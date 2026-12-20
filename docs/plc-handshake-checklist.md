# PLC Handshake Verification Checklist

Use this checklist when a PLC talks to another device: a second machine, a robot, an inspection unit, a printer, a scale — anything that exchanges start, busy, done, and result signals.

A handshake fails in quiet ways. The machine runs for an hour, then one part gets the wrong result, or the line stops with both sides waiting. Most of these failures come from a short list of disciplines. Check each one on the real signals, not only in the code.

## Signals in this checklist

Names differ by vendor. The roles are the same:

- **Ready** — the device can accept a new request.
- **Request** — the PLC asks the device to start work (trigger, start, execute).
- **Busy** — the device is working.
- **Result Valid** — a finished result is available to read.
- **Result ID** — a number that changes for every new result (inspection ID, sequence number, part ID).
- **Ack** — the PLC confirms it has taken the result.

## The checklist

### 1. Wait for Ready before you send Request

- [ ] The PLC sends Request only while Ready is true.
- [ ] If Ready is false, the PLC waits. It does not queue the request silently and fire it later without a check.
- [ ] After power-on or a reset, the PLC waits for the device to report Ready before the first Request. Devices need boot time.

**Why:** A request sent to a device that is not ready is often dropped, not stored. The PLC then waits for a result that will never come.

### 2. Hold Request until the device accepts it

- [ ] The PLC keeps Request on until the device shows acceptance (Busy rises, or Ready drops, or an accept bit answers).
- [ ] The PLC does not pulse Request for a fixed short time and hope the device saw it. Scan times and network cycles can swallow a short pulse.
- [ ] After acceptance, the PLC turns Request off and waits for the result. It does not send the next Request early.

**Why:** A handshake is a conversation. If you hang up before the other side answers, you do not know if the message arrived.

### 3. Judge a new result by Valid + changing ID, never by timing or toggle alone

- [ ] The PLC accepts a result only when Result Valid is true **and** the Result ID differs from the last accepted ID.
- [ ] The PLC does not use "Busy went down" alone as proof of a new result. Busy can fall for other reasons (error, abort, mode change).
- [ ] The PLC does not use a fixed wait time ("result should be ready in 200 ms") as proof. Cycle times change with part size, recipe, and load.
- [ ] If the device offers a toggle bit, treat it as a hint, not as proof. A toggle tells you something changed; the ID tells you *what* changed.

**Why:** The classic failure is reading the previous part's result as this part's result. A changing ID is the only cheap proof that the result is new.

### 4. Acknowledge every result

- [ ] After reading a result, the PLC sends Ack for that result.
- [ ] The PLC acks even a bad result (NG, error code). An un-acked NG result can block the device or be re-read as the next part's result.
- [ ] The PLC acks in the right order: read data first, then ack. Acking before the read can let the device overwrite the data.

**Why:** Many devices hold the result until acked. No ack, no next cycle — or worse, a silent overwrite.

### 5. Match results to parts by ID, not by order or timing

- [ ] Every part that enters the process carries an ID (from a sensor count, a carrier, a barcode, or a PLC sequence).
- [ ] The PLC stores the expected ID when it sends Request, and compares it with the ID in the result.
- [ ] If IDs do not match, the PLC raises an alarm and holds the part. It does not guess which part the result belongs to.
- [ ] This rule still applies when the line "always runs in order." Order breaks the first time an operator removes a part by hand.

**Why:** Timing-based matching works until the day it does not. ID-based matching fails loudly instead of passing a bad part.

### 6. Handle buffered results correctly

- [ ] Know whether the device can hold a finished result while starting the next cycle (buffered mode). Ready = 1 together with Busy = 1 can be normal in buffered mode: the device accepts the next request while the previous result waits for ack.
- [ ] In buffered mode, track how many results are waiting. Know the buffer depth.
- [ ] If the PLC is slower than the device, decide in advance what happens when the buffer fills: stop sending requests, or accept that results will be overwritten — and alarm if overwrite is not acceptable.
- [ ] Test the buffered case on purpose: delay the Ack and watch whether results stay correct and in order.

**Why:** Buffered mode is where "it worked in the demo" goes to die. The demo acks instantly. Production does not.

### 7. Timeouts and retry behavior

- [ ] Every wait state has a timeout: waiting for Ready, waiting for acceptance, waiting for result.
- [ ] On timeout, the PLC stops the sequence in a defined state and alarms with a message that names the step that timed out.
- [ ] Retry rules are explicit: how many retries, with what delay, and what changes between retries (re-send Request only if the device state allows it).
- [ ] A retry never sends a second Request while the first may still be active, unless the device defines that case.
- [ ] After a timeout and recovery, the PLC re-syncs IDs: it does not assume the next result belongs to the current part.

**Why:** Without timeouts, a dead device looks exactly like a slow device, and the line waits forever.

### 8. Recipe and mode changes

- [ ] A recipe switch is accepted only in a defined machine state (idle, no part in process), or the device confirms acceptance and the PLC waits for "load complete" as a separate signal from "switch accepted."
- [ ] The PLC records which recipe was active for each part ID, so results are judged against the right limits.
- [ ] Mode changes (auto/manual, local/remote) during a cycle follow a written rule, tested once on purpose.

**Why:** "Switch accepted" and "new recipe active" are two different events. Judging a part with the wrong recipe is a silent quality escape.

### 9. Error and reset behavior

- [ ] Device errors reach the PLC as a distinct signal or code, not only as "Busy stopped."
- [ ] After an error reset, both sides return to a known state: Request off, Ack state cleared, IDs re-synced, buffer state known.
- [ ] The first cycle after reset is treated as a fresh start: wait for Ready, send Request, expect a new ID.

**Why:** Half of all handshake bugs live in the reset path, because the reset path is tested least.

### 10. Power and communication loss

- [ ] If communication drops mid-cycle, the PLC alarms and holds parts whose results are unknown. Unknown means "not passed," never "passed."
- [ ] On reconnection, the PLC re-reads device state (Ready, Busy, current ID) before sending anything.
- [ ] Parts processed during the outage are identified and handled by rule, not by hope.

## A 15-minute test script

1. Run 10 normal cycles. Confirm IDs increase and results match parts.
2. Delay one Ack by 5 seconds. Confirm no result is lost or doubled.
3. Remove one part by hand mid-cycle (in a safe test setup). Confirm the PLC alarms on ID mismatch instead of passing the next part.
4. Stop the device mid-cycle (pause or error). Confirm the PLC times out with a named message.
5. Reset and restart. Confirm the first cycle waits for Ready and produces a fresh ID.

If all five pass, the handshake is probably sound. If one fails, the checklist section with the same theme tells you where to look.
