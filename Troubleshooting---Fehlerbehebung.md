# Troubleshooting | Fehlerbehebung

[English](#english) · [Deutsch](#deutsch)

## English

### The website cannot be scanned

- Check that the address starts with `http://` or `https://` and is publicly accessible.
- Check your connection and try opening the address in a browser.
- The website may restrict crawling, return errors, require JavaScript, or require a login. The tool does not bypass these restrictions.
- The crawler respects `robots.txt`; pages disallowed for the crawler are not processed.
- The default limit is 500 HTML-page requests. A large website may be only partly scanned.

### `AUTH_ERROR`

The Internet Archive rejected the credentials. Check the S3 Access Key and Secret Key at [the account settings page](https://archive.org/account/s3.php). These are not your normal account password. See [[Internet Archive Credentials]].

### `RATE_LIMIT`

The archive service is limiting requests. Stop the run and try again later. Do not shorten the wait between requests or repeatedly retry while the limit is active.

### `REDIRECTED` or `REDIRECTED_SKIPPED`

The live site or archive service pointed to a different URL. Review `archiv_weiterleitungen.csv` and `wayback_archiv_log.csv`. The program cannot disable a server-side redirect. If an old page now redirects to the homepage, try searching the Wayback Machine for older captures of the original URL.

### `PENDING`

The program did not receive a confirmed final result. Open any provided snapshot URL and check later, or retry if appropriate. A pending result is not the same as a confirmed success.

### The program closes or reports an unexpected error

- Keep the console open and note the exact error text.
- Check that the folder containing the EXE is writable.
- Make a copy of report files before restarting, because some reports can be replaced on a new run.
- When asking for help, share the error text and non-sensitive logs only. Remove API keys, private URLs, personal data, and authentication tokens.

## Deutsch

### Die Website lässt sich nicht durchsuchen

- Prüfe, ob die Adresse mit `http://` oder `https://` beginnt und öffentlich erreichbar ist.
- Prüfe die Internetverbindung und öffne die Adresse testweise im Browser.
- Die Website kann den Crawler einschränken, Fehler zurückgeben, JavaScript benötigen oder eine Anmeldung verlangen. Das Tool umgeht solche Beschränkungen nicht.
- Der Crawler berücksichtigt `robots.txt`; für den Crawler gesperrte Seiten werden nicht verarbeitet.
- Standardmäßig werden höchstens 500 HTML-Seitenaufrufe geprüft. Eine große Website kann daher nur teilweise erfasst werden.

### `AUTH_ERROR`

Das Internet Archive hat die Zugangsdaten abgelehnt. Prüfe Access Key und Secret Key in den [S3-Kontoeinstellungen](https://archive.org/account/s3.php). Es handelt sich nicht um dein normales Kontopasswort. Siehe [[Internet Archive Credentials]].

### `RATE_LIMIT`

Der Archivdienst begrenzt die Anfragen. Beende den Durchlauf und versuche es später erneut. Verkürze nicht die Wartezeit und wiederhole die Anfragen nicht ständig, solange die Begrenzung aktiv ist.

### `REDIRECTED` oder `REDIRECTED_SKIPPED`

Die Live-Website oder der Archivdienst hat auf eine andere URL verwiesen. Prüfe `archiv_weiterleitungen.csv` und `wayback_archiv_log.csv`. Das Programm kann serverseitige Weiterleitungen nicht abschalten. Leitet eine alte Unterseite inzwischen auf die Startseite um, suche in der Wayback Machine nach älteren Aufnahmen der ursprünglichen URL.

### `PENDING`

Das Programm hat kein bestätigtes Endergebnis erhalten. Öffne eine angegebene Snapshot-URL und prüfe später erneut oder starte bei Bedarf einen neuen Versuch. Ein ausstehendes Ergebnis ist kein bestätigter Erfolg.

### Das Programm schließt sich oder meldet einen unerwarteten Fehler

- Lass das Konsolenfenster geöffnet und notiere die genaue Fehlermeldung.
- Prüfe, ob der Ordner mit der EXE beschreibbar ist.
- Sichere Protokolldateien vor einem Neustart, weil einige Berichte beim nächsten Durchlauf ersetzt werden können.
- Wenn du Hilfe suchst, teile nur die Fehlermeldung und nicht vertrauliche Protokolle. Entferne API-Schlüssel, private URLs, persönliche Daten und Anmeldetokens.
