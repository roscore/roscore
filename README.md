<div align="center">  
  <img src="./assets/header.svg" width="100%" alt="roscore — Humanoid Robot Engineer Terminal Banner" />  
</div>

<br/>

<div align="center">  
  <a href="https://github.com/roscore">  
    <img src="https://img.shields.io/badge/Role-Humanoid%20Robot%20Engineer-2455d6?style=for-the-badge&labelColor=0f172a" alt="Role" />  
  </a>  
  <a href="https://arobot4all.com/">  
    <img src="https://img.shields.io/badge/Org-AeiROBOT-d5a72b?style=for-the-badge&labelColor=0f172a" alt="Org" />  
  </a>  
  <a href="https://www.linkedin.com/in/junheewon">  
    <img src="https://img.shields.io/badge/LinkedIn-in%2Fjunheewon-f5c542?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0f172a" alt="LinkedIn" />  
  </a>  
  <a href="https://github.com/roscore?tab=repositories">  
    <img src="https://img.shields.io/badge/Public%20Repos-View-10b981?style=for-the-badge&logo=github&logoColor=white&labelColor=0f172a" alt="Repos" />  
  </a>  
</div>

<br/>

```text  
> whoami  
Junhee Won | Full-size humanoid robotics systems engineer  
```

I contribute across the full-size humanoid robotics stack, from embedded motor-drive firmware and the real-time Linux/OS layer to EtherCAT-focused deterministic fieldbus, low-level robot control, and robot system integration. My open-source projects explore reusable engineering methods; they are separate from proprietary platform implementations.

### Full-size humanoid systems · Engineering scope

| Layer | Engineering work |
| :--- | :--- |
| **Embedded firmware** | Motor-drive firmware, FOC and cascaded servo loops, interrupt-driven control, encoder feedback, calibration and fault handling. |
| **Kernel & robot OS** | PREEMPT_RT integration, scheduler and interrupt behavior, CPU affinity, timing/jitter analysis, and deployment on embedded compute. |
| **Deterministic communication** | EtherCAT distributed clocks, cyclic process data, synchronization, diagnostics and recovery; CAN / CAN FD as a secondary fieldbus. |
| **Low-level robot control** | Inverse dynamics, inverse kinematics, robot model predictive control (MPC), impedance and trajectory tracking. |
| **Robot system architecture** | Hardware abstraction, real-time execution domains, middleware boundaries, state management and end-to-end integration. |
| **Verification & research** | Timing instrumentation, bench and regression tests, system identification, kinematics, simulation and reproducible analysis. |

<div align="center">
  <img src="./assets/architecture.svg" width="100%" alt="Full-size humanoid architecture: firmware, kernel and OS, EtherCAT-focused fieldbus, low-level robot control, system integration, verification" />
</div>

---

### <img src="./assets/teio-guide.png" width="28" alt="Teio mascot (fan art)" align="middle" /> Selected Research

[Google Scholar](https://scholar.google.com/citations?user=8DKeQTAAAAAJ)

- **Won, J.**, Kang, G., Jee, S., Ahn, M., & Han, J. (2024). [Design and Development of the Linear Actuator for Enhanced Agility in Humanoid Robot](https://doi.org/10.1109/UR61395.2024.10597459). *IEEE International Conference on Ubiquitous Robots (UR)*, 648–654.
- Kang, G., **Won, J.**, Ahn, M., & Han, J. (2023). [The Development of the Linear Actuator with the Series Elastic System for Robot Linkage Mechanisms](https://doi.org/10.1109/UR57808.2023.10202277). *IEEE International Conference on Ubiquitous Robots (UR)*, 764–770.
- **Patent:** [Regenerative braking method of linear actuator for robots](https://patents.google.com/patent/KR102816041B1/ko) — KR 10-2816041 · Co-inventor · AeiROBOT (assignee) · Granted 2025.

---

### Open-source engineering libraries

| Project | Scope |
| :--- | :--- |
| [lipm-workbench](https://github.com/roscore/lipm-workbench) | Exact event-aligned LIPM, ZMP and DCM; reproducible SI traces. |
| [push-bot-capture](https://github.com/roscore/push-bot-capture) | Analytic capture-point geometry with independent RK4 reference tests. |
| [urdf-kincheck](https://github.com/roscore/urdf-kincheck) | URDF mimic-chain resolution and reproducible SE(3) forward kinematics. |
| [can-budget](https://github.com/roscore/can-budget) | CAN / CAN FD and CiA 401/402 profile-aware CANopen traffic budgets. |
| [actlog-audit](https://github.com/roscore/actlog-audit) | Exact-nanosecond timebase, gap-aware statistics and threshold exposure. |
| [ecat-interconnect](https://github.com/roscore/ecat-interconnect) | Analytical interconnect sensitivity and local-only board visualization. |

Each project includes Rust source, documented assumptions, independent reference fixtures and reproducible commands. No production or certification claims.

<details>
<summary><b>Earlier public demos and tools</b></summary>

### Featured Robotics & Embedded Lab (Rust / WASM · C++)

The browser-based engineering labs are designed for local processing. Simulations and rule-based checks are exploratory tools, not certified diagnostics or a replacement for physical validation.

| Subsystem | Repo | Focus |  
| :--- | :--- | :--- |  
| **Control & Sim** | [`zmp-lab`](https://github.com/roscore/zmp-lab) | Humanoid ZMP & capture-point walking lab (`Rust/WASM`, `WebGL2`) |  
| **Control & Sim** | [`push-bot`](https://github.com/roscore/push-bot) | 3D humanoid push-recovery sandbox (`LIPM` capture point) |  
| **Robot Model** | [`urdf-check`](https://github.com/roscore/urdf-check) | URDF/MJCF 3D inspector — limits, inertia, collisions, mass rules |  
| **Bus Diagnostics** | [`can-sniff`](https://github.com/roscore/can-sniff) | Robot CAN log diagnoser (`candump`/`ASC` + `DBC`, per-node verdicts) |  
| **Bus Timing** | [`can-load`](https://github.com/roscore/can-load) | Actuator CAN / CAN FD bus load & bit timing planner |  
| **Actuator Logs** | [`actlog`](https://github.com/roscore/actlog) | Actuator CSV log analyzer with per-joint health verdicts |  
| **Board / EMI** | [`ecat-emi`](https://github.com/roscore/ecat-emi) | Board-level EtherCAT EMI coupling viewer (`KiCad`/`Gerber`) |  
| **Actuator HW** | [`epos4_6dof`](https://github.com/roscore/epos4_6dof) | 6-DOF EPOS4 hardware integration (`C++`, adapted from upstream projects) |

<details>  
<summary><b>More Hardware Planners & Kinematics / 3D Fit Labs</b></summary>

<br/>

- **Electrical & Sensor Planners (`Rust/WASM`)**: [`batt-pack`](https://github.com/roscore/batt-pack) (S×P battery pack runtime) · [`wire-drop`](https://github.com/roscore/wire-drop) (DC harness voltage drop & $I^2R$ sizer) · [`i2c-pull`](https://github.com/roscore/i2c-pull) (I2C pull-up & rise time) · [`enc-res`](https://github.com/roscore/enc-res) (encoder resolution & velocity quantization)  
- **Kinematics & Control Foundations**: [`impedance_control-study`](https://github.com/roscore/impedance_control-study) · [`forward-kinematics-for-stewart-platform`](https://github.com/roscore/forward-kinematics-for-stewart-platform) · [`matlab_FK`](https://github.com/roscore/matlab_FK)  
- **Simulation & Games (`Rust/WASM`)**: [`edie-minigames`](https://github.com/roscore/edie-minigames) (EDIE endless runner) · [`vac-sim`](https://github.com/roscore/vac-sim) (robot vacuum coverage sim) · [`car-phys`](https://github.com/roscore/car-phys) (drift physics sandbox)  
- **Everyday 3D Checkers & Maker Tools**: [`sun-fit`](https://github.com/roscore/sun-fit) · [`bike-fit`](https://github.com/roscore/bike-fit) · [`desk-fit`](https://github.com/roscore/desk-fit) · [`pack-fit`](https://github.com/roscore/pack-fit) · [`print-fit`](https://github.com/roscore/print-fit) · [`print-diff`](https://github.com/roscore/print-diff) · [`orient-check`](https://github.com/roscore/orient-check)

</details>

---

</details>

### `// Implementation languages & tooling`

<div align="center">  
  <img src="https://skillicons.dev/icons?i=rust,wasm,cpp,c,python,ros,matlab,cmake,linux,docker,github&theme=dark" alt="Tech Stack: Rust, WASM, C++, C, Python, ROS, MATLAB, CMake, Linux, Docker, GitHub" />  
</div>

---

### `// GitHub Activity`

<div align="center">  
  <img src="https://streak-stats.demolab.com/?user=roscore&theme=tokyonight&hide_border=true&background=070b14&ring=f5c542&fire=38bdf8&currStreakLabel=7dd3fc" width="49%" alt="GitHub Streak Stats" />  
  <img src="https://github-stats-alpha.vercel.app/api?username=roscore&cc=070b14&tc=7dd3fc&ic=a78bfa&bc=1e293b" width="49%" alt="GitHub Stats" />  
</div>

<div align="center">  
  <picture>  
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/roscore/roscore/output/github-contribution-grid-snake-dark.svg" />  
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/roscore/roscore/output/github-contribution-grid-snake.svg" />  
    <img alt="GitHub contribution snake" src="https://raw.githubusercontent.com/roscore/roscore/output/github-contribution-grid-snake-dark.svg" />  
  </picture>  
</div>

---

### <img src="./assets/hoshino-sleep.png" width="25" alt="Sleeping Hoshino mascot (fan art)" align="middle" /> Connect

<div align="center">  
  <a href="https://github.com/roscore">  
    <img src="https://img.shields.io/badge/GitHub-@roscore-181717?style=flat-square&logo=github" alt="GitHub" />  
  </a>  
  <a href="https://www.linkedin.com/in/junheewon">  
    <img src="https://img.shields.io/badge/LinkedIn-junheewon-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />  
  </a>  
  <a href="https://arobot4all.com/">  
    <img src="https://img.shields.io/badge/Web-arobot4all.com-2455d6?style=flat-square&logo=googlechrome&logoColor=white" alt="Website" />  
  </a>  
</div>  
