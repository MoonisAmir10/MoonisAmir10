# Hi there, I'm Moonis Amir Zaman 👋

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/moonis-amir-zaman-841112253/)
[![ORCID](https://img.shields.io/badge/ORCID-A6CE39?style=flat&logo=orcid&logoColor=white)](https://orcid.org/0009-0007-2172-2765)
[![IEEE TCAS-II Paper](https://img.shields.io/badge/IEEE%20TCAS--II-Published%20Author-blue)](https://doi.org/10.1109/TCSII.2025.3633181)
[![Email](https://img.shields.io/badge/Email-moonisamir10%40gmail.com-red)](mailto:moonisamir10@gmail.com)

🎓 **M.Sc. Student in Microelectronics & Chip Design** at **Technical University of Munich (TUM)**  
💼 **Working Student** at **Infineon Technologies AG** (Munich) — RISC-V Decoder & Logic Synthesis (Cadence Genus / MetaRTL)  
🏆 **Rector's Gold Medalist** for Best B.Sc. Engineering Thesis (NUST)  
📍 **Munich, Germany**

---

### 🔬 Technical Competencies

* **Digital Design & RTL**: SystemVerilog, Verilog, VHDL, MetaRTL, RISC-V (RV32I/IMC), Pipeline Architecture, Cache Design.
* **Verification (DV)**: UVM 1.2 (RAL, Scoreboards, Callbacks, Virtual Sequences), SystemVerilog Assertions (SVA), Mixed-Signal Behavioral Modeling (`SV-RNM`), DRAM/DDR Timing Verification, Constrained-Random & CDV Closure, C++17 DPI-C Reference Modeling, QuestaSim, VCS, Xcelium, Verilator, SymbiYosys Formal, cocotb, 3GPP 5G NR PHY (TS 38.211/38.212), Python/MCP Triage Automation.
* **Design for Test (DFT) & ATPG**: IEEE 1149.1 JTAG TAP, IEEE 1500 Core Wrapper, March-C/Checkerboard MBIST, Glitch-Free OCC & At-Speed LOC, Multi-Chain Scan Stitching, `2:8`/`8:2` LFSR+XOR Compression & X-Masked MISR, Stuck-At ATPG (`Atalanta`, `AUCOHL Fault`), ATE Fail Diagnosis.
* **EDA Tools & ASIC Flow**: Cadence Genus, Synopsys Fusion Compiler, PrimeTime (STA), Conformal LEC, SpyGlass (Lint/CDC), Yosys, OpenSTA, `IHP SG13G2` 130nm PDK.
* **FPGA Prototyping**: AMD/Xilinx Vivado (Artix-7, Virtex-7, Zynq UltraScale+), Intel Quartus (DE10).
* **Scripting & Automation**: Python, Tcl, Bash/Linux, Make, C/C++, Git.

---

### 🚀 Featured Hardware Projects

| Project | Highlights | Tools / Technologies |
|:---|:---|:---|
| **[Multi-Bank DRAM Controller & Mixed-Signal (`SV-RNM`) DV](https://github.com/MoonisAmir10/dram-rnm-dv)** | 4-bank DDR4/LPDDR4-class controller (`AXI4-Lite` 13 CSRs, `FR-FCFS` Open/Closed-Page `2.714x` speedup, Hamming `(72,64)` SEC-DED, starvation-free `REF`) co-verified with physics-based `SV-RNM` 1T1C charge-sharing, `tRAS` restore, $95^\circ\text{C}$ retention, `tFAW` droop & DLL models (`0 uV` NumPy/RK4 error): unbounded `SymbiYosys` formal proofs, **`100%` (`37/37`)** func / `99.18%` WSL RTL line / **`100%` (`10/10`)** Bind SVA / `98.16%` Stmt & `98.00%` Branch `QuestaSim 2024.1` `UVM 1.2` + `RAL` closure, **`10/10` (`100%`)** RTL+RNM mutations killed, `IHP SG13G2` 130nm `8,211` cells (`0` setup/hold violations across 3 `OpenSTA` corners @ `26.0 ns`, `slow`+`fast` `Icarus -gspecify` SDF GLS), & stdio MCP triage (`pytest 8/8`). | SystemVerilog, SV-RNM, UVM 1.2, SVA, SymbiYosys, QuestaSim, Verilator, cocotb, Yosys, OpenSTA, `IHP SG13G2`, Python/MCP |
| **[5G NR PDSCH Baseband PHY — UVM 1.2, DPI-C & Formal DV](https://github.com/MoonisAmir10/5g-nr-phy-uvm-dv)** | End-to-end 3GPP TS 38.211/38.212 5G NR Downlink PDSCH TX (`CRC24A/16`, Gold $N_c=1600$, `256-QAM`, Type-1 DM-RS, `64/128/256` Radix-$2^2$ SDF IFFT+CP): 100% bit-exact C++17/`numpy` (`0.0225%` max 256-QAM EVM), multi-agent UVM 1.2 + RAL + Bind SVA + SymbiYosys formal (`95.09%` signed-off RTL / `100%` `82/82` functional coverage across 7 merged seeds, `10/10` RTL mutations caught), stdio MCP/AI triage server (`pytest 7/7`), & PPA snapshot (`53,286 GE` IHP 130nm; `5,419` LUT / `49` DSP48 `xc7`). | SystemVerilog, UVM 1.2, C++17 DPI-C, SVA, SymbiYosys, QuestaSim, Verilator, Python/MCP |
| **[RISC-V SoC DFT, Verification & ASIC Signoff](https://github.com/MoonisAmir10/Classical-5-stage-pipelined-RISCV-Processor-In-Verilog/tree/main/DFT-ASIC-Verification)** | End-to-end open-source DFT, DV, ATPG & 9-corner OpenSTA/SDF signoff on RV32I + 2-way cache (`IHP SG13G2` 130nm: `169.49 MHz` typ / `110.50 MHz` slow, `0.2982 mm²` stdcell = `41,086 GE`, `19.28 mW` @ `100 MHz`). JTAG, IEEE 1500, March-C MBIST, OCC, 8-ch scan (`99.983%` SA FC, `8.70x` Hybrid compression), SVA/cocotb DV & ATE debug. | SystemVerilog, SVA, Verilator, cocotb, Yosys, `IHP SG13G2`, Fault/Atalanta, OpenSTA |
| **[UVM Register File Verification](https://github.com/MoonisAmir10/uvm-register-file-verification)** | Enterprise UVM 1.2 testbench with Register Abstraction Layer (RAL), front-door/back-door verification, 100% statement coverage. | SystemVerilog, UVM 1.2, QuestaSim |
| **[Classical 5-Stage RISC-V Processor](https://github.com/MoonisAmir10/Classical-5-stage-pipelined-RISCV-Processor-In-Verilog)** | 32-bit single-core RV32I pipelined CPU with hazard detection, data forwarding, and 2-way set-associative cache (`168.07 MHz`, `534` LUTs, `625` FFs), extended with full ASIC DFT flow. | Verilog, Artix-7 FPGA, Vivado, `IHP SG13G2` |
| **Hardware-Efficient NTT Accelerator** *(IEEE TCAS-II)* | Novel Twiddle Factor Generator and DSP-efficient multipliers for FHE acceleration. $2.7\times$ ATP improvement. | Verilog, Xilinx Vivado, TCAS-II |
| **Secure Sensor-to-MCU AEAD Accelerator** | ASCON-128 cryptographic engine with 3840-bit SRAM PUF hardware root of trust and fuzzy extractor. | GF 22nm, Fusion Compiler |

---

### 📄 Publications
* **Moonis Amir Zaman**, M. B. Khan, W. Ahmad, A. Khalid, and M. O’Neill, *"A Lightweight and Hardware-Efficient NTT FPGA Accelerator for FHE Applications,"* **IEEE Transactions on Circuits and Systems II: Express Briefs (TCAS-II)**, 2025. [DOI: 10.1109/TCSII.2025.3633181](https://doi.org/10.1109/TCSII.2025.3633181).
