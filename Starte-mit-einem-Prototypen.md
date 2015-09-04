Der Ionic Creator hilft beim visuellen Prototypen. Erstelle einen Prototyp und exportiere ihn, siehe [[Prototypen bauen]].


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


Bevor Du jedoch weiterentwickeln kannst, solltest Du den generierten Code menschenlesbarer machen (_refactoren_, überarbeiten). Orientiere Dich dabei an der Struktur wie Du sie in meinem Beispiel Projekt oder einem Projekt, das mit der Ionic CLI erzeugt wurde, vorfindest.

In den nächsten Schritten erkläre ich, wie ich ein Ionic Creator Projekt refactored habe. Das Wichtigste beim Programmieren ist, dass man kleine Schritte macht und nach jedem Schritt testet, ob die Software noch funktioniert, d.h. einmal den Emulator (`ionic build` und `ionic emulate`) ausführt und die App ausprobiert.
* [Teile den Code für die verschiedenen Seiten in verschiedene Dateien
(Änderungen im Ordner platforms sind generiert)](https://github.com/MilenaMMay/ionic-playground/commit/35a3b11f3a5590d3bec281f760048e92217d72a8#diff-ab469c2203f00940178ab4d78eacaad6)
* [Gib den Seiten menschenlesbare Namen, die ausdrücken, wofür diese Seite ist (Änderungen im platforms Ordner sind generiert)](https://github.com/MilenaMMay/ionic-playground/commit/9b77aa0128454324deacf4632c52675ad6184b01#diff-1963d26dca8cbfe9aeec5b5b0d6bc6c9)
* [Verschiebe den generierten Javascript Code von der index.html in app.js um Komponenten und Verhalten zu trennen](https://github.com/MilenaMMay/ionic-playground/commit/4055c9fc461b71bfb2004881907c44e11726ee81)

Wenn die App anders aussieht als im Creator, kann es sein, dass Du einen Bug gefunden hast. Hier sind alle [bekannten Bugs des Ionic Creators](https://github.com/driftyco/ionic-creator-issues/issues) aufgelistet.
