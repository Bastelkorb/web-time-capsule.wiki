# Output Files | Ausgabedateien

[English](#english) · [Deutsch](#deutsch)

## English

The executable writes reports to the folder from which it runs (normally the folder containing `WebTimeCapsule.exe`). Keep these files if you want to review results or continue work later.

| File | Purpose |
|---|---|
| `archiv_urls.txt` | URLs collected for possible archiving; one URL per line. |
| `wayback_archiv_log.csv` | Main archive log with attempt number, original URL, status, snapshot URL, captured URL, and message. |
| `website_fehler_details.txt` | Details of crawl and request errors. |
| `website_fehlgeschlagen.txt` | URLs that could not be processed during crawling. |
| `website_weiterleitungen.csv` | HTTP redirects discovered on the live website. |
| `archiv_fehlgeschlagen.txt` | Archive requests that did not reach a confirmed successful result. |
| `archiv_weiterleitungen.csv` | Archive redirects or cases where the saved destination differs from the requested URL. |
| `archiv_ausstehend.txt` | URLs not yet submitted because a run stopped, for example due to an authentication error or rate limit. |

Some files are created only if there is something to report. The application may replace old reports when a new run starts. Copy important reports elsewhere before starting a new run.

CSV report files use semicolon separators and UTF-8 encoding. A spreadsheet program may ask which delimiter to use; choose **semicolon**.

## Deutsch

Die EXE speichert Berichte in dem Ordner, aus dem sie ausgeführt wird (normalerweise im Ordner mit `WebTimeCapsule.exe`). Behalte diese Dateien, wenn du Ergebnisse prüfen oder später weiterarbeiten möchtest.

| Datei | Zweck |
|---|---|
| `archiv_urls.txt` | Für die mögliche Archivierung gesammelte URLs; eine URL pro Zeile. |
| `wayback_archiv_log.csv` | Hauptprotokoll der Archivierung mit Versuch, ursprünglicher URL, Status, Snapshot-URL, erfasster URL und Meldung. |
| `website_fehler_details.txt` | Details zu Such- und Abruffehlern. |
| `website_fehlgeschlagen.txt` | URLs, die beim Durchsuchen nicht verarbeitet werden konnten. |
| `website_weiterleitungen.csv` | Auf der Live-Website gefundene HTTP-Weiterleitungen. |
| `archiv_fehlgeschlagen.txt` | Archivierungsaufträge ohne bestätigtes erfolgreiches Ergebnis. |
| `archiv_weiterleitungen.csv` | Archivierungsweiterleitungen oder Fälle, in denen das gespeicherte Ziel von der angefragten URL abweicht. |
| `archiv_ausstehend.txt` | Noch nicht gesendete URLs, wenn ein Durchlauf beispielsweise wegen eines Anmeldefehlers oder einer Ratenbegrenzung abgebrochen wurde. |

Einige Dateien werden nur angelegt, wenn es etwas zu protokollieren gibt. Bei einem neuen Durchlauf können ältere Berichte ersetzt werden. Kopiere wichtige Berichte deshalb vor dem nächsten Start an einen anderen Ort.

CSV-Berichte verwenden Semikolons als Trennzeichen und UTF-8. Falls ein Tabellenprogramm nach dem Trennzeichen fragt, wähle **Semikolon**.
