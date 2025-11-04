## Airsoft Gun BB Ballistics Calculator (by sikino)

A tool to numerically compute the trajectory of airsoft BBs. It provides a simple Tkinter GUI to input parameters and saves figures and text results. The numerical core can also be called as a Python function.

Reference document: [Airsoft ballistics notes](https://slpr.sakura.ne.jp/sikinote/docs/airsoft/)

[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/tinoue/airsoft_ballistics)

## Features
- **GUI**: Simple Tkinter GUI (`airsoft_ballistics.py`).
- **Ballistics**: Numerical integration of equations of motion with drag and spin decay.
- **Multiple modes**: `exact`, `approx`, `approx_w_solved`, `no_rotation_decay`.
- **Figures**: Always saves `x_z.png`; optionally saves additional figures.
- **Text output**: Saves `out_{analysis_type}.txt` with time-series data.

## Requirements
- Python 3.10+ (recommended)
- Packages: `numpy`, `scipy`, `matplotlib`

Install example:
```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -U pip
pip install numpy scipy matplotlib
```

## Usage
### 1) Run the GUI
```bash
python airsoft_ballistics.py
```
- Fill in parameters, choose an output folder, and click “Calculate”.
- Progress appears under `Status`. Results are saved into the selected folder.

Key parameters (GUI label → internal name)
- General: Gravity (m/s^2) → `gravity_m_per_s2`
- Fluid: Fluid type → `fluid_type` (currently `air` only)
- Fluid: Temperature (°C) → `temprature_celsius`
- Fluid: Pressure (Pa) → `pressure_pa`
- Fluid: Humidity (%) → `relative_humidity_percent`
- Fluid: Flow velocity (m/s) → `flow_velocity_m_per_s` (comma-separated 3 values)
- BB: Mass (g) → `mass_g` (converted to kg internally)
- BB: Diameter (m) → `diameter_m` (converted to radius internally)
- Initial: Time (s) → `initial_time_s`
- Initial: Position (x,y,z) (m) → `initial_position_m`
- Initial: Velocity (x,y,z) (m/s) → `initial_velocity_m_per_s`
- Initial: Rotation (x,y,z) (rot/s) → `initial_rotation_rot_per_s` (converted to rad/s)
- Numerics: Solving EOM → `analysis_type`
- Numerics: Output time step → `output_time_step_s`
- Numerics: Num. of time step limit → `num_of_output`
- Output: Output all figures → `is_output_all_figure`

Default example (excerpt)
- BB mass 0.25 g, diameter 5.95 mm, initial z=1.0 m, muzzle ≈ 85 m/s, spin −300 rot/s (y-axis)

### 2) Call from Python (API)
Numerical core function: `compute_ballistics` in `main_ballistics.py`.

```python
import numpy as np
from main_ballistics import compute_ballistics

t, y = compute_ballistics(
    gravity_m_per_s2=9.8,
    fluid_type="air",
    temprature_celsius=25.0,
    pressure_pa=101325.0,
    relative_humidity_percent=60.0,
    flow_velocity_m_per_s=np.array([0.0, 0.0, 0.0]),
    mass_kg=0.25e-3,
    radius_m=0.00595 * 0.5,
    initial_time_s=0.0,
    initial_position_m=np.array([0.0, 0.0, 1.0]),
    initial_velocity_m_per_s=np.array([84.85281374, 0.0, 0.0]),
    initial_rotation_rad_per_s=np.array([0.0, -300 * 2.0 * np.pi, 0.0]),
    analysis_type="approx",  # exact / approx / approx_w_solved / no_rotation_decay
    output_time_step_s=0.025,
    num_of_output=401,
    output_folder_path=".",
    is_output_all_figure=False,
)
```

Returns:
- `t`: time sequence (numpy array)
- `y`: state array (shape: 9×N) with rows `[x, y, z, vx, vy, vz, wx, wy, wz]`

Side effects of `compute_ballistics`:
- Text: `out_{analysis_type}.txt`
- Figures: `x_z.png` always; more figures if `is_output_all_figure=True`

## Outputs
Saved to the output folder (default: current directory):
- Text: `out_{analysis_type}.txt`
  - Columns: `time, x, y, z, vx, vy, vz, wx, wy, wz`
- Figure (always): `x_z.png` (horizontal range x vs height z)
- Figures (if `is_output_all_figure=True`):
  - `y_z.png`, `x_y.png`
  - `x_vx.png`, `x_vy.png`, `x_vz.png`, `x_v.png`
  - `x_wx.png`, `x_wy.png`, `x_wz.png`, `x_w.png`
  - `x_t.png`

## Analysis modes
- `exact`: 9-state system with spin decay modeled explicitly
- `approx`: 9-state system with approximate spin decay
- `approx_w_solved`: 6→9 states with analytical spin-decay wrapper
- `no_rotation_decay`: 9-state system without spin decay

See the reference document for equations and details.

## Build a single binary with PyInstaller
Build the GUI (`airsoft_ballistics.py`) as a single executable.

macOS / Linux:
```bash
pyinstaller --onefile --noconsole --icon=app.ico --add-data "app.ico:." airsoft_ballistics.py
```

Windows:
```bash
pyinstaller --onefile --noconsole --icon=app.ico --add-data "app.ico;." airsoft_ballistics.py
```

See also `command_pyinstaller.txt` in this repository.

## License
MIT License. See `LICENSE`.

## Credits
Original author: sikino

## Version
GUI program version: 1.0.2 (see `airsoft_ballistics.py`)