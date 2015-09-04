Der Ionic Creator hilft beim visuellen Prototypen. Erstelle einen Prototyp, siehe [[Prototypen bauen]].

Wenn die App anders aussieht als im Creator, kann es sein, dass Du einen Bug gefunden hast. Hier sind alle [bekannten Bugs des Ionic Creators](https://github.com/driftyco/ionic-creator-issues/issues) aufgelistet.

## Ein mit dem Ionic Creator erstelltes Projekt importieren
1. Stelle sicher, dass Du alle Vorbereitungen einmalig pro PC abgeschlossen hast (TODO verlinken?)
1. Klicke im Ionic Creator auf "Export"
1. Kopiere den zweiten Eintrag, der ungefähr so aussieht `ionic start [appName] creator:641a...` in die Zwischenablage
1. Wechsele in der Konsole in den Ordner, in dem Du Deine Projekte ablegst: `cd workspace`
1. Führe den kopierten Befehl dort aus, wobei Du [appName] durch den Namen ersetzt, den Du Deiner App gibst
1. Wechsle in Deinen Projekt-Ordner: `cd [appName]`

## Unter Versionskontrolle bringen
Bevor Du Deinen Code änderst, ist es sinnvoll, ihn [[Versionskontrolle (Github)]] zu bringen, damit Du Deine Änderungen nachvollziehen und ggf. rückgängig machen kannst.

## Refactoring (Überarbeiten)

Bevor Du jedoch weiterentwickeln kannst, solltest Du den generierten Code menschenlesbarer machen (_refactoren_, überarbeiten). Orientiere Dich dabei an der Struktur wie Du sie in meinem Beispiel Projekt oder einem Projekt, das mit der Ionic CLI erzeugt wurde, vorfindest.

In den nächsten Schritten erkläre ich, wie ich ein Ionic Creator Projekt refactored habe. Das Wichtigste beim Programmieren ist, dass man kleine Schritte macht und nach jedem Schritt testet, ob die Software noch funktioniert, d.h. einmal den Emulator (`ionic build` und `ionic emulate`) ausführt und die App ausprobiert.
* [Teile den Code für die verschiedenen Seiten in verschiedene Dateien
(Änderungen im Ordner platforms sind generiert)](https://github.com/MilenaMMay/ionic-playground/commit/35a3b11f3a5590d3bec281f760048e92217d72a8#diff-ab469c2203f00940178ab4d78eacaad6)
* [Gib den Seiten menschenlesbare Namen, die ausdrücken, wofür diese Seite ist (Änderungen im platforms Ordner sind generiert)](https://github.com/MilenaMMay/ionic-playground/commit/9b77aa0128454324deacf4632c52675ad6184b01#diff-1963d26dca8cbfe9aeec5b5b0d6bc6c9)
* [Verschiebe den generierten Javascript Code von der index.html in app.js um Komponenten und Verhalten zu trennen](https://github.com/MilenaMMay/ionic-playground/commit/4055c9fc461b71bfb2004881907c44e11726ee81)

