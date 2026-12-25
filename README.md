# NovaStar LED Controller, Video Splicer & Receiving Card Engineering Reference (2027)

Open-source field engineering quick-reference for **AV systems integrators, live touring video engineers, church technical directors, and LED display repair technicians**. Covers Gigabit Ethernet port pixel-loading math, discontinued NovaStar receiving card (`MRV` / `Armor Series`) replacement compatibility, `H-Series` video wall splicer slot architecture, and `5V / 4.5V / 4.2V / 3.8V` DC power supply sizing.

---

## 1. Gigabit Ethernet Port Pixel Capacity Formula (8-Bit vs. 10-Bit / 12-Bit)

Every standard NovaStar RJ45 Gigabit Ethernet output port follows strict bandwidth frame-rate math:

$$\text{Max Pixels per Port} \approx \frac{1\text{ Gbps} \times \text{Protocol Efficiency}}{\text{Frame Rate (Hz)} \times \text{Color Depth Factor}}$$

| Color Bit Depth & Frame Rate | Max Pixels per RJ45 Port | Typical Controller Generation | Max Rectangular Example |
| :--- | :---: | :--- | :--- |
| **8-Bit @ 60Hz** | **650,000 px** | VX400, VX600, VX1000, MCTRL4K, H-Series | `1024 × 634` or `960 × 670` |
| **10-Bit @ 60Hz (HDR10 / HLG)** | **325,000 px** *(VX1000/MCTRL4K)* / **480,000 px** *(COEX)* | VX1000, MCTRL4K, MX40 Pro (COEX VMP) | Halves standard 8-bit port load on LCT controllers |
| **12-Bit @ 60Hz** | **325,000 px** | MCTRL4K, MX40 Pro, H2/H5/H9/H15 | Broadcast & XR virtual production volumes |
| **8-Bit @ 120Hz (3D / High-Frame)** | **325,000 px** | MCTRL4K, MX40 Pro, H-Series | Active 3D shutter & high-frame simulcast |

### All-in-One Controller Selection Matrix (`VX400` vs. `VX600` vs. `VX1000` vs. `VX16s`)

| Model | RJ45 Output Ports | Total Pixel Capacity (8-Bit@60Hz) | Max Width / Height | 10G Fiber OPT Ports | Best Field Deployment |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **NovaStar VX400** | 4 Ports | **2.60 Million px** | 10,240 × 8,192 px | 2 × OPT (Copy/Backup) | Small retail, church side screens (`<= 1080p`) |
| **NovaStar VX600** | 6 Ports | **3.90 Million px** | 10,240 × 8,192 px | 2 × OPT | Mid-size stage rental & sanctuary main walls |
| **NovaStar VX1000** | 10 Ports | **6.50 Million px** | 10,240 × 8,192 px | 2 × OPT | True **4K UHD (`3840×2160` = 8.29M requires 14–16 ports; VX1000 covers custom 3.5K–4K wide banners)** |
| **NovaStar VX16s / MCTRL4K** | 16 Ports | **8.80 – 10.40 Million px** | 16,384 × 8,192 px | 4 × OPT | Native **4K UHD (`3840×2160` = 8,294,400 px)** |

- **Interactive Port & Backup Cabling Calculator:** [NovaStar VX400 vs. VX600 vs. VX1000 & Pro Price & Port Matrix](https://ledonlinesale.com/novastar-vx400-vs-vx600-vs-vx1000-pro-comparison/)
- **Modular Multi-Screen Splicers (`H2 / H5 / H9 / H15 / H20`):** [NovaStar H-Series Splicer Slot & Card Configuration Guide](https://ledonlinesale.com/novastar-h2-h5-h9-h15-h20-splicer-configuration-guide/)

---

## 2. Discontinued NovaStar Receiving Card Drop-In Replacement Matrix

> **Field Rule:** Never mix different NovaLCT firmware major branches on the same Ethernet string without matching `.rcfgx` timing parameters (`DCLK`, `GCLK`, driver IC register table, and scan decoding).

| Legacy / Discontinued Card | Connector Interface | Verified Active Drop-In Replacement | HUB Groups & Max Load (PWM IC) | Field Replacement Notes |
| :--- | :--- | :--- | :--- | :--- |
| **MRV300 / MRV330 / MRV328** | 8 × Standard HUB75E | **NovaStar MRV208-1** or **MRV412** | 8 / 12 × HUB75E (`256×256` – `512×512` px) | Re-load cabinet `.rcfgx` in NovaLCT (`>= V5.4.x`) |
| **MRV336 / MRV316** | 16 × Standard HUB75E | **NovaStar MRV416** | 16 × HUB75E (`512×384` px) | Direct 16-port HUB75E ribbon pin-for-pin match |
| **MRV366 / MRV560** | High-density HUB75E | **NovaStar MRV416** (check ribbon count) | 16 × HUB75E (`512×512` px PWM) | Verify cabinet HUB board vs. integrated flat-cable |
| **Armor A4s / A5s** | High-density board-to-board | **NovaStar A5s Plus** | Compact high-density (`512×384` px) | Supports 18-bit+, pixel-level chroma calibration |
| **Armor A7s / A8s** | High-density board-to-board | **NovaStar A8s-N** or **A10s Pro** | `512×384` / `512×512` px (HDR, Low Latency) | Check DDR connector pitch & HUB adapter pinout |

- **Full Receiving Card Pinout & Replacement Lookup:** [NovaStar Receiving Card Replacement Compatibility Chart](https://ledonlinesale.com/novastar-receiving-card-replacement-compatibility-chart/)
- **NovaLCT, SmartLCT, VMP & Official Firmware Downloads:** [LED Controller Software, Manuals & Firmware Center](https://ledonlinesale.com/downloads/)

---

## 3. LED Cabinet DC Power Supply Replacement (`5V` vs. `4.5V` vs. `4.2V` / `3.8V`)

Before swapping a failed Meanwell, G-Energy, or Chuanglian PSU inside an LED cabinet, measure the existing DC rail voltage under load and verify cathode topology:

1. **Standard Common-Anode SMD/GOB Cabinets:** `5.0V DC` (`40A = 200W` or `60A = 300W`).
2. **Energy-Saving Low-Voltage Common-Anode Cabinets:** `4.5V DC` or `4.2V DC` (`200W / 300W`) — installing a `5.0V` PSU on a `4.2V`-tuned cabinet increases thermal dissipation by ~19%.
3. **Dual-Rail Common-Cathode Outdoor / Fine-Pitch COB Cabinets:** Separate `2.8V` (Red LED rail) and `3.8V` (Green/Blue LED rail) — never bridge dual rails together.
4. **80% Continuous-Load Derating Rule:** Size PSU wattage so peak full-white module draw stays `<= 80%` of rated PSU capacity (`N_modules × I_module × V_dc <= 0.80 × P_psu`).

- **DC Voltage & Mounting Hole Compatibility Guide:** [LED Display Power Supply Replacement Guide (5V / 4.5V / 4.2V)](https://ledonlinesale.com/led-display-power-supply-replacement-5v-4-5v-4-2v-guide/)
- **Complete Genuine Spare Parts Index (1,280+ SKUs):** [All LED Display Parts, Controllers, Processors & Modules Catalog](https://ledonlinesale.com/all-led-parts-catalog/) | [LEDOnlineSale Official Store](https://ledonlinesale.com/)

---

## License

Released under the MIT License for the global commercial AV & live-event video engineering community.
