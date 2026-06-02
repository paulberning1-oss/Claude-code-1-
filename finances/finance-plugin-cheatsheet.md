# Finance Plugin Cheat Sheet (Python)
> Für Einsteiger | Fokus: ETFs & Einzelaktien

Dieses Cheat Sheet zeigt die wichtigsten Python-Pakete für private Anleger.
Da aktuell keine Finance-Pakete installiert sind, findest du hier auch die
Installationsbefehle.

---

## Pakete installieren

```bash
pip install yfinance pandas matplotlib mplfinance ta
```

> **Hinweis:** `pandas-ta` ist nicht mehr mit Python 3.11 kompatibel.
> Als Ersatz wird `ta` verwendet — es bietet dieselben Indikatoren, aber mit einer etwas anderen Syntax (siehe Abschnitt 5).

---

## 1. `yfinance` — Kursdaten kostenlos laden

> Lädt historische und aktuelle Kurs- und Stammdaten direkt von Yahoo Finance.
> Kein API-Key nötig — perfekt für Einsteiger.

| Befehl | Beschreibung | Wann sinnvoll? |
|--------|-------------|----------------|
| `yf.Ticker("MSFT")` | Erstellt ein Ticker-Objekt für eine Aktie oder einen ETF | Immer als erster Schritt, bevor du Daten abrufst |
| `ticker.history(period="1y")` | Lädt Kursverlauf der letzten 12 Monate | Wenn du sehen willst, wie sich eine Position im letzten Jahr entwickelt hat |
| `ticker.history(start="2020-01-01", end="2024-12-31")` | Kursverlauf für einen exakten Zeitraum | Für Vergleiche über einen bestimmten Zeitraum, z. B. Corona-Crash bis heute |
| `ticker.info` | Allgemeine Stammdaten: KGV, Dividende, Sektor, Name ... | Wenn du schnell Kennzahlen zu einer Aktie nachschlagen willst |
| `ticker.dividends` | Alle historischen Dividendenausschüttungen | Um zu sehen, ob und wie regelmäßig eine Aktie Dividende zahlt |
| `ticker.fast_info["lastPrice"]` | Aktueller Kurs als einzelne Zahl | Wenn du nur den aktuellen Preis brauchst, ohne viele Daten zu laden |
| `yf.download(["AAPL","MSFT"], period="6mo")` | Kursdaten für mehrere Wertpapiere gleichzeitig laden | Wenn du mehrere ETFs oder Aktien im Portfolio vergleichen möchtest |

**Beispiel: Aktienkurs der letzten 6 Monate laden**
```python
import yfinance as yf

ticker = yf.Ticker("VOO")          # VOO = Vanguard S&P 500 ETF
df = ticker.history(period="6mo")  # Letzte 6 Monate
print(df[["Close"]].tail(5))       # Die letzten 5 Handelstage
```

**Tipp:** ETF-Kürzel funktionieren genauso wie Aktien-Kürzel.
Bekannte ETFs: `VOO` (S&P 500), `IWDA.AS` (MSCI World, Amsterdam), `EUNL.DE` (MSCI World, Xetra)

---

## 2. `pandas` — Daten auswerten und berechnen

> Die Grundlage für fast jede Datenanalyse in Python.
> Stellt dir Tabellen (sogenannte DataFrames) zur Verfügung, mit denen du rechnen,
> filtern und zusammenfassen kannst.

| Befehl | Beschreibung | Wann sinnvoll? |
|--------|-------------|----------------|
| `df.head(10)` | Zeigt die ersten 10 Zeilen an | Schneller Blick auf die Daten nach dem Laden |
| `df["Close"].mean()` | Berechnet den Durchschnittskurs | Um den mittleren Kurs über einen Zeitraum zu verstehen |
| `df["Close"].pct_change()` | Tägliche prozentuale Veränderung | Tagesrenditen berechnen — Basis für Risikoanalysen |
| `df["Close"].cumsum()` | Kumulierte Summe | Nicht direkt für Kurse, aber z. B. für kumulierte Renditen |
| `df["Close"].rolling(50).mean()` | Gleitender Durchschnitt über 50 Tage | Trend erkennen: Liegt der Kurs über dem 50-Tage-Schnitt? → Aufwärtstrend |
| `df.resample("ME").last()` | Daten auf Monatsende zusammenfassen | Monatsrenditen berechnen statt täglicher Daten |
| `df.dropna()` | Zeilen mit fehlenden Werten entfernen | Datenpflege, bevor du berechnest |
| `df.describe()` | Statistik-Zusammenfassung (Min, Max, Ø ...) | Schnelle Übersicht über die Streuung von Kursen |

**Beispiel: Monatliche Renditen berechnen**
```python
import yfinance as yf

df = yf.Ticker("IWDA.AS").history(period="2y")
monthly = df["Close"].resample("ME").last()
returns = monthly.pct_change().dropna() * 100  # In Prozent
print(returns.round(2))
```

**Warum wichtig?** Tägliche Schwankungen bei ETFs sind normal und harmlos.
Monatliche Renditen zeigen dir das große Bild besser.

---

## 3. `matplotlib` — Einfache Diagramme zeichnen

> Das Standard-Diagramm-Paket in Python. Damit kannst du Kursverläufe,
> Renditen oder Vergleiche visualisieren.

| Befehl | Beschreibung | Wann sinnvoll? |
|--------|-------------|----------------|
| `plt.plot(df["Close"])` | Einfaches Liniendiagramm des Kursverlaufs | Grundlegendste Visualisierung eines Wertpapiers |
| `plt.title("Kurs VOO")` | Titel über dem Diagramm | Immer setzen, damit du später weißt, was du dir anschaust |
| `plt.xlabel("Datum")` / `plt.ylabel("Kurs (USD)")` | Achsenbeschriftungen | Für verständliche, saubere Diagramme |
| `plt.legend()` | Legende einblenden (bei mehreren Linien) | Wenn du mehrere ETFs im selben Diagramm vergleichst |
| `plt.savefig("kurs.png")` | Diagramm als Bild speichern | Um Charts in Präsentationen oder Notizen zu übernehmen |
| `plt.show()` | Diagramm anzeigen | Am Ende jedes Plot-Abschnitts |

**Beispiel: Kursverlauf und 200-Tage-Linie vergleichen**
```python
import yfinance as yf
import matplotlib.pyplot as plt

df = yf.Ticker("IWDA.AS").history(period="3y")
plt.figure(figsize=(12, 5))
plt.plot(df["Close"], label="MSCI World (IWDA)")
plt.plot(df["Close"].rolling(200).mean(), label="200-Tage-Ø", linestyle="--")
plt.title("MSCI World ETF – Kursverlauf")
plt.legend()
plt.tight_layout()
plt.savefig("msci_world.png")
plt.show()
```

**Tipp:** Die 200-Tage-Linie ist eine der bekanntesten Orientierungshilfen.
Liegt der Kurs dauerhaft darüber, gilt das als positives Zeichen.

---

## 4. `mplfinance` — Profi-Kerzencharts

> Erstellt klassische Finanzcharts mit Candlesticks (Kerzen), Volumen
> und gleitenden Durchschnitten — wie sie auf Finanzplattformen zu sehen sind.

| Befehl | Beschreibung | Wann sinnvoll? |
|--------|-------------|----------------|
| `mpf.plot(df, type="candle")` | Kerzenchart zeichnen | Wenn du Tages- oder Wochenkursbewegungen analysieren willst |
| `mpf.plot(df, type="line")` | Einfacher Linienchart | Für langfristige Übersichten ohne Detail-Rauschen |
| `mpf.plot(df, type="candle", volume=True)` | Kerzenchart + Handelsvolumen | Volumen zeigt, wie stark ein Kursanstieg oder -rückgang "bestätigt" ist |
| `mpf.plot(df, mav=(50, 200))` | Gleitende Durchschnitte einblenden | Trend auf einen Blick erkennen |
| `mpf.plot(df, savefig="chart.png")` | Chart als Datei speichern | Für Dokumentation oder den Vergleich über Zeit |

**Beispiel: Kerzenchart der letzten 3 Monate**
```python
import yfinance as yf
import mplfinance as mpf

df = yf.Ticker("AAPL").history(period="3mo")
mpf.plot(
    df,
    type="candle",
    volume=True,
    mav=(20, 50),
    title="Apple – Kerzenchart",
    style="yahoo",
)
```

**Was sind Kerzen?**
Jede Kerze zeigt Eröffnungs-, Schluss-, Hoch- und Tiefstkurs eines Tages.
- Grüne Kerze = Kurs stieg an diesem Tag
- Rote Kerze = Kurs fiel an diesem Tag

---

## 5. `ta` — Technische Indikatoren berechnen

> Berechnet technische Indikatoren direkt auf pandas-Spalten.
> Technische Indikatoren helfen, Trends und mögliche Wendepunkte zu erkennen.
> **Wichtig:** Als Langzeit-ETF-Investor brauchst du diese seltener —
> sie sind eher für aktives Trading relevant.

| Befehl | Beschreibung | Wann sinnvoll? |
|--------|-------------|----------------|
| `ta.trend.sma_indicator(df["Close"], 200)` | Simple Moving Average (Gleitender Ø) | Langfristigen Trend eines ETF oder einer Aktie einschätzen |
| `ta.trend.ema_indicator(df["Close"], 50)` | Exponential Moving Average (gewichteter Ø) | Reagiert schneller auf aktuelle Kursbewegungen als SMA |
| `ta.momentum.rsi(df["Close"], 14)` | Relative Strength Index (0–100) | Ist eine Aktie überkauft (>70) oder überverkauft (<30)? |
| `ta.trend.macd(df["Close"])` | MACD-Linie – Moving Average Convergence Divergence | Trendwechsel erkennen: Signal-Linie kreuzt MACD-Linie |
| `ta.trend.macd_signal(df["Close"])` | MACD-Signal-Linie | In Kombination mit `macd()`: Kreuzung zeigt möglichen Trendwechsel |
| `ta.volatility.bollinger_hband(df["Close"])` | Oberes Bollinger Band | Kurs nahe dem oberen Band → mögliche Überbewertung |
| `ta.volatility.bollinger_lband(df["Close"])` | Unteres Bollinger Band | Kurs nahe dem unteren Band → mögliche Unterbewertung |

**Beispiel: RSI für einen ETF berechnen**
```python
import yfinance as yf
import ta

df = yf.Ticker("IWDA.AS").history(period="1y")
df["RSI"] = ta.momentum.rsi(df["Close"], window=14)
print(df[["Close", "RSI"]].tail(10))
```

**Beispiel: Alle gängigen Indikatoren auf einmal hinzufügen**
```python
import yfinance as yf
import ta

df = yf.Ticker("IWDA.AS").history(period="1y")
df = ta.add_all_ta_features(
    df, open="Open", high="High", low="Low", close="Close", volume="Volume"
)
print(df.columns.tolist())  # Zeigt alle berechneten Spalten
```

**Was sagt der RSI?**
- RSI > 70 → Aktie/ETF gilt als "überkauft" → manche Anleger warten auf einen Rückgang
- RSI < 30 → gilt als "überverkauft" → manche sehen das als Kaufgelegenheit
- Als Buy-and-Hold-ETF-Investor reicht es, den RSI ab und zu zu checken

---

## Zusammenfassung: Welches Paket wofür?

| Ich möchte ... | Paket |
|---------------|-------|
| Kursdaten für einen ETF oder eine Aktie laden | `yfinance` |
| Daten filtern, berechnen, Renditen ausrechnen | `pandas` |
| Einfachen Kursverlauf als Diagramm anzeigen | `matplotlib` |
| Professionelle Kerzencharts erstellen | `mplfinance` |
| RSI, MACD oder andere Indikatoren berechnen | `ta` |

---

## Empfohlene Lernreihenfolge für Einsteiger

1. `yfinance` → Daten laden (10 Minuten zum Einstieg)
2. `pandas` → Kurse analysieren und Renditen berechnen
3. `matplotlib` → Ergebnisse visualisieren
4. `mplfinance` → schönere Finanzcharts
5. `pandas-ta` → technische Indikatoren (optional, wenn Interesse geweckt)

---

*Letzte Aktualisierung: 2026-06-02*
