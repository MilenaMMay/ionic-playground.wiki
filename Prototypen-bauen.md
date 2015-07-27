Gehe auf https://creator.ionic.io und lege dir einen Account an.

Erstelle ein neues Projekt (_new project_) mit einer leeren Startseite (_blank starter page_).

Per _Drag and Drop_ (Ziehen und Loslassen) kannst du Komponenten (_Components_) auf deiner Seite (_Page_) platzieren.

Die Komponenten heißen:
* **_Button Bar_**, Knopfleiste, mehrere _Buttons_, die nebeneinander angeordnet sind
* **_Button_**, Knopf, kann gedrückt werden, um eine Aktion auszuführen, z.B. um Informationen abzuschicken oder eine andere Seite aufzurufen (mit _Link_, Verknüpfung)
* **_Card_**, Karte, optisch abgehobene Komponente mit _Header_ (Kopfzeile) und _Footer_ (Fußzeile)
* **_Heading_**, Überschrift, größer als normaler Text
* **_Html_**, _HyperText Markup Language_, "Übertext-Auszeichnungssprache", bietet die Möglichkeit, HTML-Schnipsel einzufügen, führt erstmal zu weit, darf aber ausprobiert werden, siehe auch [[HTML]]
* **_Image_**, Bild, benötigt eine URL als Quelle (_Image src_, _src_ steht für _source_ = Quelle), wenn du ein öffentliches Bild braucht, nutze http://lorempixel.com
* **_List_**, Liste, enthält Elemente (_Items_)
* **_Markdown_**, bietet ähnlich wie die _Html_ Komponente die Möglichkeit, einen Text-Bereich freier zu gestalten, mit der _Markdown_ Sprache, siehe hierzu [[Dokumentation (Wiki)]]
* **_Spacer_**, Abstandshalter (_Space_ bedeutet leerer Raum, deshalb heißt sowohl das Weltall als auch die Leertaste _Space_), kann beliebigen Abstand zwischen Komponenten erzeugen, aber nur nutzen, wenn wirklich nötig, die Komponenten sind so gebaut, dass sie unter und nebeneinander gut aussehen und zu viele eigene Abstände nicht nötig sein sollten
* **_Checkbox_**, Kontrollkästchen, bietet dem Nutzer mehrere Möglichkeiten (_Options_), von denen der Nutzer beliebig viele aktivieren kann, also keine, manche oder alle
* **_Form_**, Formular, beinhaltet ein bis mehrere Elemente, in die der Nutzer etwas eingeben oder von denen der Nutzer etwas auswählen kann, damit diese Informationen an die App gesendet werden können, siehe unten
* **_Input_**, Eingabe, hier kann der Nutzer in einer Zeile einen Text aus beliebigen Zeichen eingeben - um das Format der Eingabe zu beschränken, kann man den _Type_ (Art) ändern
* **_Radio_**, Optionsschalter, häufig auch _Radio Button_, bietet dem Nutzer mehrere Möglichkeiten, von denen genau eine aktiviert sein muss, also eine Entweder-Oder-Oder-...-Entscheidung
* **_Range_**, Bereich, bietet dem Nutzer die Möglichkeit, einen Wert stufenlos zu regulieren, z.B. die Lautstärke oder die Helligkeit
* **_Search_**, Suche, Eingabefeld, das dem Nutzer verdeutlicht, dass er einen Suchbegriff eingeben soll
* **_Select_**, Auswahl, klappt eine Liste von Möglichkeiten auf, aus denen der Nutzer eine wählen muss, die Funktion ist die gleiche wie die die _Radio_ Komponente, wird nur anders dargestellt. Wähle die _Radio_ Komponente bei wenigen Möglichkeiten und die _Select_ Komponente bei vielen Möglichkeiten, um die Seite übersichtlich zu gestalten 
* **_Textarea_**, Textbereich, Eingabefeld ähnlich wie _Input_, nur mehrzeilig, also für viel Text
* **_Toggle_**, Schalter, wird verwendet, um eine Option zu aktivieren oder zu deaktivieren, gleiche Funktion wie die der _Checkbox_, wird nur anders dargestellt
* **_Item Divider_**, Element Trenner, kann in einer Liste verwendet werden, um Überschriften zwischen Elementen einzufügen und sie zu gliedern
* **_Item_**, Element, kann in einer Liste verwendet werden
* **_Item Thumbnail_**, Element (mit) _Thumbnail_, _Thumbnail_ bedeutet Daumennagel und bezeichnet ein Bild, das ungefähr die Größe eines Daumennagels hat, solche Bilder werden verwendet um z.B. das Bild einer Person an einer Chat-Nachricht oder einem Kommentar darzustellen oder bei einer Liste von Suchergebnissen eine Vorschau auf die einzelnen Einträge zu bieten, wenn diese sich mit einem Bild besser beschreiben lassen als mit wenigen Worten (ebay, chefkoch...)

Die Komponenten können nacheinander auf der Seite platziert oder ineinander geschachtelt werden.

Beachte, dass nicht alle Komponenten direkt auf der Seite liegen dürfen. Manche benötigen eine andere Komponente als _Wrapper_ (Hülle). 
* Alle Komponenten, in die der Nutzer etwas eingeben oder etwas auswählen kann, müssen in einer _Form_ geschachtelt sein. Das betrifft die Komponenten _Checkbox_, _Input_, _Radio_, _Range_, _Search_, _Select_ und _Toggle_. **(TODO Milena: Was ist mit der _Textarea_?)**
* _Items_ können nur in einer Liste (_List_) verwendet werden, also _Item Divider_, _Item_ und _Item Thumbnail_.

Mit dem _Toggle_ im Ionic Creator _Edit_ / _Test_ (Bearbeiten / Ausprobieren) kannst Du in den _Test_-Modus schalten und dort deine App ausprobieren. Das ist bereits die Emulation eines Smartphones im Browser, siehe auch [[Emulieren von Smartphones]].

**Achtung:** Die Performance des Ionic Creators ist manchmal schlecht. Es kann sein, dass man keine Möglichkeiten hat, Seiten zu verknüpfen, obwohl man verschiedene Seiten angelegt hat. Da hilft nur: Geduld, nochmal laden, später nochmal probieren.