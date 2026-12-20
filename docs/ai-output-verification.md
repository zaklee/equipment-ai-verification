# Verifying AI-Generated Control Logic: A Three-Layer Method

AI tools write PLC and control logic quickly, and the code often looks clean. Clean-looking is not the same as correct. This method checks AI output in three layers, from the outside in. Do the layers in order: a flaw in layer 1 makes layers 2 and 3 meaningless.

## Before you start: state your machine facts

AI output fails most often where it guesses facts about your machine. Before you ask for logic, write down the facts the logic may use:

- Which sensors and actuators exist, and what each signal means.
- How parts move: continuous flow, indexed positions, carriers, manual load.
- What the upstream and downstream machines expect (handshake signals, cycle time).
- What must happen on stop, on error, and on power loss.
- Which safety level each stop needs (normal stop, controlled stop, immediate power removal).

Give these facts to the AI tool with your request. Then verify against the same list. Any AI output that uses a device not on your list is wrong by definition, however elegant the code looks.

## Layer 1 — Architecture assumptions

Ask: *Does this logic assume the machine I actually have?*

- [ ] Every sensor, encoder, actuator, and communication partner in the code exists on the real machine.
- [ ] The motion model matches reality. If the belt runs continuously, the logic must not assume indexed positions. If there is no encoder, the logic must not count encoder pulses.
- [ ] The code does not invent helper devices ("the camera will confirm…") that the machine does not have.
- [ ] Sequence boundaries are real: the logic starts and ends where the machine cycle starts and ends, and hands off to upstream/downstream steps that exist.
- [ ] Timing assumptions are stated and plausible for the real cycle time.

**Typical AI failure at this layer:** the code is internally consistent but built on a machine that does not exist — an indexed conveyor where yours is continuous, an encoder where you have a single sensor, a downstream station that can absorb parts your real downstream cannot.

## Layer 2 — Signal and interface correctness

Ask: *Does every signal behave the way the real device behaves?*

- [ ] Handshake discipline holds: wait for ready, hold request until accepted, ack every result. (See `plc-handshake-checklist.md`.)
- [ ] New results are judged by a valid flag plus a changing ID, not by timing or a toggle alone.
- [ ] Results are matched to parts by ID. Mismatch raises an alarm; it never guesses.
- [ ] Edge cases are handled in code, not in comments: sensor bounce, a part removed by hand, a device that answers late, a buffer that fills.
- [ ] Every wait has a timeout, and every timeout lands in a defined state with a named alarm.
- [ ] Reset and restart paths return both sides to a known state and re-sync IDs.
- [ ] Signal polarity, normally-open/normally-closed choices, and fail-safe directions match the wiring. A broken wire must read as the safe state, not as "part present."

**Typical AI failure at this layer:** correct-looking sequence, wrong handshake manners — request pulsed instead of held, results accepted on a timer, no ack for NG results, no timeout on the one wait that matters.

## Layer 3 — Safety level

Ask: *When something goes wrong, does the machine stop the right way?*

- [ ] Each stop in the logic uses the correct category for its hazard: a quality problem may stop the cycle; a hazard to people must remove energy through the safety path, not through normal program logic alone.
- [ ] The logic never depends on a single non-safety sensor for a safety decision.
- [ ] Guards, interlocks, and presence detection are treated as safety inputs with monitored behavior, not as ordinary sequence inputs.
- [ ] Restart after a safety stop requires a deliberate human action. The logic does not auto-restart motion on signal recovery.
- [ ] The AI output does not quietly downgrade safety: for example, replacing a monitored interlock with a software flag, or treating an emergency stop as a pause button.

**Typical AI failure at this layer:** the logic stops the machine, but at the wrong level — a controlled software stop where the hazard needs power removal, or an auto-restart where a human must confirm first. This layer is where "the code works" can still be dangerous.

> Note: this checklist supports engineering judgment. It does not replace your plant's safety standards, risk assessment, or the machine builder's safety design. Safety functions belong in rated safety hardware and validated designs.

## The blind-test exercise format

The fastest way to learn where AI output needs your judgment is to test it blind, against an answer key written before you see the output.

### Setup (10 minutes)

1. Pick a small, real control problem from your own experience. Small enough to solve on paper.
2. Write the task description: machine facts, signals available, required behavior, edge cases that must be handled.
3. Write your answer key **before** asking the AI: the correct approach, the traps, and the failure modes you expect. Seal it (a file you do not open, a note you fold).

### Run (15 minutes)

4. Give the task to the AI tool. Do not coach it. One prompt, machine facts included.
5. Read the output against your answer key, layer by layer: architecture, signals, safety.
6. Score it: for each trap in your key, mark *handled*, *missed*, or *made worse* (the code adds a new hazard or a wrong assumption).

### Learn (10 minutes)

7. Write down the pattern, not just the instance. "AI assumed an encoder again" is a pattern. "Line 42 is wrong" is an instance.
8. Turn each pattern into a checklist line for your next real task, or into a fact you will state up front in your next prompt.
9. Keep the exercise. Re-run it when you change AI tools or models. The score change tells you what improved and what did not.

A worked example is in `exercises/seam-skip-exercise.md`.

## Rules of thumb

- **AI proposes, the engineer disposes.** Treat AI output as a draft from a fast junior who has never seen your machine.
- **Verify at the layer where the cost lives.** A wrong architecture assumption costs a redesign. A wrong safety level costs much more. Spend checking time in that order.
- **Make failures loud.** Prefer logic that alarms on mismatch over logic that guesses. This rule catches both human and AI mistakes.
- **Keep the facts list.** The machine-facts list you write for one task becomes the prompt header for the next. Over time it becomes your plant's control standard, in writing.
