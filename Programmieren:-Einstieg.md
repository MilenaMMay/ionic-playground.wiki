# Dateien

Sieh Dir die Ordner und Dateien in Deinem Projekt-Ordner an. 
Vergleiche die Ordner,
* die Du mit dem Ionic Creator erstellt hast
* die Du mit der CLI (_Command Line Interface_, Kommandozeilenschnittstelle) erstellt hast 
* den Du von meinem Github Repository geforkt hast

Sie enhalten (manche Ordner enthalten einige Dateien nicht):

* hooks --- Haken, hier kann man sich in die CLI Befehle einhängen, wenn der Standard nicht ausreicht - erstmal ignorieren
* platforms --- Plattformen, hier befindet sich Code, der dazu dient, die App für das jeweilige Gerät zu übersetzen - hier drin muss man nur etwas ändern, wenn der Standard nicht ausreicht - erstmal ignorieren
* plugins --- Zusatzprogramme, hier wird zusätzliche Software installiert, wenn man sie benötigt - erstmal ignorieren
* **scss** --- _Syntactic Cascading Style Sheets_ ("Syntaktische geschachtelte Stil Zettel"), werden verwendet, um das Design der Anwendung zu definieren
 * **ionic.app.scss** --- in dieser Datei kannst Du die Werte von Farben und Schriftarten überschreiben, um das vorgegebene Design anzupassen, siehe auch [[CSS]]
* **www** --- _World Wide Web_, Weltweites Netz, also das Internet, in diesem Ordner befindet sich Deine App
 * css --- _Cascading Style Sheets_ ("Geschachtelte Stil Zettel") werden verwendet, um ein eigenes Design für die App zu definieren, wir nutzen aber die einfachere Methode, nur einzelne Werte in der ionic.app.scss anzupassen, siehe oben - erstmal ignorieren 
 * **img** --- _Images_ (Bilder), hier legst Du Bilder ab, die Du in der App nutzen möchtest
 * **js** --- _[[Javascript]]_ (ist der Name einer Programmier-Sprache), hier befindet sich ein Teil der Logik Deiner App
    * **app.js** --- definiert die _Routes_ (Verbindungen), d.h. wie eine Seiten aufgerufen wird, welches _Template_ (Vorlage) angezeigt werden soll und welcher Controller für die Seite zuständig ist. **Wenn Du eine neue Seite einfügen möchtest, musst Du hier etwas ändern.**
    * **controllers.js** --- beschreibt, welche Logik ausgeführt werden soll, wenn eine Seite aufgerufen wird. **Wenn Du das Verhalten Deiner Anwendung anpassen möchtest, musst Du hier etwas ändern.**
    * **services.js** --- wird benötigt, wenn man viel Logik schreiben muss, um zu beschreiben, was passiert - dann macht es Sinn, diese Logik in einen _Service_ (Dienst) auszulagern, damit der _Controller_ (_Steuerung_) übersichtlich bleibt
 * lib --- _libraries_ (Bibliotheken), Software von anderen Leuten, die Du benutzt - erstmal ignorieren
 * **templates** --- Vorlagen, hier befinden sich die einzelnen Seiten, sie sind in [[HTML]] geschrieben. **Wenn Du auf den Seiten Deiner Anwendung  Komponenten hinzufügen oder wegnehmen möchtest, musst Du hier etwas ändern.**
* README.md --- Das Deckblatt Deiner Anwendung für Github. Es ist mit Markdown geschrieben, siehe [[Dokumentation (Wiki)]].
* bower.json, config.xml, gulpfile.js, ionic.project, package.json --- sind Konfigurationsdateien - ignorieren

# Entwicklungsumgebung
Um zu programmieren, benötigst Du eine Entwicklungsumgebung. Es gibt IDEs, Integrated Development Environments, Integrierte Entwicklungsumgebungen, das sind spezielle Programme, die Dich beim Programmieren unterstützen.

Wir benutzen aber nur einen Texteditor und die Konsole. 

Mit dem Texteditor bearbeiten wir den Code. Der Vorteil eines Texteditors liegt darin, dass er den Code sehr viel schneller lädt als eine IDE, weil diese meist viele Unterstützungs-Programme laden muss.

Als Texteditor kann man zum Beispiel [Sublime](http://www.sublimetext.com/) oder [Notepad++](https://notepad-plus-plus.org/) nutzen. Aber es geht auch der bereits installierte Texteditor des PCs.

Mit der Konsole können wir die Git Befehle nutzen (siehe [[Versionskontrolle (Github)]]) und das Ionic CLI zum Bauen, Emulieren und Hochladen unserer App (siehe [[Emulieren von Smartphones]] [[Apps auf ein Smartphone laden]]). Die Konsole ist sehr mächtig, weil man viele Programme installieren kann, die einem beim Programmieren unterstützen. Anders als bei der IDE werden diese nicht beim Start geladen, sondern nur, wenn man sie braucht.

# Wie hängt alles zusammen?

Im Wesentlichen brauchst Du Dich nur auf folgende Dateien konzentrieren:
* www/js/app.js
* www/js/controller.js
* www/templates/...
* www/index.html


# Eine eigene App entwickeln
Egal, was Du machst, bring Dein Projekt unter [[Versionskontrolle (Github)]].

Arbeitet zusammen! Zu zweit, zu dritt oder zu viert, mal zu zweit an einem PC, mal alleine an einem PC, sodass ihr euch gegenseitig helfen könnt, aber auch kleine Aufgaben alleine lösen könnt und versteht, wie man mit Git gemeinsam an einem Repository arbeiten kann.

Es gibt verschiedene Möglichkeiten, Deine eigene App anzufangen. Such Dir aus, welche Dir am besten gefällt:

* [[Starte mit einem Prototypen]]
* [[Starte mit der Ionic CLI]]
* [[Starte mit einem Beispiel-Projekt]]

# Weiterführende Links
* Ionic Documentation (Englisch): http://ionicframework.com/docs/
* Ionic Concepts (Englisch): http://ionicframework.com/docs/concepts/structure.html
* Ionic Examples (Englisch): http://codepen.io/ionic/public-list/