# ND Boat Legacy – Datenschutzhinweise mit optionalem Google Drive

Stand: **10.12.2026** · Fassung **1.2** · Veröffentlichung vollständig bestätigt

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

### Ergänzung nach vollständigem Datenflussabgleich

`src/cloud/model.ts` (`CloudRevision.actor/device`) überträgt zusätzlich
eine zufällige Installationskennung und Gerätehersteller/-modell mit den
unveränderlichen Gruppenrevisionen. Diese tatsächlichen Sync-Metadaten in
beiden öffentlichen Fassungen ausdrücklich ergänzt. Die Play-Datensicherheit
berücksichtigt dadurch längerfristig gespeicherte Geräte-/App-Kennungen.
Die übrigen Inhalte der Fassung 1.0 bleiben erhalten.

## Prüfung und Soll-Prüfsummen

Einmalige Prüfung der fertigen HTML-Dateien: UTF-8, gültig geschachtelte
HTML-Struktur, richtige Sprache und Aktualisierungsdatum, zehn lückenlos
nummerierte Hauptabschnitte, gegenseitige Sprachlinks, keine eingebundenen
Skripte oder Browser-Markierungen. Bestehende Gestaltung beibehalten.

| Datei | Bytes | SHA-256 |
| --- | ---: | --- |
| boat-legacy-privacy.html | 19.230 | `90aca513fa767b39df1db1187a8702cdeb1bcb1db8cf03184eea0dc420a5467a` |
| boat-legacy-privacy.en.html | 16.296 | `205f8cbc0c52b62c5d8aff8eafda6c1b7829c3290c4057cec17160c82a0b0967` |

## Veröffentlichungsstatus

Fassung 1.0 wurde am 10.12.2026 um **14:49 MEZ** erfolgreich veröffentlicht:
[Workflow 48560527316](https://github.com/neotheliberator/neotheliberator.github.io/actions/runs/48560527316),
Quelle `9b4360d5`. SFTP/Hostprüfung, Sicherung und bytegleicher öffentlicher
HTTPS-Abgleich beider Dateien erfolgreich. Backup-Artefakt
[16412032011](https://github.com/neotheliberator/neotheliberator.github.io/actions/runs/48560527316/artifacts/16412032011),
ZIP-SHA-256 `9ae0c072904af50a26d39dfed2321d18d3bd2db53d7cfd9a4a8e9a664068df77`.
Archiv geladen, ZIP-Prüfsumme und beide bisherigen Datei-Prüfsummen geprüft.
Exakte frühere öffentliche Serverdateien dauerhaft zugeordnet:
[DE, Stand 08.10.2026](archive/2026-10-08/boat-legacy-privacy.html),
[EN, Stand 08.10.2026](archive/2026-10-08/boat-legacy-privacy.en.html) und
[Übertragungsmanifest](archive/INITIAL_PRIVACY_DEPLOYMENT_MANIFEST_2026-12-10.json).
Die CI-Sicherung läuft am 09.01.2027 ab; diese Git-Fassungen bleiben erhalten.
Neue öffentliche Texte zusätzlich im Browser mit Abschnitt 6 DE/EN bestätigt.

**Endgültige Fassung einschließlich Sync-Metadaten am 10.12.2026 um
15:03 MEZ öffentlich bestätigt.**
[Workflow 48563190497](https://github.com/neotheliberator/neotheliberator.github.io/actions/runs/48563190497),
Quelle [`f465e773`](https://github.com/neotheliberator/neotheliberator.github.io/commit/f465e773ad6c4ada5d0837852fce32049122b20d),
Job `149210769447`: sämtliche Schritte erfolgreich.
Nur `boat-legacy-privacy.html boat-legacy-privacy.en.html` übertragen;
SFTP-Identität, vorherige Sicherung und HTTPS-Bytevergleich erfolgreich.
Beide veröffentlichten Prüfsummen entsprechen exakt der Tabelle oben.
Abschnitt 6, Datum 10.12.2026 und Installationskennung/Gerätemodell zusätzlich
in beiden Sprachfassungen im Browser bestätigt.

Sicherung der vorherigen Fassung 1.0:
[Artefakt 16413353035](https://github.com/neotheliberator/neotheliberator.github.io/actions/runs/48563190497/artifacts/16413353035),
ZIP-SHA-256 `aa16169e3766fd857ae25a2d23bcb628d315438130feb513f50caefbfa8c5704`.
Die Fassung 1.0 bleibt außerdem unverändert im Git-Quellstand `9b4360d5`
erhalten; Fassung 1.1 ersetzt sie um die ausdrücklich genannten Sync-Metadaten.
Die Berichtsrevision 1.2 bestätigt die Veröffentlichung dieser HTML-Fassung.
