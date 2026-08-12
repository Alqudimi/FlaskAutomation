# FlaskAutomation

A Flask-based automation workspace with a web application, route modules, reusable utilities, and computer-vision-oriented components under `cv_modules/`. The repository is structured as a server-rendered Python application with static assets and templates.

## Requirements

Use Python 3.9 or newer and install the project dependencies:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Run locally

The primary application entry points are `app.py` and `main.py`. Start the entry point that is used by your deployment configuration:

```bash
python app.py
```

If your environment or deployment file points to `main.py`, use `python main.py` instead. The Flask server will print its local URL.

## Repository layout

| Path | Responsibility |
| --- | --- |
| `app.py` | Flask application entry point when used locally |
| `main.py` | Alternate application/runner entry point |
| `routes/` | HTTP route modules |
| `cv_modules/` | Computer-vision-related processing modules |
| `templates/` | Server-rendered HTML |
| `static/` | Browser assets |
| `utils/` | Shared helper functions |

## Configuration and deployment

Keep credentials and environment-specific settings outside source control. Review the existing installation, operation, and user guides in the repository before deploying. For production, run behind a WSGI server and configure HTTPS, request limits, logging, and access controls.
