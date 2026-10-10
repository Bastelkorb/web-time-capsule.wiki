# Using the Tool | Bedienung

[English](#english) · [Deutsch](#deutsch)

## English

### Typical workflow

1. Start `WebTimeCapsule.exe`.
2. Enter the public website URL you want to scan.
3. Let the crawler check links and available sitemaps. Do not close the console while it is working.
4. Review `archiv_urls.txt`, the crawl error list, and the redirect report.
5. Confirm whether to submit the discovered URLs for archiving.
6. Provide Internet Archive S3 credentials if the program requests them.
7. At the end, review the CSV log and any remaining error lists.

### Search limits and pace

The default limit is 500 HTML page requests. The crawler waits between page requests, and the archive submission process waits at least 10 seconds between save requests. These pauses are intentional. They reduce unnecessary load on websites and the archive service; do not remove them merely to make the process faster.

### Repeat failed requests

The program can ask whether it should try failed crawl requests and failed archive requests again. This is a limited additional attempt, not an unlimited loop. Authentication failures and rate limits should be resolved before trying again.

### Existing URL lists

The application can process an existing URL list when launched with its `--archive-only` option. The default list is `archiv_urls.txt`. This is an advanced command-line option; a typical user can simply follow the prompts.

## Deutsch

### Typischer Ablauf

1. Starte `WebTimeCapsule.exe`.
2. Gib die öffentliche Website-Adresse ein, die durchsucht werden soll.
3. Lass den Crawler Links und verfügbare Sitemaps prüfen. Schließe das Konsolenfenster währenddessen nicht.
4. Prüfe `archiv_urls.txt`, die Suchfehlerliste und den Weiterleitungsbericht.
5. Bestätige, ob die gefundenen URLs zur Archivierung gesendet werden sollen.
6. Gib die S3-Zugangsdaten des Internet Archive ein, falls das Programm danach fragt.
7. Prüfe am Ende das CSV-Protokoll und mögliche verbliebene Fehlerlisten.

### Suchlimit und Geschwindigkeit

Standardmäßig werden höchstens 500 HTML-Seitenaufrufe geprüft. Zwischen Seitenaufrufen pausiert der Crawler. Beim Senden von Archivierungsaufträgen liegen mindestens 10 Sekunden zwischen zwei Aufträgen. Diese Pausen sind beabsichtigt. Sie vermeiden unnötige Belastung für Websites und Archivdienst und sollten nicht nur zur Beschleunigung entfernt werden.

### Fehlgeschlagene Anfragen wiederholen

Das Programm kann fragen, ob fehlgeschlagene Suchanfragen und fehlgeschlagene Archivierungsaufträge erneut versucht werden sollen. Dies ist ein begrenzter zusätzlicher Versuch, keine Endlosschleife. Authentifizierungsfehler und Ratenbegrenzungen sollten vor einem erneuten Versuch behoben werden.

### Vorhandene URL-Listen

Eine vorhandene URL-Liste kann mit der Option `--archive-only` verarbeitet werden. Die Standarddatei ist `archiv_urls.txt`. Diese Kommandozeilenoption ist für fortgeschrittene Nutzer gedacht; im normalen Ablauf kannst du einfach den Abfragen folgen.
