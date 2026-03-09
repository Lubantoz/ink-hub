# Ink-Hub

A Django-based web application.

## Setup

1. Ensure you have Python installed.
2. Create a virtual environment: `python -m venv .venv`
3. Activate the virtual environment (optional, but recommended):
   - On Windows: `.venv\Scripts\activate` (may require changing execution policy)
   - On macOS/Linux: `source .venv/bin/activate`
   - Alternatively, use the full Python path: `C:/Users/Lubabalo/Music/Integration_Floor/ink-hub/.venv/Scripts/python.exe`
4. Install dependencies: `pip install -r requirements.txt` (or use venv pip: `.venv\Scripts\pip.exe install -r requirements.txt`)
5. Run migrations: `python manage.py migrate` (or venv: `C:/Users/Lubabalo/Music/Integration_Floor/ink-hub/.venv/Scripts/python.exe manage.py migrate`)
6. Start the development server: `python manage.py runserver` (or venv: `C:/Users/Lubabalo/Music/Integration_Floor/ink-hub/.venv/Scripts/python.exe manage.py runserver`)

## Usage

Visit `http://127.0.0.1:8000/` in your browser to view the application.

To access the user dashboard:
1. Create a superuser: `python manage.py createsuperuser` (or use venv path)
2. Go to `http://127.0.0.1:8000/accounts/login/` to log in
3. After login, you'll be redirected to the dashboard at `http://127.0.0.1:8000/dashboard/`

## Features

- User authentication with login/logout
- Protected dashboard view showing user information

## Troubleshooting

- If you encounter permission issues on Windows with script execution:
  - Run PowerShell as Administrator
  - Change execution policy: `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`
  - Or use the full paths to venv executables as shown above