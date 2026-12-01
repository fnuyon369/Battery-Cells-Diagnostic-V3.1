# Battery-Cells-Diagnostic-V3.1
![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?logo=windows&logoColor=white)
![GUI](https://img.shields.io/badge/GUI-Tkinter%20%2B%20Matplotlib-00A8C6)

Battery Cells Diagnostic is a windows desktop tool for engineers who run EV Battery ageing (cycle-life) or charging-discharging test to analyze or diagnostic every single cell performance.s. It reads native `.CDS` files from the tester, automatically finds the **UVP** (lowest cell voltage) and **OVP** (highest cell voltage) points of every cycle, and shows the state of all **23 cells** together with **charge/discharge capacity** and **temperature range**, all in a single dashboard.

---

## Key Features

| Feature | Description |
|---|---|
| **Native `.CDS` support** | Opens the tester's SQLite-based `.CDS` files directly, with no manual conversion. Text-based exports (CSV/TSV/semicolon) are supported as a fallback. |
| **Automatic UVP / OVP detection** | Finds the under-voltage and over-voltage points of each cycle, either by **SOC** or by **cell voltage thresholds**, with configurable tolerance and event merging. |
| **Weak-cell identification** | Lowest/highest cell, voltage **spread (mV)**, and per-cell OVP − UVP delta, with colour highlighting. |
| **Capacity & temperature summary** | Capacity Charge, Capacity Discharge, and Min–Max temperature for charge and discharge, calculated per cycle. |
| **Interactive dashboard** | Cycle navigation (◄ ►), average over all cycles, grouped bar chart, optional two-panel zoom view, and a per-cell table. |
| **Export & integration** | One-click CSV export of all cycles, and JSON `POST` to any HTTP API with optional Bearer token. |
| **Portable & offline** | Runs as a single `.exe` (PyInstaller). No server or database required. Source files are opened **read-only**. |

---

## How It Works

### 1. Reading the data

A native `.CDS` file is a SQLite database. Cell voltages, SOC, current, timestamps, cycle counter, capacities and cell temperatures are stored as fixed-size binary records (344 bytes each). The record layout is read from the file's own `RecordSampDec_*` table, and the records are read from the `RecordData_<step>` tables.

Fields used: `VCELL_1…VCELL_23`, `SOC`, `STRING_CURRENT`, `STRING_VOLT`, `STRING_SYSTEM_TIME`, `CYCLE`, `STRING_CHARGE_CAPCITY`, `STRING_DISCHARGE_CAPCITY`, `CTemp_1…CTemp_3`.

### 2. Finding UVP and OVP

| Mode | UVP point | OVP point |
|---|---|---|
| **By SOC** | SOC ≤ tolerance | SOC ≥ 100 − tolerance |
| **By cell voltage** | lowest cell ≤ UVP threshold | highest cell ≥ OVP threshold |

If the file has no SOC column, the tool falls back to voltage mode automatically. Consecutive matching rows are merged into one event (configurable gap), and the reference point is selected as the **extreme** (lowest/highest cell), the **first**, or the **last** matching record.

### 3. Capacity and temperature

Tester capacity counters reset at every step, so the value on the UVP/OVP row itself is always 0 Ah (it sits at the start of a rest step). The tool therefore works on **blocks of consecutive steps**:

| Quantity | Definition |
|---|---|
| **Capacity Charge** | Sum of all charge steps in the charge block that precedes the OVP point |
| **Capacity Discharge** | Sum of all steps in the full discharge block that follows that charge block (falls back to the block before the UVP point when no charge precedes it) |
| **Temperature (Min–Max)** | Minimum and maximum of cell temperature sensors `CTemp_1…3` over the steps of the same block |

> Cycle labels in the file can change in the middle of a rest step, so grouping is done by step rather than by the `CYCLE` column alone.

---

## Requirements

- Windows (the UI is designed for Windows; the code itself is plain Python)
- Python **3.8 or newer**
- `numpy` and `matplotlib`
- Tkinter (included with the standard Python installer)

```bash
pip install numpy matplotlib
```

## Quick Start

```bash
python battery_cells_analyzer_ii.py
```

1. Click **BUKA FILE .CDS** (Open file) and select a `.CDS` file.
2. Choose the filter mode (SOC or cell voltage), set thresholds, and click **TERAPKAN** (Apply).
3. Use **◄ ►** to move between cycles, or select *Semua cycle (rata-rata)* for the average.
4. Review the cards, chart, table, and the capacity & temperature panel.
5. Click **EKSPOR CSV** to export, or **KIRIM KE API** to send the selected cycle to your API.

The default filter values are SOC tolerance 0.5 %, UVP ≤ 2.80 V, OVP ≥ 4.20 V and a merge gap of 5 rows. Adjust them to your cell chemistry.

---

## Output

### CSV export

One row per cell per cycle (UTF-8 with BOM, opens correctly in Excel):

```
Cycle, Cell, UVP_V, OVP_V, Delta_V,
Cap_Charge_Ah, Cap_Discharge_Ah,
Temp_Charge_Min_C, Temp_Charge_Max_C,
Temp_Discharge_Min_C, Temp_Discharge_Max_C
```

### API payload

`POST` with `Content-Type: application/json` (and `Authorization: Bearer <token>` when a token is entered; the token is never stored). The last used URL is remembered in `cds_viewer_config.json` next to the program.

```json
{
  "source_file": "example.cds",
  "generated_at": "2026-11-27T10:30:00",
  "selection": "Cycle 912",
  "cycle": 912,
  "unit": "V",
  "cells": [{ "cell": 1, "uvp": 2.665, "ovp": 3.654 }],
  "uvp_summary": { "min_cell": 21, "min_v": 2.484, "max_cell": 6, "max_v": 2.829, "spread_mv": 345.0, "mean_v": 2.68 },
  "ovp_summary": { "min_cell": 8, "min_v": 3.587, "max_cell": 1, "max_v": 3.654, "spread_mv": 67.0, "mean_v": 3.61 },
  "capacity_temperature": {
    "capacity_charge_ah": 21.807,
    "capacity_discharge_ah": 21.996,
    "capacity_discharge_partial": false,
    "temp_charge_c": [33, 39],
    "temp_discharge_c": [38, 41],
    "steps_charge": [9, 10],
    "steps_discharge": [12, 13]
  }
}
```

---

## Build a Standalone Executable

```bash
pip install pyinstaller
pyinstaller --onefile --windowed --name "BatteryCellsAnalyzerII" ^
  --icon icon.ico --add-data "icon.ico;." battery_cells_analyzer_ii.py
```

The resulting `.exe` runs on any Windows machine without Python installed.

## Project Structure

```
.
├── battery_cells_analyzer_ii.py   # application (core logic + GUI, single file)
├── icon.ico                       # application icon
├── docs/
│   └── screenshot.png             # screenshot used in this README
└── README.md
```

The file is organised in two layers: a GUI-independent **core** (file parsing, UVP/OVP detection, step segmentation, capacity and temperature calculation) and a **Tkinter/Matplotlib** interface on top of it.

---

## Known Limitations

- Developed and verified on sample ageing files with a 23-cell pack; files from other tester templates may need column mapping (a mapping dialog is provided for text exports).
- Files containing many cycles with repeated step IDs have not been verified yet.
- A cycle without an OVP point (the highest cell never reaches the OVP threshold) shows no charge capacity or charge temperature.
- The "partial discharge" flag is currently set whenever the discharge block is taken from before the UVP point, so it can appear on a complete discharge.
- Temperature values have the resolution of the tester's sensors (1 °C in the sample data).

## Roadmap

- [ ] Cycle-to-cycle trend charts (weakest cell, spread, capacity)
- [ ] UVP/OVP threshold lines and automatic warnings
- [ ] Automatic PDF report
- [ ] Batch processing of multiple files
- [ ] Integration with quality dashboards / databases

---

## Author

Developed by **Triono**.
