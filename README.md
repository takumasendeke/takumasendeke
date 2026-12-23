<h1 align="center">Takudzwa Masendeke</h1>

<p align="center"><b>RF & antennas · Embedded, FPGA & real-time DSP · Electrical & Computer Engineering @ UCT</b></p>

<div align="center">
  <a href="https://takumasendeke.github.io/" target="_blank">
    <img src="https://img.shields.io/badge/Website-2B3BFF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website" />
  </a>
  <a href="mailto:takumasendeke@gmail.com">
    <img src="https://img.shields.io/badge/Email-333333?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://www.linkedin.com/in/takumasendeke/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
</div>

<br/>

I'm an Electrical and Computer Engineering student at the University of Cape Town, moving into RF, radar and signal processing. I like working close to the hardware: antennas and matching networks, digital logic in Verilog, firmware on microcontrollers, and the sensing and control loops that make physical systems behave.

**Looking for RF or radar vacation work in 2027 and a graduate role from early 2028. Willing to relocate.**

## RF projects

| Project | What it is | Stack |
| :--- | :--- | :--- |
| [**371 MHz Yagi–Uda antenna**](https://takumasendeke.github.io/#/engineer/project-yagi-array) | Five-element directional antenna, modelled first as ideal wires and then with its hardboard boom, and retuned to bring the simulated S11 minimum to about −22 dB within 2 MHz of the target. | Altair Feko |
| [**Circuit Match Designer**](https://takumasendeke.github.io/#/engineer/project-circuit-match-designer) | Designs quarter-wave, lumped-element and single-stub matching networks, then turns them into microstrip dimensions and real E12/E24 parts. | MATLAB |
| [**Transmission Line Calculator**](https://takumasendeke.github.io/#/engineer/project-transmission-line-calculator) | Line parameters, impedance, reflection coefficient and VSWR for coaxial, two-wire, parallel-plate and microstrip lines. | MATLAB |
| [**Two-Ray Radio Coverage Simulator**](https://takumasendeke.github.io/#/engineer/project-two-ray-coverage) | Adds the direct ray to the one reflected off lossy, sloping ground, for both polarisations, and draws the coverage as a heatmap. | Python |

How each one works, step by step, is on [my site](https://takumasendeke.github.io/).

## Embedded & digital projects

| Project | What it is | Stack |
| :--- | :--- | :--- |
| [**Micromouse**](https://github.com/takumasendeke/EEE3097S-Micro-Mouse) | Autonomous maze-solving robot: floodfill search, return home, then a shortest-path sprint. Sensor fusion with encoders, gyro and three ToF sensors feeding a corridor Kalman filter. 98.6/100 on the course simulator. | MicroPython · STM32L476 |
| [**Hygiene Hero**](https://github.com/takumasendeke/hygiene-hero) | Touchless handwashing coach that guides users through a 20-second wash with an LCD animation, 7-segment countdown and audio prompts, driven by a state machine. Custom PCB and 3D-printed enclosure. | C++ · Arduino · KiCad · Onshape |
| [**verilog-engineering-log**](https://github.com/takumasendeke/verilog-engineering-log) | Running log of digital design exercises, from combinational logic to flip-flops and state machines, each simulated and synthesised to a netlist. | Verilog · Icarus Verilog · GTKWave · Yosys |

## Languages & Tools

<img src="https://skillicons.dev/icons?i=c,cpp,cmake,matlab,py,linux,bash,git,arduino" alt="Software Stack" />
<br/>
<img src="https://img.shields.io/badge/Altair_Feko-333333?style=for-the-badge" alt="Altair Feko" />
<img src="https://img.shields.io/badge/KiCad-314CB0?style=for-the-badge&logo=kicad&logoColor=white" alt="KiCad" />
<img src="https://img.shields.io/badge/Verilog-000000?style=for-the-badge&logo=alpenglow&logoColor=white" alt="Verilog" />
<img src="https://img.shields.io/badge/SystemVerilog-054CE6?style=for-the-badge&logo=c&logoColor=white" alt="SystemVerilog" />

<details>
<summary><b>Early experiment: 8-bit LFSR in Logisim</b></summary>
<br/>

One of the first circuits I built: an 8-bit linear feedback shift register made from edge-triggered flip-flops with XOR feedback taps, seeded with a single <code>1</code> to produce a pseudo-random sequence. A small simulation exercise, kept here because it's where the interest in digital logic started.

<img alt="8-bit LFSR simulated in Logisim" width="600" src="./lfsr-engine.gif" />
</details>
