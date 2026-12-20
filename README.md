# Equipment AI Verification Toolkit

Practical tools for controls and equipment engineers who use AI to write or review machine programs.

AI can write PLC logic fast. But a machine does not forgive a wrong signal. This toolkit helps you check AI output before it touches a real machine.

## Who this is for

- Controls engineers who write PLC, HMI, or SCADA programs.
- Equipment engineers who connect machines, sensors, and inspection devices.
- Any engineer who asks an AI assistant for control logic and must sign off on the result.

## What is inside

| File | What it does |
|---|---|
| `docs/plc-handshake-checklist.md` | A checklist to verify a PLC-to-device handshake: ready, request, busy, acknowledge, result matching, timeouts. |
| `docs/ai-output-verification.md` | A three-layer method to check AI-generated control logic: architecture, signals, safety. Includes a blind-test exercise format. |
| `exercises/seam-skip-exercise.md` | A worked blind-test exercise. A conveyor has a seam. The program must skip the seam position. See what AI tools get wrong. |
| `tools/handshake-diagram.html` | A small offline tool. It draws a 4-signal handshake timing diagram. Open it in a browser. No internet needed. |

## How to use it

1. **Before you accept AI-written logic**, run the three-layer check in `docs/ai-output-verification.md`.
2. **When you connect two machines or a machine and a device**, walk the handshake checklist line by line. Test each line on the real signals.
3. **To train your own checking skill**, do the blind-test exercise. Write your answer first. Then ask an AI tool. Compare. The gaps teach you where AI output needs your judgment.
4. **To explain a handshake problem** to a colleague or a supplier, open `tools/handshake-diagram.html` and show the timing picture.

## The idea in one line

Find where AI can help on the equipment floor — and verify the output before it enters production.

AI is strong at writing code that looks correct. It is weaker at knowing your machine: what sensors exist, what happens downstream, and what safety level the stop must have. Those three gaps are where verification earns its keep.

## About the author

Zak Lee is an equipment controls engineer in Taiwan. He has worked 23 years at equipment makers. His work covers PLC, HMI, LabVIEW, and SCADA. He has led install teams of up to five engineers. This toolkit collects checking methods from that field work, written in generic form so any engineer can use them.

## License

MIT. See `LICENSE`. Use it, copy it, adapt it to your plant. Contributions are welcome — see `CONTRIBUTING.md`.

---

# 設備 AI 驗證工具組（繁體中文簡介）

給控制與設備工程師的實用工具：當你用 AI 寫或檢查機台程式時，在程式碰到真機台之前先驗證它。

## 內容

- `docs/plc-handshake-checklist.md`：PLC 與設備交握（handshake）的驗證清單，涵蓋 ready、request、busy、acknowledge、結果配對與逾時處理。
- `docs/ai-output-verification.md`：三層檢查法（架構假設、訊號與介面、安全等級），附盲測練習格式。
- `exercises/seam-skip-exercise.md`：一個完整的盲測練習：輸送帶接縫跳位，看 AI 常犯哪些錯。
- `tools/handshake-diagram.html`：離線交握時序圖工具，瀏覽器直接開啟即可使用。

## 核心想法

在設備現場找到 AI 能幫忙的地方，並且在 AI 產出進入量產之前驗證它。AI 擅長寫出「看起來正確」的程式，但它不知道你的機台：有哪些感測器、下游會發生什麼事、停止需要哪個安全等級。這三個落差正是驗證發揮價值的地方。

授權：MIT，見 `LICENSE`。
