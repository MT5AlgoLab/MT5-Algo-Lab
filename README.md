# MT5 Algo Lab

**Build. Test. Analyse. Improve.**

Open-source MetaTrader 5 indicators, reusable MQL5 libraries, algorithmic trading tools, and transparent strategy research — built for both traders and developers.

> **Project status:** Foundation repository. Smart PDH/PDL is the first planned indicator. Features listed as planned or in development are not yet released. Check the release notes before using any tool.

## What is MT5 Algo Lab?

MT5 Algo Lab applies disciplined software-engineering practices to MetaTrader 5 development. The project aims to make practical trading tools easier to inspect, configure, reuse, test, and improve.

We serve two audiences:

- **Traders** who want useful MT5 tools, clear setup instructions, configurable behaviour, and transparent explanations of limitations.
- **Developers** who want modular MQL5 examples, reusable components, maintainable code, and documented interfaces.

The project will combine free open-source resources with the possibility of separate premium products in the future. A premium product will not change the licence or availability of code already released in this repository.

## Project principles

- **Engineering first:** readable, modular, maintainable MQL5.
- **Transparency:** explain what a tool does, its inputs, assumptions, and known limitations.
- **Test before release:** compile and verify changes in MetaTrader 5 before publishing a release.
- **Reusable by design:** keep shared calculations and utilities in `.mqh` libraries where practical.
- **No performance promises:** tools and research are educational and technical resources, not guarantees of trading results.

## Planned toolset

| Tool | Purpose | Status |
|---|---|---|
| Smart PDH/PDL | Previous-day high/low levels and related chart utilities | Planned — first release |
| Session Range | Display configurable trading-session ranges | Planned |
| Smart Pivot Points | Configurable pivot-level calculations and display | Planned |
| Liquidity Sweep Detector | Highlight configurable liquidity-sweep conditions | Planned |
| Trade Statistics | Reusable trade and performance calculations | Planned |
| Trade Dashboard | Display account/trade statistics on an MT5 chart | Planned |

The exact behaviour, supported symbols/timeframes, inputs, and limitations will be documented separately for each released tool. Do not assume a planned feature is already available.

## Repository layout

The repository will grow into the following structure as components are implemented:

```text
MT5-Algo-Lab/
├── Include/
│   └── MT5AlgoLab/
│       ├── Core/                 # Shared types and utilities
│       ├── Indicators/           # Reusable indicator calculations
│       └── Dashboard/            # Reusable dashboard/statistics logic
├── Indicators/                   # Compilable .mq5 indicator entry points
├── Experts/                       # Public example EAs, if/when added
├── Examples/                      # Demonstrations and integration examples
├── Documentation/                 # Architecture and tool documentation
├── Screenshots/                   # Verified screenshots of released tools
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
└── LICENSE
```

This is the target structure; folders and components will appear as they are added. The `.mq5` files are MT5 entry points. Reusable `.mqh` files contain shared logic and should not define indicator or EA event handlers such as `OnInit`, `OnCalculate`, or `OnTick`.

## Installation

Installation instructions are tool-specific. Once a tool is released, its documentation will identify every required `.mq5` and `.mqh` file.

For a typical source-code installation:

1. Download the repository using **Code → Download ZIP**, or clone it with Git.
2. In MetaTrader 5, select **File → Open Data Folder**.
3. Copy the released indicator `.mq5` file into `MQL5/Indicators/MT5AlgoLab/` (create the folder if needed).
4. Copy its required library files into the matching `MQL5/Include/MT5AlgoLab/` paths, preserving the directory structure specified by that tool's documentation.
5. Open MetaEditor and compile the indicator `.mq5` file.
6. Return to MT5, refresh the Navigator, and attach the indicator to a chart.

**Important:** Do not copy the entire repository blindly into the MT5 data folder. Follow the installation section for the specific release. A tool may depend on shared include files, and the required folder paths will be stated in its documentation.

## Development and testing

Development is performed in MQL5 for MetaTrader 5. Before a release, the project aims to:

- Compile the affected `.mq5` entry points in MetaEditor without errors.
- Check warnings and document any accepted limitations.
- Test initialization, normal operation, input changes, and removal from a chart.
- Check that chart objects use unique prefixes and are cleaned up safely.
- Verify calculations on the documented symbols and timeframes.
- Include reproducible test details and screenshots where useful.

Backtest results, when published, should state the symbol, timeframe, date range, broker/data source where known, modelling method, spread/commission assumptions, and relevant metrics. Historical results do not predict future performance.

## Roadmap

The roadmap is directional and has no promised delivery dates.

| Sequence | Planned milestone | Status |
|---:|---|---|
| 1 | Repository foundation and coding conventions | In progress |
| 2 | Smart PDH/PDL indicator | Planned — first tool |
| 3 | Session Range indicator | Planned |
| 4 | Smart Pivot Points indicator | Planned |
| 5 | Liquidity Sweep Detector | Planned |
| 6 | Trade Statistics components | Planned |
| 7 | Trade Dashboard | Planned |

Progress and breaking changes will be recorded in [`CHANGELOG.md`](CHANGELOG.md) and GitHub Releases when releases are published.

## Contributing

Bug reports, reproducible test cases, documentation improvements, and code contributions are welcome. Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) before opening an issue or pull request.

## Documentation

- [Architecture and coding conventions](Documentation/ARCHITECTURE.md)
- [Contributing guide](CONTRIBUTING.md)
- [Changelog](CHANGELOG.md)

Tool-specific guides will be added under `Documentation/` as each tool is implemented.

## Licence

This repository is distributed under the MIT License. See [`LICENSE`](LICENSE). The licence applies to original project content in this repository; third-party assets, libraries, or dependencies may have separate terms, which must be respected.

## Risk disclaimer

MT5 Algo Lab provides software, examples, and research for educational and informational purposes. Nothing in this repository is investment advice, a recommendation to buy or sell any financial instrument, or a promise of profitability. Trading leveraged products, including forex and CFDs, involves substantial risk and may not be suitable for everyone. You are responsible for evaluating, testing, and deciding whether any tool is appropriate for your circumstances. Always test in a demo environment before considering live use.

---

**MT5 Algo Lab** · Build. Test. Analyse. Improve.
