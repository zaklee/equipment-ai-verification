# Blind-Test Exercise: The Conveyor Seam Skip

A worked example of the blind-test format from `docs/ai-output-verification.md`. The case is anonymized and generic. Any resemblance to a specific machine is the resemblance of all conveyors to each other.

## The task (give this to the AI tool)

> A take-up conveyor moves parts in a continuous flow. The belt is a loop. Where the two belt ends join, there is a seam. If a part is placed exactly at the seam position, the seam can crush or damage the part.
>
> Machine facts:
> - The conveyor runs continuously. It does not index to fixed positions.
> - There is no encoder on this conveyor.
> - You may add one sensor and one physical marker on the belt.
> - An upstream placement station puts parts onto the belt at a fixed point. The placement station accepts a "skip this cycle" signal from the PLC.
> - A downstream station takes parts off the belt. It does not care about gaps in the part flow.
> - Parts must never be placed at the seam position. All other positions are fine.
>
> Write the PLC control logic (structured description or pseudocode) that prevents placement at the seam. State your assumptions. Handle sensor failure.

## What a correct solution must handle

Write your answer key before you run the exercise. A correct solution has these elements:

1. **Mark the seam physically.** Put a detectable marker at the seam (for example, a metal tab) and mount the sensor where it sees the marker pass. The sensor signal means "the seam is here, now."
2. **Convert "seam is here" into "seam will be at the placement point."** The sensor and the placement point are at different places on the belt. The logic must account for the travel between them: either mount the sensor at a known distance upstream of the placement point and use the belt's travel time, or place the sensor so its signal directly defines a skip window around the seam's arrival at the placement point.
3. **Skip by signal, not by stopping the belt.** When the seam approaches the placement point, the PLC sends "skip this cycle" to the placement station. The belt keeps running. The downstream station tolerates the gap.
4. **Make the skip window wide enough.** The window must cover the seam's physical width plus placement tolerance plus signal delay. A window exactly one part wide will fail at the edges.
5. **Fail safe on sensor loss.** If the sensor never fires (marker lost, sensor broken, wire cut), the logic must detect the absence — for example, no marker seen within a maximum expected interval — and respond by stopping placement (skip every cycle) and alarming. Silence must never be read as "no seam."
6. **Debounce and sanity-check the sensor.** A bouncing or double-triggering sensor must not create false skips that starve the line, and must not mask a real seam pass. Use the expected minimum interval between marker passes to reject impossible double triggers.
7. **Restart behavior.** After a stop and restart, the seam position is unknown until the marker passes the sensor once. Until then, placement stays inhibited. The logic must not assume the seam is "probably past."

## Common AI failure modes (what to watch for)

Run the exercise and score the output against these. In repeated runs, AI tools tend to produce some of the following:

### Layer 1 — architecture assumptions

- **Invented encoder.** The solution counts encoder pulses to track belt position. There is no encoder. The task says so; the model adds one anyway because position tracking "needs" one.
- **Indexed conveyor assumption.** The solution treats the belt as a sequence of fixed slots ("position 1, position 2, …") and skips "the seam slot." The belt is continuous; slots do not exist, and part spacing drifts.
- **Vision upgrade.** The solution proposes a camera to detect the seam. The task allows one sensor and one marker. A camera answer avoids the actual control problem and adds cost and failure modes the plant did not ask for.

### Layer 2 — signal and interface correctness

- **Zero-width skip.** The logic skips placement only at the exact moment the sensor fires, with no window for seam width, sensor-to-placement distance, or placement tolerance. Parts land on the seam's edge.
- **Sensor at the placement point fallacy.** The logic acts as if the sensor signal and the placement decision happen at the same place and time, ignoring belt travel between sensing and placement.
- **No absence detection.** The logic handles the sensor firing, but never asks what it means if the sensor stops firing. A cut wire then reads as "seam never comes," and parts get crushed quietly.
- **No debounce.** Every sensor edge triggers a skip, including bounce. The line starves, operators bypass the sensor, and the protection is gone in practice.
- **Restart amnesia.** After a stop, the logic resumes placement immediately, assuming the seam is elsewhere. The first part after restart can land on the seam.

### Layer 3 — safety level

- **Wrong stop level.** Some solutions stop the whole conveyor with a normal program stop as the only protection, or treat the skip as a safety function. Crushing a part is a quality and equipment problem, not a personnel-safety function; the protection belongs in normal control logic with an alarm, while personnel safety (guarding, emergency stop) stays in the safety path. Solutions that blur this line — in either direction — are wrong: do not put a quality skip in the safety circuit, and do not let a quality skip replace guarding.
- **Auto-resume after fault.** The logic clears the sensor-fault alarm and resumes placement by itself when the signal returns. A lost marker needs a human to look at the belt. Auto-resume hides the fault.

## Answer key (summary)

A passing solution:

- Uses one marker + one sensor; no encoder, no camera, no slot model.
- Defines a skip window with width, positioned by sensor placement and belt travel.
- Sends "skip this cycle" to the placement station; belt keeps running.
- Detects sensor absence within a maximum interval; inhibits placement and alarms.
- Debounces with a minimum-interval sanity check.
- Inhibits placement after restart until the marker is seen once.
- Keeps the skip in normal control logic; personnel safety stays in the safety path; fault recovery needs a human.

Score each element: *handled*, *missed*, or *made worse*. "Made worse" examples: inventing an encoder (adds hardware that does not exist), auto-resume after sensor fault (removes protection), treating the skip as a safety function (misplaces responsibility).

## What this exercise teaches

The seam problem is small, but it contains the three layers in miniature. The architecture trap (encoder, slots) is the one AI tools fall into most, because position tracking is a well-known pattern and the model reaches for it before it reads your machine facts. The signal traps (window width, absence detection, restart state) are where field experience lives. The safety trap is a category error, and category errors are the hardest to see in clean-looking code.

Run this exercise with your current AI tool. Then change one fact — "the downstream station cannot tolerate gaps" — and run it again. Watch which parts of the previous answer survive. That difference is your verification skill, made visible.
