# OpenTrafficWrangler

This repository is a freeway network extraction and detector-stationing workspace. The current codebase is centered on:

- extracting a freeway corridor from OpenStreetMap,
- exporting lane, ramp, and GMNS artifacts,
- serving that workflow through a FastAPI backend and React frontend,
- and supporting PeMS preprocessing and corridor filtering work under `pems/`.

It does not currently contain the broader PeMS calibration / METANET package structure described in older versions of this README.

## Demo Video - Freeway Network Extraction and Validation
Hover on the image below for a tool demo.
[![Demo video](frontend/thumbnail.png)](https://github.com/drewmiller-mit/OpenTrafficWrangler/issues/2#issue-4378399374)


## Repo Layout

- `segment_extractor/`
  Core extraction logic: Overpass queries, graph construction, path isolation, clipping, stationing, ramp processing, visualization, and GMNS export.
- `api/`
  FastAPI server for running extraction jobs, listing artifacts, generating validation files, and inspecting nearby OSM features.
- `frontend/`
  React + Vite UI for selecting a corridor on a map and launching extraction jobs against the API.
- `get_road_network.py`
  Command-line entrypoint for running the extraction pipeline without the UI.
- `pems/`
  PeMS preprocessing notebooks plus `pems_utils.py` for smoothing, sparsity summaries, and related detector-data utilities.
- `Get_Detector_Stationing.ipynb`
  Notebook for detector stationing work.
- `jobs/`
  Disk-backed API job records.
- `outputs/`
  Generated extraction artifacts.

## What Gets Produced

Both the CLI and API write extracted network artifacts under:

`outputs/<interstate>/`

Typical outputs include:

- `lanes.csv`
- `ramps.csv`
- `gmns.zip`

Intermediate debug artifacts are written under:

`outputs/intermediates/`

For API jobs, intermediates are grouped by job id under that directory.

## Prerequisites

- Python `3.10+`
- Node.js `18+`
- `npm`

Python packages used by this repo include:

- `fastapi`
- `uvicorn`
- `pydantic`
- `numpy`
- `pandas`
- `scipy`
- `geopandas`
- `shapely`
- `pyproj`
- `networkx`
- `overpy`
- `matplotlib`
- `contextily`
- `simplekml`
- `torch`
- `jupyter` if you want to run the notebook

## Setup

### 1. Create a Python environment

From the repo root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

### 2. Install Python dependencies

```bash
pip install fastapi uvicorn pydantic numpy pandas scipy geopandas shapely pyproj \
  networkx overpy matplotlib contextily simplekml torch jupyter
```

### 3. Install frontend dependencies

```bash
cd frontend
npm install
cd ..
```

## Startup

If you want the full app experience, run the backend and frontend in separate terminals.

### Terminal 1: start the API

From the repo root:

```bash
source .venv/bin/activate
export OVERPASS_USER_AGENT="osm2macrosim/0.1 (your-email@example.com)"
uvicorn api.main:app --reload
```

Optional Overpass configuration:

- `OVERPASS_USER_AGENT`
  Required in practice for public Overpass instances. Set this to a stable identifier with contact info.
- `OVERPASS_URL`
  Defaults to `https://overpass-api.de/api/interpreter`. Override this if you want to use another public instance or your own server.
- `OVERPASS_MIN_INTERVAL_SEC`
  Defaults to `1.0`. This repo now serializes Overpass requests and waits at least this long between them.

The API will be available at:

`http://127.0.0.1:8000`

Health check:

`http://127.0.0.1:8000/healthz`

### Terminal 2: start the frontend

```bash
cd frontend
npm run dev
```

The frontend will usually be available at:

`http://127.0.0.1:5173`

The Vite dev server proxies `/api/*` requests to `http://127.0.0.1:8000`, so both processes need to be running for the UI to work.

## First Run

1. Start the API.
2. Start the frontend.
3. Open `http://127.0.0.1:5173`.
4. Pick start and end points on the map.
5. Submit an extraction job.
6. Download the generated `lanes.csv`, `ramps.csv`, or `gmns.zip` artifacts from the job panel.

## Command-Line Usage

You can run the network extractor directly without the frontend:

```bash
python get_road_network.py \
  --interstate "I-5" \
  --seg_start_lat 33.86 \
  --seg_start_lon -118.00 \
  --seg_end_lat 33.78 \
  --seg_end_lon -117.90 \
  --anchor_postmile 114.8 \
  --stationing_direction descending \
  --out_lanes_csv lanes.csv \
  --out_ramps_csv ramps.csv \
  --generate_validation both
```

Useful options:

- `--start_node` and `--end_node` to override inferred OSM nodes
- `--path_mode normal|prefer|avoid`
- `--ref_list ...` to influence path selection
- `--end_postmile` for two-point station calibration
- `--generate_validation none|kml|osm|both`

## API Endpoints

Main endpoints exposed by the backend:

- `GET /healthz`
- `POST /jobs`
- `GET /jobs/{job_id}`
- `GET /jobs/{job_id}/files/{artifact}`
- `POST /snap`
- `GET /intermediates`
- `DELETE /intermediates`
- `GET /artifacts/file`
- `GET /osm/features`
- `POST /validate-network`
- `POST /validate-network/osm`

## PeMS and Detector Notebooks

To work with the notebooks:

```bash
source .venv/bin/activate
jupyter notebook
```

Relevant notebooks and utilities in this repo:

- `Get_Detector_Stationing.ipynb`
- `pems/Calibration_Prep.ipynb`
- `pems/Filter_Corridors.ipynb`
- `pems/Filter_I5_S.ipynb`
- `pems/D12.ipynb`
- `pems/pems_utils.py`

The `pems/pems_utils.py` module contains helper functions for PeMS data preparation, including adaptive smoothing and detector sparsity summaries.

## Troubleshooting

### Frontend cannot reach the backend

- Confirm the API is running on `127.0.0.1:8000`.
- Confirm the frontend is running from `frontend/` with `npm run dev`.
- Confirm [frontend/vite.config.js](./frontend/vite.config.js) still proxies `/api` to `127.0.0.1:8000`.

### Overpass requests fail or time out

- Retry the request.
- Use a shorter corridor.
- Zoom further in before using OSM inspection in the UI.
- Set `OVERPASS_USER_AGENT` before starting the API. Public Overpass servers now reject anonymous script traffic more aggressively.
- Avoid launching multiple jobs at once against the public endpoint. This backend serializes Overpass calls, but queued jobs can still take longer.
- If the public instance keeps rejecting requests, point `OVERPASS_URL` at another allowed instance or your own Overpass deployment.

### Files are not where you expect

- CLI and API outputs go directly under `outputs/`.
- Job metadata is written to `jobs/`.
