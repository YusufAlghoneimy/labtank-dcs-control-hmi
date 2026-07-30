# TANK DCS Tank Level Control Loop & HMI

A complete Distributed Control System (DCS) project built on the **Schneider Electric Foxboro I/A Series** platform, covering the full lifecycle of an industrial control application: control strategy configuration, live deployment, and static-to-dynamic HMI development.

The project simulates a single-tank level control system — a Level Transmitter feeding a PID controller that drives a control valve, with the physical process itself simulated to give the loop something real to control. It was built end-to-end in **ArchestrA IDE** and **FoxDraw**, then verified live through **FoxSelect** and **FoxView**.

---

## What this project demonstrates

- Reading and translating an I/O-list-style tag specification into a working control strategy
- Building a standard AIN → PID → AOUT control loop in ArchestrA IDE
- Connecting a control strategy to a simulated process (dead-time/lag dynamics) in a hardware-free environment
- Deploying a compiled strategy to a Control Processor (CP) and troubleshooting real deployment issues
- Designing a static process graphic (piping, tank, valve, pump, reservoir) in FoxDraw
- Dynamically binding every graphic element to live control-block parameters for real-time operator visualization
- Building interactive operator overlays with working Start/Stop, Auto/Manual, Local/Remote, and Acknowledge controls

---

## System overview

**Control loop:** `LT100 (AIN) → LC100 (PID) → LV100 (AOUT)`

| Block | Role | Key parameters |
|---|---|---|
| `LT100` | Level Transmitter (Analog Input) | `IOMOPT`, `PNT`, engineering units, scaling |
| `LC100` | Level Controller (PID) | `SPT` (setpoint), `MODOPT = 4` (PI mode), `PBAND = 30`, `INT = 0.2` |
| `LV100` | Control Valve (Analog Output) | `IOMOPT`, `OUT`, feedback/back-calculation wiring |
<img width="874" height="231" alt="image" src="https://github.com/user-attachments/assets/ad638a60-c438-461b-81c7-2a5f331f16ba" />




Since no physical FBM hardware was available, `IOMOPT` was set to route I/O through another block instead of a real Fieldbus Module — a standard technique for validating control logic in a simulation-only environment. A second compound (`PROCESS2` / `tank1_process`) models the tank's physical behavior (dead-time, lag, ratio conversion) so the loop has a realistic, dynamic process to actually control rather than a static test signal.

**Alarming:** `LC100` is configured with absolute high/low measurement alarms and priority/group assignments, surfaced later in the HMI via alarm-driven visibility and color states.

---

## Deployment

The compiled strategy was deployed to **CP2701** and validated two ways:

1. **FoxSelect / Block View** — confirming the compound and its blocks were live and correctly parameterized on the target CP.
2. **FCS InTouch → Block Select** — opening live faceplates for the loop's blocks, changing the setpoint, and confirming the measurement tracked it in real time (closed-loop proof, not just a configuration check).

Deployment troubleshooting was a real part of this project: diagnosing a CP that reported `Off Line` in System Manager despite valid configuration, verifying supporting Windows services, and — as a fallback path — using the classic `load_all` command-line utility (via the Korn Shell environment) to load exported Save/SaveAll data directly into a station's live database.
<img width="784" height="754" alt="image" src="https://github.com/user-attachments/assets/2c2d919d-0752-4e01-aaf9-001e946951d9" />


---

## HMI development (FoxDraw)

**Static graphic** — hand-drawn process mimic including the tank, interconnecting piping, control valve, pump, and reservoir, laid out to visually mirror the physical process rather than just listing values.

**Displays and overlays built:**

| File | Type | Purpose |
|---|---|---|
| `LAB_TANK.fdf` | Base display | Main process overview — tank, piping, valve, pump, live values |
| `LAB_TANK_GRP.fdf` | Group display | Called from the base display's Group Display softkey |
| `LAB_TANK_PUMP_OVL.fdf` | Overlay | Pump Start/Stop control, on/off status light |
| `LAB_TANK_OVL.fdf` | Overlay | Full PID control panel — Auto/Manual, Local/Remote, Ack, ramp setpoint, block detail, trend |
<img width="556" height="403" alt="image" src="https://github.com/user-attachments/assets/b013c6ad-7661-45f6-8e7f-7d80262727f1" />
<img width="1714" height="939" alt="image" src="https://github.com/user-attachments/assets/b41c795c-e2f7-4047-ac68-f10d4993ce67" />
<img width="1716" height="936" alt="image" src="https://github.com/user-attachments/assets/f63e556a-d78e-4386-8b11-78bb576088dd" />
<img width="1718" height="933" alt="image" src="https://github.com/user-attachments/assets/b9a635ac-c1cf-48e7-9190-eef5b44ff21b" />
<img width="1123" height="617" alt="image" src="https://github.com/user-attachments/assets/22bdff29-3fcf-4d78-9655-4a1b797b64d2" />


**Dynamic bindings implemented:**

- **Valve position & level readouts** — numeric fields bound to `LC100.OUT` and `LC100.MEAS` with fixed-decimal formatting and update deltas
- **Setpoint field** — dual-purpose: a live *Update* (reads `LC100.SPT`) and an *Action* (operator can enter a new value within a configured 0–10 range)
- **Alarm-driven text visibility** — "TANK LEVEL HIGH" / "TANK LEVEL LOW" labels bound to `MEASHI` / `MEASLI`, invisible until the corresponding alarm is active
- **Tank fill animation** — polygon fill level bound to `LC100.MEAS` (0–100% scaled to 0–10 in.) [doesn't work properly yet]
- **Alarm-state fill color** — tank color bound to `LC100.PRTYPE`, mapped across 7 alarm states (normal, hi/lo absolute, hi-hi/lo-lo, hi/lo deviation)
- **Reservoir fill level** — bound to the same `MEAS` parameter with inverted high/low fill percentages, so the reservoir visibly drains as the tank fills [doesn't work properly yet]
- **Setpoint and measurement markers** — triangular indicators that move vertically along the tank scale; the setpoint marker is also a draggable Active Connection, letting an operator change the setpoint by dragging it directly
- **Pump status color** — indicator polygon bound to `MTR_CNTRL.MSTAT` (red = off, green = running)
- **Overlay call configuration** — pump symbol opens `PUMP2_OVL`; valve symbol opens `LAB_TANK_OVL`; both configured with position, size, and moveable/stationary behavior
- **Operator action buttons** (`LAB_TANK_OVL`) — ACK, Manual/Auto toggle, Local/Remote toggle, and Block Detail, each wired to Display Manager commands (`almack`, `toggle`, `dmcmd stddisp`)
- **Setpoint ramp buttons** — configured against the `$PICK1` global so any selected object's value can be ramped up/down in 1% or 5% steps
- **Trend scaling** — trend pens scaled to `LC100`'s configured measurement control range
<img width="1720" height="937" alt="image" src="https://github.com/user-attachments/assets/83c8cb5a-5af0-44e5-83ee-55ae75a5dbe5" />

---

## Tech stack

`Schneider Electric Foxboro I/A Series` · `ArchestrA IDE` · `FoxDraw` · `FoxView` · `FoxSelect` · `System Manager` · `FCS InTouch`



## Notes

This project was built in a hardware-free training environment (no physical FBMs/CPs), so all field I/O is simulated at the block-configuration level rather than through real transmitters and actuators. The control logic, HMI configuration, and deployment workflow are otherwise representative of a real Foxboro I/A Series implementation.
