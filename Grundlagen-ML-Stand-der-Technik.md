# Stand der Technik

## Bibliotheken und Frameworks

Programmiert wird in Python, da es dafür viele Möglichkeiten der
kostenlosen Benutzung von Frameworks gibt. Die Modelle sind in aktuellen
Versionen trainiert worden. In der Schnittstelle zur Maschine ist die
Python-Version 3.6.8 zur Vermeidung von Versionsfehlern.

Für Machine Learning mit neuronalen Netzen gibt es einige Open-Source
Frameworks, wovon die am meist genutzten Tensorflow, Keras, das auf
Tensorflow beruht, Caffee und PyTorch sind. Ein DL-Framework ist die
Schnittstelle, das Werkzeug und die Bibliothek für das Erstellen eines
neuronalen Netzes. Die Entscheidung ist auf Keras und Tensorflow
gefallen. Keras ist einfach zu nutzen und bietet eine Reihe an
Funktionen, die das Vorbereiten der Bilder, das Erstellen, Trainieren
sowie Speichern von neuronalen Netzen vereinfachen. Keras ist
Open-source und daher frei zugänglich. Des Weiteren sind bereits
trainierte neuronale Netze abrufbar. Auch die stetige Verbesserung all
dieser Funktionen und Werkzeuge durch eine aktive Community trägt zur
Entscheidung auf Keras und Tensorflow bei. \[18\](grundlagen-literatur#18)

## Lokales Framework für das Erstellen eines neuronalen Netzes

Für die Erstellung, das Trainieren und vor allem für die Dokumentation
eines neuronalen Netzes ist Python 3.7.9 in Benutzung. Die genauen
Versionen sind im Anhang 1 in der Datei
Versionen\_Framework\_Modellerstellung.txt zu finden.

In diesem Framework sind drei Python-Skripte vorhanden:

-   Modelexecutor (ME)

-   SpecificModelExecutor (SME)

-   DataSetSorter (DSS)

Zur richtigen Funktion befinden sich diese Dateien in einem Ordner. Vor
dem Trainieren des Netzes werden aus einem Rohbilddatensatz bestehend
aus 72.900 Bildern nach Belieben Datensätze angelegt.

**Der DataSetSorter (DSS)** erstellt Vorlagen für die Datensätze als
Json-Datei. Die Vorlagen werden vom DSS im Ordner Templates abgelegt,
der sich ebenfalls im Ordner mit den Python-Skripten ebenfalls. Es
können beliebige Kombinationen von Bildern erstellt werden.
Auswahlkriterien sind zum Beispiel Steintyp, Ansicht, Form und Farbe.
Auch mehrere Bilder können zu Einem zusammengefügt werden. Dies
geschieht mit Hilfe der Numpy-Funktion „concatenate“.

**Der SpecificModelExecutor (SME)** ist die Datei, die ausgeführt wird.
Darin wird das Modell erstellt (mit model.add(\*Schicht\*)) und es
werden verschiedene Parameter mitgegeben wie Anzahl Epochen (ein
Durchgang über alle Daten eines Datensatzes), Eingabegröße (Größe des
Bildes), Batchsize (Anzahl Proben, die durch das Netz propagiert
werden), Callbacks, Optimizer und Loss. Die richtige Vorlage (erstellt
vom DataSetSorter) des Bilddatensatzes, auf Basis dessen das Modell
trainieren soll, ist auszuwählen. Im SME werden die Funktionen der
Klasse des Modelexecutors aufgerufen.

**Der ModelExecutor (ME)** verarbeitet alle im SME eingegebenen Daten.
Im ME werden die im SME angegebenen Templates eingebunden und bei Bedarf
(wenn nicht auf Rechner gefunden) geladen.

Nach dem Einbinden der gewählten Templates werden die dazugehörigen
Bilder im ImageDataGenerator für das Modell vorbereitet und angepasst.
Die angepassten Bilder werden dann mit dem geladenen Model und der von
Keras bereitgestellten Fit-Funktion trainiert.

Das Ergebnis des Aufwands für die Erstellung dieses Frameworks ist die
bestmögliche Dokumentation aller Modelle und aller Parameter für die
Vergleichbarkeit verschiedener neuronaler Netze. Die Log-Dateien sind in
folgender Abbildung 105 zu sehen.

|                                                                        |
|------------------------------------------------------------------------|
| <img src="media\image107.PNG" style="width:1.75in;height:2.20029in" /> |

<span id="_Ref60308021" class="anchor"></span>Abbildung 105 Log-Dateien
des Modellexecutors

Hinter den Dateien Accuracy.png und Loss.png verbergen sich Graphen, die
den Verlauf der Genauigkeit und des Verlusts (engl. „loss“) über die
Epochen darstellen (x-Achse). In der History („history.json“) sind die
konkreten Werte der Validierungs-Genauigkeit sowie des Verlustes in den
jeweiligen Epochen dokumentiert. In der Datei „model.json“ ist die
Architektur des Modells gespeichert und in den „result\_weights.h5“ die
Gewichte des bereits trainierten Modells. „Score“ enthält die
Performance bezogen auf Testdaten des gleichen Datensatzes und ist
angegeben in Genauigkeit und Loss. Die skript.py-Datei ist ein Duplikat
des SMEs zur Nachverfolgung, welches Modell im ursprünglichen SME
erstellt ist. In den Dateien „start.json“ und „stop.json“ sind alle
relevanten Informationen gespeichert wie z.B. Größe des Bildes, Epochen,
Speicherorte, Templates oder Optimizer.

# Schnittstelle zur Maschine

Zur fehlerfreien Funktion ist die Python-Version 3.6.8 in Benutzung,
weil es sonst zwischen Raspberry Pi und Rechner und den einzelnen
Bibliotheken Versions-Inkompatibilitäten geben kann. Die benutzten
Bibliotheken mit deren Versionen sind aufgeführt in der Datei
Versionen\_Schnittstelle.txt im Anhang 1.

In der Schnittstelle gibt es eine zentrale Python-Datei, von der alles
ausgeführt wird: Zentrale.py (angehängt im Anhang 1). Sie liegt am
obersten Ende einer Ordnerstruktur. Diese ist in Abbildung 106 sehen.

|                                                                                                                                                 |
|-------------------------------------------------------------------------------------------------------------------------------------------------|
| <img src="media\image108.PNG" style="width:1.69815in;height:1.30226in" alt="Ein Bild, das Text enthält. Automatisch generierte Beschreibung" /> |

> <span id="_Ref60308052" class="anchor"></span>Abbildung 106
> Ordnerstruktur Schnittstelle

Hier liegt der Ordner „models“, in dem die einzelnen Modelle der
neuronalen Netze in ihren Ordnern liegen. In diesen Modell-Ordnern
liegen die Gewichte („result\_weights.h5“) des trainierten Modells, die
Architekturen „model.json“, die Datei \_\_init\_\_.py zum Ermöglichen
des Ladens der Module und die jeweiligen „Detector.py“-Dateien. Diese
Datei heißt in allen Modell-Ordnern gleich. Dieses Skript wird von der
Zentrale.py angesteuert. Um zu realisieren, dass mehrere Python-Dateien
mit dem Namen „Detector“ aufgerufen werden können, ist eine Klasse in
der Zentrale vorhanden, in der mehrere Funktionen liegen. Der ersten
Funktion werden die Ordnernamen der Modelle mitgegeben und die Funktion
holt sich die Module der verschiedenen „Detector.py“-Dateien.

Wie in Abbildung 107 zu sehen wird zuerst der Pfad der Detector-Datei
definiert, damit mehrere Module gleichzeitig geladen werden können. Mit
der Funktion importlib.import\_module wird die Datei, vorhin im Pfad
definiert, geladen. Die dazugehörige Klasse wird mit getattr(Modul, Name
des Moduls) geladen.

<table>
<tbody>
<tr class="odd">
<td><p>    def import_model(self, folder):</p>
<p>        path__ =  "models.%s.Detector" % folder</p>
<p>        my_module = importlib.import_module(path__)</p>
<p>        my_class = getattr(my_module, "detector")</p>
<p>        return(my_class())</p></td>
</tr>
</tbody>
</table>

<span id="_Ref60308078" class="anchor"></span>Abbildung 107 Funktion
import\_model in der Zentrale.py

In der nächsten Funktion, abgebildet in Abbildung 108 wird die vorhin
definierte Funktion aufgerufen. Es wird eine Liste erstellt und die
Detectoren der einzelnen Ordner hinzugefügt, damit diese aus dieser
Liste aufrufbar sind.

<table>
<tbody>
<tr class="odd">
<td><p>    def addClassifier(self):</p>
<p>        self.Classifiers = []</p>
<p>        for folder in os.listdir("models"):</p>
<p>            self.Classifiers.append(self.import_model(folder))</p>
<p>        self.Classifiers[0].load_model()</p></td>
</tr>
</tbody>
</table>

<span id="_Ref60308116" class="anchor"></span>Abbildung 108 Funktion
addClassifier in der Zentrale.py

Je nachdem, welche Architekturen und Gewichte geladen werden, wird der
Index n in self.Classifiers\[n\].load\_model() angepasst. N wird der
Reihenfolge (im Normalfall alphabetisch) im „models“-Ordner angepasst.
In der letzten Funktion wird dann die Erkennungsfunktion „detect“ im
geladenen Classifier aufgerufen, dem eine Liste von Bildern mitgegeben
wird.

Im Detector-Skript (Siehe Zentrale.py im Anhang 1), das in den
jeweiligen Modell-Ordnern liegt, befinden sich mehrere Funktionen, die
Wichtigsten sind jedoch Folgende:

-   Preprocessing (Bilder-Vorbereitung)

-   load\_model (Model laden)

-   detect (Vorhersage)

-   prediction\_to\_attributes (Attributzuordnung)

In der Funktion **Preprocessing** wird mithilfe von Opencvs CV2 das Bild
geladen, zu RGB (rot-grün-blau) umgewandelt, die Größe auf das Modell
angepasst sowie die Dimension um eins erweitert. Diese Bilder werden
dann zurückgegeben aus dieser Funktion.

In der Funktion **load\_model** wird als Erstes die Json-Architektur
geöffnet. Der Output daraus wird umgewandelt in einem String. Damit
keine Versionsprobleme mit Tensorflow auftreten, ist folgende
Wörterliste gelöscht worden: \['"ragged": false,' ,'"groups": 1,'\].

Durch diese Schnittstelle wird ermöglicht, dass Modelle mit wenig
Aufwand eingeladen und verglichen werden können. Es muss lediglich der
geloggte Modellordner per Drag & Drop kopiert und in den model-Ordner
gelegt werden. Es wird ebenso eine \_\_init\_\_.py und ein geeigneter
Detector.py (Vorne-Sicht-Detector zu Vorne-Modelle, Seite-Sicht-Detector
zu Seite-Modelle, usw.) aus dem Ordner „Vorlagen“ genommen und in den
Ordner geschoben. Die Bildgröße wird im Detector dem Modell angepasst.
Die Laufzeit des Klassierens wird mithilfe des Moduls time für die
Laufzeit Modell laden und Bausteine klassieren ausgegeben.

Es gibt zusätzlich noch einen Detector.py, der drei Outputs von drei
Modellen miteinander verrechnet. Dazu werden die drei model.json\[n\]
und result\_weights\[n\] mit n = eins bis drei der jeweiligen Modelle
der drei Sichten eingeladen. Der Detector für die Ergebniskombination
frägt zuerst ab, ob es für ein einzelnes Attribut einen Eintrag im
angelegten Dictionary gibt. Wenn ja, dann addiert er die Werte. Wenn
sich für die drei Attribute die Wahrscheinlichkeit 1 gibt, werden diese
addiert und am Ende durch 3 geteilt.

In der Funktion **detect** werden die einzelnen Bilder mit Hilfe des
Modells vorhergesagt, mithilfe der Funktion
**prediction\_to\_attributes** die Attribute aufgeteilt und nicht wie
üblich bei der Keras-Funktion „model.predict(\*Bild\*)“ als Array
zurückgegeben. Die vier Attribute sind Breite (b), Länge (l), Höhe (h
(Stein oder Platte)) und Farbe (c). Die Ausgabe kann abhängig von der
Wahrscheinlichkeit folgendermaßen aussehen:

-   \[\[0.99, 2b\],\[0.99, 2l\],\[0.99, 1h\],\[0.99, 0c\]\],\[\[nächste
    Wahrscheinlichkeit, nächstes Attribut\]…\]

Zusätzlich gibt es noch (siehe Abbildung 106) den Ordner
„models\_tested“ und „models\_in\_queue“. In „models\_tested“ sind die
bereits getesteten Modelle gespeichert, in „models\_in\_queue“ die
Modelle, die noch getestet werden.

Zusammengefasst sind im Folgenden die Schritte zum Testen eines
einzelnen Modells:

1.  Geloggte Dateien des Modelexecutors in Form eines Ordners in den
    Ordner „models“ ziehen

2.  Aus Vorlagen den geeigneten Detector und die \_\_init\_\_.py-Datei
    in diesen Log-Ordner schieben

3.  Bildgröße im Detector an das Modell anpassen

4.  In der Zentrale in den Funktionen addClassifier, detect und getLabel
    den richtigen Ordner anwählen mithilfe der richtigen Zahl

5.  In der Funktion run entweder getcolor, get27Klassen oder
    get243Klassen auswählen – je nach benötigten Bildern

    Beim Kombinieren der Ergebnisse ändert sich der Ablauf. Hier werden
    die zu kombinierenden Modellarchitekturen (model.json) je nach
    Ansicht in model1.json (Vorne-Modell), model2.json (Seite-Modell)
    und model3.json (Oben-Modell) umbenannt und in den Ordner
    ClassifierKomb (-243) geschoben. Analog werden die Gewichte
    (result\_weights.h5) benannt und verschoben. Dies entspricht den
    Schritten 1 und 2. Schritt 3 bleibt der Gleiche. Im 4. Schritt wird
    statt in der Funktion getLabel in getLabelKombi die Zahl des Modells
    angepasst und in den Funktionen get27Klassen oder get243Klassen (je
    nach Bedarf) die zweite Zeile in Abbildung 109 auskommentiert und in
    der ersten Zeile das \# entfernt.

<table>
<tbody>
<tr class="odd">
<td><p>#if i == self.getLabelkombi(predict):</p>
<p>if i == self.getLabel():</p>
<p>#___________________________________________</p>
<p>print("Prediction is right",i)</p></td>
</tr>
</tbody>
</table>

<span id="_Ref63593473" class="anchor"></span>Abbildung 109 If-Bedingung
in get27Klassen oder in get243Klassen

Dies hat den Hintergrund, da dadurch die Auswertung, also die richtigen
Vorhersagen zusammengezählt werden können. Diese werden in der Funktion
getCounter berechnet. GetCounter wird in der Funktion run ausgeführt.

Im Ordner Testdaten liegen drei Ordner für die drei Funktionen
get27Klassen, getColor und get243Klassen. In diesen Ordnern liegen die
Testbilder in die einzelnen Klassen einsortiert. Diese Bilder werden wie
oben erwähnt in den jeweiligen eben genannten Funktionen aufgerufen. Es
liegen die Bilder der jeweiligen Sichten eines Bausteins in den Ordnern,
die nacheinander aufgerufen und in einer Liste, von Oben zu Vorne zu
Seite, gespeichert werden. Aus dieser Bilder-Liste werden die einzelnen
Bilder für die jeweiligen Modelle angewählt (z.B. Bilder-Liste\[0\] für
die Oben-Bilder) in den Detectoren für die Vorhersage. In der
Zentrale.py im Ordner Umgebung des Anhang 1 ist die Umsetzung
ersichtlich, wie diese Bilder aus dem Ordner Testdaten eingeladen
werden.
