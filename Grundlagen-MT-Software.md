## Softwareprogrammierung

Zur Steuerung der Maschine wurde sowohl für den Arduino als auch für den
Raspberry PI eine eigene Software geschrieben. Die Funktionsweise wird
im Folgenden erläutert.

### Programmcode Arduino Nano

Der Programmcode auf dem Arduino wurde mithilfe der Arduino IDE
geschrieben. Wie bei Mikrocontrollern üblich läuft hier eine
Dauerschleife. Die Kommunikation mit dem Raspberry Pi erfolgt hierbei
über die serielle Schnittstelle. In jedem Zyklus der Schleife überprüft
hier der Arduino, ob ein neues Kommando gesendet wurde. Ist ein Byte in
der Warteschleife, wird dieses gelesen, und anhand dessen wird die
Entscheidung getroffen, welches Kommando ausgeführt werden soll. Dies
kann dann, im einfachsten Fall, zum Beispiel eine Änderung im
Zustandsautomaten hervorrufen, oder einfach nur einen Wert zurückgeben.
Manche Kommandos erlauben es, eine Zahl an die Nachricht anzuhängen; für
jedes Kommando wurde das im Vorhinein festgelegt. Falls dies der Fall
ist, ruft der Arduino die Funktion *readVal()* auf. Diese liest die
darauffolgenden Bytes nacheinander ein. Falls das erste ein „-„ Zeichen
ist, wird die Zahl am Ende negativiert. Sobald das Zeichen „ , “
eingelesen wird, gilt die Nachricht als beendet und die Zahl wird
ausgegeben.

#### Zustandsautomat

Der Steuerung liegt ein einfacher Zustandsautomat zugrunde, welcher
durch vier Zustände rotiert. Diese sind IDLE, Calibrating, Running,
Sorting. Abbildung 98 zeigt eine Übersicht dieser. Beim Wechseln der
Zustände war es wichtig, die passenden Interrupts zu aktivieren bzw. zu
deaktivieren (siehe Kapitel Sensordatenverarbeitung Arduino).

<img src="media/image100.png" style="width:3.12727in;height:1.9685in" />

<span id="_Ref57305495" class="anchor"></span>Abbildung 98
Zustandsautomat Arduino Übersicht

Die Zustände können manuell gewechselt werden; das Auslösen des
Fallsensors versetzt die Maschine allerdings automatisch in den
Einsortiermodus („Sorting“). Zwei Funktionen laufen unabhängig vom
Status der Maschine: Dies ist zum einen das Überprüfen auf neue
Nachrichten und das Aktualisieren der Waage. Wird die Maschine
eingeschaltet, startet der Microcontroller automatisch im Zustand IDLE.
Hier sind alle Motoren, Interrupts und Steuerfunktionen deaktiviert.
Nach dem Start muss die Maschine zunächst in den Kalibrierungsmodus
geschaltet werden (Befehl „q“). Dadurch werden alle Bewegungseinheiten
kalibriert (siehe Kapitel Kalibrierung). Da die Kalibrierungsfunktionen
die benötigten Interrupts automatisch aktivieren, werden zunächst alle
deaktiviert. Sind alle Motoren kalibriert, kann die Maschine in den
Zustand „Running“ geschaltet werden. Nun aktivieren sich fast alle
Steuereinheiten. Die Portionierungseinheit sowie die beiden
Vereinzelungsröhren laufen. Die beiden Interrupts für die Fallsensoren
werden aktiviert, alle anderen deaktiviert.

Durch den Fall eines Steins oder durch manuelles Auslösen mittels eines
Befehls kann die Maschine nun in den Sortierzustand (Sorting) geschalten
werden. Die Vereinzelungsröhren werden gestoppt, die Interrupts
deaktiviert und die Korrektur der Erkennungsposition wird initialisiert.
Es wird außerdem eine „1“ an die serielle Schnittstelle geschickt. Diese
dient als Auslöser für die Steuerung am Raspberry Pi, welcher nun die
Erkennungsröhre in Position bringt, den Stein erkennt und in den
richtigen Eimer ablegt. Am Ende dieses Erkennungsprozesses wird wieder
in den Zustand „Running“ gewechselt und es wird auf den nächsten Stein
gewartet.

#### Steuerung der Aktuatoren

Da nur Schrittmotoren als Aktuatoren verwendet wurden, wurde die
Software stark vereinfacht. Die verwendeten Schrittmotortreiber werden
über ein Step/Dir Protokoll angesprochen. Aufgabe der Software auf dem
Arduino ist es daher, den Treibern einzelne Impulse und Richtungssignale
zu senden, damit die Motoren bewegt werden. In der Maschine des
Semesterprojekts wurde hierfür eine einfache unterbrechende Funktion
verwendet, welche Impulse von 1 ms Länge mit einer Pause von 1 ms
versendet. Da in der neuen Maschine allerdings bis zu fünf Motoren auf
einmal angesteuert werden und zusätzlich ständig Sensordaten verfügbar
sein sollen, kann hier nicht mit einer unterbrechenden Funktion
gearbeitet werden. Als Alternative hierfür wurde die AccelStepper
Bibliothek gewählt. Diese ist nicht nur, so weit wie möglich, nicht
blockierend (während des Aussendens des Steps wird hier trotzdem um ca.
20 us verzögert), sondern bietet zudem eine reiche Auswahl
verschiedenster Funktionen, mit welchen Beschleunigungen, maximale
Geschwindigkeit und vieles mehr eingestellt werden können.

Wie die einzelnen Bewegungseinheiten im Konkreten gesteuert werden, wird
im Folgenden erläutert:

##### Steuerung Auswurf

Die Steuerung des Auswurfs beschränkt sich auf einen einfachen
Algorithmus, welcher eine ganze Zahl zwischen 0 und 9 annimmt (diese
beschreibt den anzufahrenden Eimer) und die dazugehörige Position
anfährt. Dabei wird immer die kürzere Stecke gewählt.

##### Steuerung Erkennung

Die Steuerung der Erkennung wurde sehr einfach gehalten. Man kann dieser
eine Gradzahl schicken, welche dann in Schritte umgerechnet wird.
Anschließend wird die Einheit gedreht. Die bestimmten Positionen zum
Erkennen und Auswerfen werden dabei vom Raspberry vorgegeben.

##### Steuerung Kleine Röhre

Die kleine Röhre wurde so konstruiert, dass diese keine volle 360°
Drehung ausführt, sondern ständig zwischen zwei vorgegebenen Winkeln
pendelt. Dabei kann der Öffnungswinkel verändert werden. Standartmäßig
pendelt die Röhre mit einem Winkel von 135° um den von der Kalibrierung
festgelegten Nullpunkt. Erzielt wird die Pendelbewegung, indem der
Schrittmotor ein Minimum und ein Maximum berechnet, welche nacheinander
angefahren werden.

##### Steuerung Große Röhre

Der großen Röhre kann lediglich eine Geschwindigkeit vorgegeben werden,
mit welcher diese rotiert.

##### Steuerung Portionierung

Die Steuerung der Portioniereinheit stellte eine größere Herausforderung
dar. Zwar gibt das Waagemodul sehr genaue Werte aus, allerdings führen
schon kleine Erschütterungen an der Maschine zur starken Fluktuation der
Messwerte. Durch die *get\_average()* Funktion konnte hierbei allerdings
eine Glättung der Werte erzielt werden (siehe Kapitel Waage). Die
Variable *box\_target\_weight* beschreibt in der Steuerung das
Wunschgewicht, welches erreicht werden soll. Dieses kann durch Befehle
vom Raspberry verändert werden. Wird die Differenz von Wunschgewicht zu
aktuellem Gewicht größer als ein vorgegebener Schwellwert (aktuell 25),
wird der Auswurfprozess eingeleitet und das aktuelle Gewicht
gespeichert; die Box dreht sich nun mit einer konstanten
Geschwindigkeit. Wird die Differenz des gemerkten Gewichts zum aktuellen
Gewicht größer als ein zuvor eingestellter Schwellwert, fährt die Box
schnell um ca. 25 Grad zurück und verhindert somit, dass weitere Steine
herausfallen können. Nun beginnt der Prozess, nach einer kurzen
Erholungspause von vorne.

#### Sensordatenverarbeitung Arduino

Insgesamt laufen im Arduino die Daten von sieben Sensoren zusammen;
allerdings nur von vier verschiedenen. Dies sind 2x IR-Abstandssensor,
2x Hall Effekt Sensor, 2x Mikroschalter, 1x Waage. Mit Ausnahme der
Waage basieren alle Signale auf einem HIGH LOW Prinzip. In diesem
Kapitel wird das Verarbeiten dieser Sensoren erläutert. Für die
Kommunikation mit der Waage siehe Kapitel: Waage

Die LOW oder HIGH Pegel können dabei entweder durch Polling abgefragt,
oder es kann durch eine Interrupt Einheit ein Wechsel des Pegels erkannt
werden. Vor allem bei der Fallerkennung war es sehr wichtig, diese
vollständig automatisiert verarbeiten zu können, da Impulse, welche
durch den fallenden Stein erzeugt werden, nur sehr kurz sind. Dies gilt
auch für die Hall Effekt Sensoren. Für diese vier Sensoren wurde sich
daher entschlossen eine Interrupt basierte Lösung zu verwenden. Hierfür
wurde das PCICR Register so verändert, dass die analogen Pins des
Arduinos als Interrupt dienen können (*PCICR \|= 0x02*). Mithilfe des
*PCMSK1* werden dann je nach Status der Maschine die einzelnen Pins als
Interrupt Quelle freigegeben. Da alle hierfür verwendeten Pins (A0, A1,
A4, A5) nur einen Interruptvektor besitzen, wird dabei immer dieselbe
Interrupt Funktion aufgerufen. In dieser muss also überprüft werden, in
welchem Status die Maschine gerade ist.

Da für die zwei Schalter an der Kleinen Röhre und an der
Portionierungseinheit keine digitalen Pins mehr verfügbar waren, wurden
werden diese mithilfe der *analogRead()* Funktion ausgelesen. Da diese
nur für die Kalibrierung verwendet werden müssen, ist die
Lesegeschwindigkeit allerdings vollkommen ausreichend.

#### Kalibrierung

Um die einzelnen Module beim Start der Maschine nicht manuell in die
richtige Position stellen zu müssen, kann die Maschine, während diese im
Zustand „Calibration“ ist, kalibriert werden. Die Steuerung findet
hierbei vollständig über den Arduino statt. In der Benutzeroberfläche
kann diese gestartet werden, sowie Kalibrierparameter eingestellt
werden. Für die große Röhre ist keine Kalibrierung nötig.

Das zugrundeliegende Konzept hierfür ist es durch den Sensor eine
Position zu ermitteln, welche mechanisch vorgegeben ist. Von dieser kann
mittels eines Versatzes die Nullposition angefahren werden. Für die
Kalibrierung der Maschine werden aufgrund der verschieden
angeschlossenen Sensoren (Kapitel Sensordatenverarbeitung Arduino) zwei
verschiedene Algorithmen verwendet: einer mit den Endschaltern, welche
für die Kleine Röhre und die Portionierungseinheit verwendet werden und
ein zweiter, welcher mit den Hallsensoren funktioniert (Erkennung und
Auswurf).

Bei der Portionierung und der kleinen Röhre wird hierbei mit einem Takt
von 20Hz überprüft, ob der Schalter ausgelöst wurde. Wenn dies noch
nicht geschehen ist, dreht sich die Einheit um acht Schritte weiter.
Falls der Schalter ausgelöst wird, wird der Nullpunkt mithilfe eines
vordefinierten Versatzes festgelegt.

Da die Erkennung und der Auswurf mithilfe des Interrupts kalibriert
werden, können die zwei Einheiten nicht gleichzeitig kalibriert werden.
Sobald bei einer Einheit die Kalibrierung aktiviert wird, wird auch das
zugehörige Interrupt aktiviert. Nun vollzieht die Einheit eine 360°
Drehung und die zwei Positionen, an welchem das Interrupt ausgelöst
wurde, werden gespeichert (Sowohl die steigende als auch die fallende
Flanke wird hierbei registriert). Da bekannt ist, dass die zwei Flanken
weniger als 180° auseinander liegen, kann die Position eindeutig
bestimmt werden, um mithilfe eines Versatzes nun die gewünschte
Nullposition anzufahren.

#### Waage

Der verbaute HX711 Chip kommuniziert auf einem sehr einfachen seriellen
Kommunikationsprotokoll. Wenn der Chip bereit ist, zieht dieser die DOUT
Leitung auf LOW. Nun kann der Wert Bit für Bit durch Impulse an der SCK
Leitung ausgelesen werden. Dieser besteht dabei aus 24 Bit. Nach diesem
Auslesen müssen dann noch ein bis drei Impulse folgen, welche den
Kanal/Verstärkung für die nächste Messung vorgeben.

<img src="media/image101.png" style="width:3.12371in;height:1.9685in" />

<span id="_Toc66795221" class="anchor"></span>Abbildung 99
Kommunikationsprotokoll HX711 \[10\](grundlagen-literatur#10)

Einige weit verbreitete Bibliotheken für den HX711 sind allerdings
blockierend. Sie warten beim Auslesen, bis der Chip bereit ist (DOUT
-&gt; LOW), mit einer unterbrechenden *delay()* Funktion. Dies hat zur
Folge, dass es bis zu einer halben Sekunde dauern kann, bis die Funktion
die Werte zur Verfügung stellt. In dieser Zeit kann der Arduino nichts
anderes machen. Das Auslesen selbst würde allerdings nur wenige µs
dauern.

Eine weitere Möglichkeit das Auslesen zu realisieren ist es, in jedem
Schleifendurchlauf die DOUT Leitung zu überprüfen und nur, wenn diese
auf LOW gezogen ist, Daten auszulesen. Speichert man diese in einer
Variablen ab, kann ein anderer Teil des Programms jederzeit auf den
letzten Messwert zurückgreifen. Die NBHX711 Bibliothek von Whandall
\[16\](grundlagen-literatur#16) ermöglicht genau dies. Allerdings unterstützt es diese Bibliothek
standartmäßig nicht, beide Kanäle des HX711 zu nutzen. Das erforderte
also eine Modifikation dieser. Die Bibliothek wurde dabei so
modifiziert, dass bei jedem Datenaufruf der Kanal gewechselt wird. So
werden abwechselnd die Werte jeder Wägezelle gelesen und abgespeichert.
Mit den zwei Funktionen *getRawB()* und *getRawC()* können dann die
Rohdaten abgeholt werden. Im Arduino Code werden diese dann noch mit
experimentell ermittelten Versätzen und Skalierungen verrechnet, sodass
die Funktion *read\_scale()* verwendet werden kann, um das Gewicht des
Boxinhalts zu bekommen. sIm 20Hz Takt werden diese Daten in ein Array
geschrieben, damit durch die Funktion *get\_average()* ein
Durchschnittswert gebildet werden kann.

### Kommunikation Pi Arduino

Für die Kommunikation zwischen Arduino und Raspberry Pi wurde
hardwaremäßig die serielle Schnittstelle angeschlossen. Für die
Kommunikation wurde ein eigenes Protokoll entwickelt. Dabei bildet ein
einzelnes ASCII Zeichen den Befehl. Diese können in zwei Kategorien
eingeteilt werden: Befehle, welche Daten zum Arduino senden und solche,
die keine Daten mitsenden. Im Arduino bzw. im Raspberry ist dann
hinterlegt, ob bei dem Befehl noch zusätzliche Daten übertragen werden.
Diese wurde auf die ganzen Zahlen beschränkt. Eine vollständige Liste
aller Befehle kann Tabelle 2 entnommen werden:

| ASCII-Value | Character | VAL Y/N | Funktion                | In Python |
|-------------|-----------|---------|-------------------------|-----------|
| 40          | (         | Y       | DetectAngel Rotation    | 0         |
| 41          | )         | Y       | Bucket Rotation         | 1         |
| 42          | *         | Y       | Small Angle Input       | 2         |
| 43          | +         | Y       | Speed Bog set           | 3         |
| 44          | ,         | Y       | remove weight in gramm  | 4         |
| 45          | -         | N       | disable/enable outputs  | 5         |
|             |           |         |                         |           |
| 65          | A         | Y       | small call with offset  | 11        |
| 66          | B         | Y       | box cal with offset     | 12        |
| 67          | C         | Y       | DET cal with offset     | 13        |
| 68          | D         | Y       | AUS cal with offset     | 14        |
| 69          | E         | N       | small call w/ os        | 15        |
| 70          | F         | N       | box cal w/ os           | 16        |
| 71          | G         | N       | DET cal w/ os           | 17        |
| 72          | H         | N       | AUS cal w/ os           | 18        |
|             |           |         |                         |           |
| 73          | I         | Y       | threshold box           | 22        |
| 74          | J         | Y       | SpeedErk                | 23        |
| 75          | K         | Y       | AccErk                  | 24        |
| 76          | L         | Y       | SpeedAus                | 25        |
| 77          | M         | Y       | AccAus                  | 26        |
| 78          | N         | Y       | SpeedKl                 | 27        |
| 79          | O         | Y       | AccKL                   | 28        |
|             |           |         |                         |           |
| 111         | o         | N       | Switch into Sorting     | 20        |
| 112         | p         | N       | Switch into IDLE        | 9         |
| 113         | q         | N       | Switch into CALIB       | 10        |
| 114         | r         | N       | return to sorting state | 6         |
| 118         | v         | N       | print version           | 7         |
| 119         | w         | N       | print weight            | 8         |
| 120         | x         | N       | set Box                 | 19        |
| 121         | y         | N       | weight diff printout    | 21        |

<span id="_Ref63515260" class="anchor"></span>Tabelle 2 Befehle Serielle
Schnittstelle

### Programmcode Raspberry Pi

Der Code auf dem Raspberry Pi wurde in der sehr flexiblen Sprache Python
verfasst. Da die Thonny Python IDE standartmäßig auf Raspbian
mitinstalliert ist, wurde hier keine weitere IDE installiert. Um auf dem
Raspberry Pi alle Kameras und vor Allem die Erkennung laufen lassen zu
können, wurde auf diesem Tensorflow und OpenCV, sowie einige weitere
Bibliotheken für die Programmierung mittels Pip installiert; dafür war
eine spezielle Python Version (3.6.8) nötig. Eine genaue Beschreibung
der Vorgehensweise, um diese Module (sowie die verwendeten Versionen)
gleichzeitig auf Raspbian zum Laufen zu bringen, kann dem Anhang
entnommen werden.

Um die vielen Aufgaben, welche gleichzeitig erfolgen müssen, zu
erledigen, wurde viel mit Pythons Multithreading Bibliothek sowie der
Queue Bibliothek gearbeitet, um Daten zwischen den Threads
auszutauschen. Dadurch lässt sich die Software in fünf Teilbereiche
aufteilen: Benutzerinterface, Kameraverarbeitung,
Sortierablaufsteuerung, Kommunikation Raspberry, Erkennung.

Hierbei hat die Kameraverarbeitung, die Sortierablaufsteuerung, die
Kameraverarbeitung, sowie das Interface jeweils einen eigenen Thread.
Diese kommunizieren entweder über die eingerichteten Queues oder über
die Konfigurationsdatei. Abbildung 100 gibt einen Überblick über die
Kommunikation zwischen den Threads.

<img src="media/image103.png" style="width:5.56351in;height:1.96726in" />

<span id="_Ref57305613" class="anchor"></span>Abbildung 100
Threadkommunikation Raspberry Übersicht

#### Benutzerinterface

Das Benutzerinterface, welches direkt an der Maschine mit einem Monitor
angezeigt werden soll, erfüllt zweierlei Aufgaben: das Steuern der
Maschine, das heißt den Sortiervorgang starten und stoppen sowie
Parameter während des Sortierens verändern, und das Abbilden der
wichtigsten Daten, um das Erkennen und die Abläufe der Maschine auch für
die breite Öffentlichkeit verständlich darzustellen. In Python gibt es
zahlreiche Tools, um eine Benutzerinterface zu erstellen. Hierfür wurde,
wie schon im Semesterprojekt, die *Tkinter* Bibliothek verwendet.
Hiermit ist es sehr einfach möglich Daten anzuzeigen, sowie
Benutzereingaben zu integrieren. Hierfür wurde ein eigenes Modul
geschrieben, welches die mehrzeiligen Befehle, um zum Beispiel ein
Eingabefeld zu erstellen, mit einer Zeile auf eine Zeile reduziert
(GUI\_helper.py). Das Benutzerinterface wurde außerdem in zwei Bereiche
aufgeteilt: das Einstellungsfenster, in welchem Parameter eingestellt
sowie die Kalibrierungen ausgeführt werden können, und ein zweites
Fenster, welches die aufgenommenen Bilder und Informationen über die
Erkennung darstellt und die wichtigsten Funktionen bereitstellt. Diese
erben im Initialisierungsprozess gegenseitig „Manager“ voneinander,
sodass jedes Fenster das jeweilig andere steuern kann. Dies wird vor
Allem dafür genutzt einen reibungsfreien Übergang zwischen Vollbildmodus
und Fenstermodus zu erzielen, nachdem alle Einstellungen vorgenommen
wurden, aber auch um direkt aus dem Einstellungsfenster Daten an den
Arduino senden zu können. Dieser wird nämlich vom Anzeigefenster
initialisiert.

##### Anzeigefenster

Dieses Fenster soll vor allem eine ansprechende Visualisierung des
Sortierprozesses bieten.

<img src="media/image104.png" style="width:3.61391in;height:1.9685in" />

<span id="_Toc66795223" class="anchor"></span>Abbildung 101
Anzeigefenster „LEGOLAS“

Der obere Header enthält dabei die wichtigsten Steuerbefehle für die
Maschine: Diese sind das Starten und Stoppen des Sortierprozesses, das
manuelle Auslösen, das Zurückkehren in den Zustand „Running“ sowie der
Notstopp, welcher alle Motoren deaktiviert. Unter diesem befindet sich,
den größten Bereich ausfüllend, die Ausgabe der Erkennungsdaten,
bestehend aus den drei Bildern der Kameras und die jeweiligen
Einzelvorhersagen der zugeordneten Modelle, sofern diese aktiviert
wurden. Darunter wird das zusammengerechnete Ergebnis ausgegeben. Auf
der rechten Seite ist eine Infoleiste eingeblendet. Hier können die
aktuell verwendeten Modelle sowie Infos über diese, z.B. deren Klassen
und Genauigkeiten, angezeigt werden. In der rechten unteren Ecke ist
eine kleine Uhr und zusätzliche Knöpfe, um das Programm zu schließen,
oder das Einstellungsfenster zu öffnen.

##### Einstellungsfenster

Das Einstellungsfenster ist in sechs Registerkarten unterteilt. Diese
sind die Modellauswahl, Sortiermodusauswahl, Kalibrierung, eine Seite
zur manuellen Kontrolle, eine Karte, um Schrittmotorparameter
einzustellen, und eines mit Zeitablaufeinstellungen.

<img src="media/image105.png" style="width:3.31017in;height:1.9685in" />

<span id="_Ref57730660" class="anchor"></span>Abbildung 102
Einstellungsfenster "Settings"

Die zwei ersteren sowie die Seite zur Zeitablaufeinstellung
funktionieren dabei, indem sie Einstellungen in die Konfigurationsdatei
schreiben. In Abbildung 102 wurde hier nur Modell 1 „colors\_cam0\_2019“
gewählt. Die anderen drei Seiten sind eine Implementierung aller Arduino
Kommandos. Sie verfügen daher meist über ein Eingabefenster und einer
Schaltfläche, welche die Inhalte des Fensters an den Arduino sendet.
Immer verfügbar sind auf dieser Seite auch der Notstopp, sowie die
Initialisierung der eingestellten Einstellungen und eine Schaltfläche,
welche sowohl initialisiert als auch das Anzeigefenster als Vollbild in
den Vordergrund bringt.

##### Kameraverarbeitung

Die Kameras sind per USB an den Raspberry Pi angeschlossen und werden
von diesem gesteuert. Dafür wurde die OpenCV Bibliothek verwendet. Sie
bildet zusammen mit der Bibliothek Numpy eine sehr einfache Möglichkeit
auch mehrere Kameras gleichzeitig in Python zu verwalten. Die
Verarbeitung wurde dabei in einen eigenen Thread verlagert. Durch die
begrenzte Rechenkapazität des Raspberry Pis können hier die Kameras nur
mit einer Bildgröße von 320x240 Pixeln und mit maximal 15 Bildern pro
Sekunde ausgelesen werden. Höhere Werte als diese führen zu häufigem
Abstürzen des Threads. In dem Thread werden ständig die Bilder der
Kameras abgerufen und in eine dafür eingerichtete Queue geladen. Dadurch
kann die Zeit, bis ein Bild aufgenommen wird, enorm reduziert werden.
Eine Möglichkeit die Auflösung der Kameras zu erhöhen ist es, die
Kameras in jedem Sortierdurchgang neu zu initialisieren. Dies dauert
aber ca. 1,7 Sekunden, um dies durchzuführen. Es wurde daher die
schnellere Variante mit geringerer Auflösung vorgezogen.

#### Sortierablaufsteuerung

Wie in der Maschine aus dem Semesterprojekt wurde auch hier eine
einfache Schleife verwendet, welche nacheinander die bestimmten
Bewegungsabläufe ausführt, sowie die Erkennung steuert. Diese wurde
hierbei allerdings in einen eigenen Thread ausgelagert. Dabei läuft,
nachdem die Schaltfläche „Start Sorting“ gedrückt wurde eine
Dauerschleife, welche im Abbildung 103 visualisiert ist.

<img src="media/image106.png" style="width:3.21962in;height:5.90551in" />

<span id="_Ref57733031" class="anchor"></span>Abbildung 103
Ablaufdiagramm Sortierung

Die Wartezeiten sowie die Winkel, welche den Bewegungsablauf der Röhre
beeinflussen, können dabei, auch während des Sortiervorgangs, im
Einstellungsfenster modifiziert werden, um den Ablauf zu optimieren. Bei
der Überprüfung der Portionierung wird dem Arduino gesendet, wie viele
Steine dieses auswerfen soll. Der Takt und die Anzahl der Steine, die
ausgeworfen werden, kann im Einstellungsfenster eingestellt werden. Die
Erkennung sowie die Korrektur der Erkennungsposition werden in den
folgenden Kapiteln genauer erläutert.

#### Erkennung

Hier wurde wie bereits in der Maschine aus dem Semesterprojekt auf eine
Erkennung mittels Maschine Learning mit Tensorflow gesetzt. Dabei wurde
die Erkennungsroutine angepasst auf die damals erstellten Modelle.

Beim Initialisieren durch das Einstellungsfenster werden dabei die
Modelle in den Speicher geladen. Dafür wird beim Starten des Programms
ein „Detector“ instanziiert. Dieser lädt beim Initialisieren durch das
Einstellungsfenster für jede Kamera die Modelle. Diese sind als *json*
abgespeichert. Auch die Gewichte werden in diesem Zuge aus einer .*h5*
Datei eingeladen. Als Graph wird mit der Funktion
*get\_default\_graph()* der Graph geladen.

Wird nun in der Sortierschleife zum Erkennen die Funktion *predict()*
aufgerufen, werden die Bilder zunächst skaliert und in das richtige
Format gebracht. Dies passiert unabhängig vom ausgewählten Modell, da
für alle Modelle in der Vergangenheit die Größe 150x150 Pixel gewählt
wurde. Anschließend wird für jedes ausgewählte Modell eine Vorhersage
für das jeweilige Bild getroffen. Hier muss mit der Funktion
*graph.as\_default()* gearbeitet werden, da dies nicht im Hauptthread
abläuft und sonst Fehlermeldungen auftreten. Dabei wird ein Array
erzeugt, welches für jedes Modell ein Array aus Nullen und einer 1
enthält. Diese 1 beschreibt die Klasse, welche vom Modell vorhergesagt
wird. Da bei den verwendeten Modellen aufgrund eines Fehlers in der
Bildvorbearbeitung für das Erkennen keine Gleitkommazahlen für die
Klassenwahrscheinlichkeiten herauskommen, wird dies zu einem Integer
gewandelt. Eine Beispielausgabe der Funktion *predict()* kann also
folgendermaßen aussehen: \[\[0,1\],\[0,0,0,0,0,1,0,0\]\]. Hier hat das
erste Modell zwischen Platte und Stein unterschieden, das zweite
zwischen Farben. Nun wird aus diesen Vorhersagen mit der Funktion
*get\_brick() d*er vorhergesagte Stein ermittelt und in das im
Semesterprojekt eingeführtes Format gebracht (Breite;Länge;Höhe;Farbe).
Dafür werden für jedes Modell zunächst, aus der info.txt in ihrem
Ordner, die verwendeten Klassen ausgelesen. Anschließend wird aus allen
Vorhersagen der ersten Kamera eine Liste an Attributen und einer
zugehörigen Genauigkeit (Validation Accuracy des Modells) erstellt.
Diese Liste wird mit der Funktion *get\_brick\_from\_attributes()*
verrechnet, sodass eine Steinvorhersage der Form
\[Breite,Länge,Höhe,Farbe\] herauskommt, wobei das Attribut mit der
höchsten Wahrscheinlichkeit gewählt wird.

Dabei wird überprüft, ob Attribute mehrmals vorkommen; ist dies der Fall
werden die zugehörigen Genauigkeiten miteinander nach Formel verrechnet.
Dies ist der Fall, wenn zwei Kameramodelle dasselbe Attribut ausgeben.

Genauigkeit = 1 - ( (1- Genauigkeit\_1 )\*(1-Genauigkeit\_2 ))

Dies wird für die weiteren Kameras wiederholt. Es wird außerdem ein
gemeinsames Dictionary geschaffen, welche alle Vorhersagen vereint. Mit
der Variable *brickinfos* bekommt die Sortierschleife dann alle
Informationen des Steins, welche die Kameras herausgefunden haben. Dabei
ist das Element *brickinfos\[0\]\[0\]* die finale Vorhersage der
kombinierten Attribute (Alles oben Beschriebene funktioniert im Moment
nicht für die ersten zwei Stellen, die Größe).

Daraus kann nun der anzufahrende Eimer gewählt werden. Außerdem wird
diese Info an das Anzeigefenster weitergegeben, welche dies nun anzeigt.

#### Korrektur der Erkennungsposition

Da die Erkennungsröhre sehr schnell gefahren wir, verliert hier der
Schrittmotor immer wieder Schritte. Um dies zu korrigieren, wurde
ermittelt, dass die Distanz zwischen vertikaler Position und Auslösen
des Sensors 160 Schritte betragen muss. Dies wird vom Arduino überprüft
und an den Raspberry weitergeleitet. Falls dies nicht der Fall ist, wird
die Röhre beim nächsten Sortieren um einen Grad gedreht, wodurch dies
korrigiert werden kann.
