# Airsoft Gun BB Ballistics Calculator (by sikino)

エアソフトガン用 BB 弾の弾道を数値計算するツールです。GUI でパラメータを入力して図やテキストを出力できます。数値計算コアは Python から関数としても呼び出せます。

参考ドキュメント: https://slpr.sakura.ne.jp/sikinote/docs/airsoft/

[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/tinoue/airsoft_ballistics)

## 主な機能
- **GUI**: Tkinter ベースの簡易 GUI を同梱（`airsoft_ballistics.py`）。
- **弾道計算**: 空気抵抗・回転減衰を考慮した運動方程式を数値積分。
- **複数モード**: `exact` / `approx` / `approx_w_solved` / `no_rotation_decay` に対応。
- **図の自動出力**: 代表図（`x_z.png`）に加え、オプションで複数の図を自動保存。
- **テキスト出力**: 計算結果を `out_{analysis_type}.txt` に保存。

## 必要要件
- Python 3.10 以上（目安）
- 依存パッケージ: `numpy`, `scipy`, `matplotlib`

インストール例:
```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\\Scripts\\activate
pip install -U pip
pip install numpy scipy matplotlib
```

## 使い方
### 1) GUI で使う
```bash
python airsoft_ballistics.py
```
- 項目に値を入力し、出力先フォルダを選択して「Calculate」を押します。
- `Status` に進捗が表示され、計算完了後に画像とテキストが出力フォルダへ保存されます。

主要パラメータ（GUI 表示名 → 内部名）
- 一般: Gravity (m/s^2) → `gravity_m_per_s2`
- 流体: Fluid type → `fluid_type`（現在は `air` のみ）
- 流体: Temperature (°C) → `temprature_celsius`
- 流体: Pressure (Pa) → `pressure_pa`
- 流体: Humidity (%) → `relative_humidity_percent`
- 流体: Flow velocity (m/s) → `flow_velocity_m_per_s`（カンマ区切り 3 要素）
- BB: Mass (g) → `mass_g`（g 指定、内部で kg に変換）
- BB: Diameter (m) → `diameter_m`（直径指定、内部で半径に変換）
- 初期条件: Time (s) → `initial_time_s`
- 初期条件: Position (x,y,z) (m) → `initial_position_m`
- 初期条件: Velocity (x,y,z) (m/s) → `initial_velocity_m_per_s`
- 初期条件: Rotation (x,y,z) (rot/s) → `initial_rotation_rot_per_s`（回転/秒。内部で rad/s に変換）
- 数値: Solving EOM → `analysis_type`
- 数値: Output time step → `output_time_step_s`
- 数値: Num. of time step limit → `num_of_output`
- 出力: Output all figures → `is_output_all_figure`

既定値の例（抜粋）
- BB 質量 0.25 g、直径 5.95 mm、初期位置 z=1.0 m、初速 ≈ 85 m/s、回転 −300 rot/s（y 軸）

### 2) Python から呼び出す
数値計算コアは `main_ballistics.py` の `compute_ballistics` です。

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

戻り値:
- `t`: 時刻配列 (numpy array)
- `y`: 状態配列 (shape: 9×N)。行は `[x, y, z, vx, vy, vz, wx, wy, wz]` を表します。

`compute_ballistics` は同時に以下の出力も行います。
- テキスト: `out_{analysis_type}.txt`
- 画像: `x_z.png`（必須）、`is_output_all_figure=True` のとき追加で複数の図を保存

## 出力ファイル
出力フォルダ（既定はカレントディレクトリ）に以下が保存されます。
- テキスト: `out_{analysis_type}.txt`
  - 列: `time, x, y, z, vx, vy, vz, wx, wy, wz`
- 画像（常時）: `x_z.png`（水平到達距離 x と高さ z）
- 画像（`is_output_all_figure=True` のとき追加）:
  - `y_z.png`, `x_y.png`
  - `x_vx.png`, `x_vy.png`, `x_vz.png`, `x_v.png`
  - `x_wx.png`, `x_wy.png`, `x_wz.png`, `x_w.png`
  - `x_t.png`

## 解析モード
- `exact`: 回転減衰を厳密に考慮する 9 変数系
- `approx`: 回転減衰を近似的に扱う 9 変数系
- `approx_w_solved`: 回転減衰の解析解を組み合わせる 6→9 変数系
- `no_rotation_decay`: 回転減衰を考慮しない 9 変数系

詳細な数式・背景は上記ドキュメントを参照してください。

## PyInstaller による単一バイナリの作成
`airsoft_ballistics.py` の GUI を単一実行ファイルにビルドできます。

macOS / Linux:
```bash
pyinstaller --onefile --noconsole --icon=app.ico --add-data "app.ico:." airsoft_ballistics.py
```

Windows:
```bash
pyinstaller --onefile --noconsole --icon=app.ico --add-data "app.ico;." airsoft_ballistics.py
```

プロジェクトには参考用に `command_pyinstaller.txt` も含まれています。

## ライセンス
MIT License. 詳細は `LICENSE` を参照してください。

## 謝辞 / クレジット
Original author: sikino

## バージョン
GUI 表示上のプログラムバージョン: 1.0.2（`airsoft_ballistics.py` 参照）

