# Testprotokoll - Feedback & Testing

**Tester:** Benedict Albrecht, Reik  
**Datum:** 01.06.2026  
**Status:** Laufend

---

## Zusammenfassung

| Bereich | Erfolgsrate | Priorität |
|---|---|---|
| Sign-Up | ~90% | Niedrig |
| GitHub Laden | Funktional | Mittel |
| Template Erstellen | ~50% ohne Lag | Hoch |
| Template Löschen | ~30% direkt | Hoch |
| Template Laden | ~60% ohne Lag | Mittel |
| Parsing Angular | ~90% | Hoch |
| Parsing Python | ~70% | Hoch |
| Parsing TSQL | ~40% | Hoch |
| Repo-Beispiele Laden | Funktional | Niedrig |
| Objektbetrachtung | Funktional | Niedrig |
| Workbench-Ansicht | ~50% (aktuell 0%) | Kritisch |

---

## 1. Sign-Up

### 1.1 Relinking Issue
- **Priorität:** Niedrig
- **Beschreibung:** Beim Sign-Up tritt ein Relinking-Issue auf.
- **Häufigkeit:** Ca. jeder 10. Aufruf betroffen.
- **Verbesserung:** Reduziert von vorher alle 3-4 Aufrufe auf ca. alle 10 Aufrufe.

### 1.2 Username vergessen
- **Priorität:** Niedrig
- **Beschreibung:** Username wird bei Aufrufen gelegentlich nicht beibehalten.
- **Häufigkeit:** Ca. alle 20 Aufrufe.

### 1.3 Designbruch
- **Priorität:** Niedrig
- **Beschreibung:** Sign-Up funktioniert grundsätzlich gut, es gibt jedoch noch einen visuellen Designbruch.

---

## 2. GitHub Laden

- **Priorität:** Mittel
- **Ladezeit:** Durchschnittlich ca. 10-15 Sekunden.
- **Verbesserung:** Von ca. 1 Minute (vor 2 Wochen) auf 10-15 Sekunden reduziert.
- **Offener Punkt:** Berechtigungsverwaltung - aktuell werden alle Repos angezeigt. Ggf. Filterfunktion ergänzen.

---

## 3. Template-Erstellung

### 3.1 Erstellen
- **Priorität:** Hoch
- **Erfolgsrate ohne größeren Lag:** ~50%
- **Lag bei restlichen 50%:** Ca. 30 Sekunden.
- **Seitenabsturz:** In ca. 10% der Aufrufe hängt sich die Seite auf.

### 3.2 Löschen
- **Priorität:** Hoch
- **Erfolgsrate (direkt):** ~30%
- **Problem:** In den restlichen Fällen bleiben Ghost-Images bestehen, bis sich das Backend aktualisiert hat.

### 3.3 Laden von Templates
- **Priorität:** Mittel
- **Erfolgsrate ohne größeren Lag (>1 min oder Neuladen):** ~60%
- **Antwortzeiten bei Lag:** 10-20 Sekunden.

---

## 4. Parsing (Template-Verarbeitung)

- **Priorität:** Hoch

| Beispiel | Erfolgsrate | Durchschnittliche Dauer |
|---|---|---|
| Angular | ~90% | ~30-45 Sekunden |
| Python | ~70% | ~1 Min 30 Sek |
| TSQL | ~40% | ~4 Minuten |

---

## 5. Laden von Repo-Beispielen

- **Priorität:** Niedrig
- **Ladezeit:** Durchschnittlich ca. 30 Sekunden.
- **Slicing:** Funktioniert gut, soweit beurteilbar.

---

## 6. Objektbetrachtung

- **Priorität:** Niedrig
- **Status:** Funktioniert gut, keine Auffälligkeiten (sofern vorherige Schritte erfolgreich waren).

---

## 7. Workbench-Ansicht

- **Priorität:** Kritisch
- **Failure Rate:** ~50%
- **Aktueller Status:** Seit Freitag funktioniert die Ansicht remote nicht mehr. Nur lokal ausführbar.

---

## Offene Punkte / Action Items

| # | Bereich | Beschreibung | Priorität |
|---|---|---|---|
| 1 | Workbench-Ansicht | Remote-Ausführung seit Freitag defekt - Ursache klären | Kritisch |
| 2 | Template Erstellen | 10% Seitenabstürze beheben | Hoch |
| 3 | Template Erstellen | Lag in 50% der Fälle reduzieren | Hoch |
| 4 | Template Löschen | Ghost-Images nach Löschen beseitigen | Hoch |
| 5 | Parsing TSQL | Erfolgsrate von 40% verbessern, Dauer (~4 min) reduzieren | Hoch |
| 6 | Parsing Python | Erfolgsrate von 70% verbessern, Dauer (~1:30) reduzieren | Hoch |
| 7 | GitHub Laden | Filterfunktion für Repos ergänzen | Mittel |
| 8 | Template Laden | Lag-Quote (40%) reduzieren | Mittel |
| 9 | Sign-Up | Relinking-Issue weiter reduzieren | Niedrig |
| 10 | Sign-Up | Designbruch beheben | Niedrig |
| 11 | Sign-Up | Username-Verlust untersuchen | Niedrig |
