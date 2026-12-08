<!-- Banner -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e3a8a,100:0e7490&height=210&section=header&text=Pranay%20V&fontSize=64&fontColor=ffffff&fontAlignY=36&desc=RTL%20Design%20%26%20Verification%20%C2%B7%20Embedded%20Systems%20%C2%B7%20Edge%20AI&descSize=18&descAlignY=58&animation=fadeIn" alt="Pranay V — RTL Design & Verification · Embedded Systems · Edge AI" width="100%" />
</p>

<p align="center">
  <a href="https://pranayviswaraj.github.io">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=2800&pause=900&color=0EA5E9&center=true&vCenter=true&width=720&lines=I+design+and+verify+digital+hardware.;Chiplet+links+%C2%B7+GPU+compute+units+%C2%B7+caches;From+spec+%E2%86%92+RTL+%E2%86%92+UVM+%E2%86%92+formal+%E2%86%92+silicon;Embedded+systems+and+Edge+AI+that+ship." alt="I design and verify digital hardware." />
  </a>
</p>

<p align="center">
  <a href="https://pranayviswaraj.github.io"><img src="https://img.shields.io/badge/Portfolio-pranayviswaraj.github.io-0ea5e9?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/pranayviswaraju/"><img src="https://img.shields.io/badge/LinkedIn-pranayviswaraju-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://pranayviswaraj.github.io/Pranay_V_Resume_VLSI.pdf"><img src="https://img.shields.io/badge/R%C3%A9sum%C3%A9-PDF-1e3a8a?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Résumé" /></a>
  <a href="mailto:vpranay2005@gmail.com"><img src="https://img.shields.io/badge/Email-vpranay2005%40gmail.com-ea4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/B.E.%20ECE%20(VLSI%20Honors)-CGPA%209.06-0f172a?style=flat-square" alt="B.E. ECE, VLSI Honors, CGPA 9.06" />
  <img src="https://img.shields.io/badge/Patents-2%20published-0e7490?style=flat-square" alt="2 published patents" />
  <img src="https://img.shields.io/badge/Internships-4-1e3a8a?style=flat-square" alt="4 internships" />
  <img src="https://img.shields.io/badge/SIH%202025-National%20finalist-7c3aed?style=flat-square" alt="Smart India Hackathon 2025 national finalist" />
  <img src="https://img.shields.io/badge/Hackathons-10%2B%20wins%20%26%20top%20finishes-b45309?style=flat-square" alt="10+ hackathon wins and top finishes" />
</p>

---

## 👋 Hi, I'm Pranay

I'm a final-year **Electronics & Communication Engineering (VLSI Honors)** student at Sri Venkateswara College of Engineering, Chennai. I take digital hardware through the whole front end: **specification → microarchitecture → RTL → constrained-random and formal verification → lint → synthesis**. Every result below is measured and reproducible from the repo.

Outside silicon I build **embedded and IoT systems that run in the real world**: automotive end-of-line testers, a forklift fleet monitor and a medical fingerprint device. Two of them led to **published patents**.

```yaml
now:        Embedded Engineer Intern @ Tivor — end-of-line test software for automotive electronics
focus:      [RTL design, design verification, FPGA prototyping, embedded systems]
looking_for: full-time roles in RTL design · design verification · FPGA · embedded (2027)
based_in:   Chennai, India
```

---

## 🔬 Flagship silicon projects

<table>
<tr>
<td width="50%" valign="top">

### [🔗 D2D-Link](https://github.com/PranayViswaraj/D2D-Link)
**UCIe-inspired chiplet die-to-die link controller** carrying AXI4 traffic between two dies over a narrow, lossy link.

- 128-bit flits · **CRC-16** · **Go-Back-N** retry · credit flow control · link training · **3 async clock domains**
- **44/44** regression jobs · **5,108** AXI transactions, **0** lost or corrupted
- **3,604** injected faults, all recovered · **233/233** coverage bins (100%)
- **4 unbounded formal proofs** (SymbiYosys) · Verilator `-Wall` clean · synthesized to **SKY130**

`SystemVerilog` `pyuvm` `cocotb` `SymbiYosys` `Yosys` `SKY130`

</td>
<td width="50%" valign="top">

### [🧮 SIMT GPU Compute Unit](https://github.com/PranayViswaraj/simt-gpu-core)
**Synthesizable 16-lane SIMT GPU compute unit** with a bit-exact Python golden model, an assembler and an RTL performance study.

- Up to 8 wavefronts · LRR / GTO scheduler · 4-bank VRF · FP32 pipelines · divergence stack
- **18,098/18,098** FP32 vectors bit-exact · **200/200** random seeds pass
- **7.6×** IPC from latency hiding · bank-conflict fix **1.74×** faster
- **99.4%** functional coverage · 0 assertion failures

`SystemVerilog` `Python` `Icarus Verilog` `computer architecture`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [🗃️ Adaptive Cache Controller](https://github.com/PranayViswaraj/Mini-Project---Cache-Memory-Management)
**32-bit, 1–16 KB, 2/4-way cache** with Random, LRU and Pseudo-LRU replacement and a **set-dueling runtime policy selector**.

- **218/218** regression tests · **~3.7 M** requests checked against a Python reference model
- Lint-clean across **6 configurations**
- Nangate 45 nm: **+0.43%** area for up to **−38.7%** stall cycles vs LRU

`Verilog` `Python` `Verilator` `Yosys + ABC`

</td>
<td width="50%" valign="top">

### [✈️ ARINC 429 Health-Aware Controller](https://github.com/PranayViswaraj/ARINC429)
**Avionics data-bus TX, RX and controller RTL** (32-bit words, odd parity, 100 kbps) with 2-FF synchronizers and mid-bit sampling. *Final-year project.*

- **271/271** self-checking tests
- Fault-injection campaign: **100%** single-bit parity error detection
- Fault data feeds ML-based link-health classification (next phase)

`Verilog` `Icarus Verilog` `Python`

</td>
</tr>
</table>

> **Also:** *Gesture-to-Speech on FPGA*, an FSM-based RTL design closed at **200 MHz** in Cadence Genus (critical path < 2 ns, < 25 mW) and validated on an Altera FPGA.

---

## 🛠️ Beyond silicon: systems that ship

| Project | What it does | Proof |
|---|---|---|
| [**SDEW manuf AI**](https://github.com/PranayViswaraj/SDEW-manuf-AI) | From a turned-part drawing to a machined part on a **FANUC 0i-TF lathe**: AI drawing reading, a G-code generator, a 3D machining simulator and engineer, programmer and operator checks | Live web app · real machine link |
| [**Restock**](https://github.com/PranayViswaraj/restock) | Trust layer for agentic commerce: the AI proposes purchases, **deterministic code guards the money**, PayPal pays the supplier | PayPal AI Hackathon |
| [**PROTECT-R**](https://github.com/PranayViswaraj/ProtectR-Intelligent-Safety-and-Emergency-Response-System) | Offline women-safety wearable on ESP32-S3 with 3 on-device models (TinyML audio, CNN gesture, LSTM motion), GSM, GPS, LoRa and a custom KiCad PCB | **96%** accuracy · Top 10 PEC Hacks 4.0 |
| **B-Logic** · 📜 *patent* | Non-invasive blood-group prediction from fingerprints (ensemble CNNs, ESP32 capture unit) | **94%** accuracy, < 5 s |
| **AgroSmart** · 📜 *patent* | ESP32 → MQTT → Flask → React precision agriculture: sensor rover, ML drip irrigation, rainwater harvesting | **92%** yield forecast · **−30%** water |
| [**RecoverAI**](https://github.com/PranayViswaraj/RecoverAI) | Payment-recovery agent: ranks failed payments and picks an intervention through auditable guardrails | Next.js · FastAPI |
| [**AgriOS**](https://github.com/PranayViswaraj/AgriOS-Sample) | Crop-health platform: disease and pest detection, risk alerts, GIS hotspots, multilingual advisories | Team project |

➡️ **Full case studies with diagrams:** [pranayviswaraj.github.io/projects](https://pranayviswaraj.github.io/projects/)

---

## 💼 Experience

| | Role | Where | When | Impact |
|:-:|---|---|---|---|
| 🟢 | **Embedded Engineer Intern** | Tivor, Chennai | Sep 2026 – now | End-of-line test platform for automotive electronics (CAN / CAN FD, LIN, SCPI, GigE vision); hardware abstraction layer with runtime driver binding; running on a live production line |
| ⚪ | **Embedded & Software Engineer Intern** | Rela Hospitals | Feb – Apr 2026 | ESP32 non-invasive blood-group prediction: **94%** accuracy in **< 5 s**, tested against clinical requirements |
| ⚪ | **Industrial IoT Project Intern** | Ashok Leyland | Nov 2025 – Apr 2026 | ESP32 → MQTT battery and GPS monitoring for **30+ forklifts**: **−60%** manual inspection, **−40%** unplanned downtime |
| ⚪ | **RAG & Application Development Intern** | Playful Python | Dec 2024 – Jan 2025 | Production RAG over **1,000+ documents**: **+35%** retrieval precision |

---

## 📜 Patents & research

- **A Non-Invasive Biometric System for Blood Group Prediction Using Fingerprint Analysis and Adaptive Deep Learning**: IN202641051215 A1 · published 12 Jun 2026
- **An IoT-Enabled Intelligent System for Adaptive Irrigation and Rainwater Harvesting Using Machine Learning**: IN202641051218 A1 · published 12 Jun 2026
- **Smart-Wear: IoT-Enabled AI Healthcare System for Women and Geriatric Care**: published
- 🎤 [Paper presentations](https://github.com/PranayViswaraj/papers_presented): AI health bands, energy management, 5G → 6G, radar and sonar signal processing

---

## 🧰 Tech stack

**Design & verification**
<br/>
<img src="https://img.shields.io/badge/SystemVerilog-3461C4?style=for-the-badge" alt="SystemVerilog" />
<img src="https://img.shields.io/badge/Verilog-1e3a8a?style=for-the-badge" alt="Verilog" />
<img src="https://img.shields.io/badge/UVM%20%2F%20pyuvm-0e7490?style=for-the-badge" alt="UVM / pyuvm" />
<img src="https://img.shields.io/badge/cocotb-0f766e?style=for-the-badge" alt="cocotb" />
<img src="https://img.shields.io/badge/SymbiYosys%20(formal)-6d28d9?style=for-the-badge" alt="SymbiYosys" />
<img src="https://img.shields.io/badge/Verilator-334155?style=for-the-badge" alt="Verilator" />
<img src="https://img.shields.io/badge/Icarus%20Verilog-334155?style=for-the-badge" alt="Icarus Verilog" />

**Synthesis & implementation**
<br/>
<img src="https://img.shields.io/badge/Cadence%20Genus-b91c1c?style=for-the-badge" alt="Cadence Genus" />
<img src="https://img.shields.io/badge/Yosys%20%2B%20ABC-334155?style=for-the-badge" alt="Yosys + ABC" />
<img src="https://img.shields.io/badge/SKY130%20%C2%B7%20Nangate45-475569?style=for-the-badge" alt="SKY130, Nangate 45" />
<img src="https://img.shields.io/badge/Quartus%20Prime-0071c5?style=for-the-badge&logo=intel&logoColor=white" alt="Quartus Prime" />
<img src="https://img.shields.io/badge/ModelSim-334155?style=for-the-badge" alt="ModelSim" />

**Embedded, protocols & hardware**
<br/>
<img src="https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white" alt="ESP32" />
<img src="https://img.shields.io/badge/Embedded%20C-A8B9CC?style=for-the-badge&logo=c&logoColor=black" alt="Embedded C" />
<img src="https://img.shields.io/badge/CAN%20%C2%B7%20CAN%20FD%20%C2%B7%20LIN-475569?style=for-the-badge" alt="CAN, CAN FD, LIN" />
<img src="https://img.shields.io/badge/I2C%20%C2%B7%20SPI%20%C2%B7%20UART%20%C2%B7%20AXI4-475569?style=for-the-badge" alt="I2C, SPI, UART, AXI4" />
<img src="https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=mqtt&logoColor=white" alt="MQTT" />
<img src="https://img.shields.io/badge/LoRa%20%C2%B7%20GSM%20%C2%B7%20GPS-475569?style=for-the-badge" alt="LoRa, GSM, GPS" />
<img src="https://img.shields.io/badge/KiCad-314CB0?style=for-the-badge&logo=kicad&logoColor=white" alt="KiCad" />

**Software & AI**
<br/>
<a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=python,c,cpp,linux,git,docker,react,ts,fastapi,flask,mongodb,firebase,tensorflow&perline=13" alt="Python, C, C++, Linux, Git, Docker, React, TypeScript, FastAPI, Flask, MongoDB, Firebase, TensorFlow" /></a>

---

<details>
<summary><b>🏆 Achievements & leadership</b></summary>
<br/>

- **Smart India Hackathon 2025 (AICTE):** national finalist
- **K-Hacks 2025 (CEG, Anna University):** Special Track winner
- **PEC Hacks 4.0:** Top 10 · **IETE Convention:** finalist
- **10+ hackathon wins and top finishes:** Hack-Erupt 2026 · Hack-Infinity 2025 · Make-a-thon 2025 · Hack-Elite 2024 · Elite-Com · Startup Surge
- **Joint Secretary, ECE Association, SVCE:** coordinated the department's technical events
- **Web Developer, Science Club, SVCE**

</details>

<details>
<summary><b>🎓 Certifications</b></summary>
<br/>

- VLSI Digital Design: Chip Design and Verilog Programming (Infosys Springboard)
- Application-Driven Electronics & Embedded Technology with IoT (IITM Pravartak)
- Oracle Agentic AI Foundations (Oracle University)
- GenAI, LLMs, AI Agents & RAG (Yuva AI, MeitY)
- Concepts of Cybersecurity (Microsoft)
- Getting Started with Docker (Simplilearn)
- Embedded Systems & Machine Learning (RAIC, ECE Association)

</details>

---

<p align="center">
  <b>Open to full-time roles in RTL design, design verification, FPGA prototyping and embedded systems.</b><br/>
  Let's talk: <a href="mailto:vpranay2005@gmail.com">vpranay2005@gmail.com</a> · <a href="https://www.linkedin.com/in/pranayviswaraju/">LinkedIn</a> · <a href="https://pranayviswaraj.github.io">Portfolio</a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0e7490,50:1e3a8a,100:0f172a&height=110&section=footer" alt="" width="100%" />
</p>
