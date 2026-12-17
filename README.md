# Smart Attendance System

A Flask application for registering students, recording attendance and exporting reports. It uses SQLAlchemy for storage and provides both camera-assisted and manual check-in.

## Illustrated walkthrough

[![Record a manual check-in and export a report](docs/walkthrough.gif)](https://raw.githubusercontent.com/adithybommanahalli-ui/smart_attendence_system/main/docs/walkthrough.mp4)

[Download the 12-second video with sound (MP4)](https://raw.githubusercontent.com/adithybommanahalli-ui/smart_attendence_system/main/docs/walkthrough.mp4)

## Run a local demo

Use Python 3 in an isolated test environment. From the repository root, enter the application directory and create a virtual environment.

```sh
cd "SMART ATTENDANCE SYSTEM"
python -m venv .venv
```

Activate it with `.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` in Bash on macOS or Linux. Then run the following in the same directory.

```sh
python -m pip install -r requirements.txt
python -m flask --app app run --host 127.0.0.1 --port 5000
```

Open [the dashboard](http://127.0.0.1:5000/). Use fictional records and keep the demo local. Exclude personal images, face descriptors and attendance records from commits.

## Walk through the app

1. Register a test student at `/register` and check the entry at `/students`.
2. Open `/attendance` to try manual check-in or grant camera access for the camera workflow.
3. Review the recorded attendance at `/reports` and download the filtered results as an Excel-compatible CSV.

The [Flask routes](SMART%20ATTENDANCE%20SYSTEM/app.py) handle registration, attendance and reporting. The [database models](SMART%20ATTENDANCE%20SYSTEM/database.py) describe student and attendance records.

## Author

Aditya Basavaraj
