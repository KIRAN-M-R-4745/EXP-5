# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** |KIRAN | **Reg. No.:** |26016835 |
|---|---|---|---|
| **Date:** | 5/12/2026| **Batch / Section:** | 26ODJ102|

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED 

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation

*[ Insert the line regulation circuit diagram here ]*

**Figure 1:** Zener voltage regulator – line regulation
<img width="1280" height="532" alt="WhatsApp Image 2026-12-05 at 10 52 24 PM" src="https://github.com/user-attachments/assets/266ce683-4af6-47d7-a756-acae693f72be" />

### B. Load regulation

*[ Insert the load regulation circuit diagram here ]*

**Figure 2:** Zener voltage regulator – load regulation
<img width="1280" height="461" alt="image" src="https://github.com/user-attachments/assets/25c014b2-075a-4838-9215-6b21bf5305b3" />

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

*[ Paste the Proteus line regulation simulation screenshot here ]*

**Figure 3:** Proteus simulation – line regulation
<img width="1284" height="454" alt="BEEE EX-5-LINE" src="https://github.com/user-attachments/assets/16d2dfe6-d7f9-4411-b4ba-a7813c7fbe54" />

### B. Load regulation – simulation

*[ Paste the Proteus load regulation simulation screenshot here ]*
<img width="1232" height="507" alt="BEEE EX-5-LOAD" src="https://github.com/user-attachments/assets/d748762a-dc50-4978-8601-53e0e51253f9" />

**Figure 4:** Proteus simulation – load regulation

## TABULATION
### A. Line regulation 

<img width="1280" height="798" alt="image" src="https://github.com/user-attachments/assets/aa92b545-4e37-49b9-9832-5bdff15385dc" />

### B. Load regulation 
<img width="1280" height="743" alt="image" src="https://github.com/user-attachments/assets/286f11bc-51e6-4058-af06-ddaab88cabf1" />


## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

*[ Paste / draw the line regulation graph here ]*

**Figure 5:** Line regulation characteristics
<img width="1280" height="542" alt="image" src="https://github.com/user-attachments/assets/a4fdc067-9bb2-453d-88a4-2bdf3373f739" />

### B. Load regulation (RL vs Vo)

*[ Paste / draw the load regulation graph here ]*

**Figure 6:** Load regulation characteristics
<img width="1280" height="657" alt="image" src="https://github.com/user-attachments/assets/0de7bbb3-d863-4d9d-98b4-ab44a4e1909a" />

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
