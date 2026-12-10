# ND Boat Legacy – Datenschutzhinweise mit optionalem Google Drive

Stand: **10.12.2026** · Fassung **1.0** · Veröffentlichung vorbereitet

## Umfang und Zuordnung

Nutzer bestätigt Nebukad-Website, Repository
`neotheliberator/neotheliberator.github.io`, Zielbranch `main` und Hauptpapier
`docs/ARBEITS_UND_REVISIONSPAPIER.md`. Nur folgende Dateien veröffentlichen:

| Repository-Datei | Öffentlicher Zielpfad |
| --- | --- |
| [nebukad/boat-legacy-privacy.html](../../../nebukad/boat-legacy-privacy.html) | https://nebukad-international.com/boat-legacy-privacy.html |
| [nebukad/boat-legacy-privacy.en.html](../../../nebukad/boat-legacy-privacy.en.html) | https://nebukad-international.com/boat-legacy-privacy.en.html |

Zugehörige Android-App: **0.5.29 / 540**,
[Quelle `85c41b51`](https://github.com/neotheliberator/Boat-Legacy-App/tree/85c41b514fd25e9f8d6405d4671c7582b178f650).
Das Website-Update baut oder verändert kein APK/AAB.

## Ausgangsfassung und Änderungen

Beide öffentlichen Seiten vollständig gelesen, vorheriger Stand **08.10.2026**.
Dateien und Pfadhistorie fehlten im Website-Repo; Dateibaum, Namensvarianten
und alle Branches geprüft. Inhaltsgleiche öffentliche HTML-Ausgangsfassung
in [`d934a18f`](https://github.com/neotheliberator/neotheliberator.github.io/commit/d934a18f96c8c21e9463db2dccdf8f5125225513)
übernommen. Browser-Markierung entfernt, HTML-Doctype ergänzt; der
Veröffentlichungsablauf sichert zusätzlich die exakten bisherigen Serverbytes.

Neue Fassung **10.12.2026** in beiden Sprachen:

- Zusammenfassung und lokale Speicherung auf freiwillige Google-Verbindung abgestimmt.
- Neuer Abschnitt 6: nur benannte, im Spot Manager gespeicherte Gruppen;
  Namen, Koordinaten/Home, Notizen, Rückrouten und Änderungszeiten.
- Privater Drive-App-Datenbereich `drive.appdata`, HTTPS, Konto-E-Mail/
  Kontokennung lokal, native Zugriffstokens im Arbeitsspeicher, Nachholung
  ausstehender Änderungen bei laufender App im Vordergrund.
- Verbindung trennen und Einwilligung widerrufen; lokale und Cloud-Daten
  werden dadurch nicht automatisch gelöscht. Gruppenlöschung und
  möglicherweise verbleibende Revisionen erläutert; vollständige Entfernung
  des verborgenen Drive-App-Speichers über Google Drive.
- Einwilligungsgrundlage und vorhandene Google-Informationen zu Verarbeitung,
  Aufbewahrung und internationalen Übermittlungen passend ergänzt.
- Vorhandene Bluetooth-/Maps-/Diagnose-/Kontakt- und Rechteabschnitte erhalten;
  nachfolgende Überschriften 7–10, vorhandene Abschnitt-5-Verweise unverändert.

## Prüfung und Soll-Prüfsummen

Einmalige Prüfung der fertigen HTML-Dateien: UTF-8, gültig geschachtelte
HTML-Struktur, richtige Sprache und Aktualisierungsdatum, zehn lückenlos
nummerierte Hauptabschnitte, gegenseitige Sprachlinks, keine eingebundenen
Skripte oder Browser-Markierungen. Bestehende Gestaltung beibehalten.

| Datei | Bytes | SHA-256 |
| --- | ---: | --- |
| boat-legacy-privacy.html | 18.871 | `2777649c4979a9fab1b33f0f5f1a168c109e6a289e47cd84de5cb5d108f2ea94` |
| boat-legacy-privacy.en.html | 15.986 | `74b3644f4c2f9e82a622c8435281655d7149bf7b14df0adc6391c4bdc233a807` |

## Veröffentlichungsstatus

**Vorbereitet, noch nicht als öffentlich aktualisiert bestätigt.**
Vorhandenen Workflow `.github/workflows/nebukad-ionos.yml` auf `main`
mit exakt `boat-legacy-privacy.html boat-legacy-privacy.en.html` ausführen.
SFTP-Hostprüfung und geschütztes Environment bleiben erhalten. Sicherung
wird vor Übertragung als Workflow-Artefakt gespeichert; nur ausgewählte
Dateien übertragen und anschließend über HTTPS bytegleich prüfen.
Lauf, Sicherungsartefakt und öffentlicher Sichtbefund nach Abschluss ergänzen.
