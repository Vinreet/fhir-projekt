# FHIR-Projekt: Patientendaten laden und Datenqualität prüfen

Eigenprojekt: Synthetische Patientendaten im FHIR-Format mit Python lesen, in eine SQL-Datenbank laden und auf Datenqualität prüfen.

Personal practice project: read synthetic FHIR patient data with Python, load it into an SQL database and check its quality.

**[Bericht (PDF, Deutsch)](Bericht_Datenqualitaet.pdf)** | **[Notebook (English)](01_fhir.ipynb)**

## Ergebnisse / Key findings

- 4 von 650 Blutdruckmessungen sind unmöglich (diastolisch höher als systolisch) / 4 of 650 blood pressure measurements are impossible (diastolic higher than systolic)
- 2 Patienten haben zur selben Zeit zwei verschiedene Kreatininwerte / 2 patients have two different creatinine values at the same time
- 7 HbA1c-Werte unter 3 % sind fraglich / 7 HbA1c values below 3 % are questionable
- 8 Tests haben zwei verschiedene Einheiten / 8 tests use two different units
- Viele Einträge in „Condition“ sind keine Diagnosen, zum Beispiel „Full-time employment“ / many "Condition" entries are not diagnoses, for example "Full-time employment"

## Vorgehen / Approach

1. **Lesen / Read:** 108 FHIR-Dateien (JSON) mit Python öffnen / open 108 FHIR files (JSON) with Python
2. **Tabellen / Tables:** vier Tabellen mit pandas erstellen / build four tables with pandas
3. **Datenbank / Database:** Tabellen in SQLite laden / load the tables into SQLite
4. **Fragen / Questions:** häufigste Krankheiten und Blutdruck mit SQL auswerten / analyse common diseases and blood pressure with SQL
5. **Datenqualität / Data quality:** Vollständigkeit, Plausibilität, Widersprüche und Einheiten prüfen / check completeness, plausibility, contradictions and units

## Tabellen / Tables

| Tabelle / Table | Inhalt / Content | Zeilen / Rows |
|---|---|---|
| `patient` | Personen / people | 108 |
| `encounter` | Besuche und Aufenthalte / visits and stays | 3.307 |
| `condition` | Diagnosen und Befunde (SNOMED CT) / diagnoses and findings | 2.351 |
| `observation` | Messwerte (LOINC) / measurements | 29.146 |

## Dateien / Files

```
01_fhir.ipynb                Notebook mit Code und Ergebnissen
Bericht_Datenqualitaet.pdf   Bericht
data/synthea_fhir.zip        synthetische FHIR-Daten
README.md
```

Das Notebook erstellt die Datenbank `data/fhir.db` selbst. / The notebook creates the database `data/fhir.db` itself.

## Werkzeuge / Tools

Python 3.11 (pandas), SQL (SQLite), Jupyter, VS Code, GitHub.
Code und Texte sind mit Unterstützung eines KI-Assistenten (Claude) entstanden. / Code and texts were created with the help of an AI assistant (Claude).

## Datenquelle / Data source

Erzeugt mit [Synthea](https://github.com/synthetichealth/synthea). Alle Personen sind erfunden, es sind keine echten Patientendaten.

Generated with [Synthea](https://github.com/synthetichealth/synthea). All people are invented, no real patient data is used.
