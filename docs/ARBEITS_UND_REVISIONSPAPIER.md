# Arbeits- und Revisionspapier – Nebukad-Website

Stand: **10.12.2026** · maßgeblich auf **`main`**  
Repository: `neotheliberator/neotheliberator.github.io`  
Website-Quellen: `nebukad/` · Veröffentlichung: IONOS über SFTP

## Aktueller Arbeitsstand und Entscheidungen

- Die Zuordnung von Repository, Zielbranch und diesem Hauptpapier ist am
  10.12.2026 bestätigt. Dieser Arbeitsgang betrifft die **Nebukad-Website**,
  ausschließlich die zwei Android-Datenschutzseiten für ND Boat Legacy.
  Die AEXUM-Dateien im Repository-Hauptverzeichnis sind nicht Gegenstand
  dieses Arbeitsgangs.
- Öffentliche URLs:
  [Deutsch](https://nebukad-international.com/boat-legacy-privacy.html) und
  [Englisch](https://nebukad-international.com/boat-legacy-privacy.en.html).
- Die heute gelesenen Seiten tragen den Stand **08.10.2026**. Beide nennen
  lokale Spots/Gruppen und Google Maps; der optionale Google-Drive-Abgleich
  fehlt. Diese Ausgangsfassung wurde vor der Änderung in Git gesichert;
  der neue Stand 10.12.2026 ist im Repository vorbereitet, noch nicht veröffentlicht.
- Die Dateien fehlten auf `main` unter `nebukad/`. Rekursiver Dateibaum,
  verwandte Datenschutzdateien, Pfadhistorie und alle Branches geprüft;
  nur `main` vorhanden, keine ältere Git-Fassung dieser Boat-Seiten gefunden.
  Die vorhandenen Light-Legacy-/Website-Datenschutztexte ersetzen sie nicht.
- Grundlage der Erstübernahme ist die öffentliche HTML-Darstellung beider
  Seiten. Browser-Markierung entfernt und HTML-Doctype ergänzt; keine
  fremden Texte oder neuen Datenverarbeitungen ergänzt. Die exakten bisherigen
  Serverbytes werden vor Veröffentlichung vom vorhandenen SFTP-Ablauf gesichert.
- Neue Datenschutzfassung **10.12.2026** mit freiwilligem Drive-Abgleich vorbereitet.
  Nur benannte, im Spot Manager gespeicherte Gruppen synchronisieren;
  freiwillige Google-Verbindung, privater App-Datenbereich, präzise Angaben
  zu Daten, Konto, Tokens, Offline-Nachholung, Trennen und Löschen.
  Die App-Implementierung liegt im eigenständigen
  [Boat-Legacy-App-Repository](https://github.com/neotheliberator/Boat-Legacy-App),
  Release `0.5.29 / 540`, Quellbranch `build/play-drive-0.5.29`.
- Veröffentlichung über
  [nebukad-ionos.yml](../.github/workflows/nebukad-ionos.yml):
  ausschließlich explizit ausgewählte Dateien, geschütztes Environment
  `nebukad-ionos-production`, geprüfter SSH-Host, Sicherung vor Änderung
  und anschließender bytegleicher HTTPS-Abgleich.
  Keine vollständige Spiegelung und keine Löschung anderer Dateien.

## Prüfstand und offene Punkte

| Punkt | Stand |
| --- | --- |
| Bestehende öffentliche DE-/EN-Texte | Vollständig gelesen; Stand 08.10.2026 übernommen |
| Repo-Zuordnung | Am 10.12.2026 vom Nutzer bestätigt |
| Drive-Ergänzung DE/EN | Fassung 10.12.2026 vorbereitet, HTML geprüft; Veröffentlichung ausstehend |
| FTP/SFTP-Zugang | Bestehender GitHub-Workflow; heutiger Lauf noch ausstehend |
| Öffentliche Fassung / Nachweis | Erst nach erfolgreichem SFTP- und HTTPS-Abgleich bestätigen |

## Revision 10.12.2026 – Optionale Drive-Synchronisierung in DE/EN ergänzt

Abschnitt 6 ergänzt, Zusammenfassung und Kontoverwendung angepasst, Datum
beider Fassungen auf 10.12.2026 gesetzt. Bestehende Maps-/Bluetooth-/Diagnose-
und Rechtsinformationen erhalten. HTML-Struktur, Sprache, Datum, Nummerierung,
Sprachlinks und erwartete Inhalte einmalig geprüft. Veröffentlichung nur der
zwei ausgewählten Dateien über vorhandenen SFTP-Ablauf als nächster Schritt.

Maßgeblich: [Änderungs-/Prüfnachweis, Fassung 1.0](reports/nebukad/BOAT_LEGACY_DRIVE_PRIVACY_2026-12-10.md).

## Revision 10.12.2026 – Datenschutzseiten erstmals im Website-Repo gesichert

Anlass: ND Boat Legacy erhält optionalen Google-Drive-Gruppenabgleich für den
offenen Android-Betatest. Nutzer benennt direkte FTP-Veröffentlichung und
korrigiert die Zuordnung auf Nebukad. Bestehenden Website-Unterordner und
SFTP-Workflow lesend geprüft, dann Zuordnung zu `main` und diesem Papier
bestätigen lassen. Beide bisher nur öffentlich vorhandenen Boat-Datenschutz-
seiten als Ausgangsfassung übernommen. Keine Veröffentlichung in diesem
Erstübernahme-Commit.
