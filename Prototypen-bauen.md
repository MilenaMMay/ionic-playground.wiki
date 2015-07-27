Gehe auf https://creator.ionic.io und lege dir einen Account an.

Erstelle ein neues Projekt (_new project_) mit einer leeren Startseite (_blank starter page_).

Per _Drag and Drop_ (Ziehen und Loslassen) kannst du Komponenten (_Components_) auf deiner Seite (_Page_) platzieren.

Die Komponenten heißen:
* **_Button Bar_**, Knopfleiste, mehrere _Buttons_, die nebeneinander angeordnet sind
* **_Button_**, Knopf, kann gedrückt werden, um eine Aktion auszuführen, z.B. um Informationen abzuschicken oder eine andere Seite aufzurufen
* **_Card_**, Karte, optisch abgehobene Komponente mit _Header_ (Kopfzeile) und _Footer_ (Fußzeile)
* **_Heading_**, Überschrift, größer als normaler Text
* **_Html_**, _HyperText Markup Language_, "Übertext-Auszeichnungssprache", bietet die Möglichkeit, HTML-Schnipsel einzufügen, führt erstmal zu weit, darf aber ausprobiert werden, siehe auch [[HTML]]
* _Image_
* _List_
* _Markdown_
* _Spacer_
* _Checkbox_
* _Form_
* _Input_
* _Radio_
* _Range_
* _Search_
* _Select_
* _Textarea_
* _Toggle_
* _Item Divider_
* _Item_
* _Item Thumbnail_

Die Komponenten können nacheinander auf der Seite platziert oder ineinander geschachtelt werden.

Beachte, dass nicht alle Komponenten direkt auf der Seite liegen dürfen. Manche benötigen eine andere Komponente als _Wrapper_ (Hülle). 
* Alle Komponenten, in die der Nutzer etwas eingeben oder etwas auswählen kann, müssen in einer _Form_ geschachtelt sein. Das betrifft die Komponenten _Checkbox_, _Input_, _Radio_, _Range_, _Search_, _Select_ und _Toggle_. **(TODO Milena: Was ist mit der _Textarea_?)**
* _Items_ können nur in einer Liste (_List_) verwendet werden, also _Item Divider_, _Item_ und _Item Thumbnail_.