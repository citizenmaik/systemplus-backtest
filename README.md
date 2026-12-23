# systemplus-backtest

Tageskerzen für den System+-Backtest: alle US-Aktien an Nasdaq und NYSE, die seit 2018
die Grundfilter erfüllt haben – automatisch per GitHub Actions und yfinance.

## Was passiert wann

| Lauf | Zeit (UTC) | Inhalt |
|---|---|---|
| Mo–Fr | 22:17 | letzter Monat für alle Universum-Titel, anhängen |
| Sonntag | 06:43 | Vollaufbau: anhängen wie Mo–Fr, dazu Kandidatenliste neu, neue Titel mit Historie ab 2018 aufnehmen, Sektor/Float |
| manuell | – | Actions → update-data → Run workflow → `full` oder `incremental` |

Ist noch kein Datensatz da, macht auch der tägliche Lauf einen Vollaufbau (Kurse ca. 10 Min., Metadaten ca. 30 Min.).

## Universum

1. Kandidaten: alle Stammaktien aus den Nasdaq-Trader-Symbolverzeichnissen (Nasdaq + NYSE),
   ohne ETFs, Fonds, SPACs, Optionsscheine, Units, Rechte, Vorzugsaktien.
2. Aufnahme: an mindestens 20 Tagen seit 2018 Rohkurs > 5 USD und Ø-Volumen(30) ≥ 1 Mio.
3. **Wer einmal drin ist, bleibt drin** – auch nach Delisting. Ab dem ersten Lauf
   wächst so ein Datensatz ohne Survivorship-Lücke heran.

Plus Benchmarks (SPY, QQQ, QQQE, RSP, IWM, die 10 SPDR-Sektor-ETFs) und alle Titel aus `cohorts.csv`, auch wenn sie die Filter nicht erfüllen.

## Dateien

| Datei | Inhalt |
|---|---|
| `data/ohlcv/<Aufnahmedatum>/YYYY-MM.parquet` | **Rohkurse** wie damals gehandelt: date, ticker, open, high, low, close, volume |
| `data/splits.csv` | Splits (ticker, date, ratio) – Bereinigung passiert erst beim Laden |
| `universe/universe.csv` | Ticker, Name, Börse, aufgenommen am, zuletzt gelistet, Tage mit erfüllten Grundfiltern |
| `universe/cohorts.csv` | Herkunft: `handverlesen`, `zufall`, sonst `neu` |
| `data/meta.csv` | Sektor, Branche, Market Cap, Float – **Stand Abruf, nicht point-in-time** |
| `data/quality.csv` | Prüfung je Ticker, `status` ok / warn / bad |
| `data/last_run.json` | Ergebnis des letzten Laufs |

Warum Rohkurse: Ein Split ändert dann nur `splits.csv`, nicht die gespeicherte Historie.
Und der Filter „Kurs > 5“ prüft den echten damaligen Kurs.

Warum Ordner je Aufnahmedatum: Neue Titel landen in einem eigenen kleinen Ordner, statt
alle bestehenden Monatsdateien zu verändern. Täglich ändert sich nur der laufende Monat –
die Git-Historie wächst so um wenige MB pro Woche statt um den ganzen Datensatz.

## Laden im Backtest

```python
import sys; sys.path.insert(0, "scripts")
from load import load

df = load(start="2019-01-01")             # bereinigt + point-in-time-Filter
df = load(cohorts=["zufall", "neu"])      # ohne die handverlesenen Titel
signals = df[df.base_ok & df.atr_ok]      # Grundfilter am jeweiligen Tag
```

Spalten: bereinigtes OHLCV, `raw_close`, `raw_volume`, `bar_no`, `avgvol30`, `dollarvol30`,
`atr_pct`, `base_ok`, `atr_ok`, `cohort`, `quality`, `sector`, `industry`, `float_pct`.

## Grenzen

- Titel, die **vor dem ersten Lauf** delistet wurden, fehlen. Ganz sauber geht das nur mit
  einer survivorship-freien Quelle (z. B. Norgate Data).
- Market Cap und Float gibt es nur mit heutigem Stand. Im Backtest dient `dollarvol30` als Ersatz.
- yfinance ist inoffiziell. Bei Drosselung holt der nächste Lauf fehlende Titel nach.

## Merkpunkte V4.2-Bericht

- **Earnings-Sperre am Datenende (behoben 28.11.2026):** `earn_since(..., until=True)` in
  `backtest/v42_report.py` zählte jeden Earnings-Termin nach dem letzten Kurstag als „nächster
  Handelstag“. Die Sperre „1–2 Tage vor Earnings“ hat dadurch jedes Signal der letzten zwei
  Kurstage verworfen (z. B. PLTR, NWL, EAT am 27.11.2026). Künftige Termine werden jetzt über
  NYSE-Börsentage hinter dem Datenende gezählt (`_nyse_days`).
- **Prüfen bei jedem Bericht:** Neue Datumsregeln immer auch am **letzten Kurstag** testen.
  Daten jenseits des Kurskalenders (künftige Earnings, Feiertage) nie per `searchsorted` auf den
  Kalender legen, ohne das Ende abzufangen. Signale des letzten Tages gegen eine Rechnung ohne die
  neue Regel vergleichen; fehlen dort plötzlich alle, ist es ein Randfehler, kein Marktbild.

- **Earnings-Termine ohne Uhrzeit (behoben 10.12.2026):** Yahoo liefert sie als 00:00 UTC,
  `scripts/earnings.py` speichert sie in New Yorker Zeit, also 19:00 (EST) bzw. 20:00 (EDT) am
  Vortag (686 Termine). `earn_since` legte den Reaktionstag dadurch einen Tag zu früh. Beispiel NTAP:
  Meldung 01.12.2026 nach Schluss, Yahoo „30.11. 19:00“, Backtest-Entry am 09.12. (Tag 6 statt 5),
  den der Pine-Indikator korrekt sperrte. Jetzt: Folgetag, Meldung nach Börsenschluss (wie
  TradingView). Auswirkung: nur dieser eine Trade, CAGR/DD unverändert (25,6 % / −17,0 %).

- **Leere Yahoo-Antworten in `meta.csv` (behoben 28.11.2026):** Der *full*-Lauf vom 28.11.
  holte 1.500 Einträge neu, Yahoo lieferte ohne Fehlermeldung leere Daten, und `scripts/meta.py`
  überschrieb damit die alten Werte (Market Cap fehlte bei 1.514 statt 37 Titeln). Weil der Filter
  „Market Cap > 300 Mio. / Float > 70 % oder unbekannt“ unbekannte Werte durchlässt, kamen
  60 falsche Trades in den Bericht (CAGR 23,9 statt 25,8 %). Behoben: Einträge aus dem Stand vom
  21.11. wiederhergestellt; `meta.py` wertet eine komplett leere Antwort jetzt als Fehler,
  überschreibt nichts und bricht nach 5 in Folge ab.
- **Prüfen nach jedem *full*-Lauf:** Anzahl Titel ohne `marketCap` in `data/meta.csv` (normal
  ~40). Springt sie stark, ist es ein Datenfehler; dann nicht rechnen, sondern Einträge aus dem
  vorigen Commit wiederherstellen. Springt die Tradezahl im Bericht ohne Regeländerung, zuerst
  `git diff` auf `data/meta.csv` ansehen.

## SMA 9/21 statt 10/20 (seit 23.12.2026)

Schnelle SMA 9 (Entry-Bedingung, SL, ATR-Multiple, Fail, TP1), langsame SMA 21 (TP2). Längen:
`fast`/`slow` in `backtest/signals.py`, `fastLen`/`slowLen` in beiden `pine/systemplus_v42*.pine` –
immer gemeinsam ändern. Die Spalten im Backtest heißen weiter `sma10`/`sma20`.

Backtest 2019 bis 21.12.2026 (Lauf vom 23.12.2026; der 22.12. war unvollständig):

| Variante | CAGR | Max. DD | Sharpe |
|---|---|---|---|
| SMA 10/20 (bis 22.12.2026) | 26,3 % | −17,0 % | 1,21 |
| **SMA 9/21** | 29,6 % | −16,7 % | 1,35 |
| SMA 9/20 | 30,3 % | −16,5 % | 1,36 |
| SMA 9/22 | 29,4 % | −17,1 % | 1,33 |
| SMA 8/21 | 28,8 % | −17,7 % | 1,33 |
| SMA 10/21 | 25,9 % | −17,8 % | 1,20 |
| EMA 10/20 | 21,8 % | −21,8 % | 1,04 |
| EMA 9/21 | 22,2 % | −21,1 % | 1,04 |

Vorsicht: an denselben Daten ausgewählt. Die Summe in R ist mit 9/21 nicht höher (289 statt 296 R,
geschlossene Trades); der Vorsprung entsteht über Positionsgröße, Cash-Belegung und Zinseszins.
Ältere Ergebnisse in `backtest/out/v4*.csv` und die Zahlen in den Merkpunkten stammen noch aus 10/20.

## Live-Ablauf V4.2 (ab 01.12.2026, „Weg 1“)

Der Backtest entscheidet mit dem **Schlusskurs des Breakout-Tages** (Box, Gates, Signal). Live gilt
deshalb dieselbe Informationslage, nicht nur die Liste vor Börseneröffnung:

1. **Vor Eröffnung:** Pine Screener `pine/systemplus_v42_screener.pine`, Signal „In Box“ →
   Beobachtungsliste (nur Orientierung, keine Vorauswahl).
2. **Kurz vor Schluss:** Pine Screener kurz vor 15:45 New York starten (MEZ meist 21:45; Ende März
   und Ende Oktober/Anfang November je ca. 1 Woche eine Stunde früher wegen der Zeitumstellung),
   Signal „Breakout heute“, ganzes Universum. **Zeitfenster im Screener (seit 01.12.2026):**
   Breakout-Signale, Treffer und Alarme erst in den letzten 15 Minuten vor Handelsschluss
   (Eingabe „Minuten vor Handelsschluss“, Schluss laut Session, sonst 16:00 New York); vorher und
   nach Schluss bleibt Signal 2 leer. Spalte „Zeitfenster aktiv (1/0)“ zeigt den Zustand.
   **Push-Alarme (seit 04.12.2026) im Chart-Indikator `systemplus_v42.pine`**, ganze Handelszeit,
   kein Zeitfenster: Alarm je Watchlist (V42_NYSE, V42_Nasdaq), Bedingung „System+ V4.2“ →
   „Any alert() function call“, Intervall 1D, Session Regular. Meldet je Titel und Tag höchstens
   einmal: **Entry** (Kurs über Oberkante, Gates ok), **Exit 1** (offene Position, Kurs < SMA9:
   vor 1R Fail 100 %, ab 1R TP1 40 %), **Exit 2** (Kurs < SMA21: TP2 Rest bzw. 100 %). Alles
   Hinweise auf der laufenden Kerze, verbindlich ist der Close. Exits gelten für die Position, die
   der Indikator selbst führt. Der Stop (SMA9 vom Entry-Tag) liegt als Stop-Order beim Broker. Der
   Screener rechnet mit der laufenden Tageskerze: neue Pivot-Tiefs, ATR, 52W-Abstand zum aktuellen Kurs.
3. **Prüfung im Chart-Indikator** `pine/systemplus_v42.pine` (verbindlich), Earnings-Sperre
   0–5 Tage nach / 1–2 Tage vor Earnings beachten, max. 3 Käufe nach niedrigstem ATR-Multiple.
4. **Entry zum Schluss.** MOC-Orders: Annahmeschluss NYSE 15:50, Nasdaq 15:55 New York.

Warum: Nur mit der Liste vor Eröffnung wären 165 von 676 Backtest-Trades nicht handelbar gewesen
(Stand 30.11.2026): 110× wird die Box erst am Breakout-Tag gültig (neues Pivot-Tief hebt die
Unterkante), 74× 52W- bzw. 34× ATR-Gate an der Oberkante verfehlt, Rest Universum/Box. Mit nur
der Vorab-Liste: CAGR 20,8 statt 25,5 %, Max. DD −25,2 statt −17,0 %.

Offen: Prüfen, ob der Pine Screener tagsüber wirklich mit der laufenden Kerze und Echtzeitdaten
rechnet (ohne Echtzeit-Abo für NYSE/Nasdaq ggf. verzögert). Dazu Treffer des Laufs vor Schluss
gegen die Backtest-Signale desselben Tages vergleichen.

## Lokal

```bash
pip install -r requirements.txt
cd scripts
python update.py --mode full    # Vollaufbau
python quality.py
python load.py                   # Kurzübersicht
```
