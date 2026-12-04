## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | SRIMATHI S | **Reg. No.:** | 212225230275 |


---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

<img width="1530" height="1369" alt="WhatsApp Image 2026-12-04 at 11 52 04 PM" src="https://github.com/user-attachments/assets/ecca9277-820a-46b7-bd3c-ad7952f13658" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1530" height="1334" alt="WhatsApp Image 2026-12-04 at 11 52 04 PM (1)" src="https://github.com/user-attachments/assets/6fc9e999-ba37-456a-86bc-4810fee08acd" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1346" height="632" alt="WhatsApp Image 2026-12-02 at 22 37 37" src="https://github.com/user-attachments/assets/09c279d0-6282-4de8-a3aa-2fe79d1e2382" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1279" height="654" alt="WhatsApp Image 2026-12-02 at 22 37 42" src="https://github.com/user-attachments/assets/d3093dfa-480a-4966-8f8b-56717fa8cde0" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical |100 |16.68  |2708  |555.6 |100.05 |
| Practical | 100|16.7|27.8 |55.6 |100.1 |

### B. KCL – Current measurements

| S. No. |BRANCH CURRENT I1| Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A)|
|:---:|:---:|:---:|:---:|:---:|
| Theoritical |-1.48  |1.85 |0.56 |52.63 |
| Practical | 1.58|1.05 |0.53 |52.6 |
## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1600" height="1200" alt="WhatsApp Image 2026-12-04 at 11 52 17 PM" src="https://github.com/user-attachments/assets/36b1ccf5-cc47-4ebe-aa86-8eb96ae3d143" />

<img width="1600" height="737" alt="WhatsApp Image 2026-12-04 at 11 52 26 PM" src="https://github.com/user-attachments/assets/48db3fd4-e3d0-4eb4-947a-65deca91899f" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="993" height="894" alt="WhatsApp Image 2026-12-04 at 11 53 36 PM" src="https://github.com/user-attachments/assets/7468e193-f73b-4327-8c51-3179888353a4" />

<img width="1441" height="1080" alt="WhatsApp Image 2026-12-04 at 11 53 56 PM" src="https://github.com/user-attachments/assets/67362934-2eda-4282-99be-9e3d98700a84" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
