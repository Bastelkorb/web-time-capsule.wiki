# Getting Started | Erste Schritte

[English](#english) · [Deutsch](#deutsch)

## English

### 1. Download the application

1. Open the [latest Web Time Capsule release](https://github.com/Bastelkorb/web-time-capsule/releases/latest).
2. Download `WebTimeCapsule.exe` from the release assets.
3. Keep the executable in a folder where it can create its report files. The program writes its working files alongside the executable.
4. Run it and keep its console window open while it works.

Only download the executable from the official project release. If Windows displays a security warning, do not disable your security software automatically; verify that you downloaded the correct official file first.

### 2. Enter a website

Enter a public `https://` or `http://` address when prompted. You can usually enter a domain without the scheme; the program prepares an HTTPS URL. Do not put usernames or passwords in the URL.

### 3. Review discovered URLs

The crawler follows links within the selected website scope and checks available XML sitemaps. It respects `robots.txt` when deciding which pages may be crawled. Documents such as PDFs may be collected as URLs. External sites that are merely linked from the starting site are not automatically crawled.

The default crawl limit is 500 HTML-page requests. A large site may therefore be only partially scanned. Check `archiv_urls.txt` before sending archive requests.

### 4. Submit archive requests

When asked, choose whether to send the collected URLs to the Wayback Machine. If credentials are requested, see [[Internet Archive Credentials]]. Submissions are rate-limited with pauses between requests.

### 5. Review the reports

After the run, check `wayback_archiv_log.csv` and the separate failure/redirect lists. See [[Output Files]] for the meaning of each file.

## Deutsch

### 1. Programm herunterladen

1. Öffne die [aktuelle Veröffentlichung der Webseiten-Zeitkapsel](https://github.com/Bastelkorb/web-time-capsule/releases/latest).
2. Lade `WebTimeCapsule.exe` aus den Dateien der Veröffentlichung herunter.
3. Speichere die EXE in einem Ordner, in dem sie ihre Berichtsdateien anlegen darf. Die Arbeitsdateien werden neben der EXE gespeichert.
4. Starte das Programm und lass das Konsolenfenster geöffnet, solange es arbeitet.

Lade die EXE nur aus der offiziellen Veröffentlichung herunter. Zeigt Windows eine Sicherheitswarnung, schalte den Schutz nicht automatisch ab; prüfe zuerst, ob du die richtige offizielle Datei heruntergeladen hast.

### 2. Website eingeben

Gib auf Nachfrage eine öffentliche Adresse mit `https://` oder `http://` ein. Meist kannst du auch nur die Domain eingeben; das Programm ergänzt dann HTTPS. Schreib keine Benutzernamen oder Passwörter in die URL.

### 3. Gefundene URLs prüfen

Der Crawler folgt Links innerhalb des ausgewählten Website-Bereichs und prüft verfügbare XML-Sitemaps. Bei der Entscheidung, welche Seiten durchsucht werden dürfen, berücksichtigt er `robots.txt`. Dokumente wie PDFs können als URLs gesammelt werden. Externe Websites, auf die nur verlinkt wird, werden nicht automatisch durchsucht.

Standardmäßig werden höchstens 500 HTML-Seitenaufrufe geprüft. Eine große Website kann deshalb nur teilweise erfasst werden. Prüfe `archiv_urls.txt`, bevor du Archivierungsaufträge sendest.

### 4. Archivierungsaufträge senden

Wenn das Programm fragt, entscheide, ob die gefundenen URLs an die Wayback Machine gesendet werden sollen. Werden Zugangsdaten verlangt, lies [[Internet Archive Credentials]]. Zwischen den Aufträgen liegen Pausen.

### 5. Berichte prüfen

Prüfe nach dem Durchlauf `wayback_archiv_log.csv` und die separaten Fehler- und Weiterleitungslisten. Unter [[Output Files]] wird jede Datei erklärt.
