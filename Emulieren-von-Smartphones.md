# Hintergrund

Software benötigt Hardware um zu funktionieren. Hardware, das sind Computer aller Art, also PCs, Laptops, Smartphones, Smartwatches, Fernseher, Waschmaschinen, etc.
Software gliedert sich in Schichten und abstrahiert die Funktionen, die die Hardware bietet (z.B. das Blinken einer LED) und fasst sie zu komplexeren Funktionen zusammen (z.B. mit der Handykamera ein Foto aufnehmen).
Zwischen Hardware und Software und auch zwischen Software verschiedener Schichten gibt es Schnittstellen (_Interfaces_), die definieren, wie die einzelnen Schichten miteinander Informationen austauschen.
Verschiedene Hardware Geräte (_Devices_) bieten der übergeordneten Software unterschiedliche Schnittstellen an, diese sind nicht einheitlich.

Deshalb gibt es viele App-Hersteller, die für jedes Gerät (Android, IOS, Windows Phone, Blackberry) jeweils eine App entwickeln lassen oder auch nur eine App für ein Gerät. Die Entwickler sind dann auf die Entwicklung von Software für das jeweilige Gerät spezialisiert und können so die Software optimal an das Gerät anpassen. Man nennt das _native Apps_, _native_ bedeutet "dort geboren" (_natives_ sind die Ureinwohner eines Landes), _native Apps_ sind also Apps, die auf einem bestimmten Gerät "zu Hause" sind.

Ionic benutzt [Apache Cordova](https://cordova.apache.org/), eine Software, die eine Schnittstelle definiert, mit der man auf verschiedenen Smartphones die gleiche App ausführen kann.

Diese App funktioniert allerdings nur auf Smartphones, nicht auf einem PC, weil dieser wieder eine andere Hardware verwendet als die Smartphones. Um unsere App am PC auszuprobieren, benötigen wir einen Emulator.
Emulieren bedeutet Nachahmen, also tut ein Emulator so, als wäre er ein Smartphone und zwar ein ganz bestimmtes. Wenn man wissen möchte, wie die App mit einem Android oder einem IOS Smartphone aussieht, kann man auch den Emulator nutzen, falls man kein echtes Gerät hat.

# Vorbereitung einmalig pro PC

1. Du benötigst [node.js](https://nodejs.org/), eine Plattform, die von Ionic genutzt wird. Klicke auf _Install_ und folge der Anleitung.
2. Du benötigst Apache Cordova, was Du mit dem _Node Package Manager_ (npm) installieren kannst. Öffne Dein _Terminal_ und tippe folgenden Befehl ein:<br>
`npm install -g cordova ionic`

# Vorbereitung einmalig pro Projekt

1. Du benötigst ein Ionic Projekt auf deinem PC. Folge der Anleitung unter [[Versionskontrolle (Github)]], um es zu erstellen.
2. Öffne Dein Terminal und wechsle in den Ordner, der unter Versionskontrolle ist und Dein Ionic Projekt enthält (`cd [Ordnername]`, cd steht für _change directory_, d.h. Verzeichnis wechseln)
3. Verknüpfe Dein Projekt mit den Plattformen, für die Du den Emulator nutzen möchtest:
 1. Tippe <br>
`cordova platform list`<br>
um eine Liste aller verfügbaren Plattformen zu erhalten. 
 2. Installiere diejenige, die Du benötigst, also z.B.<br>
`ionic platform ios` (wenn Du mit einem Mac Rechner arbeitest)<br>
`ionic platform android` (wenn Du mit einem Windows oder Linux Rechner arbeitest)
 3. Führe erneut <br>
`cordova platform list`<br>
aus, um zu sehen, dass die Plattform installiert wurde.
 4. Welchen Emulator Du benutzen kannst, hängt davon ab, mit was für einem Rechner Du arbeitest. Du kannst auf einem Mac die App als IOS App emulieren und später auf ein Android Smartphone übertragen oder umgekehrt.

# Emulieren

1. Immer, wenn Du etwas an Deinem Projekt verändert hast, musst Du es neu "bauen", das bedeutet, von menschenlesbarer in maschinenlesbare Sprache umwandeln. Dazu führst Du folgenden Befehl aus:<br>
`ionic build [platform]`<br>
wobei Du statt [platform] die gewünschte Plattform (android, ios) einträgst.
2. Danach startest Du den Emulator mit:<br>
`ionic emulate [platform]`<br>

# Weiterführende Links

Indem Du die Befehle `ionic ...` ausgeführt hast, hast Du das Ionic CLI (Command Line Interface, Kommandozeilen-Schnittstelle) verwendet. Emulieren ist nur ein Teil der möglichen Befehle. Wenn Dich interessiert, was die Schnittstelle noch bereithält, findest Du die Dokumentation hier (English): http://ionicframework.com/docs/cli/

Wenn Du die Vorbereitung des PCs aufwändig findest, kann dieses Projekt für Dich interessant sein (Englisch): http://blog.ionic.io/ionic-vagrant-android/