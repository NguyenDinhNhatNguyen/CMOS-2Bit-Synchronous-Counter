# Full-Custom 2-Bit Synchronous Counter (CMOS 90 nm)

Lab 4 of Digital IC Design (CE222), University of Information Technology (UIT), VNU-HCM.

A 2-bit synchronous counter designed full-custom, from transistors up. I started with an inverter and a NAND2, built a master-slave D flip-flop from them, turned it into a JK flip-flop, and used two JK flip-flops for the counter. Each block has a schematic, a symbol, a layout, and pre-layout and post-layout simulations.

## Tools

Synopsys Custom Compiler on a 90 nm CMOS process: DRC and LVS, parasitic extraction with StarRC, transient simulation with HSPICE.

## Folders

- `inv/`, `NAND2/`: basic gates
- `DFF/`: master-slave D flip-flop
- `JKFF/`: JK flip-flop (D flip-flop plus a NAND2 input network)
- `Counter/`: the 2-bit counter and its testbench

## Design

### 1. D Flip-Flop (Master-Slave)
A positive-edge-triggered D flip-flop built from NAND2 gates. The clock goes through an inverter inside the flip-flop so that the master and slave latches open on opposite clock phases. The inverter uses Wp = 3Wn so that rise and fall times come out close to each other.

**Schematic and symbol**

DFF Schematic: <img width="1276" height="397" alt="Screenshot 2026-06-01 191604" src="https://github.com/user-attachments/assets/a3d84efb-9aeb-4864-9b54-53c95d58fe25" />

DFF Symbol: <img width="1091" height="610" alt="Screenshot 2026-06-01 191543" src="https://github.com/user-attachments/assets/5aa7f5a8-691b-4fec-b1d6-bb2d78fbf5bf" />

**Pre-layout simulation**
DFF Pre-Layout Waveform: <img width="1217" height="476" alt="Screenshot 2026-06-01 191509" src="https://github.com/user-attachments/assets/8b52cce5-2489-4d7d-9b62-6f76e998181a" />

**Layout and post-layout simulation**

DFF Layout: <img width="1092" height="632" alt="Screenshot 2026-06-01 191428" src="https://github.com/user-attachments/assets/89d6b8f8-b0be-4fee-999b-b233a12071c8" />

DFF Post-Layout Waveform: <img width="1217" height="495" alt="Screenshot 2026-06-01 191358" src="https://github.com/user-attachments/assets/5591a3d3-a782-4b1f-87fb-4a4a06359b60" />


### 2. JK Flip-Flop
The input network uses only NAND2 and NOT gates (rewritten with De Morgan's law) in front of the D flip-flop.
Characteristic equation: $D = \overline{(\overline{J\overline{Q}}) \cdot (\overline{\overline{K}Q})}$

**Schematic and symbol**

JKFF Schematic: <img width="1065" height="404" alt="Screenshot 2026-06-01 191303" src="https://github.com/user-attachments/assets/686b4718-b336-4024-a482-d98861eca409" />

JKFF Symbol: <img width="944" height="452" alt="Screenshot 2026-06-01 191248" src="https://github.com/user-attachments/assets/1e41a53f-26ab-48f2-a207-6e049c149127" />

**Pre-layout simulation**
JKFF Pre-Layout Waveform: <img width="1050" height="429" alt="Screenshot 2026-06-01 191109" src="https://github.com/user-attachments/assets/48a2e9b7-6b9e-4ce8-b859-bde72c5ff44e" />

**Layout and post-layout simulation**

JKFF Layout: <img width="1076" height="479" alt="Screenshot 2026-06-01 191034" src="https://github.com/user-attachments/assets/671aa920-0365-4d6a-a4b4-94fb798699e2" />

JKFF Post-Layout Waveform: <img width="1158" height="475" alt="Screenshot 2026-06-01 191005" src="https://github.com/user-attachments/assets/6bf90d32-2c75-4800-958a-2c843fb4eeda" />


### 3. 2-Bit Synchronous Counter
The counter goes through three states, `00 -> 01 -> 11 -> 00`. From the K-maps: $J_1 = K_1 = Q_0$, $J_0 = V_{DD}$, $K_0 = Q_1$.

**Schematic and symbol**

Counter Schematic:

<img width="858" height="485" alt="Screenshot 2026-06-01 190806" src="https://github.com/user-attachments/assets/e2b96d95-cfef-4fea-93b7-7a3128767edd" />

Counter Symbol:

<img width="727" height="424" alt="Screenshot 2026-06-01 190747" src="https://github.com/user-attachments/assets/76c38354-97f6-418d-9d6f-ed15164d5ea5" />

**Testbench (self-correction check)**
The unused state is `10`. The testbench forces the counter into it with an HSPICE `.ic` statement (through `includeSPICE`) and delays the first clock edge.

Counter Testbench:

<img width="816" height="769" alt="Screenshot 2026-06-01 190455" src="https://github.com/user-attachments/assets/e2ad2206-6e79-4d9c-b41c-8667714dac07" />

**Pre-layout simulation (recovers to 11)**
*Forced to `10` from 0 to 2 ns, the counter moves to `11` on the first clock edge and then follows the normal sequence.*

Counter Pre-Layout Waveform: 
<img width="1289" height="535" alt="Screenshot 2026-06-01 190425" src="https://github.com/user-attachments/assets/0fc563d6-6a2c-4637-bbd8-ad960da916ac" />

**Layout and post-layout simulation**

Counter Layout:
<img width="1403" height="363" alt="Screenshot 2026-06-01 190343" src="https://github.com/user-attachments/assets/140da238-2a24-424b-b6ed-022e0245e53c" />

Counter Post-Layout Waveform:
<img width="1292" height="489" alt="Screenshot 2026-06-01 190243" src="https://github.com/user-attachments/assets/8fb6e41b-3d87-4dba-bc79-426d84f66b0b" />


## Timing results

Transient simulation before layout and after layout (with extracted RC parasitics):

| Circuit Block | Stage | Rise Time ($t_r$) | Fall Time ($t_f$) | Delay ($t_{cq}$) |
| :--- | :--- | :--- | :--- | :--- |
| D-FF | Pre-layout | 86.7 ps | 47.7 ps | 52.4 ps |
| | Post-layout | 87.9 ps | 51.4 ps | 58.0 ps |
| JK-FF | Pre-layout | 91.2 ps | 66.0 ps | 62.0 ps |
| | Post-layout | 117.0 ps | 84.3 ps | 74.7 ps |

Post-layout delays are longer because of the resistance and capacitance of the routing. The JK flip-flop is slower than the D flip-flop: its outputs also drive the feedback wiring, and its inputs pass through the extra NAND2 stage.

Author: Nguyen Dinh Nhat Nguyen (23521043), Faculty of Computer Engineering, UIT.
