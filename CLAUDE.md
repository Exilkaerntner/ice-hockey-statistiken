# Anweisungen für Claude – ICE Hockey Statistiken

Hobby-Projekt von Manfred: Statistikseite zur ICE Hockey League und ihren Vorgängerligen,
veröffentlicht über GitHub Pages. Manfred schreibt selbst keinen Code; er beschreibt die
Anforderungen, Claude setzt um, Manfred prüft. Diese Datei gilt für jede Arbeit am Repository.

## Aufbau

- `index.html` ist die komplette Website: Layout, Daten und Rechenlogik in einer Datei.
  Die Spieldaten stehen eingebettet in `const DATA = {...}`. Jedes Spiel hat das Format
  `[datum, saisonIdx, runde, detail, heim, gast, toreHeim, toreGast, ot]`.
  Runden: `GD` Grunddurchgang, `PO` Playoffs, `PR` Pick-Round, `QU` Qualifikation, `DERBY`.
  Detail bei Playoffs: `QF`, `HF`, `F` oder leer (Saisonen 02/03 bis 07/08 ohne Rundenangabe).
- `ice_hockey_homepage.jsx` ist eine React-Fassung. Die Website lädt sie nicht.
- `GitHub_Anleitung.md` erklärt Manfred das Hochladen per Browser.

## Arbeitsweise

1. Nie direkt auf `main` arbeiten: Was dort landet, ist nach 1–2 Minuten öffentlich.
   Änderungen kommen auf einen eigenen Branch und als Pull Request; Manfred übernimmt sie selbst.
2. Jede Änderung bekommt einen Eintrag ganz oben unter „Änderungen zur Vorversion“ auf der Seite
   „Wer bin ich“: Datum, was sich geändert hat, Datenstand.
3. Rechenlogik nur ändern, wenn Manfred das ausdrücklich verlangt. Bei Datenupdates gilt:
   „Layout und Rechenlogik unverändert“.
4. Links nur aus der Linkliste der Seite oder aus Manfreds Vorgaben verwenden, nie selbst ausdenken.
5. Fakt, Schätzung und Meinung trennen. Was nicht geprüft werden konnte, offen sagen.

## Binomialbaum für Serienwahrscheinlichkeiten – verbindliche Logik

Referenz ist die Version vom 21.09.2026 (Commit `888df13`). Die aktuelle Seite rechnet
nachweislich identisch: Vergleich über alle 896 Serienstände aus 29 Saisonen, Abweichung 0.

1. **Datenbasis:** alle direkten Duelle von A gegen B, über alle Saisonen und Runden
   (Grunddurchgang, Pick-Round, Qualifikation, Playoffs, Derbys). Bei bereits gespielten Serien
   zählen nur Spiele vor dem ersten Spiel der Serie, damit die Prognose das Ergebnis nicht kennt.
2. **Team A** ist das Team mit Heimrecht: bei gespielten Serien das Heimteam von Spiel 1,
   bei eigener Paarung das erstgewählte Team.
3. **Je Spielort getrennt** (A zu Hause, A auswärts):
   - P[w] = (Siege regulär + Siege nach Overtime) / Spiele
   - P[l] = (Niederlagen regulär + Niederlagen nach Overtime) / Spiele
   - Unentschieden (TIE) zählen im Nenner mit, aber weder als Sieg noch als Niederlage.
4. **Gewichtung:** P[ges w] = 0,7 · P[w] (letzte 5 Duelle an diesem Spielort)
   + 0,3 · P[w] (alle Duelle an diesem Spielort); P[ges l] genauso.
5. **Normierung** (Playoff-Spiele haben immer einen Sieger): p = P[ges w] / (P[ges w] + P[ges l]).
6. **Fehlende Daten:** Gibt es an einem Spielort keine Duelle, gilt dort die Gesamtbilanz beider
   Spielorte, mit Hinweis auf der Seite. Gibt es gar keine Duelle, gilt 50 % je Spiel, ebenfalls
   mit Hinweis.
7. **Spielfolge Best-of-7:** A hat Heimrecht in den Spielen 1, 3, 5 und 7 (H-A-H-A-H-A-H).
8. **Baum:** rekombinierender Baum über die Serienstände. Jeder Pfad wird mit den
   spielortabhängigen Wahrscheinlichkeiten einzeln multipliziert, die Pfade werden summiert.
   Keine Näherung mit konstantem p.
   Pfadanzahl für „A gewinnt 4:l“ ab Stand a0:b0 = C((3 − a0) + (l − b0), l − b0),
   ab 0:0 also 1, 4, 10, 20.
9. **Serienstand:** frei wählbar (Serienbeginn bis nach dem letzten Spiel); dann rechnet der Baum
   nur die verbleibenden Spiele. Siege nach Overtime zählen als Sieg.
10. **Anzeige:**
    - Auswahl: Playoff-Saison (alle Saisonen mit Playoffs plus die laufende), Paarungen nach Runde
      gruppiert mit Endstand, „Eigene Paarung …“.
    - Zwei Kennzahlen: P[ges w] Heimspiel A und Auswärtsspiel A.
    - Tabelle Head-to-Head-Basis: Heim gesamt, Heim letzte 5, Auswärts gesamt, Auswärts letzte 5
      mit Spielen, P[w] und P[l].
    - Baumgrafik.
    - Tabelle Serienausgänge: Spiele, Pfade, Wahrscheinlichkeit mit zwei Nachkommastellen,
      Zwischensumme je Team, Zeile „Test: Summe aller Ausgänge“, die 100,00 % ✓ ergeben muss.
    - Bei gespielten Serien der tatsächliche Ausgang.
11. **Nicht einbauen:** hypothetische Paarungen nach Tabellenstand. Die echten Paarungen entstehen
    durch Pre-Playoffs und Gegnerwahl der Top 3.

## Skills für die Arbeit an der Homepage

Diese Skills vor der jeweiligen Arbeit laden und befolgen:

| Wann | Skill | Zweck |
|---|---|---|
| Jede Änderung an Seite, Tabelle, Auswahlfeld, Tab | `ui-ux-behaves:ui-ux` (Einstieg), dazu `ui-ux-behaves:ui-ux-table`, `ui-ux-behaves:ui-ux-tabs`, `ui-ux-behaves:ui-ux-form`, `ui-ux-behaves:ui-ux-passive` je nach Element | Leer-, Lade- und Fehlerzustände, Bedienbarkeit, Tastatur und Fokus |
| Prüfung einer ganzen Ansicht | `ui-ux-behaves:review`, `ui-ux-behaves:copy-check` | Review gegen die UI-Regeln, doppelte Wörter in Texten |
| Diagramme, Baumgrafik, Kennzahlen, Farben | `dataviz`, `ui-ux-behaves:ui-ux-chart` | Lesbare Diagramme, Farben mit ausreichend Kontrast, Achsen, Legenden |
| Texte (Wer bin ich, Erklärungen, Änderungsprotokoll) | `slop-stopper:final-review`, `humanizer:humanizer` | Keine KI-Floskeln; Fakten, Zahlen und Links vor der Veröffentlichung prüfen |
| Bevor eine Änderung als fertig gemeldet wird | `superpowers:verification-before-completion`, `code-review` | Nachweis statt Behauptung, Fehlersuche im Diff |

Die Skills stehen nur zur Verfügung, wo sie installiert und aktiviert sind. Fehlt einer, das
offen sagen und die Regeln dieser Datei trotzdem einhalten.

## Prüfungen vor jedem Pull Request

1. Seite im Browser laden (Playwright), keine JavaScript-Fehler in der Konsole.
2. Alle „Test“-Spalten zeigen ✓ (Head-to-Head: Summe der Ergebnisarten = Spiele;
   Binomialbaum: Summe aller Ausgänge = 100,00 %).
3. Bei Änderungen an Rechenlogik: Ergebnisse gegen die Referenzversion vergleichen und die
   Abweichung nennen.
4. Screenshot der geänderten Ansicht ansehen.
5. Im Pull Request auflisten, was geprüft wurde und was nicht.
