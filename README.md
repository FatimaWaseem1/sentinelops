# SentinelOps

**[Try the live demo](https://fatima-sentinelops.streamlit.app)** It may take a minute to wake up.

An interactive hackathon demo of how a team of AI agents could handle a fire at a London Underground station, from the first emergency call to dispatch.

The main technical idea is to keep arithmetic away from the language model. Distances to emergency units are calculated by code running in an isolated [Daytona](https://www.daytona.io/) sandbox, so the numbers are never guessed by an LLM.

## The demo

You step through six stages: call intake, vision, coordination, allocation, safety check and dispatch. The dashboard shows CCTV footage, the agent pipeline, a 3D map and passenger diversions.

## What is real and what is simulated

| Part | Status |
|---|---|
| Distance calculation in a Daytona sandbox | Working. Falls back to local code without an API key |
| Dashboard and 3D map | Working |
| Agent messages and reasoning | Scripted |
| Fire detection, crowd counts and station data | Simulated |
| Dispatch time, ETA and confirmation | Simulated |

This is a concept demo, not a system for real emergencies.

## Run it

```bash
pip install -r requirements.txt
cp .env.example .env    # optional: add a Daytona key
streamlit run dashboard.py
```

## Structure

| File | Purpose |
|---|---|
| `dashboard.py` | Streamlit dashboard and demo flow |
| `daytona_engine.py` | Runs the distance calculation in a sandbox |
| `assets/` | Video and maps |

## Tech

Python, Streamlit, Daytona, PyDeck
