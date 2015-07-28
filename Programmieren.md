wie man den Code des Prototyps in einem Texteditor anpasst und erweitert

Sieh Dir die Ordner und Dateien in Deinem Projekt-Ordner an.

* hooks, Haken, hier kann man sich in die CLI (_Command Line Interface_, Kommandozeilenschnittstelle) Befehle einhängen, wenn der Standard nicht ausreicht - erstmal ignorieren
* platforms, Plattformen, hier befindet sich Code, der dazu dient, die App für das jeweilige Gerät zu übersetzen - hier drin muss man nur etwas ändern, wenn der Standard nicht ausreicht - erstmal ignorieren
* plugins, Zusatzprogramme, hier wird zusätzliche Software installiert, wenn man sie benötigt - erstmal ignorieren
* **scss**, _Syntactic Cascading Style Sheets_ ("Syntaktische geschachtelte Stil Zettel"), werden verwendet, um das Design der Anwendung zu definieren
 * **ionic.app.scss**, in dieser Datei kannst Du die Werte von Farben und Schriftarten überschreiben, um das vorgegebene Design anzupassen, siehe auch [[CSS]]
* **www**, _World Wide Web_, Weltweites Netz, also das Internet, in diesem Ordner befindet sich die Logik Deiner App
 * css, _Cascading Style Sheets_ ("Geschachtelte Stil Zettel") werden verwendet, um ein eigenes Design für die App zu definieren, wir nutzen aber die einfachere Methode, nur einzelne Werte in der ionic.app.scss anzupassen, siehe oben - erstmal ignorieren 
 * **img**, _Images_, Bilder, hier legst Du Bilder ab, die Du in der App nutzen möchtest
 * **js**, _Javascript_, 
 * lib
 * templates
* README.md
* bower.json
* config.xml
* gulpfile.js
* ionic.project
* package.json