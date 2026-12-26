<p align="center"><img src="media/logo.svg" width="88" alt="Dexta logo"></p>
<h1 align="center">Dexta</h1>

<p align="center">
  A financial charting and analysis platform with order flow, options, practice trading, backtesting and an AI copilot,<br>
  which turn it into a full trading workstation that runs on your own computer.
</p>

<p align="center">
  <a href="https://github.com/sh1lll/dexta-app/releases/latest"><img src="media/download.svg" width="350" alt="Download for Mac, Windows and Linux"></a><br>
  <sub>Free for your own use · No account · Bitcoin opens live on first start</sub>
</p>

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/sh1lll/dexta-app@v0.2.0/media/trailer.mp4"><img src="media/preview.webp" width="100%" alt="Silent clip from the Dexta trailer; click for the full trailer with sound"></a><br>
  <a href="https://cdn.jsdelivr.net/gh/sh1lll/dexta-app@v0.2.0/media/trailer.mp4"><b>▶ Watch the full trailer with sound</b></a> (90 seconds)
</p>

## Beyond the trailer

<img src="media/workstation.webp" width="100%" alt="A live chart with a volume profile, Bollinger bands and cumulative delta, beside a watchlist, headlines and risk limits">

<br>

<img src="media/windows.webp" width="100%" alt="Three Dexta windows: a volatility surface, the payoff of an iron condor and a 3D order book">

*A volatility surface, an iron condor's payoff and the order book in 3D.*

<table>
  <tr>
    <td width="50%"><img src="media/funnel.webp" alt="The day's moves of the largest coins, by sector, with the strongest and weakest"></td>
    <td width="50%"><img src="media/lab.webp" alt="Strategy lab: six bred strategies, graded on data they were not trained on; most fail"></td>
  </tr>
  <tr>
    <td><b>Crypto funnel.</b> The top 100 coins: who leads, who lags and which sector is behind it.</td>
    <td><b>Strategy lab.</b> Breeds strategies, then grades them on data they never saw. Most fail, and it says why.</td>
  </tr>
</table>

<br>

<img src="media/backgrounds.webp" width="100%" alt="Two charts, one over a picture of a sunset and one over a video">

*Put a picture, GIF or video behind your chart.*

## Everything inside

| Area | What you get |
|---|---|
| **Charts** | 30 types you can combine · second, tick, volume, range and Renko bars · up to 16 at once, in your own grid · compare symbols · spreads and formulas such as `NQ-2*ES` · log, percent and inverted scales · any time zone or session · saved workspaces · pictures and video of your chart |
| **Drawing** | 80 tools: Fibonacci, Gann, pitchforks, Elliott waves, patterns, position planner, notes · magnet · object list · undo |
| **Indicators** | 350, from moving averages to market structure, automatic harmonics and session levels |
| **Order flow** | Footprint · depth heatmap · DOM · tape · delta · volume and market profile · icebergs, sweeps, absorption and pulled orders · order-by-order (Level 3) data where the feed has it · queue, tape speed and book imbalance · microprice, OFI and VPIN · large-trade signals · a decision panel that shows its reasons |
| **Options** | Gamma, delta, vanna and charm exposure · levels on the chart · volatility surface · strategy payoffs |
| **Markets** | Stocks, funds, indices, futures, forex and crypto · watchlists · screener · heatmap · breadth · news · earnings and economic calendars · yields · company filings · futures positioning · correlation · seasonality · economic data · supply and demand zones · crypto liquidations and open interest |
| **Practice** | As many accounts as you like · 11 order types, brackets and OCO · trade from the chart, DOM or hotkeys · macros · trade copier · prop-firm rules and payouts |
| **Replay** | Step or play any recorded day · trade it · bookmarks · random day with the date hidden · video of any trade |
| **Risk** | Daily and weekly limits · lockouts · risk preview before an order · news guard · pre-trade checklist |
| **Journal** | Statistics, calendar, notes and tags · seven layouts · your habits after wins and losses · Monte Carlo · built-in lessons |
| **Strategies** | Backtester with costs · optimizer · strategy lab · test a trade you drew · if-this-then-that rules |
| **Scripts** | Dexta's own language · paste Pine Script, thinkScript or EasyLanguage · write JavaScript, Python, C++, C# or Java · plug-ins |
| **Copilot** | Reads the chart, writes scripts, runs the app · copies a look or indicator from a picture · asks before it trades or deletes · undo · uses your own Claude, OpenAI or other key, Claude Code, Codex, or a local model · works with your own AI apps through MCP |
| **Alerts** | On prices, drawings and scripts · sound, voice, push, Telegram, Discord and webhooks |
| **Your look** | 50+ themes · glass, neon, paper, clay and pixel panels · fonts, candles, cursors and custom sounds · move any button · edit any menu · command palette and shortcuts · screen-reader and keyboard use · color-blind colors · share your look |
| **Devices** | Your computer is the home; phones, tablets and other computers open the same workspace from it · panels in their own windows · PIN lock |
| **Data** | Always-on recorder · import and export · backup · gaps marked, not hidden |

## Data and brokers

- **Free, without an account:** live crypto with order books. Stocks, indices, futures and forex are 10 to 15 minutes late.
- **With your own account:** real-time data, including the futures order book.
- **Brokers:** more than 25 connections, including Tradovate, ProjectX, Rithmic, Interactive Brokers, Schwab, tastytrade, Alpaca, OANDA,
  Kraken and Coinbase. Most have only been tested on simulated servers, so start with a demo account. Real orders are off until you turn them on.
- **Private:** your data stays on your computer. There is no Dexta server. An online AI model or a broker sees only what you use it for.

> [!WARNING]
> Trading is risky and you can lose more than you put in. Dexta is software, not advice, and has no warranty. Prices can be late, missing
> or wrong. With a real account, keep your broker's own platform within reach.

## Install

| Computer | [Latest release](https://github.com/sh1lll/dexta-app/releases/latest) | First start |
|---|---|---|
| Mac, M1 or later | `Dexta-<version>-arm64.dmg` | Drag to Applications and open. Then System Settings › Privacy & Security › **Open Anyway** |
| Mac, Intel | `Dexta-<version>.dmg` | Same as above |
| Windows, 64-bit | `Dexta-Setup-<version>.exe` | **More info** › **Run anyway** |
| Linux, 64-bit | `Dexta-<version>.AppImage` | Allow it to run (`chmod +x`), then open it |

Mac and Windows warn you because Dexta is not code-signed yet. Continue only if you downloaded it here. Then choose
**Make this computer the home**.

<details>
<summary>Check the file first</summary>

<br>

Compare its SHA-256 with `SHA256SUMS` on the release page: `shasum -a 256 <file>` on a Mac, `Get-FileHash <file>` in PowerShell.

</details>

**Found a problem?** Open an [issue](https://github.com/sh1lll/dexta-app/issues). Issues are public, so never post passwords, keys or account numbers.

<sub>© 2026 Dexta. All rights reserved. Free to use yourself; do not copy, share or resell it. Share this page instead of the file.
[License](LICENSE). Dexta is independent and not affiliated with the companies named here.</sub>
