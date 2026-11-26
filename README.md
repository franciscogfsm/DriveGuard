<div align="center">

# 🛡️ DriveGuard

**Drive safer with AI.**

DriveGuard shows where driving is risky right now, across Portugal.<br>
Live traffic, incidents and weather become one risk score per zone, on one map.

[![Stars](https://img.shields.io/github/stars/franciscogfsm/DriveGuard?style=flat&color=E3B341)](https://github.com/franciscogfsm/DriveGuard/stargazers)
[![Licence](https://img.shields.io/github/license/franciscogfsm/DriveGuard?style=flat&label=licence&color=A42E2B)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/franciscogfsm/DriveGuard?style=flat&label=updated&color=2EA043)](https://github.com/franciscogfsm/DriveGuard/commits)
[![Top language](https://img.shields.io/github/languages/top/franciscogfsm/DriveGuard?style=flat&color=0969DA)](https://github.com/franciscogfsm/DriveGuard)
[![Live](https://img.shields.io/badge/live-Vercel-000000?style=flat&logo=vercel&logoColor=white)](https://drive-guard-brown.vercel.app)

### [Open DriveGuard](https://drive-guard-brown.vercel.app)

<sub>React · TypeScript · Leaflet · TomTom Traffic</sub>

<br>

<img src="docs/assets/screenshot.webp" width="820" alt="DriveGuard: drive safer with AI intelligence">

</div>

## How it works

| 1. Read the road | 2. Score the risk | 3. Learn from accidents |
| --- | --- | --- |
| Live traffic flow and incidents from TomTom, plus the current weather, for every region. | Speed, congestion, incidents, rain, visibility and time of day combine into one risk score per zone. | Each detected accident is recorded with its conditions, and the model reweights itself for the next prediction. |

## What you get

- **A live risk map.** Leaflet map with TomTom's traffic overlay and colour-coded risk zones.
- **The why, per zone.** Click a zone to see what is driving its score.
- **Faster emergency response.** High-risk zones are flagged before something happens, not after.
- **A model that improves.** The accident learning loop is explained in [`ML_INTEGRATION.md`](ML_INTEGRATION.md).

## Run it

```bash
npm install
echo "VITE_TOMTOM_API_KEY=your-key" > .env.local
npm run dev
```

Get a free key at [developer.tomtom.com](https://developer.tomtom.com).

## Documentation

| File | What it covers |
| --- | --- |
| [`QUICKSTART.md`](QUICKSTART.md) | Up and running in five minutes |
| [`DOCUMENTATION.md`](DOCUMENTATION.md) | Full technical documentation |
| [`RISK_FLOW.md`](RISK_FLOW.md) | How a risk score is computed |
| [`ML_INTEGRATION.md`](ML_INTEGRATION.md) | The accident learning loop |

## Licence

[MIT](LICENSE) © Francisco Martins
