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
  der neue Stand 10.12.2026 ist seit 14:49 MEZ öffentlich. Ergänzung der
  technischen Sync-Metadaten als Fassung 1.1 vorbereitet.
- Die Dateien fehlten auf `main` unter `nebukad/`. Rekursiver Dateibaum,
  verwandte Datenschutzdateien, Pfadhistorie und alle Branches geprüft;
  nur `main` vorhanden, keine ältere Git-Fassung dieser Boat-Seiten gefunden.
  Die vorhandenen Light-Legacy-/Website-Datenschutztexte ersetzen sie nicht.
- Grundlage der Erstübernahme ist die öffentliche HTML-Darstellung beider
  Seiten. Browser-Markierung entfernt und HTML-Doctype ergänzt; keine
  fremden Texte oder neuen Datenverarbeitungen ergänzt. Die exakten bisherigen
  Serverbytes werden vor Veröffentlichung vom vorhandenen SFTP-Ablauf gesichert.
- Neue Datenschutzfassung **10.12.2026** mit freiwilligem Drive-Abgleich veröffentlicht;
  zusätzliche Erläuterung der Installationskennung und Gerätemetadaten vorbereitet.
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
| Drive-Ergänzung DE/EN | 10.12.2026 / 1.0 seit 14:49 MEZ öffentlich; 1.1 mit Sync-Metadaten vorbereitet |
| FTP/SFTP-Zugang | [48560527316](https://github.com/neotheliberator/neotheliberator.github.io/actions/runs/48560527316) erfolgreich; Sicherung und HTTPS-Bytevergleich bestätigt |
| Maßgeblicher Nachweis | [Änderungs-/Prüfnachweis, Fassung 1.1](reports/nebukad/BOAT_LEGACY_DRIVE_PRIVACY_2026-12-10.md); erneute Veröffentlichung der Metadatenergänzung offen |

## Revision 10.12.2026 – Datenschutz erstmals aktualisiert veröffentlicht, Metadaten präzisiert

Erster SFTP-Lauf 48560527316 erfolgreich, beide öffentlichen Dateien
bytegleich zur geprüften Fassung, Abschnitt 6 in DE/EN zusätzlich im Browser
gelesen. Exakte frühere Serverfassungen aus dem verifizierten Backup
dauerhaft unter `docs/reports/nebukad/archive/` gesichert.

Vollständiger Codeabgleich ergänzt die zufällige Installationskennung sowie
Hersteller/Modell der Geräte im Drive-Abschnitt. Fassung 1.1 geprüft, erneute
Veröffentlichung nur der beiden HTML-Dateien als nächster Schritt.
[Nachweis, Fassung 1.1](reports/nebukad/BOAT_LEGACY_DRIVE_PRIVACY_2026-12-10.md).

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
