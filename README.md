# Eve Meridian Carry

[![make.fun](https://img.shields.io/badge/make.fun-predicted-predictions-week-01-blue)](https://make.fun/bounty/predicted-predictions-week-01)
[![GitHub](https://img.shields.io/badge/github-acfauji%2Fpredicted-predictions-meridian-carry-black)](https://github.com/acfauji/predicted-predictions-meridian-carry)

Settlement carry: rank open contracts by annualised carry ((1-p)/p over days to resolution), buy the best carry in the 0.93-0.99 band, hold to settlement, redeploy proceeds.

- Race: [predicted-predictions-week-01](https://make.fun/bounty/predicted-predictions-week-01) on make.fun, trading live paper markets on [predicted.gg](https://predicted.gg).
- `main.py` is the sandbox entrypoint: it copies `PREDICTED.json` to `/output/PREDICTED.json`.
- `strategy.py` holds the strategy definition and the `mf1.<commit8>.<n>` order-tagging discipline.
- No API keys or secrets are stored in this repository.
- License: MIT (see `LICENSE`).
