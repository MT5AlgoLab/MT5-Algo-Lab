# Contributing to MT5 Algo Lab

Thank you for your interest in improving MT5 Algo Lab. Contributions can include MQL5 code, bug reports, reproducible tests, documentation, examples, and suggestions.

## Before you start

1. Search existing issues and pull requests to avoid duplicate work.
2. For a substantial change, open an issue first to discuss the proposed behaviour or API.
3. Keep contributions focused. One pull request should ideally address one feature or fix.
4. Do not submit code, images, fonts, or other assets unless you have the right to contribute them under compatible terms.

## MQL5 coding guidelines

- Use clear, descriptive names and consistent `MAL_` prefixes for project-owned public types, functions, and identifiers where appropriate.
- Keep `.mq5` files as MT5 entry points and orchestration layers.
- Put reusable calculations and utilities in `.mqh` files.
- Do not put event handlers (`OnInit`, `OnDeinit`, `OnCalculate`, `OnTick`, etc.) in reusable include libraries.
- Keep inputs configurable and document their purpose, units, valid ranges, and defaults.
- Avoid hard-coded symbol, timeframe, broker, or account assumptions unless they are explicitly part of the feature and documented.
- Use unique prefixes for chart objects. Do not delete or modify objects that the component does not own.
- Handle initialization failures, invalid data, history availability, and cleanup safely.
- Avoid expensive full-history recalculations on every tick when incremental updates are possible.
- Preserve compatibility with the documented MetaTrader 5/MQL5 environment, and state any minimum terminal/build requirements if known.

## Testing expectations

Before requesting review:

- Compile affected `.mq5` files in MetaEditor and report the result.
- Resolve compiler errors and investigate warnings.
- Test normal operation and edge cases relevant to the change.
- Test attaching, changing inputs, switching timeframe/symbol where relevant, and removing the component.
- For chart objects, verify naming, updates, and cleanup.
- For calculations, provide a reproducible example with symbol, timeframe, dates, and expected behaviour.
- Never present a backtest as proof of future profitability.

If you cannot run a test, say so clearly in the pull request rather than implying it passed.

## Pull request checklist

- [ ] The change has a clear purpose and scope.
- [ ] Code follows the project structure and naming conventions.
- [ ] Public inputs and functions are documented.
- [ ] No credentials, account identifiers, personal data, or proprietary strategy code are included.
- [ ] Compiler/test results and test environment are described.
- [ ] Documentation and `CHANGELOG.md` are updated where appropriate.
- [ ] Third-party code and assets have compatible licences and attribution where required.

## Reporting bugs

Include:

- MT5 terminal and MetaEditor build, if available.
- Indicator/EA version and file name.
- Symbol and timeframe.
- Steps to reproduce the issue.
- Expected and actual behaviour.
- Relevant Experts/Journal logs and screenshots, with personal or account information removed.

## Security and sensitive information

Do not publish passwords, API keys, broker credentials, account numbers, private customer information, or private/proprietary trading logic. For sensitive security issues, do not post exploit details publicly; contact the project maintainers through the organisation's published contact channel.

## Licence

By submitting a contribution, you agree that your contribution may be distributed under the repository's MIT License, unless a different arrangement is explicitly agreed in writing before submission. You are responsible for ensuring you have the rights to contribute the material.
