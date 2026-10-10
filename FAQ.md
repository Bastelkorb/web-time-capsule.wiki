# FAQ | Frequently Asked Questions / Häufige Fragen

[English](#english) · [Deutsch](#deutsch)

## English

### Does a `SUCCESS` status guarantee the complete website was archived?
No. It means the archive service reported a successful capture for the requested page identity. Images, scripts, embedded media, dynamic features, or other pages may still be missing.

### Can the tool prevent redirects?
No. It can detect and report redirects, and it can skip a URL that redirects during the pre-check. It cannot change the behaviour of the live website.

### Why do I need Internet Archive credentials?
Some automated Save Page Now requests require S3 Access Key and Secret Key credentials. See [[Internet Archive Credentials]].

### Does the tool crawl every website linked from the starting website?
No. It primarily follows links within the selected website scope. External websites are not automatically crawled just because a page links to them.

### Why are some pages missing?
The site may be offline, restrict automated access, disallow crawling in `robots.txt`, use JavaScript-generated navigation, or exceed the page limit. Some links may also require a login or a browser session.

### Where are the results saved?
Reports are saved beside the executable. See [[Output Files]].

### Where can I download the program?
From the [latest official release](https://github.com/Bastelkorb/web-time-capsule/releases/latest).

## Deutsch

### Garantiert `SUCCESS`, dass die komplette Website archiviert wurde?
Nein. Es bedeutet, dass der Archivdienst eine erfolgreiche Aufnahme für die angefragte Seitenidentität gemeldet hat. Bilder, Skripte, eingebettete Medien, dynamische Funktionen oder andere Seiten können trotzdem fehlen.

### Kann das Tool Weiterleitungen verhindern?
Nein. Es kann Weiterleitungen erkennen und protokollieren und eine bei der Vorprüfung weiterleitende URL überspringen. Das Verhalten der Live-Website kann es nicht ändern.

### Warum benötige ich Zugangsdaten des Internet Archive?
Für manche automatisierten Save-Page-Now-Aufträge werden S3-Access-Key und Secret-Key benötigt. Siehe [[Internet Archive Credentials]].

### Durchsucht das Tool jede Website, auf die von der Startseite verlinkt wird?
Nein. Es folgt hauptsächlich Links innerhalb des ausgewählten Website-Bereichs. Externe Websites werden nicht allein deshalb automatisch durchsucht, weil eine Seite auf sie verweist.

### Warum fehlen manche Seiten?
Die Website kann offline sein, automatisierte Zugriffe einschränken, das Durchsuchen in `robots.txt` verbieten, eine JavaScript-generierte Navigation nutzen oder das Seitenlimit überschreiten. Manche Links erfordern außerdem eine Anmeldung oder eine bestehende Browsersitzung.

### Wo werden die Ergebnisse gespeichert?
Die Berichte werden neben der EXE gespeichert. Siehe [[Output Files]].

### Wo kann ich das Programm herunterladen?
Über die [aktuelle offizielle Veröffentlichung](https://github.com/Bastelkorb/web-time-capsule/releases/latest).
