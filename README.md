# Spine Bone Health Prediction System

A Python desktop application for assessing sitting posture and potential spinal health risks using accelerometer readings, sitting duration, pressure, temperature and humidity. The system uses mathematical calculations and rule-based scoring to generate risk classifications and corrective recommendations.

## Features

- User information and sensor data entry
- CSV-based assessment input
- Simulated sensor data generation
- Forward/backward and sideways bending angle estimation
- Sitting duration calculation
- Weighted risk score (0–100)
- Low, Moderate, High and Very High risk classifications
- Posture illustrations and recommendations
- Local SQLite assessment storage

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.11 | Application and prediction logic |
| PyQt5 | Desktop graphical interface |
| SQLite3 | Local database |
| CSV | Assessment data import |
| Math and Datetime | Angle and duration calculations |
| Tabulate | Terminal database display |

## System Workflow

```mermaid
flowchart TD
    A[Manual entry or CSV upload] --> B[Sensor and session data]
    B --> C[Calculate sitting duration and tilt angles]
    C --> D[Rule-based risk assessment]
    D --> E[Risk score and recommendations]
    E --> F[Result dashboard]
    E --> G[SQLite database]
```

## Project Structure

```text
BONE_HEALTH_PREDICTION/
├── app.py                 # GUI launcher
├── main.py                # Prediction algorithm and simulation
├── page1.py               # Welcome page
├── page2.py               # Assessment form and CSV import
├── page3.py               # Results page
├── database.py            # SQLite operations
├── view_DB.py             # Terminal database viewer
├── styles.py              # Common GUI styling
├── requirements.txt       # Dependencies
├── bone_health.db         # Local assessment database
└── assets/
    ├── posture_low.png
    ├── posture_moderate.png
    ├── posture_high.png
    └── posture_very_high.png
```

## Installation and Execution

1. Extract or download the project and open its folder in a terminal.
2. Create a virtual environment (recommended):

   ```bash
   python -m venv .venv
   ```

3. Activate the environment on Windows:

   ```powershell
   .venv\Scripts\Activate.ps1
   ```

   On Linux or macOS:

   ```bash
   source .venv/bin/activate
   ```

4. Install dependencies:

   ```bash
   python -m pip install -r requirements.txt
   python -m pip install tabulate
   ```

5. Launch the application:

   ```bash
   python app.py
   ```

To run the standalone prediction demonstration:

```bash
python main.py
```

To view stored assessments:

```bash
python view_DB.py
```

## Input Parameters

| Parameter | Description |
|---|---|
| Name, age, phone, address | Personal information |
| Height and weight | User profile information |
| Room temperature | Ambient temperature |
| Room humidity | Relative humidity |
| Body/surface temperature | LM35-style temperature input |
| Pressure value | Sitting pressure input |
| Accelerometer X, Y, Z | Sensor orientation readings |
| Start and end time | Sitting session duration |

## Prediction Methodology

The application calculates forward and sideways tilt using `atan2`, combines the angles using their Euclidean magnitude, and calculates the sitting duration from the session timestamps. Predefined rules assign points to posture, duration, pressure, environmental conditions, temperature and combinations of risk factors. The resulting score is capped at 100 and mapped to a risk category.

| Overall bending angle | Posture points |
|---|---:|
| 0–10° | 0 |
| Above 10–20° | 10 |
| Above 20–30° | 22 |
| Above 30–45° | 34 |
| Above 45° | 45 |

The result page displays the calculated angles, sitting duration, risk classification and recommendations. These are rule-based estimates, not probabilities of disease.

## CSV Upload

Create a CSV file with the following header and example row. The values below are synthetic demonstration data.

```csv
name,age,phone,address,height_cm,weight_kg,room_temperature,room_humidity,body_temperature,pressure_value,accel_x,accel_y,accel_z,start_time,end_time
Demo User,22,0000000000,Demo Address,165,60,25,50,36.5,50,0,0,1,09:00,09:20
```

Supported time formats include `HH:MM`, `HH:MM:SS`, `YYYY-MM-DD HH:MM` and `YYYY-MM-DD HH:MM:SS`. The current GUI imports time-of-day values; it does not preserve full dates.

Choose the CSV file, load its values, review the form and select **Analyze & Save Assessment**. The current implementation imports the first data record only. A sample CSV is not included in the supplied archive.

## Database

The application uses `bone_health.db` and automatically creates the `assessments` table when required. Completed assessments are stored locally. Do not publish a database containing real personal or health-related information. The current implementation does not provide database encryption.

## Future Enhancements

- ESP32 or Arduino integration for live sensor readings
- MPU6050-based posture monitoring with sensor calibration
- Pressure and temperature sensor integration
- Continuous monitoring and posture alerts
- Improved input validation and batch CSV processing
- Historical trends and assessment reports
- Machine learning using appropriately labelled and validated datasets
- Privacy and security improvements

## Limitations and Disclaimer

This is an educational software prototype. Physical sensor integration and a trained machine learning model are not currently implemented. The algorithm estimates sensor tilt, not actual spinal curvature, bone density or bone strength. Its scoring thresholds have not been clinically validated. It must not be used to diagnose, predict or treat medical conditions.

## License

No license was supplied with the original project. Obtain the author's permission before redistribution or reuse.
