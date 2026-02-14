# RD77MS4 — Home Position Return (Data Set Method) — Ladder Logic
## PLC: R04CPU | Motion Module: RD77MS4 (Start I/O: 0160h) | Servo Amp: MR-J415KB4-EB

---

## 1. DEVICE MAPPING

### Module I/O Signals — Axis 1 (Start I/O: 0160h)

| Device | Signal Name              | Direction       | Description                                |
|--------|--------------------------|-----------------|--------------------------------------------|
| Y160   | Servo ON (SON)           | PLC → Module    | Turns servo amplifier ON                   |
| Y161   | Start (ST)               | PLC → Module    | Starts the current operation               |
| Y162   | Speed/Position Change    | PLC → Module    | Triggers speed change during operation     |
| Y163   | Stop (STP)               | PLC → Module    | Decelerate stop command                    |
| Y164   | Rapid Stop (RSTP)        | PLC → Module    | Emergency rapid stop                       |
| Y165   | DOG (near-point dog)     | PLC → Module    | Near-point dog input for home return       |
| Y166   | FLS override             | PLC → Module    | Forward limit switch override              |
| Y167   | RLS override             | PLC → Module    | Reverse limit switch override              |
| X160   | Servo Ready (RD)         | Module → PLC    | Servo amplifier is ready                   |
| X161   | BUSY                     | Module → PLC    | Axis operation in progress                 |
| X162   | Positioning Complete     | Module → PLC    | Operation complete                         |
| X163   | Home Return Complete     | Module → PLC    | Home position return complete              |
| X164   | Speed Reached            | Module → PLC    | Target speed reached in speed control      |
| X165   | Error Detected           | Module → PLC    | Axis error has occurred                    |
| X166   | Warning                  | Module → PLC    | Axis warning active                        |
| X167   | Torque Limiting          | Module → PLC    | Torque limit active                        |

### External Input
| Device | Description                          |
|--------|--------------------------------------|
| X13F   | Home position proximity sensor (DOG) |

### Buffer Memory — Axis 1 (Unit No: U22)

> **Note:** Unit number = Start I/O (0160h) ÷ 10h = 16h → decimal 22 → **U22**
> Verify exact G addresses against your **RD77MS4 User's Manual (SH-030B37)**.
> Below are the commonly used buffer memory addresses for Axis 1.

| Buffer Addr     | Cd/Md No.  | Data Type | Description                             |
|-----------------|------------|-----------|-----------------------------------------|
| U22\G10000      | Cd.1       | WORD      | Axis 1 — Operation mode setting         |
| U22\G10002      | Cd.6       | DWORD     | Axis 1 — Speed control: speed command   |
| U22\G10004      | Cd.7       | DWORD     | Axis 1 — Speed control: accel time (ms) |
| U22\G10006      | Cd.8       | DWORD     | Axis 1 — Speed control: decel time (ms) |
| U22\G10020      | Cd.190     | DWORD     | Axis 1 — Current value change: position |
| U22\G10022      | Cd.191     | WORD      | Axis 1 — Current value change: execute  |
| U22\G0          | Md.26      | WORD      | Axis 1 — Axis status word               |
| U22\G2          | Md.20      | DWORD     | Axis 1 — Current feed value (position)  |
| U22\G10         | Md.21      | DWORD     | Axis 1 — Current speed                  |

### Internal Devices (Auxiliary Relays & Data Registers)

| Device | Description                                         |
|--------|-----------------------------------------------------|
| M100   | START command (push button / HMI trigger)           |
| M101   | RESET command (resets sequence and errors)           |
| M106   | Speed change request trigger (from HMI / external)  |
| M200   | Step 0 — Servo ON, waiting for ready                |
| M201   | Step 1 — Speed control running (searching for home) |
| M202   | Step 2 — Home sensor detected, decelerating/stopping|
| M203   | Step 3 — Motor stopped, writing home position       |
| M204   | Step 4 — Home position set COMPLETE                 |
| M210   | Error latch flag                                    |
| M300   | One-scan pulse: Step 1 entry                        |
| M301   | One-scan pulse: Speed change                        |
| M302   | One-scan pulse: Step 3 entry (current value write)  |
| D100   | Initial speed command (rpm × 100 or pulse/s)        |
| D101   | (paired with D100 for 32-bit)                       |
| D110   | New speed command for speed change                  |
| D111   | (paired with D110 for 32-bit)                       |

---

## 2. PARAMETER PREREQUISITES (Set in GX Works3 Module Configuration)

Before running the ladder, configure these in the RD77MS4 module parameters:

| Parameter | Setting                    | Description                              |
|-----------|----------------------------|------------------------------------------|
| Pr.1      | As per mechanical system    | Unit setting (pulse, mm, degree, etc.)   |
| Pr.49     | **Data set type (6 or 7)** | Home position return method = Data Set   |
| Pr.44     | As needed                  | Home position return speed               |
| Pr.45     | As needed                  | Creep speed                              |
| Pr.46     | As needed                  | Home position return acceleration time   |

> **Important:** For Data Set method, Pr.49 must be set to the Data Set type.
> Direction 6 = Forward data set, 7 = Reverse data set. Choose based on your setup.

---

## 3. LADDER LOGIC — RUNG BY RUNG

### RUNG 0: Initialization (First Scan)
```
  |  SM402                                                          |
  |---| |---+---[RST M200]---[RST M201]---[RST M202]---[RST M203]--|
  |         +---[RST M204]---[RST M210]                             |
  |         +---[RST Y160]---[RST Y161]---[RST Y162]---[RST Y163]  |
```
> SM402 = Initial pulse (ON for one scan at RUN). Clears all step flags and outputs.


### RUNG 1: Start Sequence Trigger
```
  |  M100        M204         M210         M200   M201              |
  |---| |---+---| / |---+---| / |---+---| / |---| / |---[SET M200]-|
  |         |        |                                              |
  |         | (NOT   | (NOT                                         |
  |         | done)  | error)                                       |
```
> When M100 (start) is pressed, and sequence is not complete (M204=OFF)
> and no error (M210=OFF), and not already in Step 0 or 1, SET Step 0.


### RUNG 2: Step 0 — Servo ON Command
```
  |  M200                                                           |
  |---| |---[SET Y160]                                              |
```
> Energize Servo ON signal to the motion module.


### RUNG 3: Step 0 → Step 1 Transition (Servo Ready Confirmed)
```
  |  M200        X160                                               |
  |---| |-------| |-------[RST M200]---[SET M201]---[PLS M300]     |
```
> When servo is ready (X160=ON), transition to Step 1 (speed control).
> M300 = one-scan pulse for parameter write on entry to Step 1.


### RUNG 4: Write Speed Control Parameters to Buffer Memory (One-shot on Step 1 entry)
```
  |  M300                                                           |
  |---| |---[DMOV  D100   U22\G10002]   ← Speed command (32-bit)   |
  |---| |---[DMOV  K1000  U22\G10004]   ← Accel time 1000ms        |
  |---| |---[DMOV  K1000  U22\G10006]   ← Decel time 1000ms        |
  |---| |---[MOV   K3     U22\G10000]   ← Operation mode = 3       |
  |                                        (Speed control forward)  |
```
> On first scan of Step 1, write speed parameters and operation mode
> to buffer memory. K3 = Forward speed control (verify value in manual).
> D100-D101 holds the 32-bit speed command value (set from HMI or program).
> Adjust K1000 accel/decel values as needed for your application.


### RUNG 5: Step 1 — Start Forward Speed Control
```
  |  M201                                                           |
  |---| |---( Y161 )                                                |
```
> While in Step 1, keep the Start signal (Y161) ON.
> Motor runs forward in speed control mode.


### RUNG 6: Speed Change During Operation
```
  |  M201        M106                                               |
  |---| |-------| |-------[PLS M301]                                |
```
```
  |  M301                                                           |
  |---| |---[DMOV  D110   U22\G10002]   ← New speed (32-bit)       |
  |---| |---( Y162 )                      ← Speed change trigger    |
```
```
  |  M301                                                           |
  |---| |---[RST M106]                    ← Clear speed change req  |
```
> When M106 is triggered (from HMI or external), write new speed (D110-D111)
> to buffer memory and pulse Y162 (speed change signal).
> The module updates the speed in real-time without stopping.
>
> **To change speed:** Write desired value to D110-D111 and SET M106.


### RUNG 7: Speed Change Signal — Auto OFF (next scan)
```
  |  M201        Y162        M301                                   |
  |---| |-------| |-------| / |-------[RST Y162]                   |
```
> Turn OFF Y162 one scan after the pulse to create proper edge detection.


### RUNG 8: Home Sensor Detection — Transition to Step 2
```
  |  M201        X13F                                               |
  |---| |-------| |-------[RST M201]---[SET M202]                   |
```
> When home position sensor X13F turns ON during speed control,
> transition to Step 2 (stop sequence).


### RUNG 9: Step 2 — Issue Stop Command
```
  |  M202                                                           |
  |---| |---[RST Y161]                    ← Turn OFF start signal   |
  |---| |---( Y163 )                      ← Activate stop command   |
```
> Remove start signal and activate deceleration stop.


### RUNG 10: Step 2 → Step 3 Transition (Motor Stopped)
```
  |  M202        X161                                               |
  |---| |------| / |------[RST M202]---[RST Y163]---[SET M203]     |
  |                                    ---[PLS M302]                |
```
> When BUSY (X161) turns OFF → motor has stopped.
> Transition to Step 3 (write home position).


### RUNG 11: Step 3 — Data Set: Write Home Position to Current Value
```
  |  M302                                                           |
  |---| |---[DMOV  K0     U22\G10020]   ← Set position = 0 (home)  |
  |---| |---[MOV   K1     U22\G10022]   ← Execute current val change|
```
> Write 0 as the home position to the current value change register.
> Trigger the current value change by writing 1 to the execute register.
> This sets the current position of Axis 1 to 0 (home position).


### RUNG 12: Clear Current Value Change Execute Flag (after 1 scan)
```
  |  M203        M302                                               |
  |---| |------| / |------[MOV  K0    U22\G10022]                   |
```
> Clear the execute flag after the one-shot pulse scan.


### RUNG 13: Step 3 → Step 4 Transition (Home Set Complete)
```
  |  M203        T100                                               |
  |---| |-------| |-------[RST M203]---[SET M204]                   |
```
> After timer T100 expires (short delay for processing), set complete.

```
  |  M203                                                           |
  |---| |---[OUT T100  K10]              ← 100ms delay (K10 × 10ms)|
```
> Small delay to allow module to process the current value change.


### RUNG 14: Home Position Set Complete — Output Indication
```
  |  M204                                                           |
  |---| |---( Y010 )                     ← Home complete lamp (example)|
```
> Turn ON an indicator when homing is complete. Adjust Y010 to your output.


### RUNG 15: Maintain Servo ON Throughout Sequence
```
  |  M200   M201   M202   M203   M204                              |
  |--+| |--+| |--+| |--+| |--+| |--+---( Y160 )                   |
  |  (OR across all steps)                                          |
```
> Keep Servo ON (Y160) active during the entire homing sequence.
> This overrides Rung 2 by keeping Y160 ON across all active steps.


### RUNG 16: Error Detection & Handling
```
  |  X165                                                           |
  |---| |---[SET M210]                    ← Latch error flag        |
  |---| |---[SET Y164]                    ← Rapid stop              |
  |---| |---[RST Y161]                    ← Kill start signal       |
  |---| |---[RST M200]---[RST M201]---[RST M202]---[RST M203]      |
```
> If error (X165) is detected at any time: rapid stop, kill all steps.


### RUNG 17: Error/Sequence Reset
```
  |  M101        X165                                               |
  |---| |------| / |------[RST M210]---[RST Y164]---[RST M204]     |
```
> M101 (reset button): Clears error latch and rapid stop.
> Only works when the error source (X165) is cleared first.


---

## 4. SEQUENCE FLOWCHART

```
    [START M100]
         │
         ▼
   ┌─────────────┐
   │  STEP 0     │  SET Y160 (Servo ON)
   │  M200       │  Wait for X160 (Servo Ready)
   └──────┬──────┘
          │ X160 = ON
          ▼
   ┌─────────────┐
   │  STEP 1     │  Write speed params to buffer memory
   │  M201       │  Y161 ON → Forward speed control
   │             │  ← M106: Speed change (write new speed + pulse Y162)
   └──────┬──────┘
          │ X13F = ON (Home sensor detected)
          ▼
   ┌─────────────┐
   │  STEP 2     │  Y161 OFF, Y163 ON (Stop)
   │  M202       │  Wait for X161 OFF (motor stopped)
   └──────┬──────┘
          │ X161 = OFF (BUSY cleared)
          ▼
   ┌─────────────┐
   │  STEP 3     │  DMOV K0 → Current value (U22\G10020)
   │  M203       │  MOV K1 → Execute change (U22\G10022)
   └──────┬──────┘
          │ Timer T100 done
          ▼
   ┌─────────────┐
   │  STEP 4     │  HOME POSITION SET COMPLETE
   │  M204       │  Indicator ON
   └─────────────┘
```

---

## 5. IMPORTANT NOTES

1. **Buffer Memory Addresses**: The G addresses (U22\G10000, etc.) shown above are
   representative. **You MUST verify** the exact buffer memory map for your firmware
   version in the **RD77MS4 User's Manual (SH-030B37ENG)**. The Cd/Md parameter
   numbers are standard, but their G address offsets may differ.

2. **Speed Values**: D100-D101 (initial speed) and D110-D111 (changed speed) are
   32-bit values. The unit depends on your Pr.1 setting (e.g., pulse/s, 0.01 rpm,
   mm/min). Set these from your HMI or preset them in initialization.

3. **Operation Mode Value**: K3 written to U22\G10000 is assumed to mean "forward
   speed control." Verify the correct command code in your manual. It may be a
   different value depending on the module firmware.

4. **Data Set Method**: Pr.49 in the module parameters MUST be set to Data Set type
   (typically value 6 or 7) before this ladder will function as intended.

5. **DOG Signal (Y165)**: In this ladder, we use X13F directly as the home sensor
   trigger in the PLC logic. If your application requires feeding the DOG signal
   to the module (Y165), add: `X13F → (Y165)` in a separate rung.

6. **Mechanical Considerations**: Ensure the motor rotation direction in Step 1
   (forward) actually moves towards the home sensor. If not, use Y161/Y162 reversal
   or change the operation mode to reverse speed control.

7. **No Function Blocks Used**: This ladder uses only basic instructions (MOV, DMOV,
   SET, RST, PLS, OUT, timer). No MELSOFT Library FBs are used.

---

## 6. TESTING PROCEDURE

1. Set D100-D101 to a LOW speed value first (e.g., 100 rpm equivalent)
2. Ensure all limit switches and E-stops are functional
3. Run the sequence with M100
4. Verify motor rotates in correct direction toward home sensor
5. Verify X13F triggers the stop correctly
6. Check that current position reads 0 after home set (monitor U22\G2)
7. Test speed change by setting D110-D111 and triggering M106 during Step 1
8. Test error handling by simulating an alarm condition
