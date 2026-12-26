---
type: object
cluster: surfaces
universe: live
status: verified
entity: run_app.bat
---

# launcher - run_app.bat and the Streamlit settings

Double-click launcher for Windows, plus `.streamlit/config.toml`.

## Why this shape

The launcher is a file, not a command (D57). It must stay in the project folder because Streamlit reads `.streamlit/config.toml` from the folder it starts in. The settings keep the page private: `server.address = "localhost"`, usage statistics off, no error details, no email prompt (D49, D53, D65).

## Shape

- `run_app.bat` changes to its own folder, checks `.venv\Scripts\python.exe`, checks that `streamlit`, `ortools` and `performance_scheduling` import, then runs `-m streamlit run src\performance_scheduling\app.py`.
- `config.toml`: `gatherUsageStats = false`, `showErrorDetails = "none"`, `toolbarMode = "minimal"`, `address = "localhost"`, `showEmailPrompt = false`, `maxUploadSize = 5` (MB).

Citations: `run_app.bat:1`, `.streamlit/config.toml:1`

## Connected to

- **owns:** how the page starts and who can reach it.
- **owned-by:** repo root.
- **joins:** starts [app](app.md); install and update steps in `docs/setup-windows.md`, `docs/setup-mac.md` and `docs/environment.md`.
- **looks-like-but-is-not:** the `schedule-checker`/`schedule-finder` entry points in [cli](cli.md).

## If you change this

- **Hits:** `docs/setup-windows.md`, `docs/setup-mac.md`, `docs/environment.md`, `docs/data-privacy.md` (localhost and statistics claims), the setup video in `docs/video_tutorials/`, and the path `src\performance_scheduling\app.py` if the file moves.
- **Does not hit:** the tests (none run the launcher; this is listed as unverified in `docs/task-plan.md`).

## Surfaces

| Surface | Role |
|---|---|
| Windows organiser | double-clicks |
| Mac | has no launcher; runs `streamlit run` per `docs/setup-mac.md` |

## See

- Source: `run_app.bat`, `.streamlit/config.toml`
