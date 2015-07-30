Du musst die Beispiele nicht der Reihe nach abarbeiten und auch nicht alle selbst machen. Aber wenn Du etwas in einem späteren Beispiel schwer verständlich findest, sieh Dir die Beispiele darüber an: Die ersten Beispiele erklären manche Sachen im Detail, die spätere Beispiele nur kurz erwähnen.

Mache nicht alles nur nach. Wenn Du das Prinzip des Beispiels verstanden hast, übertrage es auf Deine Anwendung - mache es ähnlich, aber gib Deiner Anwendung ein anderes Verhalten und Aussehen.

# Zeige ein Bild an

In meiner Beispiel-Anwendung, die ich mit dem Ionic Creator erstellt habe, werden Bilder referenziert, die nicht existieren. Erstelle Dir einen Ordner `img` im `www` Ordner und lege dort Bilder für Deine App ab.

Bedenke, dass Du die Bilder veröffentlichst, wenn Du Deine App über ein öffentliches Github Repository verwaltest. Nimm deshalb keine privaten Fotos, von denen Du nicht möchtest, dass die ganze Welt sie sehen und teilen darf. Nimm auch keine von irgendwo aus dem Internet (z.B. Google Bildersuche), weil diese wahrscheinlich urheberrechtlich geschützt sind und Du eine Straftat begehst, wenn Du sie in Deiner eigenen App benutzt. <br>
Es gibt Bilder, die öffentlich und frei nutzbar sind (_Open Picture Galleries_, öffentliche Bilder Galerien), diese darfst Du nutzen, z.B. von http://lorempixel.com/. Mit http://lorempixel.com/100/100/ habe ich meine Bilder generiert und dann im Ordner  `www/img` abgespeichert.

Hier findest Du den [Commit](https://github.com/MilenaMMay/ionic-playground/commit/ed719d3ccb31a191d4d5fd1de7279d03ec3d8362).

# Füge einen Controller ein

Siehe hierzu auch [diesen Commit](https://github.com/MilenaMMay/ionic-playground/commit/8ae3d69769dc50eada3370d33454a380b0591ea4#diff-ab469c2203f00940178ab4d78eacaad6).

Lerne: Controller, Submit, Redirect

**TODO Milena: Schritt für Schritt Anleitung**

# Arbeite mit Variablen

Lerne: Variablen und ng-forms

Siehe [Commit](https://github.com/MilenaMMay/ionic-playground/commit/6771220dd6a2fa27251b4c672f11d0e3cb7a0de5).

Wenn Du diese Änderungen bei Dir ausgeführt hast, ist Dir vielleicht ein Fehler aufgefallen: https://github.com/MilenaMMay/ionic-playground/commit/488258dc552e7ad488310f407ddb87174cdbe9a9

**TODO Milena**

# Lade Daten von einem Service

Lerne: Service, der Random Infos ausgibt, z.B. Bilder auf der der hello Seite

https://github.com/MilenaMMay/ionic-playground/commit/8f0f1c7c66dae36da588e80a877141efc658f14e

**TODO Milena**

# Schicke ein Formular ab

Lerne: Request Parameters, Speichern von Infos im Service, ein bisschen REST

# Füge Tabs hinzu



# Füge eine Sidebar hinzu



**TODO Milena**

# Refactoring (Überarbeiten)
Diese Schritte sollte man durchführen, wenn man mit einem vom Ionic Creator generierten Projekt arbeitet:
* [Teile den Code für die verschiedenen Seiten in verschiedene Dateien
(Änderungen im Ordner platforms sind generiert)](https://github.com/MilenaMMay/ionic-playground/commit/35a3b11f3a5590d3bec281f760048e92217d72a8#diff-ab469c2203f00940178ab4d78eacaad6)
* [Gib den Seiten menschenlesbare Namen, die ausdrücken, wofür diese Seite ist (Änderungen im platforms Ordner sind generiert)](https://github.com/MilenaMMay/ionic-playground/commit/9b77aa0128454324deacf4632c52675ad6184b01#diff-1963d26dca8cbfe9aeec5b5b0d6bc6c9)
* [Verschiebe den generierten Javascript Code von der index.html in app.js um Komponenten und Verhalten zu trennen](https://github.com/MilenaMMay/ionic-playground/commit/4055c9fc461b71bfb2004881907c44e11726ee81)

# Weiterführende Links
* Angular Routing (Englisch): https://github.com/angular-ui/ui-router/wiki/URL-Routing