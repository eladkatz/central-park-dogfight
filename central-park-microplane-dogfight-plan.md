# Central Park Microplane Dogfight

## Codex implementation plan and execution brief

Version: 1.0  
Target builder: GPT-5.6 Sol in Codex, reasoning effort `high`  
Target platforms: modern desktop browsers and iPad Safari  
Runtime AI dependency: none

---

## 1. Execution contract for Codex

Build the playable version-one browser game defined in this document. Treat the decisions labeled **locked** as product requirements. Treat values labeled **initial tuning value** as centralized configuration that must be easy to adjust after playtesting.

If two parts of the document appear to conflict, use this authority order: locked product decisions, success criteria and boundaries, detailed system behavior, initial tuning values, then implementation suggestions. Report a genuine locked-rule conflict rather than silently choosing one.

Start by inspecting the repository and preserving any working conventions already present. If the repository is empty, create the project structure described below. Work milestone by milestone, but continue through the full version-one scope rather than stopping after scaffolding or a visual mockup.

### Success means

- Two players can create and join a private match from separate computers or iPads using a short room code.
- Each player receives a full-screen third-person chase view of their own microplane and controls it without using a mouse during flight. Version one has no split-screen view.
- Flight, fuel, radar, pickups, guns, rockets, damage, collisions, the storm boundary, win, draw, disconnect, and rematch states work as specified.
- The game is fun and readable in a gray-box arena before Central Park visual polish is added.
- The stylized Central Park arena is recognizable, performant, and does not obscure opponents or pickups.
- Multiplayer outcomes are decided by the authoritative server, with local prediction and remote interpolation keeping flight responsive.
- Tunable gameplay values live in one documented shared configuration surface.
- Changed behavior has targeted automated tests. The final build has no known console errors and passes build, typecheck, lint, unit, integration, and browser smoke checks available in the repository.
- The final game is played in a real browser on desktop and a touch-sized viewport. Visual layout, input, match flow, and major failure states are inspected and revised before completion.

### Boundaries

- Do not add accounts, public matchmaking, progression, monetization, multiple aircraft, aircraft classes, flares, a shrinking storm, a match timer, split-screen play, mouse flight controls, or OpenAI API calls at runtime.
- Do not replace the arcade flight model with a realistic rigid-body flight simulator.
- Do not allow assistance, camera behavior, arena boundaries, or collision recovery to override active player steering.
- Do not hide important tuning values across components. Keep them in shared typed configuration.
- Do not invest in detailed Central Park art until the gray-box flight and combat loop is playable and multiplayer-safe.
- Do not adopt a large backend stack merely because it appears in a generic template. Version one needs private rooms and live matches, not a database, accounts, Redis, or leaderboards.
- Ask only if a missing decision would materially change the product. For implementation details and tuning values, make the smallest reasonable assumption, document it, centralize it, and continue.

### Working method

1. Create or update `PLAN.md` from this document and create a concise repository `AGENTS.md` containing the real commands, architecture boundaries, validation expectations, and locked non-goals.
2. Keep a compact milestone log under `.logs/implementation.md`. Record decisions, failed approaches, measurements, and remaining risks, not hidden chain-of-thought.
3. Implement the shared simulation and gray-box game first.
4. Validate each milestone immediately with the narrowest useful tests.
5. Use deterministic seeds and a debug harness so game state can be inspected and replayed.
6. Use browser automation for flows and visual inspection, but do not treat a passing screenshot test as proof that controls feel good.
7. If generating visual assets, save reusable generation prompts under `.prompts/`; prefer procedural geometry and simple authored assets for the first playable version.
8. Finish by performing the critical review checklist in Section 17 and report any unresolved evidence or validation limits.

---

## 2. Product vision

The game is a fast, readable 1v1 arcade dogfight between two microplanes flying over a stylized miniature Central Park. Each player hunts the opponent, manages fuel and limited ammunition, uses landmarks as cover, and wins by destroying the opponent's single life.

The intended emotional rhythm is:

1. Search and plan a route.
2. Receive a radar clue or reveal yourself by firing.
3. Intercept and enter a close dogfight.
4. Decide whether to chase, evade, rearm, repair, or refuel.
5. Converge at the dangerous Great Lawn fuel zone.
6. Produce a decisive destruction, desperate zero-fuel recovery, crash, draw, or rematch.

The game should feel accessible within the first minute but still reward control of speed, altitude, turn energy, cover, rocket timing, and resource routes.

---

## 3. Locked version-one rules

### Match

- **Locked:** Private 1v1 internet rooms using a short room code. The same system must work on a shared Wi-Fi network.
- **Locked:** One life per player.
- **Locked:** No match timer.
- **Locked:** Destroying the opponent ends the match immediately.
- **Locked:** A simultaneous destruction in the same authoritative simulation step is a draw.
- **Locked:** Winner/draw presentation must identify the decisive cause: gun, rocket, self-rocket, scenery collision, plane collision, storm, fuel emergency, or disconnect.
- **Locked:** Both players receive a prominent rematch action. A rematch fully resets the world and randomly selects another balanced spawn pair.

### Aircraft

- **Locked:** Version one has one aircraft model with two strongly contrasting colors.
- **Locked:** Both aircraft have identical speed, handling, weapons, fuel capacity, hitboxes, and damage rules.
- **Locked:** The lobby and network protocol include a `planeId` so cosmetic aircraft selection can be added later without changing match messages.
- **Locked:** Do not show nonfunctional future aircraft choices.

### Awareness

- **Locked:** The minimap is always present.
- **Locked:** A synchronized global radar pulse occurs every 10 seconds and reveals both players for 2.5 seconds.
- **Locked:** During a reveal, the opponent updates live on the minimap and a top-screen directional hint points toward them with an above/below altitude cue.
- **Locked:** No last-known-location ghost remains when a reveal ends.
- **Locked:** An opponent within proximity range is continuously revealed in the same way and triggers a one-time radar-contact alert.
- **Locked:** Gunfire and any rocket launch reveal the shooter for two seconds. Sustained gunfire refreshes the reveal.
- **Locked:** Radar information never creates or preserves a rocket lock. Rocket lock requires visual targeting and line of sight.
- **Locked:** There is no rear-view camera button. Proximity radar, threat direction, sound, tracers, and missile warnings provide rear awareness.

### Survival resources

- **Locked:** Health begins at 100 and does not regenerate.
- **Locked:** Shield begins at 100 and does not regenerate.
- **Locked:** Ordinary weapon and nonfatal collision damage drains shield first, with overflow applied to health.
- **Locked:** Health and shield require separate pickups.
- **Locked:** A player at the relevant maximum cannot consume or deny that pickup.
- **Locked:** Storm damage bypasses shield.

### Fuel

- **Locked:** Fuel has a maximum of 100 and is consumed by engine power and boost.
- **Locked:** All ordinary fuel pickups are concentrated in the central Great Lawn fuel zone.
- **Locked:** At zero fuel, an eight-second emergency countdown begins.
- **Locked:** During the emergency, throttle and boost stop working, but the player can glide, steer, and fire.
- **Locked:** Collecting fuel cancels the emergency immediately and restarts the engine.
- **Locked:** Reaching zero on the countdown destroys the plane.
- **Locked:** The emergency uses a pulsating red gradient at the screen edge, an unmistakable countdown, an escalating alarm, engine sputter, final camera vibration, and a visible smoke trail without covering the reticle or minimap.

### Weapons

- **Locked:** Gun ammunition is limited.
- **Locked:** The gun is hitscan, fires while held, deals 2 damage per confirmed hit, fires quickly, and leaves visible tracers.
- **Locked:** Gunfire uses a small forgiveness zone rather than exact aircraft geometry or bullet magnetism. The game never steers the reticle or bends bullets.
- **Locked:** A direct rocket hit deals 100 damage. Splash damage falls with distance.
- **Locked:** Players start with two rockets and can carry at most four.
- **Locked:** A rocket has a three-second firing cooldown.
- **Locked:** A rocket can be fired without a lock and then travels straight along the reticle.
- **Locked:** A completed visual lock creates a homing rocket with limited turning capability.
- **Locked:** Version one has no flares. Players evade homing rockets by maneuvering, boosting, and breaking line of sight with scenery.
- **Locked:** Armed rocket splash damages either plane, including the shooter.

### Collision and boundary

- **Locked:** Scenery collision severity depends on impact speed, angle, and collider category.
- **Locked:** Light contact causes damage and speed loss. Hard glancing contact causes heavier damage and a brief control disturbance. A direct high-speed impact destroys the plane regardless of shield.
- **Locked:** Thin foliage is more forgiving than ground, water, buildings, bridges, and large trunks.
- **Locked:** Planes physically collide with each other using relative velocity and impact angle.
- **Locked:** The arena perimeter and altitude ceiling are surrounded by a static damaging storm rather than an invisible wall or forced turn.
- **Locked:** The storm removes 15 health per second, bypassing shield. Re-entering the arena stops damage immediately, but lost health remains lost.
- **Locked:** The player retains full control and weapons while outside. No pickups exist outside the safe area.

---

## 4. Initial balance configuration

All values in this section are **initial tuning values**, except values already marked locked above. Put them in a typed, shared configuration file and expose them in a development-only tuning panel. Never allow the production client to authoritatively change them.

### Flight and arena

| Parameter | Initial value or target |
|---|---:|
| Start speed | 80 mph indicated |
| Minimum stable glide speed | 60 to 70 mph indicated |
| Maximum normal speed | 260 mph indicated |
| Maximum boosted speed | 300 mph indicated |
| Boost speed impulse | approximately +70 mph |
| Boost fuel cost | 8 fuel |
| Boost cooldown | 10 seconds |
| Neutral-input delay before gentle leveling | 0.4 to 0.6 seconds |
| End-to-end arena traversal at normal maximum | 18 to 25 seconds |
| End-to-end traversal while boosted | 12 to 18 seconds |
| Proximity radar range | 200 meters/world-equivalent units |
| Nearby pickup sensor range | 225 meters/world-equivalent units |
| Storm health damage | 15 per second, locked |

The speedometer displays mph for fantasy and readability. Choose world scale to achieve the traversal targets rather than forcing geographically accurate meters. A useful gray-box starting footprint is roughly 2,400 by 1,200 world units with a playable vertical band of approximately 30 to 300 units. Adjust based on measured encounter time.

### Fuel economy

| Parameter | Initial value or target |
|---|---:|
| Maximum fuel | 100 |
| Full-power burn | approximately 1 fuel/second |
| Idle burn | zero or negligible |
| Low-fuel warning | 30 fuel |
| Critical warning | 15 fuel |
| Fuel pickup | +35 fuel |
| Active Great Lawn fuel bubbles | 3 |
| Fuel bubble respawn | 10 to 12 seconds at another circuit position |
| Aggressive flight endurance | roughly 70 to 100 seconds depending on boost use |
| Careful flight endurance | roughly 120 seconds or more |

Zero throttle must not enable indefinite level flight. An unpowered plane glides, slowly loses altitude/energy, and eventually needs thrust to avoid ground or water. Diving can exchange altitude for speed but cannot create energy forever. This rule is essential because the match has no timer and fuel is the convergence mechanic.

### Gun

| Parameter | Initial value |
|---|---:|
| Damage | 2 per hit, locked |
| Fire rate | 12 rounds/second |
| Starting ammunition | 240 rounds |
| Carrying capacity | 360 rounds |
| Gun pickup | +120 rounds |
| Effective range | 350 meters/world-equivalent units |
| Gun hit-volume expansion | 15% to 20% beyond visible collision volume |
| Server rewind cap | 150 ms |

At 12 confirmed hits per second, perfect uninterrupted tracking takes about 8.3 seconds to remove 200 combined shield and health. Practical time-to-kill should be longer because the opponent maneuvers and line of sight breaks. Do not increase aim forgiveness or fire rate until this is measured with real controls.

### Rockets

| Parameter | Initial value |
|---|---:|
| Starting rockets | 2, locked |
| Carrying capacity | 4, locked |
| Rocket pickup | +1 |
| Direct damage | 100, locked |
| Maximum splash damage | 60 |
| Minimum splash damage inside radius | 15 |
| Splash radius | 25 meters/world-equivalent units |
| Arming distance | 20 meters/world-equivalent units |
| Fire cooldown | 3 seconds, locked |
| Lock time | 2.25 seconds |
| Lock cone | approximately 10 to 12 degrees around the reticle |
| Lock range | approximately 60 to 500 meters/world-equivalent units |
| Line-of-sight break grace | approximately 0.35 seconds |
| Rocket speed | faster than a boosted plane, initially about 210 to 230 world units/second |
| Rocket lifetime | 4 to 5 seconds |
| Homing turn-rate cap | tune so a well-timed hard turn or obstacle can defeat it |

Use an occlusion-aware splash calculation. Solid scenery blocks or substantially reduces splash rather than damaging through buildings or terrain. Apply identical splash rules to the shooter and opponent.

A directly hit aircraft receives 100 total damage from that rocket, not 100 direct damage plus additional splash from the same explosion. Other aircraft inside the radius, including the shooter, receive the distance-based splash calculation.

### Pickups outside the fuel zone

Use authored spawn sockets distributed around multiple landmarks. The server maintains category quotas and chooses eligible empty sockets with a deterministic seeded random generator. Do not use unconstrained random spawning.

| Pickup | Active quota | Reward | Respawn target |
|---|---:|---:|---:|
| Gun ammunition | 3 | +120 rounds | 10 seconds |
| Shield | 2 | +35 shield | 14 seconds |
| Health | 1 | +35 health | 16 seconds |
| Rocket | 1 | +1 rocket | 20 seconds |

Pickups relocate when respawning. Avoid sockets inside colliders, outside the storm, at unreachable altitudes, directly beside spawn points, or in a single dominant camping lane. Fuel's location is always shown on the minimap. Other pickups appear only inside sensor range and include an above/below cue.

---

## 5. Flight model and controls

### Arcade-assisted flight

Use a custom fixed-step arcade flight model, not generic rigid-body airplane physics.

- Left/right input banks the plane and creates a coordinated turn.
- Up/down input controls pitch according to the player's Normal or Inverted setting.
- Active input always has full authority over assistance.
- Assistance never dodges obstacles, returns the plane to the arena, chooses a route, changes a player's intended turn, or fights a held input.
- After lateral input has been neutral for a short delay, gentle roll leveling begins.
- Apply only mild pitch stabilization when pitch input is neutral. Make it tunable and weaker than player input.
- Acceleration is fast at low speed and asymptotically slower near the maximum.
- Climbing reduces speed. Diving adds speed. Bank angle and turn rate bleed speed.
- Control effectiveness can soften at very low speed, but avoid a punishing simulation-grade stall in version one.
- Zero throttle produces a real glide with energy and altitude loss, not permanent free flight.
- Boost adds a short speed impulse, respects the 300 mph cap, consumes fuel immediately, and cannot be activated during cooldown or zero-fuel emergency.

Run simulation using a fixed timestep. Rendering may interpolate, but gameplay must not depend on display frame rate.

### Desktop controls

No mouse input is used during flight. Provide remapping later if easy, but ship these documented defaults:

| Action | Default input |
|---|---|
| Pitch and bank | Arrow keys |
| Increase/decrease throttle setting | W / S |
| Gun | Space, hold |
| Rocket | R, tap |
| Boost | Left Shift, tap |
| Pause/menu | Escape |

Keyboard bank and pitch input should ramp quickly into an analog-equivalent value rather than creating instant binary rotation. It must remain responsive enough for dodging.

### iPad controls

- Landscape orientation is required for play.
- Left thumb: analog virtual joystick controlling bank and pitch.
- Near the left control region: a vertical sticky throttle slider from idle to full power. It remains at the selected setting.
- Right thumb: a large holdable gun button.
- Above/near gun: rocket button with lock and cooldown presentation.
- Separate nearby boost button with a visible 10-second recharge ring.
- Support simultaneous touch input for steering, firing, boosting, and throttle changes.
- Prevent browser scrolling, selection, zoom gestures, and accidental page navigation during play while preserving accessible menu behavior.
- Respect device safe areas and avoid covering telemetry.

### Control preference

- The lobby offers Normal and Inverted vertical control with a small animated explanation.
- The selection applies to keyboard and touch and is stored locally.
- Normal: up climbs, down descends.
- Inverted: up pitches down, down pulls up.

---

## 6. Radar, minimap, targeting, and feedback

### Minimap

- Keep the minimap legible at a glance and stable in orientation. Start north-up with a clear local heading wedge; revisit only if playtesting shows confusion.
- Show the arena/storm boundary and the permanent Great Lawn fuel-zone marker.
- Show nearby non-fuel pickups only inside sensor range.
- Show the opponent only during global pulse, proximity contact, or weapon-generated reveal.
- Prioritize opponent and threat markers above pickup markers.

### Radar state machine

1. **Hidden:** No opponent minimap marker or directional hint.
2. **Global pulse:** Both opponents update live for 2.5 seconds every 10 seconds.
3. **Proximity:** Opponent remains live while inside proximity radius. Trigger the contact alert once on entry and use approximately one second of exit hysteresis to prevent flicker.
4. **Weapon reveal:** The shooter is live for two seconds after firing. Continued gunfire refreshes the timer.
5. If several reveal causes overlap, remain revealed until the latest cause ends.

Directional hints appear along the top/edge of the play view and include relative altitude. When the opponent is already visible near the center reticle, reduce arrow prominence rather than covering the target.

### Gun feedback

- Center reticle always visible.
- Reticle enters a valid-target state only when the server-compatible hitscan test could hit within effective range and without scenery occlusion.
- Visible tracers communicate the shooter's position and aim direction.
- Confirmed hit marker and spark.
- Shield hits and health hits use distinct color, shape, and sound. Do not rely on color alone.
- Aim forgiveness enlarges the target's gun hit volume only. It does not bend rays or pull camera/controls.

### Rocket lock and threat feedback

- The target must remain inside the lock cone, in range, and unobstructed for the configured lock duration.
- The targeting circle closes progressively and changes state as lock approaches completion.
- The attacker hears/feels a completed-lock confirmation.
- The defender hears escalating acquisition tones and a clear incoming-missile warning after launch.
- A threat-direction indicator gives approximate missile direction without exposing an exact missile minimap position.
- Homing uses a capped turn rate and continuous line-of-sight/target logic. It must overshoot rather than pivot unnaturally.
- The rocket input always attempts a launch. If the server's lock state is complete at launch, the rocket is homing; otherwise it launches dumbfire along the reticle. A dumb-fired rocket never acquires a target after launch unless later explicitly designed.

---

## 7. Damage, collision, death, and draw

### Damage order

1. Gun, rocket, splash, and nonfatal collision damage apply to shield.
2. Excess damage carries into health.
3. Storm damage applies directly to health.
4. Direct fatal-impact classification destroys the plane regardless of remaining shield or health.

### Scenery collision classes

- **Soft foliage:** forgiving contact, modest damage and speed loss.
- **Hard foliage/trunks:** normal severity calculation.
- **Solid structures:** buildings, bridges, terrain, ground, and water use full severity.
- **Fatal impact:** direct high-normal-velocity collision or other configured severe impact.

Initial outcome bands:

- Light scrape: 10 to 25 damage plus speed loss.
- Hard glancing collision: 30 to 60 damage, major speed loss, and a very brief disturbance that does not override continued input.
- Fatal impact: immediate destruction.

Use swept tests for aircraft and rockets. Do not rely on overlap at a single rendered frame.

### Plane collision

- Resolve from authoritative positions, swept volumes, relative velocity, and contact angle.
- Apply outcomes independently to both planes.
- If one survives, that player wins when the other is destroyed.
- If both are destroyed in the same server step, declare a draw.

### Rocket self-damage

- Unarmed rockets cannot explode within their arming distance.
- Once armed, the same splash curve applies to both aircraft.
- If only the shooter dies, the opponent wins.
- If both die in the same authoritative step, the match is a draw.

### Storm

- Represent the boundary visually before the player crosses it. Use an original storm/no-fly-zone treatment around the park rather than copying another game's exact art.
- On exit, immediately start continuous 15 health/second damage, red edge pulses, storm audio, and a clear return warning.
- Do not disable steering or weapons.
- Stop new damage immediately on re-entry.
- Apply the same system above the altitude ceiling.

### Fuel emergency

- At zero fuel, set throttle output to zero and disable boost.
- Start the authoritative eight-second timer.
- Continue glide physics, steering, guns, rockets, ordinary damage, radar, and pickup checks.
- Fuel collection restores fuel and ends all emergency effects immediately.
- If the timer expires first, destroy the plane with cause `fuel_emergency`.

---

## 8. Arena and visual direction

### Art direction

Create a bright, readable, stylized miniature Central Park, like a detailed tabletop diorama rather than a geographic simulator.

- Use simplified low-poly geometry and warm daylight.
- Make planes slightly oversized relative to scenery for visibility.
- Use strongly contrasting aircraft colors and silhouettes.
- Make pickups readable by shape, icon, animation, and color.
- Keep smoke, tracers, lock indicators, explosions, and the storm distinct from foliage and skyline colors.
- Avoid dense visual noise near common combat lanes.

### Recognizable landmarks

Include simplified interpretations of:

- Great Lawn, the central fuel conflict zone
- Jacqueline Kennedy Onassis Reservoir
- Bethesda Terrace and Fountain
- Bow Bridge
- Belvedere Castle
- tree-lined paths and clearings
- surrounding Manhattan skyline as a distant boundary/backdrop

Geographic fidelity is secondary to navigation, sight lines, performance, and balanced approaches.

### Great Lawn fuel zone

- Three fuel bubbles move slowly along separated aerial paths over the Great Lawn.
- A single player cannot cover every fuel bubble from one position.
- The lawn is open enough to reveal a waiting attacker.
- Trees at the perimeter provide several escape and missile-breaking routes.
- The zone is permanently marked on the minimap and identifiable from the world through a restrained vertical beacon.
- A full-fuel player cannot remove or deny fuel.

### Performance strategy

- Instance repeated trees, path props, windows, and skyline elements.
- Use level of detail and distance culling.
- Keep dynamic shadows limited to high-value nearby objects.
- Use simple server-side collision proxies separate from render meshes.
- Provide adaptive quality presets and a conservative iPad default.
- Target 60 fps where feasible, with a stable minimum target of 45 fps on the supported iPad test device. Never trade input stability or simulation timing for decorative effects.

---

## 9. HUD and screens

### Flight HUD

Preserve the requested information hierarchy while shifting elements enough on touch devices to avoid control overlap:

- Top center: fuel bar, numeric state, low/critical warning, and zero-fuel countdown.
- Top/edge: opponent directional cue during radar reveal and incoming-rocket direction.
- Top corner: minimap.
- Center: gun reticle and rocket-lock presentation.
- Bottom center: speedometer up to 300 mph and throttle-power indication.
- Bottom left region: gun ammunition, with rocket count above it. On touch, position this telemetry above/inside the joystick-safe region.
- Bottom right region: health, with shield above it. On touch, position it above the action-button cluster.
- Boost and rocket buttons show cooldown/recharge without requiring text reading.

### Required screens and states

1. Title/start
2. Create Match / Join Match
3. Lobby with room code, connection status, player colors, ready state, and Normal/Inverted control selection
4. Three-second match countdown
5. Active match
6. Connection interruption/recovery
7. Victory, defeat, or draw with cause
8. Rematch waiting state
9. Settings/pause for local presentation controls only

Do not allow local pause to pause a live server match.

### Accessibility and comfort

- Never encode shield versus health, warnings, or pickup type with color alone.
- Provide independent music/effects/alarm volume controls.
- Provide reduced camera shake and reduced flashing options while retaining countdown text, icons, and sound alternatives.
- Keep critical alarms distinct and avoid constant warning fatigue.
- Use large touch targets and readable type at iPad viewing distance.

---

## 10. Match flow

### Lobby

- Player creates a private room and receives a short human-readable code.
- Second player joins using the code.
- No accounts or public discovery.
- Server assigns contrasting colors.
- Each player selects Normal or Inverted control and marks ready.
- Keep `planeId` in lobby state, with the only version-one value selected automatically.

### Spawn

- Author several balanced paired spawn locations around outer areas of the park.
- Server randomly selects a pair and assignment.
- Players begin far apart, with no direct line of sight and no immediate rocket-lock opportunity.
- Both start with 100 health, 100 shield, 100 fuel, 240 gun rounds, and two rockets.
- Hold movement and weapons during a three-second cinematic countdown.
- Activate both players simultaneously.
- Trigger the first global radar pulse several seconds after `GO`, initially at about eight seconds.

### End and rematch

- Freeze authoritative combat when a terminal win/draw is determined.
- Present the same result and cause consistently to both clients.
- Preserve a short final camera view, then show rematch controls.
- Rematch requires both players to accept, then resets all transient state, pickups, seed, spawn pair, damage, ammunition, fuel, and cooldowns.

### Disconnect policy

This was not a product-level choice, so implement the smallest fair private-room behavior:

- Before match start: return the remaining player to a waiting lobby.
- During a match: pause authoritative simulation and show a reconnection state for up to 10 seconds.
- If the player returns, use a short synchronized resume countdown.
- If not, award the connected player a win by disconnect.
- Losing browser focus alone must not immediately count as disconnect, but a backgrounded client cannot pause the match locally.
- Keep this policy isolated so it can be changed after testing for abuse or mobile-browser behavior.

---

## 11. Technical architecture

### Recommended repository shape

```text
apps/
  client/           React UI, Three.js renderer, input, audio, prediction
  server/           Fastify HTTP, WebSocket rooms, authoritative match loop
packages/
  config/           typed balance and feature configuration
  protocol/         versioned network messages and validation
  sim/              shared fixed-step flight, weapons, damage, radar, pickups
  arena/            authored spawn sockets and simplified collision data
tests/
  e2e/              browser and two-client flows
  simulation/       deterministic gameplay and balance harnesses
.logs/
.prompts/
AGENTS.md
PLAN.md
```

Use a workspace-capable package manager already present in the repo. If none exists, choose a conventional TypeScript workspace and document the commands.

### Client

- TypeScript, React, Vite, and Three.js.
- React owns menus and HUD. Three.js owns the rendered game world.
- Keep the fixed-step simulation outside React render state.
- Client predicts only its own flight from acknowledged inputs.
- Client interpolates remote aircraft, rockets, and replicated world state.
- Reconcile local prediction smoothly without hiding meaningful server correction.
- Use Web Audio or browser audio with an explicit user gesture to unlock sound on iPad.
- Store only local preferences such as control inversion, volume, and quality.

### Shared simulation

- Fixed timestep with deterministic ordering.
- Typed entities and explicit state machines.
- Shared flight integration and collision proxies used by client prediction and server authority.
- Seeded pickup placement.
- Centralized damage functions and terminal-resolution ordering.
- Simulation clock independent of render frame rate.
- Development snapshot/replay capability sufficient to reproduce a short failure trace.

Avoid depending on full rigid-body determinism across browser and Node runtimes. Use custom arcade math and simple spheres, capsules, boxes, and swept tests for authoritative gameplay. Render meshes may be more detailed than collision proxies.

### Server

- Node.js TypeScript, Fastify for health/room endpoints, and WebSockets for live state.
- Server owns room codes, readiness, match seed, fixed simulation loop, spawn assignment, fuel/ammo counts, weapon acceptance, hits, damage, pickups, storm, death, draw, and rematch.
- Server owns and verifies rocket lock progress from authoritative relative pose, range, cone, and line of sight. The client requests a rocket launch only; the server decides whether the launch is homing or dumbfire from the authoritative lock state.
- No database is required for version one.
- Validate and rate-limit client input messages.
- Never accept client-authored positions, damage, ammo, cooldown completion, pickup collection, or match result.
- Send inputs with sequence numbers; acknowledge processed input so the local client can reconcile.
- Use remote snapshots with interpolation buffering.
- For hitscan, rewind target collision proxies to a bounded timestamp based on measured latency, capped initially at 150 ms.
- Do not rewind scenery or allow shots through present/rewound solid cover.

### Network cadence

Initial tuning targets:

- Shared simulation: start at 60 fixed steps/second. Client prediction and server authority must use the same configured `SIM_HZ`. If profiling forces a later move to 30, change and revalidate the shared value rather than letting client and server choose independently. Swept collision remains required.
- Client input send: 30 messages/second with compact state and sequence numbers.
- Server snapshots: 20 to 30/second.
- Client render: display refresh rate with interpolation.

Measure bandwidth and CPU before optimizing. Correctness and smooth local control are more important than premature binary protocol work. Start with versioned validated JSON messages if simpler, then compact only if measurements justify it.

### Deployment

- Client may be statically hosted.
- Server requires a public TLS WebSocket endpoint and a host that supports long-lived connections.
- Configure the server URL through environment variables and include `.env.example` without secrets.
- Provide health endpoints and concise deployment documentation.
- Keep local two-window and same-Wi-Fi development possible before public deployment.

---

## 12. Network protocol and authoritative ordering

Define and validate versioned messages for at least:

- create room, join room, leave room
- lobby state, ready state, control preference metadata, planeId
- client input frame with sequence and local timestamp
- authoritative snapshot with server tick
- fire gun start/stop intent
- fire rocket intent; the server derives lock/dumbfire mode
- radar/reveal events
- pickup collection/respawn
- damage event with cause and source
- zero-fuel emergency start/cancel/expire
- match terminal result
- disconnect/reconnect/resume
- rematch request/accept/start

Within each authoritative tick, use a documented stable order so simultaneous events are fair. One workable initial order is:

1. Apply accepted inputs.
2. Integrate flight and rockets with swept collision.
3. Resolve scenery and plane collisions.
4. Resolve gun shots and rocket explosions.
5. Resolve pickups and fuel emergency cancellation.
6. Apply storm and emergency expiration damage.
7. Determine terminal outcomes after all same-tick damage is applied.
8. Emit events and snapshot.

Review this order with edge-case tests. In particular, define whether a same-tick fuel pickup beats emergency expiration. The recommended player-friendly rule is that a valid pickup during the same tick cancels expiration before the terminal check.

---

## 13. Development and debug tooling

Create a development-only panel or command surface that can:

- show client/server tick, latency, interpolation delay, correction size, fps, draw calls, and entity counts
- adjust shared tuning values in local/offline mode
- refill or drain fuel/ammo/health/shield
- force radar pulse, proximity reveal, lock, incoming rocket, storm, collision, and zero-fuel states
- teleport to authored test points
- display flight vectors, hit volumes, collision proxies, lock cone, rocket path, spawn sockets, and storm boundary
- run deterministic seeds
- spawn a simple bot or target drone
- capture a bounded simulation trace for a failed test

Do not ship this panel enabled in production.

### Test bot

Build a deliberately simple bot for development and simulation, not as version-one player-facing scope. It should be able to:

- patrol and maintain flight energy
- navigate toward fuel when low
- seek nearby relevant pickups
- react to radar contact
- turn toward and fire at the opponent
- attempt a basic rocket evade
- avoid leaving the arena when possible

The bot enables repeatable matches, balance telemetry, and browser testing without requiring a second person for every run.

---

## 14. Milestone implementation plan

### Milestone 0: Repository contract and runnable shell

Deliver:

- repo inspection and architecture decision record
- `PLAN.md`, concise `AGENTS.md`, real commands, workspace structure
- client start screen and empty Three.js scene
- server health endpoint and WebSocket connection skeleton
- shared configuration and protocol packages
- CI/local validation commands

Done when:

- clean install and documented dev command work
- client and server start together
- build, typecheck, lint, and a minimal test run succeed
- no gameplay art work has displaced the core architecture

### Milestone 1: Offline gray-box flight

Deliver:

- fixed-step shared flight model
- chase camera with mild horizon stabilization
- desktop and iPad inputs
- throttle, speed curve, turn/climb/dive energy, boost, fuel consumption
- gray-box arena, ground/water, altitude/perimeter storm
- HUD for fuel, speed, boost, storm, and zero-fuel emergency
- collision proxies and severity bands

Done when:

- flight works without a mouse and feels controllable on keyboard and touch viewport
- assistance never overrides held input
- frame-rate variation does not materially change flight results
- zero throttle cannot sustain infinite level flight
- boost cooldown and fuel costs are authoritative in offline simulation
- zero-fuel recovery and expiration work
- storm deals direct health damage and stops on re-entry

### Milestone 2: Offline combat and resources

Deliver:

- target drone/simple bot
- gun hitscan, ammo, tracers, forgiveness hit volume, range, hit feedback
- dumbfire and lock-on rockets, cooldown, arming, limited homing, warnings, splash, self-damage
- shield/health damage order
- plane/scenery collision outcomes and draw resolution
- fuel circuit and distributed non-fuel pickup quotas
- radar pulse, proximity contact, firing reveal, minimap, directional and altitude cues
- win/draw/rematch state

Done when:

- one complete local match can be played repeatedly against the bot
- two direct rockets are required to kill a fully protected untouched opponent
- a hard maneuver or solid obstacle can defeat a representative homing rocket
- full players cannot deny pickups
- radar never creates a missile lock
- simultaneous terminal events resolve deterministically

### Milestone 3: Private-room multiplayer

Deliver:

- room create/join/ready flow
- random paired spawns and three-second countdown
- server-authoritative match loop
- input sequencing, local prediction, reconciliation, remote interpolation
- authoritative weapons, hits, pickups, storm, fuel, deaths, draws, and rematches
- bounded hitscan lag compensation
- disconnect/reconnect policy
- local two-window and two-device configuration

Done when:

- two browser instances complete multiple matches without divergent results
- both clients see the same health, shield, fuel, ammo, pickup, and terminal state
- local control remains responsive under simulated latency
- gun results remain understandable at 0, 75, and 150 ms latency
- clients cannot create health, ammo, damage, cooldown, position, or result by changing local state
- rematch resets every transient system

### Milestone 4: Stylized Central Park

Deliver:

- recognizable low-poly arena landmarks
- Great Lawn fuel zone and approaches
- instanced foliage, paths, water, skyline, lighting, and distance treatment
- authored collision proxies, pickup sockets, and balanced spawn pairs
- visual storm boundary
- readable aircraft, pickups, tracers, rockets, smoke, sparks, and explosions
- adaptive quality and iPad-safe presentation

Done when:

- landmarks improve navigation instead of merely decorating the scene
- opponents remain readable against trees, water, sky, and skyline
- common routes do not contain invisible or misleading colliders
- every pickup socket is reachable and storm-safe
- target performance is met on desktop and the supported iPad test device

### Milestone 5: Product polish and deployment

Deliver:

- finalized lobby, loading, connection, result, and rematch UX
- complete audio and haptic-capable feedback
- Normal/Inverted persistence
- accessibility/comfort settings
- public TLS WebSocket deployment configuration
- smoke tests against deployed client/server
- tuning report and known-risk list

Done when:

- a new player can create, join, understand controls, play, see why the match ended, and rematch without developer help
- iPad audio unlock and touch behavior work after a normal user gesture
- no critical state depends on color alone
- deployed private rooms work across different networks
- all available validation passes with no known critical console or server errors

---

## 15. Automated validation plan

### Unit and deterministic simulation tests

Test at minimum:

- throttle acceleration curve, normal cap, boost cap, cooldown, and fuel charge
- turn/climb/dive speed effects and neutral leveling priority
- identical fixed-step result across different render-frame schedules
- no infinite unpowered level flight
- zero-fuel start, cancellation, same-tick pickup, and expiration
- shield overflow into health
- storm bypassing shield at exactly 15 health/second
- gun fire rate, ammunition, range, 2 damage, occlusion, and forgiveness bounds
- rocket arming, dumbfire, lock duration, line-of-sight break, cooldown, homing cap, lifetime, direct damage, splash falloff, occlusion, and self-damage
- pickup quotas, relocation, capacity denial prevention, and valid sockets
- global pulse timing, proximity hysteresis, overlapping reveals, firing reveal refresh, and no stale marker
- collision severity categories, swept collision, fatal impact, plane collision, and same-tick draw
- authoritative tick ordering and terminal causes

### Server integration tests

- create/join/ready/start lifecycle
- invalid or duplicate room code handling
- rejected malformed/rate-excessive inputs
- no client-authored position/damage/ammo/result
- two-client synchronization
- reconnect within grace and timeout forfeit
- rematch full reset and new spawn assignment
- hitscan rewind cap and cover behavior

### Browser flows

- create a room in one context and join from another
- choose opposite control preferences
- complete countdown, flight, pickup, weapon, damage, death, result, and rematch
- resize to representative desktop and iPad landscape viewports
- exercise simultaneous joystick/action touches through test hooks where browser automation permits
- verify no scrolling, text selection, stuck buttons, or pointer/touch cancellation bugs
- inspect low fuel, zero fuel, radar pulse, close contact, firing reveal, missile lock, incoming missile, storm, damage, victory, defeat, and draw states
- check console and network errors

### Network conditions

Run representative matches under:

- 0 to 30 ms latency
- approximately 75 ms latency
- approximately 150 ms latency
- moderate jitter
- 1% packet loss if the chosen test harness supports it

Track prediction correction size, remote jitter, accepted/rejected hits, and player-visible desynchronization.

### Performance

Measure:

- fps and frame-time percentiles
- server tick duration
- draw calls, triangles, active particles, lights, and shadow cost
- memory growth across repeated rematches
- network messages and bandwidth
- input-to-visible-response latency

---

## 16. Gameplay evaluation targets

These are hypotheses to evaluate, not reasons to falsify telemetry or overfit bots.

- Median time to first meaningful opponent contact: under 25 seconds.
- Median reacquisition after a disengagement: under 15 seconds.
- Most matches should conclude through weapons or collision rather than fuel expiration.
- Fuel-expiration deaths should initially target under 5% of representative bot and human matches.
- Despite no timer, typical matches should naturally last about 2 to 6 minutes, with very few exceeding 10 minutes.
- Great Lawn should create recurring risk without allowing one player to guard all fuel.
- Gun combat should remain useful after rockets are spent.
- A locked rocket should be threatening but regularly avoidable by a prepared pilot using a hard maneuver, boost, or scenery.
- Touch and keyboard should produce comparable maneuvering and damage opportunity without input-specific bullet magnetism.
- Critical HUD information should be understood without reading instructions during combat.

Log death cause, match duration, first-contact time, radar-source contact, fuel level over time, pickup collections, shots fired/hit, rocket mode/hit, storm exposure, and disconnects in a local development telemetry harness. Do not add production analytics without an explicit privacy decision.

---

## 17. Critical plan review and resolved risks

This section records the second-pass challenge to the design. Codex must revisit it after implementation with evidence from the actual build.

### Risk 1: No timer could create endless hiding

Why it matters: A single-life match rewards survival, and two cautious players might avoid engagement.

Resolution:

- global 10-second radar pulse
- continuous close-range contact
- firing reveals the shooter
- finite flight energy that requires fuel over time
- all fuel concentrated at a shared central conflict zone
- no indefinite unpowered level flight

Remaining validation: Measure 95th-percentile match duration. If real matches still stall, adjust pulse cadence, proximity range, fuel burn, or arena traversal before proposing a timer or shrinking storm.

### Risk 2: Central fuel could create unbeatable camping

Why it matters: A player knows a low-fuel opponent must eventually approach.

Resolution:

- three separated moving fuel bubbles rather than one pickup
- open Great Lawn sight lines
- multiple altitude and perimeter approaches
- full players cannot consume fuel
- a camper must keep flying and consuming fuel
- radar and firing reveals expose the camper
- tree-line escape routes allow line-of-sight breaks

Remaining validation: Test whether any orbit, altitude, or landmark provides dominant coverage of all three bubbles. Relocate paths or add approach cover rather than distributing ordinary fuel around the map.

### Risk 3: Fuel could still decide too many matches

Why it matters: Fuel should create conflict, not feel like routine punishment.

Resolution:

- generous initial endurance
- clear warnings at 30 and 15
- three fuel opportunities
- +35 fuel pickup
- eight-second last-chance emergency
- telemetry target below 5% fuel deaths

Remaining validation: Tune burn and pickup respawn from measured deaths. Preserve stress at zero rather than removing the emergency.

### Risk 4: Two rockets could dominate a one-life match

Why it matters: Two direct 100-damage hits can remove 200 combined protection.

Resolution:

- 2.25-second visual lock
- lock range/cone and line-of-sight requirements
- strong acquisition and incoming warnings
- limited missile turn rate and lifetime
- boost and scenery counterplay
- unguided shots require prediction
- three-second cooldown
- rocket pickup scarcity and capacity four
- gun remains required when rockets miss or deal splash only

Remaining validation: Measure locked launch hit rate and perceived fairness. Tune turn rate, warning lead time, lock cone, and splash before changing locked direct damage.

### Risk 5: Exact nose aiming could make the gun unusable

Why it matters: There is no mouse aim, targets are small, and both aircraft move quickly in 3D.

Resolution:

- slightly oversized readable aircraft
- 15% to 20% gun-only hit-volume expansion
- valid-target reticle state
- visible tracers and hit confirmation
- close-range radar awareness
- target range limit

Remaining validation: Measure hit percentage separately for touch and keyboard. Do not add camera pull or curved bullets without a new product decision.

### Risk 6: Flight assistance could fight evasive maneuvers

Why it matters: The chosen control mode is assisted but must retain agency.

Resolution:

- active input always overrides assistance
- delayed gentle leveling only after neutral input
- no auto avoidance or boundary return
- tunable, observable assist strengths
- test rapid reversals, close obstacle dodges, and boost turns

Remaining validation: Record input and resulting angular response during manual play. Reduce or disable assist components that create unwanted correction.

### Risk 7: Sticky touch throttle and keyboard controls could feel like different games

Why it matters: Touch needs a sticky slider to free fingers, while keyboard uses keys.

Resolution:

- both control the same persistent throttle-power value
- W/S adjust the same value that the touch slider sets
- identical physics, caps, fuel costs, and gun forgiveness
- keyboard inputs ramp into the same normalized flight inputs

Remaining validation: Compare route time, turn performance, boost use, and hit opportunity across devices.

### Risk 8: A 300 mph plane could cross the map too quickly

Why it matters: Geographic scale, visual speed, and encounter pacing can conflict.

Resolution:

- treat mph as readable indicated speed
- size the arena from traversal-time targets
- use a long, widened stylized park rather than strict geographic scale
- tune camera field of view, motion cues, and landmark spacing together

Remaining validation: A maximum-speed pass should feel fast without crossing the entire useful combat space before a radar reveal can inform interception.

### Risk 9: Multiplayer authority could make local flight feel delayed

Why it matters: Server authority is necessary for fairness but direct server-driven controls would feel poor.

Resolution:

- shared simulation
- client prediction for local flight
- input acknowledgements and reconciliation
- remote snapshot interpolation
- bounded lag compensation for hitscan only
- simple collision proxies and fixed timestep

Remaining validation: Inspect correction magnitude and feel at 75 and 150 ms. Fix simulation divergence rather than hiding large corrections with excessive smoothing.

### Risk 10: Central Park visuals could make combat unreadable or slow on iPad

Why it matters: Dense trees and detailed landmarks can hide targets and overwhelm mobile rendering.

Resolution:

- stylized low-poly diorama direction
- oversized planes and pickups
- instancing, LOD, distance culling, simple shadows
- collision proxies separate from visuals
- art begins only after gray-box gameplay
- adaptive quality with an iPad-safe default

Remaining validation: Inspect target visibility against every major background and measure frame-time percentiles during the busiest fuel-zone fight.

### Risk 11: Damage and terminal-event ordering could feel arbitrary

Why it matters: Plane collision, rocket splash, fuel pickup, storm, and same-tick death can happen together.

Resolution:

- authoritative stable tick order
- apply all same-tick damage before terminal resolution
- same-tick dual destruction is a draw
- same-tick valid fuel pickup cancels emergency expiration
- explicit death causes replicated to both clients

Remaining validation: Add table-driven edge-case tests and ensure clients never independently choose a winner.

### Risk 12: Alerts could overwhelm the screen and audio

Why it matters: Radar, low fuel, zero fuel, missile lock, incoming missile, storm, hits, and cooldowns can overlap.

Resolution:

- establish priority: terminal/zero-fuel/incoming missile > storm/critical fuel > damage/radar > cooldown
- use position, icon, shape, sound, and motion consistently
- duck lower-priority audio during critical alarms
- keep minimap and reticle unobstructed
- provide reduced shake/flashing and volume controls

Remaining validation: Force overlapping states in the debug harness and inspect comprehension on iPad.

### Review conclusion

The game concept remains coherent after critical review. Radar creates information, the Great Lawn creates convergence, fuel creates strategic urgency, landmarks create rocket counterplay, and one-life rules create stakes. The most important implementation discipline is to prove this loop in a gray-box build before spending time on Central Park art. The largest residual risks are missile fairness, central-fuel dominance, touch ergonomics, and high-latency reconciliation. Each has an explicit tuning surface and validation method above.

---

## 18. Final delivery checklist for Codex

Before declaring version one complete:

- [ ] All locked rules are implemented or explicitly reported as blocked.
- [ ] All tuning values are centralized and documented.
- [ ] Offline bot match is playable.
- [ ] Two local browser clients complete and rematch a synchronized match.
- [ ] Two physical devices complete and rematch a match on shared Wi-Fi.
- [ ] A deployed private room works across different networks.
- [ ] Keyboard and iPad controls are both inspected in a live browser.
- [ ] Radar sources, fuel loop, pickups, weapons, storm, collisions, death, draw, disconnect, and rematch have tests.
- [ ] Same-tick edge cases have deterministic results.
- [ ] Target performance is measured, not guessed.
- [ ] Visual states have been rendered and checked for clipping, overlap, readability, and consistency.
- [ ] Browser and server consoles have no known critical errors.
- [ ] Critical review risks have been revisited using build evidence.
- [ ] `README.md` explains install, run, test, two-device setup, deployment variables, controls, and known limitations.

When handing back, lead with what is playable, provide exact run/test commands, summarize validation performed, name any remaining blockers, and avoid claiming unperformed device or network tests.

---

## 19. Prompt-design rationale

This plan intentionally gives GPT-5.6 Sol:

- a user-visible outcome rather than a prescribed implementation for every line
- explicit success criteria and completion checks
- locked product constraints and clearly separated tuning assumptions
- a milestone order that reduces expensive rework
- authority to make safe in-scope implementation decisions
- explicit non-goals that prevent scope creep
- validation tools and stop conditions
- a critical review grounded in specific failure modes

It avoids repeated generic instructions, unnecessary examples, runtime AI features, and premature infrastructure. The plan should remain authoritative, while `AGENTS.md` should stay concise and contain only durable repository guidance and real commands.
