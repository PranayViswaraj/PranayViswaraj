<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Pranay V. From silicon to software, with AI on top. Layers: silicon, embedded, software, AI.">
</picture>
</p>

**Forward Deployed Engineer at Tivor** · VLSI · Embedded systems · AI software<br>
ECE (VLSI Honors), SVCE Chennai · Chennai, India

[Portfolio](https://pranayviswaraj.github.io) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/pranayviswaraju/) &nbsp;·&nbsp; [Email](mailto:vpranay2005@gmail.com)

I build systems where hardware, software and AI meet, and I make every result provable. My foundation is RTL design in SystemVerilog, backed by golden models, constrained-random regressions, formal proofs and fault injection. At Tivor, I bring that same rigor to customer deployments of automotive test and embedded systems.

**2** [published patent applications](https://github.com/PranayViswaraj/Patents-Published) &nbsp;·&nbsp; **10+** hackathon wins &nbsp;·&nbsp; **National finalist**, Smart India Hackathon 2025

## Featured projects

<table>
<tr>
<td width="50%" valign="top">

**[Manuf AI](https://github.com/PranayViswaraj/SDEW-manuf-AI)**

Takes a turned-part drawing to a checked FANUC 0i-TF program and a machined part. Fixed rules generate the G-code, never the AI.

795 automated tests · 9 enforced safety rules · [live demo](https://pranayviswaraj.github.io/SDEW-manuf-AI/)

[![Tests status](https://github.com/PranayViswaraj/SDEW-manuf-AI/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/PranayViswaraj/SDEW-manuf-AI/actions/workflows/tests.yml)

`TypeScript` `FANUC` `FOCAS`

</td>
<td width="50%" valign="top">

**[SIMT GPU Core](https://github.com/PranayViswaraj/simt-gpu-core)**

Synthesizable 16-lane compute unit with up to 8 wavefronts, LRR/GTO scheduling and FP32 pipelines.

200/200 random seeds · bit-exact golden model

[![Regression status](https://github.com/PranayViswaraj/simt-gpu-core/actions/workflows/regress.yml/badge.svg?branch=main)](https://github.com/PranayViswaraj/simt-gpu-core/actions/workflows/regress.yml)

`SystemVerilog` `Python`

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[D2D-Link](https://github.com/PranayViswaraj/D2D-Link)**

UCIe-inspired die-to-die controller carrying AXI4 over a narrow, lossy link, with Go-Back-N retry and credit flow control.

44/44 tests · 100% coverage · formal proofs

[![CI status](https://github.com/PranayViswaraj/D2D-Link/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/PranayViswaraj/D2D-Link/actions/workflows/ci.yml)

`SystemVerilog` `pyuvm` `SymbiYosys` `SKY130`

</td>
<td width="50%" valign="top">

**[Restock AI](https://github.com/PranayViswaraj/restock)**

AI purchasing agent for small businesses. The AI proposes each order, and fixed code checks it before any money moves.

52 automated tests · 7 spending checks · PayPal sandbox

[![Tests status](https://github.com/PranayViswaraj/restock/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/PranayViswaraj/restock/actions/workflows/ci.yml)

`JavaScript` `React` `Node.js` `LLM agents`

</td>
</tr>
</table>

**More work**

- **[AgroSmart (AgriOS)](https://github.com/PranayViswaraj/AgriOS-Sample)**: crop-health prototype with in-browser leaf diagnosis, a GIS case map and pest advice in English and Tamil.
- **[PROTECT-R](https://github.com/PranayViswaraj/ProtectR-Intelligent-Safety-and-Emergency-Response-System)**: hand-built ESP32-S3 safety wearable prototype, designed to send alerts over LoRa or SMS without internet.
- **[ARINC 429 Controller](https://github.com/PranayViswaraj/ARINC429)**: avionics bus RTL with a 270+ test fault-injection campaign.
- **[Adaptive Cache](https://github.com/PranayViswaraj/Mini-Project---Cache-Memory-Management)**: configurable 1-16 KB cache with a runtime replacement-policy selector.

## Experience

<table>
<tr>
<td width="34%" valign="top">

**Forward Deployed Engineer**<br>
Tivor<br>
<sub>Sep 2026 to present</sub>

</td>
<td width="66%" valign="top">

- Built and deployed **Manuf AI** in a working tool room, across a CNC lathe, a VMC and a wire EDM.
- Designed the hardware abstraction layer for an automotive end-of-line test platform: CAN/CAN FD, LIN, SCPI, DAQ and GigE Vision.

</td>
</tr>
<tr>
<td width="34%" valign="top">

**Embedded & Software Engineer Intern**<br>
Rela Hospitals<br>
<sub>Feb to Apr 2026</sub>

</td>
<td width="66%" valign="top">

- Predicted all 8 ABO/Rh blood groups from a fingerprint with **94% accuracy in under 5 seconds**, using ESP32 capture and a CNN ensemble.
- Patent application published.

</td>
</tr>
<tr>
<td width="34%" valign="top">

**Industrial IoT Project Intern**<br>
Ashok Leyland<br>
<sub>Nov 2025 to Apr 2026</sub>

</td>
<td width="66%" valign="top">

- Monitored battery health and GPS across **30+ forklifts** over ESP32 and MQTT.
- Cut unplanned downtime by **40%** and manual inspection by **60%**; extended battery life by **20%**.

</td>
</tr>
<tr>
<td width="34%" valign="top">

**RAG & Application Development Intern**<br>
Playful Python<br>
<sub>Dec 2024 to Jan 2025</sub>

</td>
<td width="66%" valign="top">

- Built a production RAG assistant over **1,000+ documents**.
- Raised retrieval precision by **35%** with chunk-aware indexing and query rewriting.

</td>
</tr>
</table>

## Toolbox

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/toolbox-dark-mobile.svg">
  <source media="(max-width: 600px)" srcset="assets/toolbox-light-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/toolbox-dark.svg">
  <img src="assets/toolbox-light.svg" width="100%" alt="Silicon: SystemVerilog, Verilog, UVM, cocotb, SymbiYosys, Yosys, Verilator, Cadence Genus, Quartus, SKY130; Embedded: C, C++, ESP32, Linux, KiCad, CAN / CAN FD, LIN, I²C / SPI / UART, MQTT, LoRa; Software: Python, TypeScript, React, Next.js, FastAPI, Flask, MongoDB, Firebase, Docker, Git; AI: TensorFlow, TinyML, CNN, LSTM, Transfer learning, Ensembles, LLMs, RAG, Embeddings, AI agents">
</picture>
</p>

## Certifications

<table>
<tr><th width="560" align="left">Certification</th><th width="330" align="left">Issued by</th><th width="210" align="left">Area</th></tr>
<tr><td><b>Agentic AI Foundations</b></td><td>Oracle University</td><td>AI</td></tr>
<tr><td><b>GenAI, LLMs, AI Agents, RAG and Prompt Engineering</b></td><td>Yuva AI, MeitY</td><td>AI</td></tr>
<tr><td><b>VLSI Digital Design: Chip Design and Verilog Programming</b></td><td>Infosys Springboard</td><td>Silicon</td></tr>
<tr><td><b>Application-Driven Electronics &amp; Embedded Technology with IoT</b></td><td>IITM Pravartak</td><td>Embedded</td></tr>
</table>
