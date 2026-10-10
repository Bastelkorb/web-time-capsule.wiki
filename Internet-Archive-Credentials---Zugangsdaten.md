# Internet Archive Credentials | Zugangsdaten

[English](#english) · [Deutsch](#deutsch)

## English

Some automated Save Page Now requests require Internet Archive S3 credentials.

### Where to find them

1. Sign in to your Internet Archive account.
2. Open [Internet Archive S3 settings](https://archive.org/account/s3.php).
3. Use the **Access Key** and **Secret Key** shown there. These are not your normal account password.
4. Enter them only in the application when prompted. The Secret Key is entered as hidden text and the program does not write it to a report file.

### Keep your keys private

- Never paste the Secret Key into a GitHub issue, wiki page, screenshot, public file, or support message.
- If you think a key has been exposed, use Internet Archive's account settings to review or replace it.
- Do not put keys in the website URL.

The program can also read the environment variables `IA_ACCESS_KEY` and `IA_SECRET_KEY` when both are set before launch. This is intended for users who are comfortable managing environment variables; never commit these values to a repository.

If authentication fails, double-check that the Access Key and Secret Key belong together and are the S3 keys from the official settings page. Do not keep retrying with the same rejected credentials.

## Deutsch

Für manche automatisierten Save-Page-Now-Aufträge werden S3-Zugangsdaten des Internet Archive benötigt.

### Wo du sie findest

1. Melde dich bei deinem Internet-Archive-Konto an.
2. Öffne die [S3-Einstellungen des Internet Archive](https://archive.org/account/s3.php).
3. Verwende den dort angezeigten **Access Key** und **Secret Key**. Das sind nicht dein normales Kontopasswort.
4. Gib die Schlüssel nur dann im Programm ein, wenn danach gefragt wird. Der Secret Key wird verdeckt eingegeben und vom Programm nicht in eine Protokolldatei geschrieben.

### Bewahre deine Schlüssel geheim auf

- Füge den Secret Key niemals in ein GitHub-Issue, eine Wiki-Seite, einen Screenshot, eine öffentliche Datei oder eine Support-Nachricht ein.
- Wenn du vermutest, dass ein Schlüssel offengelegt wurde, prüfe oder ersetze ihn in den Kontoeinstellungen des Internet Archive.
- Schreib Zugangsdaten niemals in eine Website-URL.

Das Programm kann die Umgebungsvariablen `IA_ACCESS_KEY` und `IA_SECRET_KEY` verwenden, wenn beide vor dem Start gesetzt sind. Das ist für Nutzer gedacht, die sich mit Umgebungsvariablen auskennen. Diese Werte dürfen niemals in ein Repository hochgeladen werden.

Schlägt die Authentifizierung fehl, prüfe, ob Access Key und Secret Key zusammengehören und von der offiziellen S3-Einstellungsseite stammen. Wiederhole nicht ständig Anfragen mit denselben abgelehnten Zugangsdaten.
