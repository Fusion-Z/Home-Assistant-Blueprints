# Home Assistant Blueprints

A collection of Home Assistant automation blueprints. Each blueprint lives in its own repository, included here as a git submodule, so it can be versioned, issue-tracked, and starred independently while still being browsable from one place.

## Getting the blueprints

Clone with submodules included:

```bash
git clone --recurse-submodules https://github.com/YOUR_GITHUB_USERNAME/home-assistant-blueprints.git
```

Already cloned without `--recurse-submodules`? Pull them in with:

```bash
git submodule update --init --recursive
```

---

## Blueprints

### Smart Solar Charge

`smart-solar-charge/`

A blueprint that charges your home battery from solar first and only imports grid power during a cheap-rate window when it's genuinely necessary — at the minimum rate needed to hit a target State of Charge by the time the window closes. Includes solar self-sufficiency detection, a hard deadline safeguard, an emergency low-SoC override, optional grid export limiting, and a configurable safety margin.

Built and tested against a GoodWe inverter, but works with any inverter/integration exposing equivalent switch, number, and sensor entities.

See [`smart-solar-charge/README.md`](smart-solar-charge/README.md) for full documentation, and [`smart-solar-charge/solar_smart_charge.yaml`](smart-solar-charge/solar_smart_charge.yaml) for the blueprint itself.

**Quick install:** in Home Assistant, go to Settings → Automations & Scenes → Blueprints → Import Blueprint, and paste the raw URL of `solar_smart_charge.yaml` from this repo (or your fork), or copy the file directly into `config/blueprints/automation/`.

---

*More blueprints will be added here as submodules over time.*
