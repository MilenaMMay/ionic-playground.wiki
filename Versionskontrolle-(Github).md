
**TODO Milena: Trennen: Git und Github - Aufsetzen von Ionic Projekten**

# Hintergrund

Du kennst das bestimmt, wenn Du einen Text schreibst oder schon mal programmiert hast: Du machst einen dummen Fehler, löscht aus Versehen etwas oder aus Absicht und stellst erst einige Zeit später fest, dass Du diesen Abschnitt der Datei doch gebrauchen kannst, aber mit "Rückgängig machen" lässt sich das Verlorene nicht wieder herstellen. Oder Du arbeitest an verschiedenen PCs oder mit anderen Leuten zusammen an der gleichen Datei und schickst jede neue Version per Email hin und her.

Software-Entwickler kennen das, sie arbeiten häufig mit vielen Leuten an den gleichen Dateien und sie machen häufig Fehler, die sie erst Wochen oder Monate oder Jahre später bemerken und müssen dann herausfinden, welche Änderung diesen Fehler zur Anwendung (_App_) hinzugefügt hat.

Deshalb wurden Versionskontrollsysteme (_Version Control Systems_) erfunden. Sie heißen z.B. CVS, SVN und Git.

In einem Versionskontrollsystem gibt es verschiedene Nutzer, die gemeinsam an einem Projekt arbeiten. Fügt ein Nutzer etwas zum Projekt hinzu, schreibt er dazu eine Nachricht (_Commit Message_), in der kurz beschrieben ist, um was für eine Änderung es sich handelt. Das System fügt Datum, Uhrzeit und den Namen des Nutzers hinzu, sodass alle Nutzer nachvollziehen können, warum und wann wer welche Änderung durchgeführt hat. Diese kann man sich jederzeit in einem _Diff_ (_Difference_, Unterschied) ansehen.

Man kann Versionskontrollsysteme in einem eigenen Netzwerk auf einem eigenen Server aufsetzen, aber das ist aufwändig. Wir nutzen stattdessen einen _Cloud-Service_ ("Wolken-Dienst"). Ein _Cloud-Service_ ist überall im Internet verfügbar und unterscheidet meist zwischen öffentlichen (_public_) und privaten (_private_) Informationen. Wenn man seine Informationen öffentlich macht, zahlt man meist nichts, da andere diese Informationen nutzen können. Wenn man einen Cloud-Service so nutzen möchte, dass die dort abgelegten Informationen privat bleiben, muss man meist eine Gebühr zahlen.

Das Projekt https://github.com/MilenaMMay/ionic-playground liegt in meinem öffentlichen (_public_) Bereich. Dadurch erlaube ich anderen Leuten, diese Informationen auch zu nutzen. Die Projekte, die wir in unserer Firma für unsere Kunden entwickeln, liegen im privaten Bereich unseres Firmen-Accounts. Wir und unsere Kunden verdienen mit dieser Software Geld, deshalb möchten wir sie nicht veröffentlichen. Überlegt euch also, was ihr öffentlich und was privat in die _Cloud_ (Wolke) ladet.

Github ist ein _Cloud-Service_, der das Versionskontrollsystem git nutzt. Zusätzlich bietet Github viele nützliche Funktionen, z.B. ein Wiki (siehe [[Dokumentation (Wiki)]]), eine gute grafische Darstellung von _Diffs_, Analysefunktionen und vor allem eine _Community_ (Gemeinschaft), die _Open Source Code_ (Offenen Quellcode) entwickelt, also öffentliche Software, die von anderen Entwicklern gebührenfrei genutzt werden kann und somit zur Bildung und zu günstigen Computersystemen beiträgt.

# Git und Github verwenden

## Git
Installiere [Git auf Deinem PC](https://git-scm.com/book/de/v1/Los-geht%E2%80%99s-Git-installieren):
* Mac: http://sourceforge.net/projects/git-osx-installer/
* Windows: http://msysgit.github.com/

## Github
Erstelle Dir einen Account unter https://github.com/

## Ein neues Projekt erstellen
Projekte heißen bei Github _Repository_ (Ablage), also klicke in Github auf "New Repository", um ein neues Projekt zu erstellen. Als _Repository Name_ nimmst Du einen aussagekräftigen Namen für die App, die Du entwickeln möchtest.

Es gibt die Möglichkeit, "Initialize this repository with a README" zu wählen. Das heißt "Erstelle für dieses Repository eine README (Lies Mich) Datei".
Die README ist das "Deckblatt" eines Projekts und wird angezeigt, wenn man in Github auf der Hauptseite des Projekts ist. Wähl die Option erstmal aus und überleg Dir später, was Du in die README schreiben möchtest. Jedes Projekt hat auch ein Wiki, sodass man unterscheiden muss, welche Informationen man in die README und welche ins Wiki schreibt.

Nachdem Du das Projekt erstellt hast, siehst Du in Github die "SSH clone URL". Diese kopierst Du in die Zwischenablage.

Wechsele nun in Deine Konsole und mit `cd [Ordnername]` (_change directory_, Verzeichnis wechseln) in das Verzeichnis, in dem Du Dein Projekt auf Deinem PC speichern möchtest. Am besten Du erstellst dafür einen Ordner, der in Zukunft nur App-Projekte enthalten soll. Viele Entwickler nennen einen solchen Ordner `workspace` (Arbeitsplatz), aber auch `apps` oder `software-projekte` ist ein guter Name.

Führe in dem Ordner folgenden Befehl aus:<br>
`git clone [SSH clone URL]`<br>
Wobei Du [SSH clone URL] mit der tatsächlichen URL ersetzt, die Du in die Zwischenablage kopiert hast.

Mit `cd [Name des Repositories]` wechselst Du in den Projekt-Ordner. Dieser steht unter Versionskontrolle. Das erkennst Du daran, dass Du `git status` aufrufen kannst.

### Ein mit dem Ionic Creator erstelltes Projekt importieren
1. Stelle sicher, dass Du alle [Vorbereitungen einmalig pro PC](https://github.com/MilenaMMay/ionic-playground/wiki/Emulieren-von-Smartphones#vorbereitung-einmalig-pro-pc) abgeschlossen hast
2. Klicke im Ionic Creator auf "Export"
3. Kopiere den zweiten Eintrag, der ungefähr so aussieht `ionic start [appName] creator:641a...` in die Zwischenablage
4. Wechsele in der Konsole in Deinen Projekt-Ordner
5. Führe den kopierten Befehl dort aus, wobei Du [appName] durch `temp` (temporär) ersetzt
6. Mit `git status` siehst Du jetzt einen neuen Ordner temp in Deinem git Repository
7. Du möchtest aber den Inhalt dieses Ordners direkt in Deinem Verzeichnis liegen haben, also führst Du<br>
`{local dir="[Name des Repositories]"; cd .. && mv $dir/$dir/* $dir && rm -r $dir/$dir && cd $dir}` (Mac oder Linux)<br>
`cd .. && move [Name des Repositories]/temp/* [Name des Repositories] && del [Name des Repositories]/temp`  (Windows, **TODO Milena: noch nicht ausprobiert**)<br>
aus. Siehe auch [[Kommandozeilen-Befehle]]
8. Wechsle danach wieder in den Projekt-Ordner

### Ein neues Ionic Projekt ohne den Creator erstellen
1. Stelle sicher, dass Du alle [Vorbereitungen einmalig pro PC](https://github.com/MilenaMMay/ionic-playground/wiki/Emulieren-von-Smartphones#vorbereitung-einmalig-pro-pc) abgeschlossen hast
2. Wechsele in der Konsole in Deinen Projekt-Ordner
3. Führe einen der drei Befehle aus:
 * `ionic start temp blank` um eine leere App im Ordner `temp` zu erstellen
 * `ionic start temp tabs` um eine App mit _Tabs_ (Reitern) im Ordner `temp` zu erstellen 
 * `ionic start temp sidemenu` um eine App mit einem _Sidemenu_ (Seitenleiste) im Ordner `temp` zu erstellen
4. Mit `git status` siehst Du jetzt einen neuen Ordner temp in Deinem git Repository
5. Du möchtest aber den Inhalt dieses Ordners direkt in Deinem Verzeichnis liegen haben, also führst Du<br>
`{local dir="[Name des Repositories]"; cd .. && mv $dir/$dir/* $dir && rm -r $dir/$dir && cd $dir}` (Mac oder Linux)<br>
`cd .. && move [Name des Repositories]/temp/* [Name des Repositories] && del [Name des Repositories]/temp`  (Windows)<br>
aus. Siehe auch [[Kommandozeilen-Befehle]]
6. Wechsle danach wieder in den Projekt-Ordner

## Zu einem bestehenden Repository beitragen
Auch zu Repositories von Freunden kannst Du beitragen wie zu Deinem eigenen. Also kannst Du es auch mit<br>
`git clone [SSH clone URL]`<br>
runterladen und dazu beitragen. Wichtig ist nur: Sprich Dich mit den Leuten ab, zu deren Repositories Du beitragen möchtest.

Wenn Du möchtest, dass nur Menschen, denen Du das erlaubt hast, zu Deinem Repository beitragen, kannst das in den Einstellungen (_Settings_) eines _Repositories_ angeben.

Wenn Du zu öffentlichen Repositories von Menschen beitragen möchtest, die Du nicht persönlich kennst, weil Du gerne ein Teil der _Open Source Community_ (Gemeinschaft für öffentlichen Quellcode) werden möchtest, beachte die Regeln der Zusammenarbeit, die hier gelten, siehe auch: https://help.github.com/categories/collaborating/

## Funktionen von git
### Status (Zustand)
`git status` listet die aktuellen Änderungen auf und in welchem Zustand sie sich befinden.

### Diff (Difference, Unterschied)
`git diff` zeigt die Änderungen an, die man an den Dateien vorgenommen hat, die unter Versionskontrolle stehen.

### Add (Hinzufügen)
`git add [Name der Datei oder des Ordners]` fügt die Datei oder den Ordner der _Stage_ ((Vor-)Stufe) hinzu. Die Dateien in der _Stage_ sind jetzt bereit für den Commit. Änderungen (_Changes_), die noch nicht in der Vorstufe (_not staged_) sind sowie Dateien, die nicht unter Versionskontrolle sind (_untracked files_), werden nicht committed. So kann man kleine Pakete von Änderungen in einen Commit bündeln und muss nicht alle Änderungen auf einmal hochladen.

`git add .` fügt alle Änderungen der _Stage_ hinzu.

### Commit (Übergeben)
`git commit -m "[Commit Message]"` bündelt die Änderungen, die in der Stage sind, in einen Commit, wobei die [Commit Message] kurz erklären soll, was und warum es geändert wurde. Die Änderungen sind jetzt gebündelt, aber noch nicht hochgeladen.

`git commit --amend` fügt die Änderungen in der Stage dem letzten Commit hinzu. Dieser darf noch nicht gepusht sein.

### Pull (Ziehen, Holen)
Bevor man die eigenen Änderungen hochlädt, sollte man `git pull --rebase` ausführen. Damit lädt man den aktuellen Stand des Repositories herunter. _Rebase_ bedeutet "eine neue Basis setzen" und bewirkt, dass der _Commit_, den man noch hochladen möchte, den Änderungen, die bereits hochgeladen sind, nachgestellt wird. Manchmal passieren beim _Pullen_ _Merge_-Konflikte (_Merge_, Zusammenführen), weil jemand anderes die gleiche Zeile verändert hat wie man selbst. Diese muss man auflösen, bevor man die eigenen Änderungen hochlädt.

### Push (Schubsen, Wegschieben)
Mit `git push` lädt man die aktuell _committeten_ Änderungen hoch. Jetzt kann man sie auch im Browser auf Github sehen und den _Diff_ dort nochmal überprüfen.