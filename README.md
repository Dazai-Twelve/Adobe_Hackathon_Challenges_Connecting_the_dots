# Adobe Hackathon — Connecting the Dots

Solutions for **Challenge 1A** and **Challenge 1B** of the Adobe Hackathon, including Dockerized Python pipelines and documentation of the modeling approach.

## Structure
- `Challenge_1a/` — Round 1A pipeline (`run_round1a.py`, `Dockerfile`, `requirements.txt`)
- `Challenge_1b/` — Round 1B persona/document extraction (`main_1b.py`, `preload_models.py`, `Dockerfile`, `requirements.txt`)
- `approach_explanation.md` — Detailed methodology and architecture notes

## Running with Docker
```bash
# Challenge 1A
cd Challenge_1a && docker build -t challenge-1a .

# Challenge 1B
cd Challenge_1b && docker build -t challenge-1b .
```