## Cara menjalankan (Linux / macOS)

1. Buat virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
export FLASK_APP=app.py
flask run
```

Akses `http://127.0.0.1:5000/` di browser.

## Cara menjalankan (Windows PowerShell)

```powershell
python -m venv venv
venv\Scripts\Activate.ps1
pip install -r requirements.txt
$env:FLASK_APP = "app.py"
flask run
```

---

