---
status: research
type: research
tags: [research, animation, procedural-locomotion]
created: 2026-10-29
updated: 2026-12-07
team: Roblox animation
sources: 22
---

# Procedural locomotion in Luau (layered on top of authored animation)

Question: can code-driven locomotion (sine gait, foot IK, lean from acceleration, weight shift, bob) layered over authored clips make the lobby character and unit swarms feel heavier and more alive, without breaking the authored look?

Short answer: yes, but only as thin offset layers. Authored clips stay the base pose. Procedural code adds small offsets to joint `Transform` (or to IK targets) in `RunService.PreSimulation`, after the Animator has written its pose for the frame. Keep the offsets small, smooth them with springs, and gate them by distance and throttling state. Other notes already cover the adjacent ground: [[animation-ik-and-head-look]] (IKControl setup and head look), [[animation-walk-run-cycles]] (authored cycles), [[animation-many-units-npcs]] (swarm budgets), [[animation-easing-curves-and-springs]] (easing and spring maths). This note focuses on the Luau code paths and the layering/replication rules.

## Key rules (TL;DR)
- Layer procedural motion as offsets. Read the joint's current `Transform`, multiply in a small `CFrame` offset, and write it back. Do this in `RunService.PreSimulation`. Per the Motor6D reference, Animator writes `Transform` between PreAnimation and PreSimulation, so a PreSimulation write is the one that survives the frame.
- Motor6D `Transform` writes are deferred. Roblox says they apply as a batch in a parallel job after PreSimulation. Do not read back a value you wrote earlier in the same frame and expect it to be applied yet.
- Prefer AnimationConstraint for R15 avatars. The reference says R15 characters spawn with AnimationConstraints instead of Motor6Ds when AvatarJointUpgrade is enabled (default for new experiences). AnimationConstraint `IsKinematic = true` (the default) behaves like Motor6D, so the same layering logic applies.
- `Transform` is not replicated. Do not expect client offsets to reach other clients through the joint. Replicate the inputs (speed, state, phase seed) and recompute the offset on each client.
- Replicate small, low-rate state. Use Attributes for slow state and an UnreliableRemoteEvent for fast per-frame data. The UnreliableRemoteEvent docs cap a payload at 900 bytes and say packets can drop or arrive out of order, so every packet must be self-contained.
- Use springs for anything that responds to velocity change (lean, weight shift, head stabilisation). Clamp `dt`, and sub-step when stiffness is high, because explicit springs with too little damping go unstable.
- Gate every procedural layer by `Animator.EvaluationThrottled`. When throttled, the Animator reuses the previous pose, so skip new offsets that frame to avoid fighting a stale pose.
- Do not run raycasts per frame per foot. Raycast only on step events, or on a fixed interval (for example every 2 to 4 frames), and cache the last hit.
- IKControl overrides the authored animation for every joint between its ChainRoot and EndEffector. A procedural `Transform` offset on those joints will be overridden. Put procedural offsets on joints outside the IK chain, or drive the IK Target instead.
- Keep Instance reads out of parallel code. Parallel Luau (Actors) restricts Instance hierarchy reads, and `AdjustWeight` is marked unsafe for parallel use. Do the pure maths in parallel, then apply on the main thread.
- Test on phone-class hardware with the real NPC count. The forum evidence for many-NPC scaling is anecdotal.

## Details

### 1. Sine gait generator (no IK)
A gait generator is a phase accumulator plus per-joint curves. Phase advances with horizontal speed so the feet do not slide when speed changes.

```lua
-- Server or client LocalScript; runs per visible character
local RunService = game:GetService("RunService")

local GAIT = {
    strideLength = 4.0,   -- studs per full cycle (tune per unit, see Roblox-specific limits)
    hipAmp = math.rad(22),
    kneeAmp = math.rad(35),
}

local function makeGait(rig)
    -- rig: { hipL = Motor6D|AnimationConstraint, hipR = ..., kneeL = ..., kneeR = ... }
    local phase = 0
    return function(speed, dt)
        phase += (speed / GAIT.strideLength) * math.pi * 2 * dt
        local s = math.sin(phase)
        -- knee bends only during swing (second half of the cycle)
        local swingL = math.max(0, -math.cos(phase))
        local swingR = math.max(0, math.cos(phase))
        local hipL = CFrame.Angles(s * GAIT.hipAmp, 0, 0)
        local hipR = CFrame.Angles(-s * GAIT.hipAmp, 0, 0)
        rig.hipL.Transform = rig.hipL.Transform * hipL
        rig.hipR.Transform = rig.hipR.Transform * hipR
        rig.kneeL.Transform = rig.kneeL.Transform * CFrame.Angles(swingL * GAIT.kneeAmp, 0, 0)
        rig.kneeR.Transform = rig.kneeR.Transform * CFrame.Angles(swingR * GAIT.kneeAmp, 0, 0)
    end
end
```

Notes:
- Radians only. Sine and cosine take radians, and sin(x) and cos(x) are a quarter cycle apart, not opposite.
- A pure sine gait looks like a wobble. Use it as a secondary layer under an authored walk (small amplitude) or for units with no authored clip. Authored clips still carry the character.
- Keep amplitudes under about 20 to 25 degrees for a layer on top of an authored clip, or the two will visibly fight.

### 2. Layering safely: where and how to write offsets
The reference material gives the timing rules:

```lua
local RunService = game:GetService("RunService")
local animator = humanoid:FindFirstChildOfClass("Animator")

RunService.PreSimulation:Connect(function(dt)
    if animator and animator.EvaluationThrottled then
        return -- Animator reused last frame's pose; new offsets would fight it
    end
    -- layer offsets here: read Transform (Animator's pose), multiply, write back
end)
```

- Read-multiply-write is the pattern. Writing a fresh CFrame without multiplying throws away the authored pose.
- Do not write `C0`/`C1` for this. The Motor6D docs recommend `Transform` for custom animation. Writing `C0` each frame also fights any replicated joint setup.
- Stepped vs PreSimulation: older forum code uses `RunService.Stepped` to set Motor6D angles. Stepped runs before physics in the frame; PreSimulation is the documented point for `Transform`, and it runs right after the Animator writes. Prefer PreSimulation for layering.
- For AnimationConstraint, the reference says the same layering pattern applies to `Transform`. Keep `IsKinematic = true` for animation-driven limbs. Only use `false` for ragdoll-like or physics-driven offsets, where `MaxForce` and `MaxTorque` limit the applied force.

### 3. Spring-driven lean from acceleration
Lean responds to change in velocity, not velocity itself. Compute acceleration in the root's local space, feed it through a spring, and convert the spring state into torso angles.

```lua
local Spring = {}
Spring.__index = Spring

function Spring.new(stiffness: number, damping: number)
    return setmetatable({ k = stiffness, c = damping, x = Vector3.zero, v = Vector3.zero }, Spring)
end

-- Semi-implicit Euler with sub-steps. Explicit springs go unstable when k*dt is large.
function Spring:step(target: Vector3, dt: number): Vector3
    dt = math.min(dt, 1 / 30)
    local n = math.ceil(dt / (1 / 120))
    local h = dt / n
    for _ = 1, n do
        local a = (target - self.x) * self.k - self.v * self.c
        self.v += a * h
        self.x += self.v * h
    end
    return self.x
end

-- Lean controller, one per character
local lean = Spring.new(120, 14)   -- critically damped-ish: c ~= 2*sqrt(k) = ~21.9; 14 is underdamped
local prevLocalVel = Vector3.zero
local MAX_LEAN = math.rad(8)
local LEAN_GAIN = 0.004            -- studs/s^2 -> radians; tune in Studio

RunService.PreSimulation:Connect(function(dt)
    local root = character.PrimaryPart
    local localVel = root.CFrame:VectorToObjectSpace(root.AssemblyLinearVelocity)
    local localAcc = (localVel - prevLocalVel) / math.max(dt, 1e-4)
    prevLocalVel = localVel

    local s = lean:step(localAcc, dt)
    -- Roblox forward is -Z. Accelerating forward (acc.Z < 0) should pitch the torso forward.
    local pitch = math.clamp(-s.Z * LEAN_GAIN, -MAX_LEAN, MAX_LEAN)
    local roll  = math.clamp( s.X * LEAN_GAIN, -MAX_LEAN, MAX_LEAN)

    local torso = rig.Waist -- Motor6D/AnimationConstraint at the base of the spine
    torso.Transform = torso.Transform * CFrame.Angles(pitch, 0, roll)
end)
```

Caveats:
- The `Velocity` sign and axis mapping above are a starting point. Verify in Studio with a debug print of `s` while the character runs and stops. Do not assume the signs.
- Damping: a DevForum thread on a physics character controller reports that high spring force with too little damping was unstable. Start with damping near critical (c ≈ 2·√k) and lower it only for visible bounce.
- The "turn lean" needs lateral velocity change, so the roll uses `localAcc.X`. The DevForum tilting thread reports that left/right lean needs both X and Z together. Use a single 3D spring, as here, rather than two separate ones.
- Clamp the lean. Heavy-looking is mostly about a small, slow response; big angles look cartoony at phone scale.

### 4. Weight shift and head stabilisation
- Weight shift: lerp the pelvis `Transform` sideways toward the stance foot. Drive the target from the phase of the gait (`sin(phase)`) and smooth it through a spring. Keep it under about 0.1 studs for a lobby character.
- Head stabilisation: counter-rotate the head by the inverse of the torso's procedural angles, so the head stays level while the body leans. Apply to the neck joint in the same PreSimulation callback, after the torso write. Use the head look system from [[animation-ik-and-head-look]] for aiming. Keep stabilisation and look-at as separate layers.
- An IKControl with Type `LookAt` can drive the head, with the torso as ChainRoot. Per a DevForum thread, neck limits come from constraints on the joints (for example BallSocket limits), not from the IKControl itself. Treat this as anecdotal.

### 5. Foot IK with raycasts and ground adaptation
Two families are used in the community:
1. Raycast each foot to find ground height and normal, then drive a leg IK target to that point.
2. Anchor points: each leg has an anchor part that follows the character and a step target. When the anchor drifts too far from its step point and it is that leg's turn, tween the anchor to the step point. A DevForum tutorial takes this route and says it gives similar results to raycasting and is easier.

Raycast version (the one that maps to IKControl):

```lua
local params = RaycastParams.new()
params.FilterType = Enum.RaycastFilterType.Exclude
params.FilterDescendantsInstances = { character }

local FOOT_OFFSET = 0.05   -- studs above hit point (sole height above ground)
local RAY_UP, RAY_DOWN = 2, 4

local function footTarget(footWorldPos: Vector3)
    local hit = workspace:Raycast(footWorldPos + Vector3.yAxis * RAY_UP,
                                  -Vector3.yAxis * (RAY_UP + RAY_DOWN), params)
    if not hit then return nil end
    -- Orient the foot to the slope using the hit normal
    local look = hit.Normal:Cross(root.CFrame.RightVector)
    local cf = CFrame.lookAt(hit.Position + hit.Normal * FOOT_OFFSET, hit.Position + look, hit.Normal)
    return cf
end

-- Put the result on an Attachment that is the IKControl Target
footAttachL.WorldCFrame = footTarget(leftFootWorld) or footAttachL.WorldCFrame
```

Practical rules:
- Ray from above the foot (RAY_UP) and not from the root. Start the ray above the highest expected step.
- Only raycast on step events or on a fixed interval, and cache the last result.
- Use a foot-target smoother (spring or lerp) so the IK target does not snap on uneven ground.
- Pelvis drop: when one foot is far below the root, lower the root by a fraction of the difference to keep the knee bend natural. A common approach,⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​