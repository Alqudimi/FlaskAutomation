# Project documentation

## Architecture

FlaskAutomation is a Flask application with `app.py` and `main.py` entry points, route modules under `routes/`, computer-vision processing under `cv_modules/`, shared image helpers under `utils/`, and server-rendered templates.

## Development

Install the dependencies required by the repository in a Python virtual environment. Run the entry point selected by the deployment configuration and use the existing installation, operation, and user guides as the operational reference.

## Extension guidance

Keep HTTP concerns in `routes/`, image transformations in `cv_modules/`, and reusable I/O helpers in `utils/`. Add tests for invalid images, large inputs, processing failures, and route authorization before exposing new endpoints.
