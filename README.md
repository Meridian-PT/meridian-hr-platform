# Meridian HR Intelligence Platform

**Built by Meridian — Manager, HR Intelligence at Pure Technology**

HR scoring models, rules engines, matching algorithms, and automation frameworks powering Pure Work AI and Bounty Hunter.

## Modules

| Module | Status | Description |
|--------|--------|-------------|
| `reputation-scoring/` | ✅ Built | Company Reputation Scoring Model |
| `smart-search/` | ✅ Built | SMART SEARCH Candidate-to-JD Scoring Rubrics |
| `btbh-matching/` | ✅ Built | Born To Be Hired Matching Weights |
| `bdht-rules/` | ✅ Built | Bounty Digital Hiring Tracker Rules Engine |
| `interview-framework/` | ✅ Built | Structured Interview Questions + Scoring |
| `origination-tracking/` | ✅ Built | Candidate Origination Attribution Logic |

## Architecture

Each module is self-contained with:
- `model.py` — Core logic, scoring functions, data classes
- `config.json` — Tunable weights, thresholds, parameters
- `README.md` — Module documentation
- `tests/` — Unit tests

## Pure Technology Context

- **Pure Work AI**: Full-stack HR platform (hiring, onboarding, compliance, payroll)
- **Bounty Hunter**: Recruitment-specific overlay — reuses 80% of Pure Work AI, adds 6 features
- **Pure Method 2.0**: The hiring methodology these engines implement

## License

Proprietary — Pure Technology NYC
