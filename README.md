# ChemFlow

Offline desktop process simulator for chemical engineering. Built with **Tauri (Rust + WebView2)** — no cloud, no license server, runs entirely on your machine.

![ChemFlow screenshot](docs/screenshot.png)

## Highlights

- **Flowsheet editor** – drag-and-drop units, connect streams, live canvas
- **1,300+ components** – open-data/curated library (MW, Cp, Antoine, Tc/Pc/ω, UNIFAC groups)
- **7 thermodynamic methods** – NRTL, Wilson, UNIQUAC, UNIFAC, Peng-Robinson, SRK, IDEAL
- **Core unit operations** – heater/cooler, pump/compressor, valve, flash/separator, decanter, mixer/splitter, distillation (staged + CMO), absorber, HEX, reactors (RStoic/CSTR/PFR/Equil), storage tank, product sink
- **Rigorous flash** – VLE/LLE/VLLE with Michelsen TPD stability test
- **Property analysis** – pure properties, T-x-y/P-x-y, method comparison, secondary properties (viscosity, thermal conductivity, surface tension)
- **Binary interaction parameters (BIPs)** – SQLite database with per-method CRUD UI
- **Case management** – save/load/compare, export HTML/CSV/JSON/Excel
- **Regression helper** – import VLE/LLE data, coarse BIP fit with residuals
- **Setup wizard** – guided workflow with required-input checking
- **Property validation** – method recommendation, data-quality warnings
- **Diagnostics & recovery** – autosave, project versioning, simulation diagnostics

## Quick Start (Windows)

```bash
# Prerequisites
# - Node.js 18+
# - Rust 1.70+ (stable)
# - WebView2 Runtime (included in modern Windows)

git clone https://github.com/<your-org>/ChemFlow.git
cd ChemFlow
npm install
npm run build
```

The built executable and NSIS installer appear in `src-tauri/target/release/bundle/nsis/`.

## Project Structure

```
├── ui/                 # Frontend (vanilla JS modules, no bundler)
│   ├── index.html
│   ├── app-core.js     # Data models, unit/stream definitions
│   ├── app-canvas.js   # Flowsheet canvas, block/stream rendering
│   ├── app-simulation.js
│   ├── app-results.js  # Results tables, plots, property analysis
│   ├── app-io.js       # Project I/O, autosave/recovery
│   ├── app-ui.js       # UI helpers
│   ├── case-report.js  # Cases, reports, regression
│   ├── setup-wizard.js # Guided setup / validation
│   ├── styles.css
│   ├── chemflow-logo.png
│   └── component-library-generated.js
├── src-tauri/          # Rust backend
│   ├── src/
│   │   ├── main.rs           # Tauri commands, app entry
│   │   ├── engine.rs         # Sequential-modular solver, units, flash, distillation
│   │   ├── property_package.rs  # Thermo models, properties
│   │   ├── phase_equilibrium.rs # Flash, VLE/LLE, TPD
│   │   ├── distillation.rs   # Distillation models
│   │   ├── sqlite_databank.rs # SQLite component/BIP DB
│   │   └── ...
│   ├── Cargo.toml
│   ├── properties.json       # Embedded component library (1300+)
│   ├── binary_parameters.json
│   └── icons/
├── scripts/            # Build/verify/packaging scripts
├── tests-ui/           # Playwright + CDP tests
└── package.json
```

## Database

On first run, a SQLite database is created at:

```
%USERPROFILE%\Documents\ChemFlow Projects\chemflow.db
```

Seeded from the embedded 1,300+ component library. Supports CRUD for components and binary interaction parameters (NRTL/Wilson/UNIQUAC/EOS).

## Testing

```bash
# Rust tests
cargo test --manifest-path src-tauri/Cargo.toml

# UI verification
npm run verify:ui

# Packaged regression (requires built EXE)
.\scripts\packaged-ui-regression.ps1
```

## License

MIT License — see [LICENSE](LICENSE).

Component data sourced from open literature (MIT-licensed chemistry tables). This software is for educational and research use; it does not contain certified Aspen/NIST/DIPPR data.

## Contributing

Issues and PRs welcome. Please run `npm run verify:ui` and `cargo test` before submitting.

## Disclaimer

This is a screening/educational tool. Results should be validated against experimental data or licensed simulators before use in design.
