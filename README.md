# Bachelorarbeit

**Anforderungsbasierte Auswahl von Simulations- und Emulationsmodellen für digitale Zwillinge industrieller Campusnetze**

Jakob Pau · Hochschule München, FK04 · in Arbeit, Stand Dezember 2026

## Worum es geht

Ein digitaler Zwilling kann ein Industrienetz nie vollständig abbilden. Die Arbeit untersucht, wie genau ein Netzmodell sein muss, um eine bestimmte Frage zu beantworten, und welches Werkzeug das leistet.

## Forschungsfragen

1. **Anforderungen:** Was muss ein Modell eines industriellen Netzes abbilden?
2. **Verfahren:** Wie leitet man daraus je nach Zweck die nötige Abbildungstiefe ab?
3. **Werkzeuge:** Inwieweit erfüllen GNS3, OMNeT++ und ns-3 diese Anforderungen?

## Vorgehen

Netzmerkmale und Zweck → Soll-Profil → Ist-Profil des Werkzeugs → Abgleich

Jedes Profil bewertet sechs Bereiche in Stufen: Topologie, Geräte, Protokolle, Verkehr, Zeitauflösung und Datenanbindung.

## Anwendungsfälle

Geprüft an einem selbst entworfenen Referenznetz mit PROFINET:

| Fall | Frage |
|---|---|
| A: Ausfall | Bleibt die Unterbrechung nach einem Leitungsausfall im MRP-Ring unter 200 ms? |
| B: Mischverkehr | Bleibt der Jitter des IRT-Verkehrs unter 1 µs, wenn anderer Verkehr dieselbe Leitung nutzt? |
| C: Erweiterung | Ab wie vielen Geräten übersteigt die PROFINET-Last 50 % der Bandbreite? |

## Stand

| Teil | Stand |
|---|---|
| Anforderungen, Verfahren, Referenznetz | Rohfassung |
| Messungen mit GNS3 und OMNeT++ | laufen |
| Messungen mit ns-3 | geplant |
| Bewertung und Fazit | offen |

Dieses Repository enthält nur diese Übersicht. Text, Messdaten und Quellen sind nicht veröffentlicht.
