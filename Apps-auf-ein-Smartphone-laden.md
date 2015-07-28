# Hintergrund
App Stores, Apps manuell installieren für die Entwicklung, Ionic View...

# Ionic View

Installiere auf Deinem Smartphone oder Tablet "Ionic View": http://view.ionic.io/ (Android oder IOS)

Logge Dich mit Deinem Ionic Account ein. Du hast noch keine Apps ("Whoa! No apps yet?").

Gehe mit dem Terminal in Deinen Projekt-Ordner und tippe<br>
`ionic upload`

Damit gibst Du die App für Dich für Ionic View frei. Du musst Dich mit Deinem Benutzernamen und Passwort authentifizieren.

Auf Deinem Smartphone oder Tablet erscheint jetzt Deine App. Klicke darauf und wähle "_Download files_" (Dateien herunterladen), damit Du sie benutzen kannst.<br>
"_Download files_" ändert sich jetzt in "_Sync to latest_" (Auf aktuellem Stand bringen). Damit kannst Du Deine App updaten, wenn Du sie weiterentwickelt und wieder `ionic build` und `ionic upload` ausgeführt hast.

Mit "View app" (Anwendung ansehen) startest Du Deine App und kannst sie ausprobieren.

Weitere Funktionen:
* "Clear app data", Anwendungsdaten löschen, also alle Daten, die der User für die Anwendung erzeugt hat
* "Delete app", Anwendung löschen, funktioniert bei mir nicht
* "Done", Fertig, geht zurück auf die Startseite, auf der man alle Apps sieht

# Apps Teilen
Deine Apps findest Du auch unter https://apps.ionic.io/apps
Dort kannst Du Deine App mit anderen Leuten teilen. Du benötigst dazu die Emailadresse, mit der derjenige seinen Ionic Account angelegt hat.

Auch mit der CLI kannst Du Apps teilen:<br>
`ionic share [Email-Adresse]`

# Weiterführende Links
* Publish your App with Android (Englisch): http://ionicframework.com/docs/guide/publishing.html
* Publish your Ionic App (Englisch): http://alexbergin.com/2015/creating-publishing-hybrid-apps-ionic