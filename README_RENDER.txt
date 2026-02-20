Render deploy:
Build Command: pip install -r requirements.txt
Start Command: gunicorn app:app

Optional (to persist DB): set env DB_PATH=/var/data/app.db and attach Disk at /var/data
