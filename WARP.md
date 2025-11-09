# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

Project: AI-Powered ISL (Indian Sign Language) Communication Assistant built with Django and a webcam-based detection loop using OpenCV, MediaPipe, and TensorFlow.

Key prerequisites (Windows, PowerShell):
- Python 3.10+
- Git
- Optional: Docker Desktop (if using Docker)

Quickstart (Windows PowerShell):
1) Create a virtual environment and install dependencies
   - python -m venv .venv
   - .\.venv\Scripts\python -m pip install --upgrade pip
   - .\.venv\Scripts\python -m pip install -r requirements.txt
   - Install ML/runtime deps required by detection (not listed in requirements.txt):
     .\.venv\Scripts\python -m pip install opencv-python mediapipe numpy pandas tensorflow

2) Download NLTK data locally (optional but recommended for first run)
   - .\.venv\Scripts\python -m nltk.downloader averaged_perceptron_tagger wordnet omw-1.4

3) Initialize the database
   - .\.venv\Scripts\python manage.py migrate

4) Run the dev server
   - .\.venv\Scripts\python manage.py runserver

Common commands:
- Start the ISL detection loop (in a separate OS window via Django management command):
  .\.venv\Scripts\python manage.py isl_detect --camera-index 0 --window-name "Indian sign language detector"
- Run Django system checks:
  .\.venv\Scripts\python manage.py check
- Create a superuser (interactive):
  .\.venv\Scripts\python manage.py createsuperuser
- Run tests (no tests present by default; if/when added):
  .\.venv\Scripts\python manage.py test
  To run a single test label: .\.venv\Scripts\python manage.py test <app_label>.<TestClass>.<test_method>
- Docker build and run (optional):
  docker build -t isl-app .
  docker run --rm -p 8000:8000 isl-app

Architecture overview:
- Framework: Django
  - Project module: A2SL
  - Database: SQLite (A2SL/settings.py → DATABASES)
  - Templates: templates/ (configured via TEMPLATES.DIRS)
  - Static files: STATIC_URL=/static/, STATICFILES_DIRS includes ./assets (directory may be absent; add if you serve local assets)
- App configuration: A2SL/apps.py
  - AppConfig (A2SLConfig) is registered via default_app_config in A2SL/__init__.py
  - ready() spawns a background thread on server start (RUN_MAIN == 'true') to run E:\\Final Year Project\\isl_detection.py
    Note: The project also exposes a dedicated management command (A2SL/management/commands/isl_detect.py) that imports run_detection() from isl_detection.py and is the recommended path for starting the detection process deliberately.
- URL routing: A2SL/urls.py
  - Routes include:
    - '' → home_view (landing)
    - /animation/ → text-to-sign animation page (login required)
    - /live/ → launches detection and renders live status page
    - /start-sign-detection/ and /stop-detection/ → start/stop detection helpers
    - /login, /logout, /signup, /about, /contact, /admin
- Views: A2SL/views.py
  - start_isl_detection_process() runs the management command in a subprocess using current interpreter; stop_isl_detection_process() terminates it gracefully.
  - animation_view performs tokenization, POS tagging, and lemmatization (NLTK) and maps words/characters to available animations using django.contrib.staticfiles.finders.
  - live_view renders a page that assumes an external OpenCV window will appear; provides a Stop Detection control calling /stop-detection/ (POST).
- Detection module: isl_detection.py (repo root)
  - Uses OpenCV (cv2), MediaPipe Hands, TensorFlow (Keras), NumPy, Pandas.
  - Loads model.h5 at import time; predicts a character/number per frame and overlays text on the OpenCV window.
  - Exposes run_detection(camera_index=0, window_name='Indian sign language detector'). The Django management command calls this.

Important notes and caveats:
- Missing runtime dependencies: requirements.txt does not include opencv-python, mediapipe, numpy, pandas, tensorflow. Install these manually as shown above, or add them to requirements.txt.
- NLTK downloads at import time: A2SL/settings.py appends a local nltk_data path and calls nltk.download(...) during settings import, which may slow startup and require network access on first run. Pre-downloading via nltk.downloader is recommended.
- App startup side-effects: A2SL/apps.py starts a background detection process on server start (when RUN_MAIN == 'true'). This may conflict with the dedicated isl_detect management command flow. Prefer the management command for explicit control.
- Templates: templates/base.html contains a leftover merge conflict marker line (>>>>>>>) which should be cleaned up if it affects rendering.
- Camera access: The detection loop opens a native OpenCV window and uses the default camera (index 0). Ensure camera permissions are granted and close the window (ESC) to exit the loop.

How future agents should operate here:
- Prefer the management command (manage.py isl_detect ...) to run detection instead of relying on AppConfig side-effects.
- For development, use the virtual environment’s interpreter explicitly ( .\\.venv\\Scripts\\python ... ) to avoid global package conflicts.
- If detection crashes due to missing modules, install the ML deps listed above.
