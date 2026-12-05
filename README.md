# Abo-Kosten von GPS-Trackern für Hund und Katze

Was kostet das Abo eines GPS-Trackers für Hund oder Katze über ein, zwei und drei Jahre? Dieser Datensatz
stellt die Tarife von sechs Herstellern nebeneinander, jede Zeile mit der Herstellerseite als Quelle und dem
Tag, an dem der Preis dort abgelesen wurde.

*English: subscription costs of GPS pet trackers sold in Germany (EUR) over 1, 2 and 3 years, read from the
manufacturers' own pricing pages. Column names are in German; see the column tables below.*

Erläuterung und Einordnung: [GPS-Tracker-Kosten auf petgizmo.de](https://petgizmo.de/wiki/gps-tracker-kosten/)

## Dateien

| Datei | Inhalt |
|---|---|
| `gps-tracker-abokosten.csv` | Kurzfassung: je Tracker der günstigste Tarif mit GPS-Ortung, Kosten für 1, 2 und 3 Jahre |
| `gps-tracker-abokosten-gesamtkosten.csv` | Langfassung: jede Laufzeit eines Tarifs als eigene Zeile, mit Monatspreis und Vermerken |

Beide Dateien: UTF-8, Komma-getrennt, Dezimalpunkt, Beträge in Euro.

## Erfasste Tracker

Invoxia Minitailz, PAJ GPS PET Finder 4G Mini, Pawfit 3, Pawfit Lite, Prothelis Area Pets,
Tractive GPS CAT 6 Mini / DOG 6 / DOG 6 XL, Weenect XS / XT.

## Methode

- Je Laufzeit zählt der günstigste Tarif des Herstellers, der GPS-Ortung enthält und die Laufzeit ganz abdeckt.
- Ohne Gerätepreis. Der Datensatz enthält nur die laufenden Abo-Kosten.
- 3 Jahre = 2-Jahres-Tarif plus 1 Jahr, wo der Hersteller keinen 3-Jahres-Tarif anbietet.
- Gratismonate sind nur eingerechnet, wenn der Hersteller sie anrechnet. Bei PAJ beginnt die Abrechnung erst nach
  3 Gratismonaten; diese Monate sind nicht abgezogen.
- Die Beträge sind Tarifpreise für 12, 24 und 36 Monate Abo-Laufzeit in Euro laut Hersteller.
- Keine eigenen Tests, nur Herstellerangaben.

## Spalten der Kurzfassung

| Spalte | Bedeutung |
|---|---|
| `tracker` | Gerät |
| `tarif` | Name des Tarifs beim Hersteller |
| `tierart` | Hund, Katze oder beides |
| `abo_1_jahr_eur`, `abo_2_jahre_eur`, `abo_3_jahre_eur` | Abo-Kosten über die Laufzeit in Euro |
| `stand_tarif` | Tag, an dem der Tarif auf der Herstellerseite abgelesen wurde |
| `quelle` | Herstellerseite |

## Spalten der Langfassung

| Spalte | Bedeutung |
|---|---|
| `anbieter`, `modell`, `tierart`, `tarif` | Hersteller, Gerät, Tierart, Tarifname |
| `laufzeit_monate` | Laufzeit dieses Tarifs |
| `preis_je_monat_eur` | Preis je Monat bei dieser Laufzeit |
| `gesamtpreis_laufzeit_eur` | Preis für die ganze Laufzeit |
| `abo_kosten_1_jahr_eur`, `abo_kosten_2_jahre_eur`, `abo_kosten_3_jahre_eur` | günstigste Abo-Kosten über 1, 2 und 3 Jahre |
| `quelle_tarif_url` | Herstellerseite des Tarifs |
| `stand_tarif` | Tag, an dem der Tarif abgelesen wurde |
| `vermerk` | Einschränkungen und Rechenweg, wo nötig |

## Stand und Grenzen

- Die Tarife wurden zwischen dem 09.10.2026 und dem 15.11.2026 abgelesen; das genaue Datum steht in jeder Zeile.
- Hersteller ändern Tarife ohne Ankündigung. Prüfe vor einem Kauf den Preis auf der Herstellerseite.
- Massgeblich ist die Fassung auf petgizmo.de; dieses Archiv wird bei jeder Aktualisierung nachgezogen.

## Lizenz und Quellenangabe

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de). Du darfst die Daten frei verwenden, auch
gewerblich, wenn du die Quelle nennst: **petgizmo.de**, am besten mit Link auf
<https://petgizmo.de/wiki/gps-tracker-kosten/>.

petgizmo.de finanziert sich über Partnerlinks zu Händlern. Dieser Datensatz enthält keine Partnerlinks.

Fehler gefunden? Bitte ein Issue in diesem Archiv öffnen.
