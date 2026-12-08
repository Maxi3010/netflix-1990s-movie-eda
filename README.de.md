# 🎬 Netflix-Filme der 1990er – EDA

[English](README.md) · **Deutsch**

Dieses Projekt untersucht **Netflix-Filme, die zwischen 1990 und 1999 erschienen sind**.
Ziel ist, echte Datenanalyse zu üben: Filmdaten bereinigen, filtern und auswerten, um zwei Fragen zu beantworten:

1. **Welche Filmlänge kam in den 1990ern am häufigsten vor (Modus)?**
2. **Wie viele kurze Actionfilme (< 90 Minuten) erschienen in den 1990ern?**

Das Projekt gehört zu meinem Weg in die Data Science.

---

## 🛠 Tech Stack

- **Python**
- **pandas**
- **matplotlib**
- **seaborn**
- **Jupyter Notebook**
- **GitHub Codespaces**
- **Git**

---

## ⭐ Funktionen

- Netflix-Datensatz laden und ansehen
- Die unsaubere Text-Spalte `duration` bereinigen
- Filme aus den Jahren **1990–1999** filtern
- Die **häufigste Filmlänge der 1990er** berechnen
- **Kurze Actionfilme (< 90 min)** finden und zählen
- Verteilung der Filmlängen visualisieren
- Die häufigsten Genres der 1990er analysieren
- Übersichtliche Projektstruktur mit `/data` und `/notebooks`

---

## 🔍 Vorgehen

1. **Daten laden**
   Den CSV-Datensatz mit pandas eingelesen und die Struktur mit `.head()`, `.info()` und `.value_counts()` erkundet.

2. **Filme der 1990er filtern**
   Nur Zeilen mit `type == "Movie"` und `release_year` zwischen 1990 und 1999 ausgewählt.

3. **Spalte duration bereinigen**
   Den Text `"123 min"` in die Zahl `123` umgewandelt, damit sich damit rechnen lässt.

4. **Modus berechnen**
   Die häufigste Filmlänge unter den Filmen der 1990er bestimmt (Ergebnis: **94 Minuten**).

5. **Kurze Actionfilme finden**
   Filme gefiltert, bei denen gilt:
   - genre = "Action"
   - duration < 90 Minuten

6. **Visualisierung**
   Ein Histogramm der Filmlängen und ein Balkendiagramm der häufigsten Genres erstellt.

---

## 📚 Was ich gelernt habe

- Unsaubere Daten aus der Praxis bereinigen
- DataFrames mit mehreren Bedingungen filtern
- Mit `.mode()` den häufigsten Wert berechnen
- Zahlen aus Text extrahieren
- Ein Repository übersichtlich strukturieren
- In GitHub Codespaces arbeiten
- Reproduzierbare Notebooks erstellen
- Eine saubere README schreiben

---

## 🚀 Ausführen

### 1. Repository klonen
```bash
git clone https://github.com/Maxi3010/netflix-1990s-movie-eda.git
cd netflix-1990s-movie-eda
```
