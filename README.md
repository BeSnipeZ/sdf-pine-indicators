<p align="center"><img src="assets/sdf-logo.png" width="96" alt="SDF."></p>

<h1 align="center">SDF Pine Indicators</h1>

<p align="center"><em>Sense. Decide. Function.</em><br>
Two TradingView indicators for ICT-style intraday trading on index futures, by <a href="https://github.com/BeSnipeZ">BeSnipeZ</a>.</p>

---

## Ultimate ICT [SDF] v1 — `ultimate-ict.pine`

Four popular ICT studies in one script, so one indicator slot does the work of four.
Every part can be switched on and off on its own, like the originals.

| Part | Based on | Switch |
|---|---|---|
| Killzone boxes (Asia, London, NY AM, NY lunch, NY PM) | ICT Killzones & Pivots [TFO] | *Killzones → Show boxes* |
| Session pivots, day / week / month high, low, mid | ICT Killzones & Pivots [TFO] | *Pivots & levels* |
| Opening prices and timestamps NY Open (09:30) / Midday (12:00) / Close (16:00) / Midnight (00:00, off by default) | ICT Killzones & Pivots [TFO] | *Opening prices*, *Timestamps* |
| Equal highs / lows | Equal Highs and Lows (OutofOptions) | *Show equal highs/lows* |
| Equal highs / lows from higher timeframes (M30, H1, H4, D by default), e.g. on a 1-minute chart | new | *Equal highs & lows (HTF)* |
| CISD levels | MSL- CISD | *CISD → Show levels* |
| CISD from higher timeframes (M15, H1, H4, D by default) | new | *CISD (HTF)* |
| Order blocks from higher timeframes (H1, H4, D pre-selected, M15 available) | new | *Show HTF order blocks* (off by default) |
| FVG / iFVG on up to five timeframes | FVG/iFVG (Nephew_Sam_), rebuilt | *Show FVG*, one switch per timeframe; *Show iFVG* (off by default), *iFVG only from timeframe* (default 1h) |
| SMT divergence against the partner index in the same contract month (NQZ2026 with ESZ2026, MNQ with MES), labelled **SMT long / SMT short** | new | *Show SMT*, *Same contract month as the chart* |
| Consolidation ranges as white boxes (10 bars within 0.8 x the average 10-bar band and going nowhere; the box holds until a close outside it) | new | *Show consolidation* |

**Display only.** Ultimate draws levels and zones; it gives no entry signals. The settings are numbered 0 to 11
in the order the parts appear, and every group starts with its own on/off switch.

**Every look is adjustable.** *0 · General* sets the text size of every label (Tiny / Small / Normal / Large), the line
width of every line and the label text colour. Each part has its own colours, a line style (solid / dashed / dotted)
where it draws lines and a switch for its labels; opening lines and timestamps have one colour each. The SDF signature
always sits at the bottom center.

**Higher-timeframe levels** (each on up to four timeframes, one switch each) have a master switch per group plus one switch per timeframe:

| Level | Rule | Removed when |
|---|---|---|
| HTF EQH / EQL | two swing highs (lows), 2 bars each side, within 0.1 × ATR(14), not traded through in between | price trades through |
| HTF CISD | a candle closes above the open of the first candle of the last down run (bullish; bearish mirrored), and that run made the lowest low of the last 10 bars. The waiting level is dotted and only shown while a close through it would count; a confirmed one is frozen and labelled ▲ / ▼ | the last 3 per side are kept |
| HTF order block | the last down candle before a candle that closes above its high (bullish), the last up candle before a close below its low (bearish) | a chart candle closes through the far side |
| iFVG | an FVG that a candle of its own timeframe closed through; it flips colour, gets a dashed border and is labelled e.g. `1h iFVG` (a bullish gap closed below acts as resistance) | a candle of its timeframe closes back through the far side |

Alerts (create one alert on *Any alert() function call*): confirmed HTF CISD (`15m CISD bullish at …`), swept HTF
EQH/EQL (`Swept 30m EQH …`), broken session pivots and SMT.

**No repainting.** Decisions use confirmed bars only; higher timeframes are requested with `[1]` and
`lookahead_on`.

**Readable on light charts.** On-chart text (CISD, SMT, opening prices, R results) is dark, so it reads
on light or beige chart backgrounds as well as dark ones.

## Trade Checklist [SDF] v1 — `trade-checklist.pine`

An entry checklist as a table in the corner of the chart. Made to sit on the ES chart next to Ultimate on NQ: on ESZ2026 every
auto check reads NQZ2026 (switch *Check the Nasdaq contract on an ES chart*).


- **Setup** — trade with bias, BE level, sweep, displacement, leg FVG closed (IFVG), FVG reaction,
  FVG size, bar count. Manual ticks, plus automatic checks (marked ⚙) where a rule can be measured.
- **Targets** — all measured automatically, in the trade direction (above price for a long, below for a short),
  and only while untaken:

  | Target | Rule |
  |---|---|
  | Equal H/L | two swing highs (lows) on M15 within 0.1 ATR |
  | Session H/L | Asia or London high (low) after the session closed |
  | News H/L | high (low) of the candle an H/M event falls into, e.g. the 08:30 CPI / PPI candle |
  | HTF swing point | swing high (low) on H1, 2 bars each side |
  | HTF order block | H1: last up candle before a close below its low (bearish OB), and the mirror for bullish |
  | HTF FVG | open fair value gap on M15, H1 or H4 |

  Every level is also in the data window, so each check can be verified on the chart.
- **Score** — 9 points, shown as a bar, with the direction (▲ LONG / ▼ SHORT).
- **SMT** — against the partner index in the chart's own contract month (ESZ2026 with NQZ2026), says long or short and whether it matches the sweep.
- **News** — USD events (Berlin time, same format as ForexFactory), a red lock window before and after
  high and medium impact events, holidays in grey.
- **Style** — position, text size (tiny to large), glass transparency, colours for headings, met and not met, and a
  switch for each section (targets, SMT, news). Hidden news still lock the title around H/M events. The SDF signature
  is always the last row.

News list format, one event per line:

```
2026-12-10 14:30 H CPI m/m
2026-12-10 20:00 H FOMC Statement
2026-12-25 00:00 G Christmas Day
```

`H` = high, `M` = medium, `G` = holiday (whole day, no lock).

## Changes

Versions count from 1.0 on 08.12.2026 (TradingView's own counter keeps running).

- **Version 1.4 (29.12.2026)** — Ultimate (TradingView 13.0): each opening line has its own switch, and a midnight open
  line (00:00 New York time, off by default) is new. Checklist (TradingView 8.0): *FVG reaction* no longer ticks on the
  bar that creates the gap; it needs a later bar that taps the gap and closes outside it.
- **Version 1.3 (14.12.2026)** — Ultimate (TradingView 12.0) and Checklist (TradingView 7.0): the SDF signature is always
  shown at the bottom; its on/off and position inputs are gone. Ultimate: unused internal code removed (session and
  period levels were collected for sweeps the public version never shows). Drawings unchanged.
- **Version 1.2 (13.12.2026)** — Ultimate (TradingView 11.0): a range that restarts after a short poke out is one
  consolidation box instead of 2-3 overlapping ones; SMT compares with the partner's extreme over the pivot window, so a
  swing one or two bars off still counts; higher-timeframe equal highs/lows tolerance 0.1 -> 0.05 x ATR. Checklist
  (TradingView 6.0): equal highs/lows tolerance 0.1 -> 0.05 x ATR.
- **Version 1.1 (08.12.2026)** — Ultimate (TradingView 10.0): new group *0 · General* (text size, line width, label
  text colour), line styles, colours and label switches for every part, signature position. Checklist (TradingView 5.0):
  section switches, colours, large text. Logic unchanged in both.
- **Version 1.0 (08.12.2026)** — Ultimate (TradingView 9.0): display only, settings numbered 1 to 11, every group starts with
  an on/off switch. Checklist (TradingView 4.0): on an ES chart every auto check reads the Nasdaq contract of the same month
  (ESZ2026 -> NQZ2026, MES -> MNQ), so Ultimate on NQ and the checklist on ES judge the same contract; SMT compares NQ with
  the ES chart.

Before 1.0:

- **Checklist 3.0 (08.12.2026)** — SMT compares with the same contract month as the chart.
- **v1, update 7 (08.12.2026, TradingView version 8.0)** — Ultimate: higher-timeframe EQH/EQL and waiting CISD labels ride at
  the last bar, so they stay in view.
- **v1, update 6 (08.12.2026, TradingView version 7.0)** — Ultimate: order block labels sit at the right edge so they stay visible.
- **v1, update 5 (08.12.2026, TradingView version 6.0)** — Ultimate: order blocks and iFVGs off by default; SMT compares with
  the partner index in the chart's own contract month (NQZ2026 with ESZ2026) instead of the continuous ES1!.
- **v1, update 4 (08.12.2026, TradingView version 5.0)** — Ultimate: consolidation is measured against its own timeframe
  (10-bar band at most 0.8 x its 100-bar average, efficiency ratio at most 0.2), so small ranges on 1m show up; signals are
  off by default and their label shows entry, stop and target; the iFVG switch is called *Show iFVG*.
- **v1, update 3 (08.12.2026, TradingView version 4.0)** — Ultimate: consolidation is found 5 to 10 bars earlier
  (10 bars / 1.0 ATR instead of 20 / 1.5; the box holds while closes stay inside it); iFVGs only from 1h up by default;
  London killzone is yellow so it no longer reads as a bearish FVG.
- **v1, update 2 (07.12.2026, TradingView version 3.0)** — Ultimate: equal highs/lows, CISD and order blocks on up to
  four higher timeframes at once (defaults M30/H1/H4/D, M15/H1/H4/D, H1/H4/D); confirmed CISDs keep the last 3 per
  side; FVGs closed through on their own timeframe stay as inverse FVGs (iFVG) until closed back through.
- **v1, update 1 (07.12.2026, TradingView version 2.0)** — Ultimate: higher-timeframe EQH/EQL, CISD and order blocks with alerts; labels
  spelled out (NY Open, Midday, Close, London, NY AM). Checklist: higher-timeframe FVG and equal highs/lows keep
  every open level (before, a newer one replaced an older open one); session and FVG targets in the data window.
- **v1 (07.12.2026, TradingView version 1.0)** — first public release.

## Install

1. Open the Pine Editor in TradingView and create a new indicator.
2. Paste the contents of `ultimate-ict.pine` or `trade-checklist.pine`, save, *Add to chart*.
3. Adjust the switches and colors in the indicator settings.

Built and tested on MNQ / NQ 1-minute charts; it runs on any symbol and timeframe.

## Credits

- **TFO** — ICT Killzones & Pivots, ported line by line (MPL 2.0).
- **OutofOptions** — Equal Highs and Lows, ported line by line.
- **MSL** — MSL- CISD, ported line by line.
- **Nephew_Sam_** — FVG/iFVG is closed source; this part is an independent rebuild from its visible
  behaviour, no code was copied.

## Disclaimer

For education and research. Not financial advice. The stats table is in-sample on the loaded chart
bars only; it is not a backtest and no promise of future results.

## License

[Mozilla Public License 2.0](LICENSE)

---

<p align="center"><strong>SDF.</strong> · Sense. Decide. Function. · © BeSnipeZ</p>
