Simulink Model Overview: Single Phase Full Bridge Inverter

Blocks to include:
- DC Voltage Source (15V)
- 4x MOSFETs (use 'Ideal Switch' or 'MOSFET' blocks)
- 2x Pulse Generators (or 1 generator + NOT gate)
  - Pulse A: Period = 0.02s, Pulse Width = 50%, Phase Delay = 0
  - Pulse B: Period = 0.02s, Pulse Width = 50%, Phase Delay = 0.01s
- Gate Driver Connections:
  - Pulse A to Q1 and Q4
  - Pulse B to Q2 and Q3
- Load: Resistor (10 Ohm) or RL combination
- Voltage Measurement at output
- Scope to visualize output waveform
- RMS block to verify output voltage
- Optional: FFT Analysis for harmonics

Connect DC Source → H-Bridge → Load → Measurement blocks.
