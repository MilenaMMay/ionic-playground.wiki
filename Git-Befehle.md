`git status` listet die aktuellen Änderungen auf und in welchem Zustand sie sich befinden.

`git diff` zeigt die Änderungen an, die man an den Dateien vorgenommen hat, die unter Versionskontrolle stehen.

`git add [Name der Datei oder des Ordners]` fügt die Datei oder den Ordner der Stage ((Vor-)Stufe) hinzu.

`git add .` fügt alle Änderungen der Stage hinzu.

`git commit -m "[Commit Message]"` bündelt die Änderungen, die in der Stage sind, in einen Commit.

`git commit --amend` fügt die Änderungen in der Stage dem letzten Commit hinzu. Dieser darf noch nicht gepusht sein.

`git pull --rebase` lädt den aktuellen Stand des Repositories herunter.

`git push` lädt die aktuell _committeten_ Änderungen hoch.