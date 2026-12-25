# ViralNet (Software Engineering project)

A pandemic simulation game that runs in the browser. You pick a virus, watch it spread between regions on a live map, and spend a limited budget on measures such as masks, border controls and vaccines.

This was a team project for the Software Engineering course. The project description, team roles, DevOps workflow and testing strategy are in the [full project README](Software%20Engineering%20Viralnet%20Project/README.md).

A newer version, rebuilt from the ground up, is in [viralnet-2.0](https://github.com/IvoT7/viralnet-2.0).

## What is in this repository

Everything is inside the `Software Engineering Viralnet Project` folder:

| Path | What it is |
| --- | --- |
| `frontend/` | The game: HTML and JavaScript, with a Leaflet map and a Chart.js graph |
| `backend/` | A small FastAPI service that runs a SEIR simulation (with deaths) and returns the results as JSON |
| `azure-pipelines.yml` | Azure Pipelines build definition |

## Run it

**The game.** Open `frontend/index.html` in a browser. You need an internet connection, because the map, chart and styling libraries load from the web. The game does its own calculations and does not need the backend.

**The simulation API.** You need Python 3.

```bash
cd "Software Engineering Viralnet Project/backend"
pip install -r requirements.txt
python app.py
```

Then open http://127.0.0.1:8000/docs to try `POST /api/simulate`.
