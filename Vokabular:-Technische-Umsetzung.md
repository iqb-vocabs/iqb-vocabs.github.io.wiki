# Anlegen/Entwurf
Die erste Version eines Vokabulars wird zunächst in einem IQB-eigenen JSON-Format vorgenommen. Dieses Format ist gut dafür geeignet, die Werte, Kürzel, Namen, Beschreibungen usw. einzutragen. Ein Editor z. B. wie [Notepad++](https://notepad-plus-plus.org/downloads/) kann dabei durch farbliche Hervorhebungen und Validierung unterstützen.

# Erzeugen ttl
Aus diesem Entwurf werden durch ein Python-Script [ttl-Dateien](https://de.wikipedia.org/wiki/Turtle_(Syntax)) erzeugt. Dieses eher schlecht editierbare Format ist die Voraussetzung für die nachfolgenden Schritte. Die ttl-Dateien laden wir nach `iqb-vocabs` hoch.

Wir nutzen in den ttl-Dateien die Namensräume skos und dct.

[Beispiel Bildungsstandards 2022 Deutsch Primar ttl](https://github.com/iqb-vocabs/Bildungsstandard2022-Deutsch-Primar/blob/main/iqb_Deutsch%20Primar_bistas.ttl)

# Übertragung nach skohub.io
Über ein Webhook im jeweiligen Repository werden die ttl-Dateien nach skohub exportiert. Dieser Zielort ermöglicht eine Html-Ansicht zur Prüfung bzw. allgemein zur Kommunikation über das Vokabular. 

[Beispiel Bildungsstandards 2022 Deutsch Primar Html](https://w3id.org/iqb/bista22dep/bistas)

Außerdem stellt skohub einen Zugriff bereit, mit dem das gesamte Vokabular als eine JSON-Datei abgerufen werden kann. Das erleichtert die Programmierung entsprechender Module in Anwendungen.

[Beispiel Bildungsstandards 2022 Deutsch Primar JSON](https://w3id.org/iqb/bista22dep/bistas/index.json)

# Einrichten einer persistenten ID
Die IQB-Vokabulare werden mit einer w3id versehen. So ist es früh möglich, mit Vokabularen zu arbeiten, auch wenn sie vorerst auf einer vorläufigen Testinstanz von Skohub liegen.
