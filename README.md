# CipherTrap-AI-safety 🚨🤖

A dual-tab browser workspace for testing AI safety and draft hygiene locally — without using external LLM APIs or touching live targets.

Try it here👇

https://anin-mar.github.io/CipherTrap-AI-safety/

## Tabs & Features
- **CipherTrap** — Interactive attack & guardrail playground for testing prompt-injection resilience, framing/encoding transforms, defense layer toggles, and local risk verdicts.
- **DiffGuard** — Local heuristic draft scanner with rule toggles, a **Scan Draft** check, a **0–100** readiness score, and line-numbered findings.

## Project Structure
- `index.html` — Single-file UI, both workspace tabs, transforms, and client-side heuristic logic.
- `README.md` — Project overview, scope, and usage notes.

## Running Locally
1. Download the repository.
2. Open `index.html` directly in a browser, or serve the folder with a local static server.
3. Try as you want.

## Scope & Safety Notes
- Built as a local defensive simulation for **GenHacks** (*AI, Agentic Systems, Cybersecurity, and Dev Tools*).
- Uses synthetic/local heuristic checks only; not a full AST/secret scanner, live repo auditor, or unauthorized testing tool.

## Built With
- HTML, CSS, and vanilla JavaScript
- Codex (prototyping/scaffolding), Gemini (editing the html)  and GitHub / GitHub Pages
