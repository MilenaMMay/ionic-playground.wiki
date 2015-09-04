Wähle eines der drei Layouts und erzeuge ein neues App Gerüst, in das Du Deine eigenen Ideen einfließen lassen kannst. Denke daran, die Namen der Seiten zu ändern, wenn Du ihren Inhalt veränderst, sodass ihr Name für den Inhalt steht, damit der Code menschenlesbar bleibt.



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

## Unter Versionskontrolle bringen
Bevor Du Deinen Code änderst, ist es sinnvoll, ihn [[Versionskontrolle (Github)]] zu bringen, damit Du Deine Änderungen nachvollziehen und ggf. rückgängig machen kannst.
