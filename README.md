# 🌊 SIH1694: Real-Time Ganga River Water Quality Forecasting Decision Support System (DSS)

### **Ministry of Jal Shakti (National Mission for Clean Ganga - NMCG)**
**Category:** Software | **Theme:** Smart Automation | **Problem Statement:** SIH1694

---

## 📌 Executive Summary

Under the **Namami Gange** programme, ensuring safe water quality along the 2,525 km Ganga river basin is vital for public health, biodiversity (Gangetic Dolphin sanctuaries), and millions of pilgrims at sacred ghats (Haridwar, Sangam Prayagraj, Varanasi).

Traditional river water monitoring is purely **reactive** (offline lab testing or isolated threshold alerts). This prototype provides a **proactive, near-real-time Physics-Guided AI Decision Support System (DSS)** that unifies public hydrometeorological, satellite, and telemetry data into a predictive platform.

---

## 🔬 Innovative Data Science & Ecosystem Algorithms

Unlike standard black-box machine learning models that violate mass conservation and river physics, our platform integrates:

### 1. **PINN-SP (Physics-Informed Streeter-Phelps Dynamic Core)**
* **Temperature-Dependent Saturation ($DO_{sat}$)**: Elmore & Hayes polynomial formulation with atmospheric elevation lapse:
  $$DO_{sat}(T) = 14.652 - 0.41022 T + 0.007991 T^2 - 0.000077774 T^3$$
* **Kinetic Deoxygenation ($k_1$)**: Arrhenius temperature correction:
  $$k_1(T) = k_{1, 20} \cdot 1.047^{(T - 20)}$$
* **Dynamic Hydraulic Reaeration ($k_2$)**: O'Connor-Dobbins equation coupled with Leopold-Maddock hydraulic geometry ($v = a Q^b, H = c Q^d$):
  $$k_2(T, v, H) = 3.93 \cdot \frac{v^{0.5}}{H^{1.5}} \cdot 1.024^{(T - 20)}$$
* **Critical DO Sag Trough ($x_c, t_c, DO_{min}$)**: Computes the exact river chainage location where oxygen drops to its lowest level downstream of industrial clusters.

### 2. **Hydro-DAG Spatio-Temporal Network Routing**
* Models the Ganga basin as a Directed Acyclic Graph (DAG) with dynamic hydraulic transit times ($\tau = \Delta x / v$).
* Tracks when an upstream flood pulse or toxic discharge in Uttarakhand (Rishikesh/Haridwar) will arrive at Kanpur (~112h), Prayagraj (~170h), Varanasi (~202h), and Howrah.
* Calculates mass-balance mixing at major tributary junctions (Yamuna, Ramganga, Ghaghara, Gandak, Kosi).

### 3. **Hybrid Physics-Guided Residual Forecaster (Multi-Horizon: +6h to +72h)**
* Combines the deterministic Streeter-Phelps baseline with a residual machine learning component predicting storm-drain runoff wash-offs and diurnal photo-respiration.
* Generates **Quantile Uncertainty Bounds ($P10, P50, P90$)**:
  * **P10**: Worst-case hypoxia scenario (critical for early warnings).
  * **P50**: Expected forecast.
  * **P90**: Favorable reaeration scenario.

### 4. **River Biotic Assimilative Capacity (RBAC)**
* Calculates the maximum daily organic waste (BOD in metric tons/day) a river stretch can absorb before Dissolved Oxygen breaches the statutory **CPCB Class 'B' Outdoor Bathing Standard ($DO \ge 5.0\text{ mg/L}$)**:
  $$W_{max} = Q \cdot L_{0, max} \cdot 0.0864$$
* Compares current actual BOD load vs. allowable capacity to identify depleted reaches.

### 5. **Pollution Source Inversion & Drain Anomaly Detection**
* Computes mass-balance residuals between adjacent upstream and downstream nodes.
* Detects unmonitored industrial discharges or night-time STP bypasses entering the river (e.g. Sisamau, Jajmau, Assi).

### 6. **NMCG Digital Twin & Policy Sandbox**
* Interactive decision sandbox allowing NMCG officers to test "What-If" scenarios:
  * **Barrage E-Flow Releases** (+50 to +250 cumecs from Tehri/Narora).
  * **STP Efficiency Upgrades / Nallah Interception** (0% to 80% BOD cut).
  * **Extreme Monsoon Cloudburst Runoff**.
* Outputs averted hypoxic river kilometers and station-by-station compliance improvements.

---

## 📡 Synthesized Public Data Feeds

1. **CPCB NWMP & RTWQMS**: DO, BOD, COD, pH, Turbidity, Electrical Conductivity, Water Temperature, Fecal Coliform.
2. **IMD Mausam (mausam.imd.gov.in)**: Rainfall ($mm$), air temperature, relative humidity.
3. **India-WRIS / CWC (indiawris.gov.in)**: River discharge ($m^3/s$), stream velocity, water level stage.
4. **ISRO Bhuvan (bhuvan.nrsc.gov.in) & Sentinel-2**:
   * **NDTI** (Normalized Difference Turbidity Index)
   * **NDWI** (Normalized Difference Water Index)
   * **Chlorophyll-a / FAI** (Algal bloom proxy)

---

## 🚀 Quick Start Guide

### 1. Prerequisites
- Python 3.8+ (No external pip installations required; built using Python's standard library with zero friction).

### 2. Run the Decision Support System
```bash
python run_server.py
```
Or specify a custom port:
```bash
python server/app.py 8088
```

Open your browser at: **`http://127.0.0.1:8088/`**

### 3. Run Automated Tests
```bash
python -m unittest discover tests
```
*All 19 physics, forecasting, hydro-routing, and API tests pass in ~1.1s.*

---

## 📂 Project Architecture

```
ganga-water-quality-dss/
├── config.py                     # CPCB Class B standards, hydraulic coefficients, thresholds
├── run_server.py                 # Startup script & browser launcher
├── README.md                     # Documentation
├── data/
│   ├── station_registry.py       # 10 benchmark CPCB stations, coordinates, chainage, drains
│   └── data_synthesizer.py       # Multi-source CPCB, IMD, WRIS, Bhuvan telemetry engine & WQI
├── models/
│   ├── physics_engine.py         # Streeter-Phelps 1D advection-reaction, saturation, k1/k2 kinetics
│   ├── hydro_dag.py              # Spatio-temporal network routing & transit time calculator
│   ├── hybrid_forecaster.py      # Physics-guided multi-horizon residual ML forecaster (P10/P50/P90)
│   ├── assimilative_capacity.py  # River Biotic Assimilative Capacity (RBAC) & buffer metrics
│   ├── source_inversion.py       # Drain anomaly detection & illicit discharge localization
│   └── digital_twin.py           # NMCG "What-If" policy intervention simulator
├── server/
│   └── app.py                   # High-performance HTTP REST API & static server
├── frontend/
│   └── index.html                # Executive GIS dashboard (Leaflet, Chart.js, Tailwind)
└── tests/
    ├── test_physics.py           # Streeter-Phelps & saturation tests
    ├── test_forecast.py          # Quantile bounds & Hydro-DAG tests
    └── test_api.py               # REST API integration tests
```

---

## 🏛️ Government Compliance & Benchmarks
- **Target Standard**: Central Pollution Control Board (CPCB) Criteria for Class 'B' Waters (Outdoor Bathing):
  - **Dissolved Oxygen (DO)**: $\ge 5.0\text{ mg/L}$
  - **Biochemical Oxygen Demand (BOD)**: $\le 3.0\text{ mg/L}$
  - **pH**: $6.5\text{ to }8.5$
  - **Fecal Coliform**: $\le 500\text{ MPN/100 mL}$ (Desirable), $\le 2500\text{ MPN/100 mL}$ (Max permissible)
