# Redirects and Archive Results | Weiterleitungen und Ergebnisse

[English](#english) · [Deutsch](#deutsch)

## English

### Why a redirect matters

A URL can return an HTTP redirect (for example, `301`, `302`, `307`, or `308`) to another address. The Wayback Machine may also report that the saved capture corresponds to a different URL than the one submitted. In that situation, the program records the mismatch instead of counting it as a normal success.

The tool cannot turn off a redirect configured by the website. If an old subpage now redirects to a homepage, the tool cannot force the live server to serve the old content. Search for an earlier archived capture or another historical source.

### Common statuses

- **`SUCCESS`** — the archive service reported a capture for the requested page identity. This does not guarantee that every asset or interactive feature is preserved.
- **`REDIRECTED`** — the archive service reported a different destination URL. Check the log and redirect CSV.
- **`REDIRECTED_SKIPPED`** — the live site redirected during the pre-check, so the original URL was skipped to avoid treating the destination as the requested page.
- **`FAILED`** — the archive job reported an error.
- **`PENDING`** — a final capture result was not confirmed. Check the saved URL or retry later.
- **`AUTH_ERROR`** — credentials or authorization were rejected.
- **`RATE_LIMIT`** — the service is limiting requests. Stop and try later rather than repeatedly resubmitting.
- **`HTTP_...`** — an HTTP or connection error occurred; use the message in the log for detail.

### Where to look

- `wayback_archiv_log.csv` records the requested URL, status, snapshot URL, captured URL, and message.
- `archiv_weiterleitungen.csv` records redirects and mismatched archive targets.
- `website_weiterleitungen.csv` records redirects discovered while crawling the live website.

The CSV files use a semicolon as the field separator and can be opened in spreadsheet software.

## Deutsch

### Warum eine Weiterleitung wichtig ist

Eine URL kann mit einer HTTP-Weiterleitung (zum Beispiel `301`, `302`, `307` oder `308`) auf eine andere Adresse verweisen. Die Wayback Machine kann außerdem melden, dass die gespeicherte Aufnahme zu einer anderen URL gehört als der übermittelten. In diesem Fall protokolliert das Programm die Abweichung, statt sie als normalen Erfolg zu zählen.

Eine vom Webserver eingerichtete Weiterleitung kann das Tool nicht abschalten. Wenn eine alte Unterseite inzwischen auf die Startseite umleitet, kann das Programm den Server nicht zwingen, den alten Inhalt auszuliefern. Suche dann nach einer früheren Archivaufnahme oder einer anderen historischen Quelle.

### Häufige Statusmeldungen

- **`SUCCESS`** — der Archivdienst hat eine Aufnahme für die angefragte Seitenidentität gemeldet. Das garantiert nicht, dass alle Bilder, Skripte oder interaktiven Funktionen erhalten bleiben.
- **`REDIRECTED`** — der Archivdienst meldet eine andere Zieladresse. Prüfe das Protokoll und die Weiterleitungs-CSV.
- **`REDIRECTED_SKIPPED`** — die Live-Website leitete bei der Vorprüfung weiter; die ursprüngliche URL wurde übersprungen, damit das Ziel nicht fälschlich als angefragte Seite gilt.
- **`FAILED`** — der Archivierungsauftrag meldete einen Fehler.
- **`PENDING`** — ein endgültiges Ergebnis wurde nicht bestätigt. Prüfe die gespeicherte Adresse oder versuche es später erneut.
- **`AUTH_ERROR`** — Zugangsdaten oder Berechtigung wurden abgelehnt.
- **`RATE_LIMIT`** — der Dienst begrenzt Anfragen. Stoppe und versuche es später erneut, statt dieselben Anfragen laufend zu wiederholen.
- **`HTTP_...`** — es ist ein HTTP- oder Verbindungsfehler aufgetreten; die Protokollmeldung enthält weitere Details.

### Wo du nachsehen solltest

- `wayback_archiv_log.csv` protokolliert die angefragte URL, den Status, die Snapshot-URL, die tatsächlich erfasste URL und eine Meldung.
- `archiv_weiterleitungen.csv` enthält Weiterleitungen und abweichende Archivziele.
- `website_weiterleitungen.csv` enthält Weiterleitungen, die beim Durchsuchen der Live-Website gefunden wurden.

Die CSV-Dateien verwenden Semikolons als Trennzeichen und lassen sich mit Tabellenprogrammen öffnen.
