# Tesla Roadster · What the demo requires

**Feasibility study, 13 December 2026** · [Open the 3D replay](https://drandersson.github.io/roadster-dynamics/) · [Sync with Tesla’s video](https://drandersson.github.io/roadster-dynamics/#video) · [Inspect the Encore jets](https://drandersson.github.io/roadster-dynamics/?scene=encore&t=1.95&plot=jets#video)

Independent reconstruction. The calculations use public footage and stated assumptions. Tesla has not supplied individual jet commands or vehicle telemetry for this model.

The wall climb and the reported acceleration fit the assumed grip and drive envelope. The jump and landing place much stronger demands on gas flow and attitude control. The footage is consistent with several different vehicle masses and battery sizes. It cannot establish that the flight car carried a production battery.

**The strongest constraint is landing.** In the 2,000 kg nitrogen case below, the ramp needs about 55 kN peak lift. The last part of the modeled descent still needs about 44 kN as pressure approaches 29 bar. The kickflip needs about 30 kN as pressure approaches 23 bar. An impressive full-tank peak tells us little about these conditions. Actual pressure, thrust curves and side-force capability are unknown.

## 1 · What is observed

[Tesla’s event](https://www.youtube.com/watch?v=qt5p-_tE8d0) shows separate prototypes or runs. I treat each as a new run with the specified initial inventory. I used the [event transcript](https://elonmuskarchive.org/video/tesla-roadster-event-2026-10-16) for reported 600 L total volume, approximately 250 kg of gas and ten nozzles. [MotorTrend’s hardware inspection](https://www.motortrend.com/news/tesla-roadster-thrust-system-spacex-technology-explained) distinguishes four rear propulsion units, four lift units and two lateral units. The figure above 80 kN refers to **rear** propulsion. It is not a measured lift rating.

I inspected time-stamped [VideoFromSpace](https://www.youtube.com/watch?v=eqOfmtTJD1A) and [PCMag](https://www.youtube.com/watch?v=quRC56Z0EJw&t=101s) broadcast stills preserved in [az9713’s public frame archive](https://github.com/az9713/roadster-physics/tree/main/frames). Both show Tesla’s broadcast, so they do not supply independent instrumentation. The [by-eye HUD transcriptions](https://github.com/az9713/roadster-physics/tree/main/data) provide the altitude, pitch, downforce and g readings. The fits, mechanics, sensitivity runs and interactive rendering here are separate calculations. I did not obtain raw vehicle logs or continuously track the original video files.

| Segment | Evidence | Treatment |
|---|---|---|
| Slow wall ascent | Pitch reaches 170°, force display settles near 4,700 kg and height approaches 69 ft | Replayed through the vertical hold, inverted hold, reverse descent and reset at the base. |
| [Ramp and recovery](https://www.youtube.com/watch?v=7p5LxFdc-Qg) | [Roll frames](https://github.com/az9713/roadster-physics/blob/main/frames/roll/eq_51.9-53.9.jpg) around 52.25–53.4 s of the restream, HUD maximum 68.0 ft | Overhanging half-loop and 180° roll, separate 10° leveling motion. Nominal airborne duration 3.85 s. |
| [Kickflip](https://www.youtube.com/watch?v=r5vsHHPVhJg) | [Early frames](https://github.com/az9713/roadster-physics/blob/main/frames/jump_fast_01.jpg) and [recovery frames](https://github.com/az9713/roadster-physics/blob/main/frames/jump_fast_02.jpg) around 287.90–289.85 s. HUD maximum 26.2 ft. | Full roll over an assumed 30.5 m, based on a [separate scale estimate](https://www.youtube.com/watch?v=wvXkbzgZGV8). Nominal airborne duration 3.90 s. Horizontal speed is assumed constant. |
| [0–60 mph](https://www.youtube.com/watch?v=Zg9Q56t7bdo) | Tesla gives 0.81 s from rest and 0.67 s after rollout | Constant acceleration matches both to two decimal places. No independently calibrated speed trace. |
| [Standing encore](https://www.youtube.com/watch?v=qt5p-_tE8d0&t=1313s) | No gauges. [Wooten Labs](https://github.com/jonclegg/roadster-physics-check/blob/main/docs/METHODS.md) estimates height using car width. The upper part of the jump is hard to see. | Illustrative 3.0 s jump with a 1.93 s roll. The [pixel estimates](https://github.com/jonclegg/roadster-physics-check/blob/main/site/roadster/physics.js) carry roughly 30% scale uncertainty. |

### Was there a pause before the roll?

**No stop is visible at the lip on the roll pass.** The car hangs on its first trip, reverses down and waits at the bottom. It then climbs again and continues off the edge. The [live sequence](https://www.youtube.com/watch?v=eqOfmtTJD1A&t=4s) and [time-stamped overview](https://github.com/az9713/roadster-physics/blob/main/frames/wall/eq_overview.jpg) distinguish the passes. The timestamps below are seconds in the VideoFromSpace copy. Other edits have different start times.

| Video time | Evidence | Replay |
|---|---|---|
| About 4–12 s | The [pitch gauge](https://github.com/az9713/roadster-physics/blob/main/frames/wall/hudA.png) varies only from 89.5° to 89.9° between 11.5 and 12.5 s. | A short stop near vertical from 11.65 to 12.40 s approximates the near-stop. |
| About 17.5–28 s | The gauge stays near 170°. The car can move along the straight overhang at that same pitch. Its position relative to the lip in the 18, 20, 24 and 26 s frames brackets the turnaround. | The car slows, holds from 19.50 to 22.25 s and starts backing up. The timing and distance along the straight are estimates. |
| About 22–39 s | The car backs down. Pitch passes 90° near 32.7 s. Near the bottom the [PCMag frames](https://github.com/az9713/roadster-physics/blob/main/frames/wall/pc_01.jpg) show roughly 1° pitch and **18 ft** indicated altitude while on the ground. | Pitch and the fixed track geometry determine the return height. The car settles at 38.5 s, then waits at the base until the second climb. |
| 45.4–52.25 s | The [fast run](https://www.youtube.com/watch?v=eqOfmtTJD1A&t=45s) approaches the lip. The height readout rises from 64.8 ft at 51.9 s to 66.2 ft at 52.2 s. The [frames at 0.1 s intervals](https://github.com/az9713/roadster-physics/blob/main/frames/roll/eq_51.9-53.9.jpg) show the car moving relative to the edge. | The fast fit reaches 9.41 m/s along the track, about 34 km/h, at release. The speed is inferred. |
| About 52.25–53.4 s | The front clears the lip before the rear, and the roof rotates away. The [second edit](https://github.com/az9713/roadster-physics/blob/main/frames/wall/flip_01.jpg) shows the same sequence near 113–115 s. | A single release event starts the 180° roll, with no dwell. The available frames cannot rule out a very brief hesitation or date individual tire separations. |

**First-pass fit.** The car travels along the same centerline in both directions. The fit integrates a nonnegative spline for the speed of each leg, with direction reversed on the way down and zero speed and acceleration at the modeled holds. Pitch determines position on the bend. The estimated turnaround is 1.5 m beyond the bend, about 5.15 m short of the modeled release point. The modeled first peak is 19.43 m. The HUD keeps rising to 69.1 ft (21.06 m) even as the picture begins to show reverse motion. I retain those readings for comparison. The first-pass pitch residual is about 0.46° RMS on the same observations used to reconstruct the motion. There is no independent validation of exact stop times.

**Playback.** In Ramp & roll, choose **Both passes** for the continuous timeline, **Up & down** for the first pass with its reset, or **Fast run** for the original 10.70 s sequence. The first Play starts at the beginning of modeled motion, about 4 s on the video clock. Rewind includes the initial stationary footage. The individual fast replay starts at local zero and shows the corresponding video time beside the pitch. The altitude dots include the drifting first gauge. Use the pitch plot to compare the return. Signed speed goes negative during reverse and reports magnitude in flight.

The broadcast shows the kickflip car airborne at 287.50 s with altitude still reading zero. The visible roof goes through inverted around 288.8 s. The display reaches its maximum around 289.9 s. The replay starts the jump at picture time 287.30 s and aligns this to altitude time 288.10 s. This 0.80 s offset is an estimate across different HUD and camera time bases. Vapor obscures touchdown.

The fast ramp fit uses the restream ground clock from 45.40 s to 52.25 s. I allowed a 0.30 s alignment shift on the airborne height segment, using readings from 52.55 to 56.40 s. Without that adjustment and with a 4.15 s air segment, flight-only RMS altitude error is **1.04 m**. With the adjustment it is **0.45 m**. The shift improves agreement and should not be read as a measured sensor delay.

| Height comparison | Display or image | Reference model | RMS across samples | RMS on withheld samples |
|---|---:|---:|---:|---:|
| Fast ramp incl. climb | 20.73 m | 20.46 m | 0.28 m | 0.26 m |
| Kickflip | 7.99 m | 7.98 m | 0.11 m | 0.11 m |
| Encore | At least ~6.4 m, apex missing | 7.35 m | 0.95 m | No fit performed |

Every third height observation was withheld from the fast ramp speed and flight acceleration fits. This tests interpolation within one broadcast. Timing, shape and event boundaries still use common evidence. Height agreement is much easier to achieve than accurate second derivatives. HUD proper-force peaks near 3.3 and 3.5 g exceed the smooth vertical estimates near 2.9 g. Multiplying the displayed peaks by the initial mass gives **65 and 69 kN** if they were all vertical. Their direction, filtering and synchronization are unverified.

### Reading roll and exhaust across shots

In the synced replay, **Broadcast** follows the key shot directions. The framing stays close to the car so you can inspect the outlets. **Tracking** keeps a continuous angle. Pick **Front view** or **Rear view** while paused to see how one physical rotation appears from opposite ends. The angle and angular rate in the data remain in the car’s frame through every cut.

| Sequence | Picture evidence in Tesla’s event | Replay interpretation |
|---|---|---|
| [Ramp](https://www.youtube.com/watch?v=qt5p-_tE8d0&t=436s) | The roof turns away at release. The underside comes into view. A diagonal stream appears around 7:17.25 alongside the downward exhaust. | The car reverses down the ramp on pass one. Pass two includes the half-roll. An early left outlet cue gives way to the right outlet during recovery. |
| [Kickflip](https://www.youtube.com/watch?v=qt5p-_tE8d0&t=671s) | The red rear strip tilts counterclockwise. Around 11:12.5 the white headlights face the camera and the parked truck faces the opposite way. Compare the [early frames](https://github.com/az9713/roadster-physics/blob/main/frames/jump_fast_01.jpg) and [recovery frames](https://github.com/az9713/roadster-physics/blob/main/frames/jump_fast_02.jpg). | The camera cuts from rear to front at about 1.12 s. The roll stays continuous. At [11:13.7](https://github.com/az9713/roadster-physics/blob/main/frames/full_289.6.png), the estimated left outlet points up and to screen right. The next burst points left. |
| [Launch](https://www.youtube.com/watch?v=qt5p-_tE8d0&t=1047s) | The headlights travel toward screen left. The vapor cloud trails to the right. | Four rear outlets, no visible roll or separate lateral firing assigned. |
| [Encore](https://www.youtube.com/watch?v=qt5p-_tE8d0&t=1314s) | The headlights tilt clockwise. The arch obscures much of the apex. During recovery the exhaust points up-right around 21:55.55, left around 21:55.80 and right again around 21:56.10. | The estimated nose outlet sequence is vehicle left, right, then left. The roll slows as the headlights level. |

The timing fit uses rough visual angles from the lamp bars, roof, floor and plume directions. The two full rolls use the same assumed 0.34 s acceleration interval. A least-squares fit to the unwrapped angles gives a kickflip roll from about 0.60 to 2.55 s and an encore roll from about 0.34 to 2.27 s. Times are rounded to the simulation grid. Perspective, occlusion and seeking precision limit these estimates. The fit does not calibrate the cameras. The yellow torque arc opposes the motion during roll braking.

The two lateral outlets sit near the nose in the [reported layout](https://www.motortrend.com/news/tesla-roadster-thrust-system-spacex-technology-explained). The four underbody jets can also point sideways during a roll. The **Side jets · est.** chart and the CSV column `sidePlumeCue` identify the estimated exhaust side in the car’s own frame. A value of −1 denotes left, +1 right and 0 no assigned burst. The reaction acts in the opposite direction. These cues stay on the picture clock when the roll duration slider changes. The plume timings describe visible vapor. They provide no independent measurement of valve state, force or gas flow. The simulation budgets net lift and equivalent attitude control separately.

## 2 · Force, rotation and energy requirements

All values below are calculated for a **2,000 kg loaded vehicle**, including gas. This mass is a test case. Neither 1,700 kg nor 2,000 kg is a confirmed flight weight. The first model uses 550 m/s effective exhaust speed, a 0.68 m roll radius of gyration and separate equivalent control moments. The cooling test changes the gas model.

| Quantity | Ramp | Kickflip | Encore, illustrative |
|---|---:|---:|---:|
| Rotation about longitudinal axis | 180° | 360° | 360° |
| Assumed roll time | 1.15 s | 1.95 s | 1.93 s |
| Mean roll ω | 2.73 rad/s | 3.22 rad/s | 3.26 rad/s |
| Peak roll ω | 3.74 rad/s | 3.90 rad/s | 3.95 rad/s |
| Peak roll angular acceleration | 12.06 rad/s² | 11.48 rad/s² | 11.62 rad/s² |
| Peak roll torque | 11.16 kN·m | 10.35 kN·m | 10.55 kN·m |
| Peak roll kinetic energy | 6.44 kJ | 6.81 kJ | 7.00 kJ |
| Peak upward force | 54.8 kN | 56.2 kN | 58.8 kN |
| Vertical-only ideal gas use | 127 kg | 134 kg | 104 kg |
| Gas including equivalent control, fixed speed | 143 kg | 149 kg | 119 kg |
| Gas including equivalent control, cooling case | 187 kg | 197 kg | 147 kg |

**Roll direction.** In the [ramp frames](https://github.com/az9713/roadster-physics/blob/main/frames/roll/eq_51.9-53.9.jpg) the roof turns away from the initial camera. The model uses −180° about the car’s forward axis for that half-roll. The kickflip and encore each turn −360° about that same body axis. The table gives magnitudes. The plots and exported histories carry signs.

**Angular rates.** A trapezoidal roll-rate profile starts and ends at zero. For angle Δφ, duration T and acceleration interval b at each end, ω_peak = Δφ/(T − b) and α_peak = ω_peak/b. The ramp uses b = 0.31 s. The two full rolls use 0.34 s. The peaks are modeled, not direct frame readings. The ramp’s peak pitch rate on the wall is 0.745 rad/s. These are distinct from wheel and motor angular velocities.

The body axes are x forward, y roofward, z to the vehicle’s right. I used I = m diag(0.68², 1.32², 1.25²) kg·m² with m in kg and the rigid-body relation τ = Iα + ω × Iω. Changing the roll duration by −15% raises ramp torque from 11.2 to 15.4 kN·m. Increasing it by 15% lowers that to 8.4 kN·m. Actual inertia, wheel gyroscopic effects, moving gas and suspension motion could change moment requirements.

### Wall, suction and drive

The pitch and height readings fit a roughly 30.3 m curved center path followed by 6.65 m of nearly straight overhang to the fast release point. The changing curvature smooths entry and exit. On the curve, θ measures pitch from horizontal, v is path speed and ω = dθ/dt. The forces follow

- Surface reaction N = S + m(g cos θ + vω), with S fan pull toward the track.
- Tire drive F = m(dv/dt + g sin θ) + 0.012N + ½ρCdA v², using air density 1.225 kg/m³ and assumed CdA 0.54 m².
- Rear reaction Nᵣ = 0.55N + (0.46F − Izz dω/dt)/2.825. This assumes the fan center shares the static axle split and the boost line passes through the center of mass. Check F ≤ μNᵣ, positive reactions and the axle torque limit.

At rest at 170°, weight pulls the car **19.3 kN** away from the surface and **3.4 kN** along it. A 4,700 kgf display corresponds to **46.1 kN**, leaving about **26.8 kN** of tire load. At a vertical pause the tires must carry the full 19.6 kN tangential weight. With the assumed rear share, load transfer and μ = 1.2, rear traction is sufficient at full fan force.

The fast climb requires around **30 kN** peak fan force for rear grip with the reference losses held fixed. Peak drive is 18.6 kN, axle torque 6.59 kN·m, ground reaction 70.9 kN and rear tire utilization 63%. The replay assumes full suction throughout the fast climb. The measured slow run showed a ramp-up in suction. With 4 m² effective floor area, 46.1 kN needs an 11.5 kPa pressure difference. Four nominal 20 kW fans at 60% pneumatic efficiency could tolerate only about 4.2 m³/s leakage at that pressure. Seal conformity to the curved surface is critical.

The potential energy gained to 20.32 m is 0.111 kWh. At release the car is traveling at 9.41 m/s, including 1.63 m/s upward. Fans alone use 0.152 kWh in 6.85 s. Total modeled electrical use through release is **0.309 kWh**, with 208 kW peak demand. This excludes the slow climb, pre-run fan operation, post-landing motion, auxiliaries and gas compression.

**Both passes.** The first ascent, holds, reverse and reset add **0.687 kWh**, including approximately 0.566 kWh for the fans. Together with the fast climb the model draws **0.997 kWh**. The slow pass consumes no propellant in this reconstruction. The fan input follows the displayed kgf multiplied by gravity, capped at 4,700 kgf and scaled by the suction setting. Fan power varies as the 1.5 power of fan load fraction, reaching 80 kW at full pull. The last visible first-pass reading is near 38.65 s. The replay tapers fan force to zero at 40.5 s and ramps back up from 42 s to 45.4 s. This reset history is assumed. The slow pass uses signed speed and resistance, with resistance vanishing at rest. Reverse braking absorbs about 0.101 kWh of mechanical work, with no regeneration credit. Stationary traction motor losses, battery losses and auxiliaries are excluded. The ramp gas and flight results are unchanged.

### Why independent lift and torque are optimistic

The main model recovers the vertical force m(g + d²y/dt²) from a constrained, smoothed altitude fit. It assumes zero net lateral force. It accounts separately for control by adding |τ_roll|/0.85 m and the combined pitch/yaw moment divided by 1.35 m to total force expenditure. This is bookkeeping for the impulse budget. It does not allocate actual nozzles.

Four parallel, one-way lift jets with lateral arm b must satisfy |τ_roll| ≤ b ΣF_lift. They cannot deliver pure roll with zero resultant. The idealized trajectory violates this simplified condition for about 0.62 s on the ramp and 0.25 s on the kickflip. That rules out **that exact force history** using this restricted layout alone. It does not rule out a different force history or Tesla’s actual system.

I therefore ran a separate constrained optimization with the same roll history, body-normal thrust between the roll minimum and 4g per unit mass, zero final vertical velocity and a penalty on side drift and lateral speed. The amber **Coupled jets** overlay shows this second trajectory at the reference settings. It allows horizontal deviation and still assumes independent pitch and yaw authority. The 4g cap is a scenario choice.

| Coupled fit | Altitude RMS, flight only | Peak thrust | Lateral displacement | Final lateral velocity |
|---|---:|---:|---:|---:|
| Ramp | 1.01 m | 54.7 kN | −3.62 m | −1.11 m/s |
| Kickflip | 0.09 m | 58.0 kN | −0.19 m | +0.37 m/s |
| Encore | 0.38 m | 78.5 kN | −0.45 m | +0.69 m/s |

For the ramp half-roll the sideways component has the same sign throughout. Even using only the theoretical roll minimum creates around 0.77 m/s of lateral speed from rest under these geometry assumptions. The fitted 3.62 m drift is one solution, not a measured miss. Correcting it requires lateral authority, a different initial trajectory or a different thrust geometry. Neither replay validates a full six-axis control system or landing stability.

## 3 · Battery and launch

[Tesla’s acceleration clip](https://www.youtube.com/watch?v=Zg9Q56t7bdo) gives 0.81 s from rest. That requires an average 33.11 m/s², or 3.38g. Constant acceleration travels 10.86 m in that time. The first foot takes √(2 × 0.3048 / 33.11) = 0.136 s. The remaining 0.674 s matches the reported 0.67 s after rounding.

The [Top Gear](https://www.youtube.com/watch?v=JdkIOhFmbKI) and [Hagerty](https://www.youtube.com/watch?v=22rvpUecLts) interviews, [gear reduction reporting](https://kwhgarage.com/blog/tesla-vp-details-roadster-fans-thrusters-and-rear-drive-layout) and [MotorTrend first look](https://www.motortrend.com/news/first-look-2028-tesla-roadster-performance-thrust-rocket) inform the drive assumptions. I used two rear motors totaling 1 MW and 1,400 N·m, 8.4:1 reduction, 96% gearbox efficiency, effective rolling radius 0.355 m, 90% overall pack-to-wheel efficiency and an 80 kW fan load. Real motor curves, pack impedance and tire load sensitivity are missing.

- **At 60 mph**, wheel ω = 75.6 rad/s, motor ω = 635 rad/s or about 6,060 rpm. The combined axle limit is 11.29 kN·m, giving 31.8 kN tire drive.
- **The modeled launch** adds 35.2 kN peak rear thrust and 34.4 kN on average as mass falls. Wheel-only time is 1.73 s. Peak DC demand is 1.028 MW, or about 1,142 A at 900 V. The acceleration run consumes **0.124 kWh** and about **51 kg** of gas at fixed exhaust speed. Motor and wheel inertia, resistance heating, tire slip and voltage sag are omitted. The actual division of thrust and motor work is unknown.
- **The filmed runs do not identify capacity.** [MotorTrend](https://www.motortrend.com/news/first-look-2028-tesla-roadster-performance-thrust-rocket) reports more than 100 kWh, with capacity still subject to change. Reports include [115 kWh](https://electronmotion.com/2026/10/16/tesla-roadster-reviews/) and [roughly 150 kWh](https://www.notateslaapp.com/news/4840/new-tesla-roadster-specs-battery-range-speed-trims-and-more). The [200 kWh number](https://www.roadandtrack.com/news/a74151425/the-air-assisted-tesla-roadster-flies-in-demo-hits-0-60-in-08-seconds/) is from the earlier concept.

| Assumed battery | Approx. peak C at 1.028 MW | Launch share | Pack mass at 200 Wh/kg | Mass left at 2,000 kg with 250 kg gas |
|---|---:|---:|---:|---:|
| 115 kWh | 8.94 C | 0.108% | 575 kg | 1,175 kg |
| 150 kWh | 6.85 C | 0.083% | 750 kg | 1,000 kg |
| 200 kWh | 5.14 C | 0.062% | 1,000 kg | 750 kg |

The remaining mass must cover vessels, valves, drivetrain, chassis, interior and all other equipment. At 1,700 kg loaded, subtract another 300 kg from each margin. A bigger battery eases C-rate and tightens mass constraints. No pack-level specific energy or discharge curve has been confirmed here. The footage shows no evidence that separates battery mass from the rest of the car.

## 4 · Gas storage, cooling and refilling

The primary calculation integrates mass flow as total equivalent force divided by the effective exhaust speed. For purely vertical thrust the ideal impulse per unit mass is gT + v_final − v_initial. Combining that with [NASA’s rocket equation](https://www1.grc.nasa.gov/beginners-guide-to-aeronautics/ideal-rocket-equation/) gives the minimum gas at a specified effective speed, neglecting aero forces. Ideal steady hover with the full 250 kg at 550 m/s lasts 7.49 s at 2,000 kg starting mass. Reducing the effective speed to 400 m/s raises the two main flight estimates to about 194 and 202 kg.

I also used the [CoolProp nitrogen equation of state](https://coolprop.org/fluid_properties/fluids/Nitrogen.html) at 20 °C. At 250 kg in 600 L the density is 417 kg/m³. The corresponding absolute pressures are about **492 bar for nitrogen** and **437 bar for the CoolProp air model**. At 10,000 psi and the same temperature, 600 L would instead contain about 297 kg nitrogen or 319 kg air. Treat the pressure rating, gas mass and volume as separate statements. They need not all describe a full cold tank at the same moment.

The cooling check assumes a well-mixed adiabatic vessel and constant specific entropy of the remaining nitrogen. The effective exhaust speed is 80% of √[2(h_tank − h_atmosphere at the same entropy)]. It starts near 547 m/s and decreases as the vessel cools. There is substantial expansion cooling and possible condensation. The multiplier is an assumption, and the equilibrium outlet is an idealization. There is no regulator cutoff or flow cap in this calculation.

| Run, fresh 250 kg each | Gas used | End pressure, absolute | Peak required flow |
|---|---:|---:|---:|
| Ramp | 187 kg | 29 bar | 148 kg/s |
| Kickflip | 197 kg | 23 bar | 107 kg/s |
| Launch, same inventory for comparison | 55 kg | 246 bar | 73 kg/s |
| Encore | 147 kg | 65 bar | 155 kg/s |

If usable pressure ended at an illustrative 50 bar, only about 161 kg would be available. The two main 2,000 kg flights fail that test. At a 20 bar floor, about 201 kg is available and the kickflip is marginal. These floors are sensitivity tests, not Tesla ratings. Peak flow and peak thrust occur at different times. Whether a given pressure can provide the required flow remains unknown. **A single 250 kg fill is insufficient for both flights in the reference calculation.** The event does not establish that one fill or one vehicle was used.

Cooling also makes mass especially important. At 1,700 kg loaded, the ramp and kickflip need about 151 and 159 kg respectively. At 2,200 kg the estimates rise to 215 and 228 kg. The [scenario sweep](data/sensitivity.csv) varies mass, roll time, roll inertia and effective speed multiplier. It is a grid of hypotheses, not a probability distribution.

The reversible isothermal minimum to fill the whole vessel from ambient is around **28.6 kWh for air or 30.1 kWh for nitrogen** at the specified final state. A real compressor consumes more. At an illustrative 60% overall efficiency relative to that minimum, a full nitrogen fill takes around 50 kWh. Gas may be supplied externally. It does not follow that the traction battery supplied the refill during the demo.

## 5 · Inspect the calculations

The [3D replay](https://drandersson.github.io/roadster-dynamics/) runs locally in a WebGL browser. Select a run, press Play or scrub the graph. Use **Model inputs** to vary assumptions. **Coupled jets** displays a fixed 2,000 kg reference only. The graph and CSV otherwise follow the current settings. Contact, collision clearance and exhaust plumes are illustrative.

### Watch Tesla’s broadcast with the model

Open the [synced replay](https://drandersson.github.io/roadster-dynamics/#video). The official YouTube player streams the video when you enable sync. The 3D simulation also works on its own.

Press **Play** to start both. The video clock drives the simulation, including changes in playback speed and pauses for buffering. Both passes play in order. **Up & down** isolates the first pass, and **Fast run** starts the second ascent at half speed. Select a phase or drag the plot to seek. Before first playback YouTube shows the poster until you press Play. The simulation’s step buttons move one numerical sample at a time. Streaming video has coarser timing and seeking precision.

| Landmark | Tesla event | VideoFromSpace | Timing basis |
|---|---|---|---|
| Initial motion | [6:28.3](https://www.youtube.com/watch?v=qt5p-_tE8d0&t=388s) | 4.0 s | Approximate start of movement |
| Near-vertical hold | 6:36.0–6:36.7 | 11.65–12.4 s | Estimate from pitch |
| Inverted hold | [6:43.8–6:46.6](https://www.youtube.com/watch?v=qt5p-_tE8d0&t=403s) | 19.5–22.25 s | Estimated position on straight track |
| Back at base | 7:02.8 | 38.5 s | Return by pitch and pictures |
| Second ascent | [7:09.5](https://www.youtube.com/watch?v=qt5p-_tE8d0&t=429s) | 45.4 s | No stop at the lip |
| Airborne half-roll | [7:16.35–7:17.50](https://www.youtube.com/watch?v=qt5p-_tE8d0&t=435s) | 52.25–53.4 s | Model transition from track to flight |
| Kickflip takeoff | [11:11.4](https://www.youtube.com/watch?v=qt5p-_tE8d0&t=671s) | 287.3 s | Picture timing |
| 0–60 start | [17:27.3](https://www.youtube.com/watch?v=qt5p-_tE8d0&t=1046s) | ≈ 663.2 s | First plume on the Tesla feed between 17:27.23 and 17:27.33. Restream time inferred. |
| Standing flip | [21:53.6](https://www.youtube.com/watch?v=qt5p-_tE8d0&t=1313s) | — | Estimated liftoff. The apex is partly out of view. |

I compared the wall pitch and drop altitude readings with the [event-clock transcriptions](https://github.com/jonclegg/roadster-physics-check/blob/main/site/roadster/physics.js) and checked the cues in Tesla’s player. The viewer adds 384.31 s on the first pass and 384.10 s on the fast pass. It interpolates the 0.21 s change while the car is stationary at the bottom. This alignment uses picture time. The separate altitude measurement delay is applied only in the dynamics fit. Decimal places identify replay cues and do not imply frame-level accuracy. Changing roll duration or the 0–60 target deliberately changes the model while the recorded motion stays fixed.

**Local footage** also works in the standalone HTML. Click **Sync video** and **Load file**, then pick a browser-compatible recording. The viewer uses its length to guess the edit. For a different cut, pause at a known event in the model, select **Set cue**, seek in the video to the same event and choose **Lock frame**. Use **−** and **+** for 0.10 s adjustments. Click the offset to reset it. Settings apply to this session. The selected file stays in the browser.

### Model controls and reproducibility

Select **Studio** in the camera menu to orbit the car in isolation or jump to its front, profile, rear and overhead views. Press Play to return to the replay. The hand-built exterior uses [Tesla’s Roadster photos](https://www.tesla.com/roadster) as a visual reference. The mesh shares the simulation’s 2.825 m wheelbase and 0.355 m rolling radius. The other body dimensions and surface details are visual estimates. The mesh does not determine drag, mass, inertia or battery capacity.

The primary model prescribes motion, then solves for forces. Input combinations that exceed a simplified limit are still drawn to show demand. The 100 Hz flight histories come from regularized fits to approximately 10 Hz readings. They do not have 100 Hz measurement precision. The three-dimensional scene uses the inferred center path and a wheelbase correction for visual track curvature. The two primary flight paths approximate the displayed height as relative center-of-mass rise.

Use **CSV** to save the complete history for the selected run and parameters. The sensitivity table keeps the fast ramp as its reference case. The ramp columns include `sourceTime` (approximate picture time in the VideoFromSpace copy), `pass`, `pitchDeg`, `pathSpeed` (signed m/s on the ramp, magnitude airborne) and `brakingKW`. 

Positions, velocity and acceleration are in SI units. Angles and angular rates use radians. The columns `w`, `wr`, `wheel` and `motor` are pitch, roll, wheel and motor rates. `F`, `N`, `Rear`, `GasUp`, `GasX`, `Fan`, `ctrl` and `Fgas` use newtons. `Fgas` sums force expenditures, not vector resultants. `slip` is the grip demand ratio, not measured slip. `Power` is kW and `energy` is kWh. `coolBar`, `coolGas`, `coolK` and `coolFlow` describe the separate nitrogen calculation in bar absolute, kg used, kelvin and kg/s. For the browser download, `alternate`, `drift` and `deltaX` are the second fit’s height, lateral displacement and along-track deviation in metres.

The simulation cannot establish stunt safety, vehicle certification, footage authenticity or production readiness. To resolve the central uncertainty one would need the loaded vehicle mass and inertia, synchronized six-axis motion, tire loads, pack voltage/current and pressure-dependent forces for each jet, especially through landing.

The embedded renderer uses [Three.js](https://threejs.org/). Its MIT license is included in the HTML.
