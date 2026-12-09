# SmartAttend

Flask-based attendance management system.

## Run locally
```bash
pip install -r requirements.txt
python app.py
```

For deployment, set a strong `SECRET_KEY` environment variable.

The SQLite database is intentionally not included in this source ZIP because it may contain private student and teacher information. A fresh database will be created by the application; existing records must be backed up and migrated separately using secure storage.
