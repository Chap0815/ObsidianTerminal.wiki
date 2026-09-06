# Obsidian Trading Terminal

Welcome to the ObsidianTerminal wiki!

The operator's guide to a Windows trading terminal with five strategies, simulation, execution monitoring and optional AI compatibility. Start in simulation, learn the position lifecycle, and use the research tools to test assumptions. LIVE execution is optional and at your own risk; no strategy or feature promises a profit.

[Official repository](https://github.com/Chap0815/ObsidianTerminal) · [Getting started](https://github.com/Chap0815/ObsidianTerminal/wiki/Getting-Started) · [Einstieg auf Deutsch](https://github.com/Chap0815/ObsidianTerminal/wiki/Getting-Started-DE)

## Start here

| Your task | Guide |
| --- | --- |
| Install the terminal and run your first simulation | [Getting started](https://github.com/Chap0815/ObsidianTerminal/wiki/Getting-Started) |
| Understand TREND, SPOT, FUTURES, CROSS and FUTREND | [Strategies](https://github.com/Chap0815/ObsidianTerminal/wiki/Strategies) |
| Configure the exchange, sizing, mode and optional services | [Configuration](https://github.com/Chap0815/ObsidianTerminal/wiki/Configuration) |
| Understand stopping, closing, restarting and recovery | [Operating safely](https://github.com/Chap0815/ObsidianTerminal/wiki/Operating-Safely) |
| Investigate a startup, health, API or shutdown error | [Troubleshooting](https://github.com/Chap0815/ObsidianTerminal/wiki/Troubleshooting) |
| Update an existing installation | [Updates](https://github.com/Chap0815/ObsidianTerminal/wiki/Updates) |
| Use backtests, capture or optional Ollama analysis | [Research and AI](https://github.com/Chap0815/ObsidianTerminal/wiki/Research-and-AI) |
| Navigate the source and runtime components | [Architecture](https://github.com/Chap0815/ObsidianTerminal/wiki/Architecture) |
| Understand noncommercial use and personal trading permission | [Licensing](https://github.com/Chap0815/ObsidianTerminal/wiki/Licensing) |

## The public defaults

All five strategies start in SIM in the public default configuration. Existing local settings can differ, so inspect the active mode badges before starting a bot. SPOT and FUTURES offer optional Ollama analysis with AI disabled by default. TREND, CROSS and FUTREND are mechanical strategies. Research recorder and L2 capture are also disabled by default.

Stopping a process does not prove that exchange positions are closed. Use the explicit position-close workflow when that is your intention, and verify the result. Keep credentials, private configuration, databases and unreviewed runtime logs out of public reports.

## Source, support and terms

The [versioned manual](https://github.com/Chap0815/ObsidianTerminal/tree/main/manual) lives with the product source. This wiki provides the same guides with wiki navigation. Check your installed build and the [release notes](https://github.com/Chap0815/ObsidianTerminal/blob/main/RELEASE.md) when behavior differs from a current guide.

Use [issues](https://github.com/Chap0815/ObsidianTerminal/issues) for reproducible, sanitized bug reports and consult the [support guide](https://github.com/Chap0815/ObsidianTerminal/blob/main/SUPPORT.md) first. Follow the [security policy](https://github.com/Chap0815/ObsidianTerminal/blob/main/SECURITY.md) for vulnerabilities or sensitive disclosures.

Obsidian is source-available under the [published license](https://github.com/Chap0815/ObsidianTerminal/blob/main/LICENSE), which includes the project's additional personal-trading permission. Public access is not unrestricted commercial permission. The license text is authoritative; the wiki does not create additional rights or warranties.
