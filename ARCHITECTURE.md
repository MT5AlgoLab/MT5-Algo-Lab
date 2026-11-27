# MT5 Algo Lab — Architecture and Coding Conventions

## 1. Goals

The codebase is intended to support both end-user indicators and reusable components for developers. Architecture should favour clear responsibilities, small modules, explicit interfaces, predictable lifecycle management, and testable calculations.

These are project conventions and target design principles. They do not imply that every planned module has already been implemented.

## 2. Target repository layout

```text
MT5-Algo-Lab/
├── Include/
│   └── MT5AlgoLab/
│       ├── Core/
│       │   ├── MAL_Types.mqh
│       │   ├── MAL_TimeUtils.mqh
│       │   ├── MAL_PriceUtils.mqh
│       │   └── MAL_ChartObjects.mqh
│       ├── Indicators/
│       │   └── MAL_SmartPDHPDL.mqh
│       └── Dashboard/
│           ├── MAL_TradeStatistics.mqh
│           └── MAL_TradeDashboard.mqh
├── Indicators/
│   └── MAL_SmartPDHPDL.mq5
├── Experts/
│   └── MAL_DashboardDemo.mq5
├── Examples/
├── Documentation/
├── Screenshots/
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
└── LICENSE
```

Only add files when they are needed. Keep the documented structure aligned with the actual repository as it evolves.

## 3. Responsibility boundaries

### `.mq5` entry points

An indicator or EA `.mq5` file owns the MetaTrader event lifecycle and platform integration. For indicators, this normally includes `OnInit`, `OnDeinit`, and `OnCalculate`. For EAs, it may include `OnInit`, `OnDeinit`, and `OnTick` or other relevant event handlers.

The entry point should validate inputs, initialize modules, obtain platform data, call reusable logic, update outputs/objects, and release owned resources.

### `.mqh` reusable libraries

Include files should hold reusable types, calculations, data transformations, and chart/dashboard helpers. They should not define top-level MT5 event handlers. Prefer explicit functions or classes with documented inputs, outputs, ownership, and failure behaviour.

### Core utilities

Core modules should remain generic and independent of a specific indicator wherever practical:

- `MAL_Types.mqh`: shared enums, structures, and common definitions.
- `MAL_TimeUtils.mqh`: time/session/date helpers.
- `MAL_PriceUtils.mqh`: price normalization and point/digit helpers.
- `MAL_ChartObjects.mqh`: safe creation, update, naming, and deletion of objects owned by the component.

Do not add abstractions without a real reuse case.

## 4. Naming conventions

- Project prefix: `MAL_`.
- Public include files: `MAL_<Module>.mqh`.
- Indicator entry points: `MAL_<Indicator>.mq5`.
- Public functions and types should use descriptive names and consistent project prefixes where needed to avoid collisions.
- Input names should describe meaning and include units in comments or names when ambiguity is possible (for example, points, bars, minutes).
- Chart object names must include a unique component prefix and, where relevant, symbol/timeframe or level identity.

## 5. Indicator design principles

- Separate level/signal calculation from chart rendering.
- Make historical lookback and visual options explicit inputs when applicable.
- Use the appropriate symbol/timeframe data rather than assuming the chart's current timeframe is always the calculation timeframe.
- Handle missing or incomplete history without producing misleading values.
- Define whether calculations use completed bars or the current forming bar.
- Avoid look-ahead bias: a historical signal must use only information that would have been available at that time.
- Document broker/server-time assumptions for daily boundaries and sessions.
- Ensure repeated recalculation does not create duplicate objects or change historical results unexpectedly.

## 6. Chart-object lifecycle

Each module must manage only objects it owns.

- Use a stable, unique prefix for each indicator instance/component.
- Update existing objects when possible instead of creating duplicates.
- On deinitialization, remove only objects matching the component's ownership prefix.
- Avoid broad deletion by object type or chart-wide cleanup.
- Handle multiple instances on the same chart without naming collisions; include a per-instance identifier where required.

## 7. Data and calculation practices

- Check return values from platform data functions and validate array sizes/indexes.
- Be explicit about series-array direction and indexing.
- Normalize prices using symbol digits/tick size where appropriate; do not assume all instruments share the same point size.
- Distinguish points, pips, ticks, and raw price distances in names and documentation.
- Consider history availability, session gaps, daylight-saving changes, and broker daily-bar boundaries where relevant.
- Keep calculation functions deterministic where practical so they can be reused and tested independently of chart rendering.

## 8. Dashboard and trade-statistics principles

If dashboard components are implemented, distinguish at minimum:

- Closed/realized results from open/floating results.
- Profit from commission and swap; document whether reported totals include them.
- Account-wide results from current-symbol or Magic Number filtered results.
- The selected date range and the time basis used for that range.

Filters and metrics must be visible or documented. Never imply that floating P/L is realized profit.

## 9. Testing and release gates

A release should not be published until the maintainer has reviewed:

1. MetaEditor compilation results.
2. Initialization and deinitialization behaviour.
3. Symbol/timeframe changes and missing-history behaviour.
4. Input changes and chart-object cleanup.
5. Calculation correctness on representative test cases.
6. Documentation, version number, changelog, and installation steps.
7. Screenshots or other evidence that matches the released build.

For strategy/backtest research, record symbol, timeframe, period, data/broker source where known, modelling method, spread, commission, swap, and relevant performance/risk metrics. State limitations and avoid cherry-picking.

## 10. Versioning

Use Semantic Versioning where practical:

- `MAJOR`: incompatible public interface or behaviour changes.
- `MINOR`: backward-compatible functionality.
- `PATCH`: backward-compatible fixes and documentation corrections.

Record user-visible changes in `CHANGELOG.md` and tag published releases in GitHub.

## 11. Security and publication

Never commit credentials, API keys, account details, personal information, private EA source, or proprietary strategies. Review the full diff before every public commit. Check third-party libraries/assets and their licences before redistribution.
