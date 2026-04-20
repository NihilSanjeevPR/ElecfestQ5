# ElecfestQ5# 2-Bit Flash ADC using OP07 Comparators



## Circuit Description

### Components

| Component | Value | Purpose |
|-----------|-------|---------|
| V1 | 5V DC | Supply voltage (VDD) |
| V2 | SINE(2.5 2.5 1) | Analog input VIN sweeping 0V to 5V |
| R1, R2, R3, R4 | 1kΩ each | Resistor divider — generates reference voltages |
| U1, U2, U3 | OP07 | Comparators — compare VIN against each reference |

---

### Resistor Divider

Four equal resistors divide the 5V supply into equal steps:

```
GND
 |
[R1 = 1k] ──── VREF1 = 1.25V → U1 V+
 |
[R2 = 1k] ──── VREF2 = 2.5V  → U2 V+
 |
[R3 = 1k] ──── VREF3 = 3.75V → U3 V+
 |
[R4 = 1k]
 |
VDD (5V)
```

Each resistor drops exactly:

$$V_{step} = \frac{V_{DD}}{4} = \frac{5}{4} = 1.25V$$

This gives three evenly spaced reference voltages that divide the input range into 4 equal zones.

---

### Comparator Stage

Each OP07 is used **open loop** (no feedback) — this turns it into a comparator.

With open-loop gain $A \approx 10^5$:

$$V_{out} = A \times (V_+ - V_-)$$

Any tiny difference at the inputs gets amplified so hard the output **slams to VDD or GND:**

```
V+ > V-  →  Vout = VDD (logic 1)
V+ < V-  →  Vout = GND (logic 0)
```

---

## Inverted Logic — What Makes This Circuit Different

### Why is the logic inverted?

In the OP07 symbol in LTspice, the pin named `VIN` is the **inverting input (-)** and the pin named `VCM` is the **non-inverting input (+).**

In our circuit:
```
VIN  → connected to the VIN pin  = V- (inverting input)
VREF → connected to the VCM pin  = V+ (non-inverting input)
```

So the output equation becomes:

$$V_{out} = A \times (V_+ - V_-) = A \times (V_{REF} - V_{IN})$$

This means:

```
Standard comparator (VIN on V+):    Our circuit (VIN on V-):
VIN > VREF → output HIGH (1)        VIN > VREF → output LOW  (0) ← FLIPPED
VIN < VREF → output LOW  (0)        VIN < VREF → output HIGH (1) ← FLIPPED
```

> **In simple terms:** A LOW input voltage gives a HIGH output, and a HIGH input voltage gives a LOW output. This is the inverted logic behavior — caused entirely by VIN being on the inverting (-) input of the OP07.

---

### How inversion affects the thermometer code

A standard Flash ADC produces a thermometer code that **fills from bottom up** as VIN increases:

```
Standard (non-inverted):       Ours (inverted):
VIN low  → 000                 VIN low  → 111
VIN mid  → 001                 VIN mid  → 011
VIN high → 011                 VIN high → 001
VIN max  → 111                 VIN max  → 000
```

Our code **empties from bottom down** — like mercury falling in a thermometer — because each comparator goes LOW (not HIGH) as VIN rises past its reference.

---

### How inversion affects the binary mapping

Because of inverted logic, a naive reading would give:

```
111 → binary 11?  NO! 111 corresponds to VIN in 0–1.25V range → should be 00
000 → binary 00?  NO! 000 corresponds to VIN in 3.75–5V range → should be 11
```

So the thermometer-to-binary encoder must account for this inversion and map correctly:

```
111 → 00   (lowest voltage range)
011 → 01
001 → 10
000 → 11   (highest voltage range)
```

This ensures the final binary output **increases with VIN** — which is the expected ADC behavior.

> If you want to flip to normal (non-inverted) mapping, simply invert both output bits: $B1_{normal} = \overline{B1}$, $B0_{normal} = \overline{B0}$

---

## Resolution

Resolution = the smallest voltage change the ADC can detect.

$$\text{Resolution} = \frac{V_{DD}}{2^N} = \frac{5V}{2^2} = \frac{5}{4} = 1.25V$$

With a 2-bit ADC:
- **4 levels** ($2^2 = 4$)
- Each level represents **1.25V**
- Any voltage change smaller than 1.25V is **invisible** to this ADC

Compare with higher resolution ADCs:

| Bits | Levels | Resolution (5V range) |
|------|--------|----------------------|
| 2    | 4      | 1.25V                |
| 8    | 256    | 19.5mV               |
| 10   | 1024   | 4.9mV                |
| 16   | 65536  | 76.3µV               |

---

## Output Characteristics

### Raw comparator outputs (Thermometer code)

As VIN increases, comparators go LOW one by one — starting from U1 (lowest reference) up to U3 (highest reference):

| VIN Range | U1 (VREF=1.25V) | U2 (VREF=2.5V) | U3 (VREF=3.75V) | Thermometer Code |
|-----------|-----------------|-----------------|-----------------|-----------------|
| 0 – 1.25V | 1 | 1 | 1 | 111 |
| 1.25 – 2.5V | 0 | 1 | 1 | 011 |
| 2.5 – 3.75V | 0 | 0 | 1 | 001 |
| 3.75 – 5V | 0 | 0 | 0 | 000 |

> **Note:** This is an inverted thermometer code. Normally thermometer codes fill upward (000→001→011→111). Ours empties downward (111→011→001→000) because of the inverted comparator connections.

---

## Mapping Thermometer Code to Binary

To convert the 3-bit thermometer output (C3, C2, C1) to 2-bit binary (B1, B0), we use a **priority encoder.**

### Corrected truth table (with inverted logic)

Since 111 corresponds to the lowest voltage range (0–1.25V), it must map to binary **00:**

| VIN Range | C3 | C2 | C1 | B1 | B0 | Decimal |
|-----------|----|----|----|----|----| --------|
| 0 – 1.25V | 1  | 1  | 1  | 0  | 0  | 0 |
| 1.25 – 2.5V | 0 | 1 | 1 | 0  | 1  | 1 |
| 2.5 – 3.75V | 0 | 0 | 1 | 1  | 0  | 2 |
| 3.75 – 5V | 0  | 0  | 0  | 1  | 1  | 3 |

> **Key insight:** Even though the thermometer code is inverted, the final binary output correctly increases as VIN increases — this is correct ADC behavior.

---

### Deriving Boolean expressions

**For B1** — look at when B1 = 1:
```
C3=0, C2=0, C1=1 → B1=1
C3=0, C2=0, C1=0 → B1=1
```

Both rows have $C3 = 0$ and $C2 = 0$. So:

$$\boxed{B1 = \overline{C3} \cdot \overline{C2}}$$

Verification:
```
C3=1, C2=1, C1=1 → B1 = 0·0 = 0 
C3=0, C2=1, C1=1 → B1 = 1·0 = 0 
C3=0, C2=0, C1=1 → B1 = 1·1 = 1 
C3=0, C2=0, C1=0 → B1 = 1·1 = 1 
```

---

**For B0** — look at when B0 = 1:
```
C3=0, C2=1, C1=1 → B0=1
C3=0, C2=0, C1=0 → B0=1
```

Two separate cases:
- Case 1: $\overline{C3} \cdot C2 \cdot C1$
- Case 2: $\overline{C3} \cdot \overline{C2} \cdot \overline{C1}$

Combined:

$$B0 = \overline{C3} \cdot C2 \cdot C1 + \overline{C3} \cdot \overline{C2} \cdot \overline{C1}$$

Factoring out $\overline{C3}$:

$$B0 = \overline{C3}(C2 \cdot C1 + \overline{C2} \cdot \overline{C1})$$

Note that $C2 \cdot C1 + \overline{C2} \cdot \overline{C1}$ is the **XNOR** operation:

$$\boxed{B0 = \overline{C3} \cdot (C2\ \text{XNOR}\ C1)}$$

Verification:
```
C3=1, C2=1, C1=1 → B0 = 0·(1 XNOR 1) = 0·1 = 0 
C3=0, C2=1, C1=1 → B0 = 1·(1 XNOR 1) = 1·1 = 1
C3=0, C2=0, C1=1 → B0 = 1·(0 XNOR 1) = 1·0 = 0 
C3=0, C2=0, C1=0 → B0 = 1·(0 XNOR 0) = 1·1 = 1 
```

---

### Gate implementation

```
NOT C3 ──┬──────────────────────── AND ──→ B1
NOT C2 ──┘

NOT C3 ──────────────────────────┐
C2 ──┐                           ├── AND ──→ B0
C1 ──┴── XNOR ───────────────────┘
```

---

## Simulation

**Input:** `SINE(2.5 2.5 1)` — sine wave centered at 2.5V with amplitude 2.5V, sweeping 0V to 5V at 1Hz.

**Simulation command:** `.tran 0 5 0` — transient simulation for 5 seconds.

### Observed waveform behavior

```
VIN rising:
  Crosses 1.25V → U1 output goes LOW  (first to flip)
  Crosses 2.5V  → U2 output goes LOW  (second to flip)
  Crosses 3.75V → U3 output goes LOW  (last to flip)

VIN falling:
  Drops below 3.75V → U3 output goes HIGH (first to restore)
  Drops below 2.5V  → U2 output goes HIGH
  Drops below 1.25V → U1 output goes HIGH (last to restore)
```

This confirms correct ADC behavior — the circuit accurately tracks the analog input in real time!
