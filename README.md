# CipherTrap-AI-safety
A  browser playground for testing prompt-injection resilience, heuristic guardrails, and obfuscation/framing edge cases locally — without calling external LLM APIs or touching live targets.

Try it here👇

https://anin-mar.github.io/CipherTrap-AI-safety/

## What It Does
- Lets you test prompts and mutations interactively inside `index.html`.
- Evaluates risk scores, defense toggles, and multi-turn / framing scenarios in the browser.
- Helps visualize where naive rules slip (e.g., character swaps, spacing, encodings, or roleplay wrappers) before shipping guardrails.

## Project Structure
- `index.html` — Self-contained UI, mutation/framing controls, and client-side scoring logic.
- `README.md` — Project overview and usage notes.

## Running Locally
1. Clone or download the repository.
2. Open `index.html` directly in a browser (Chrome, Edge, Firefox, etc.), or serve the folder with a local static server.

## Scope & Safety Notes
- Built as a local defensive simulation and regression sandbox for **GenHacks** (*AI, Agentic Systems, Cybersecurity, and Dev Tools*).
- Uses synthetic/local checks only; not intended for unauthorized testing or live exploitation.

## Roadmap / Next Tweaks
- Tighten normalization rules for leetspeak, separator noise, and encoding wrappers.
- Add a benign-control pass check to track false positives alongside bypass catches.
- Keep the live GitHub Pages deployment synced with the latest `index.html` commit.

## Build using
- HTML
- CSS
- vanilla JavaScript

## Tool used
- Codex
