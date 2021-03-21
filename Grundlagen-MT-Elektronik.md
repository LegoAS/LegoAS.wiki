## Elektronik

Als Hauptrechenzentrum wurde ein Raspberry Pi 4b mit 4GB Arbeitsspeicher
gewählt. Dieser wurde einem Nvidia Jetson Nano vor Allem vorgezogen, da
der Software Support und die Verfügbarkeit von Online-Hilfestellungen
bei erstem weitaus besser ist. Aus *Machine Learning* Sicht wäre ein
Computer der Nvidia Jetson Serie eine bessere Variante.

### Sensordatenverarbeitung

Da der Raspberry Pi zwar GPIO Pins besitzt, allerdings nicht in der
Anzahl, die für all die angeschlossenen Sensoren und Steuereinheiten
nötig sind, wurde eine zweite Recheneinheit benötigt. Die Anforderungen
daran waren geringer. Lediglich die Anzahl der GPIO Pins war der
kritische Punkt. Es wurde sich auf einen Arduino Nano geeinigt, da
dieser sehr leicht mit der Arduino IDE zu programmieren ist und eine
hohe Anzahl an GPIOs aufweist.

### Motoransteuerung

Die Ansteuerung dieser funktioniert über spezielle Schrittmotortreiber.
Hier wurden TMC2209 Treiber gewählt, diese sind zum einen sehr leise und
haben etliche Features, welche Schrittverluste vermeiden können. Diese
wurden mit jeweils einer *Step* und einer *Dir* Leitung an den Arduino
angeschlossen. Hierfür wurden die Pins D2 bis D11 verwendet. D12 wurde
als *Enable*-Signal an alle Treiber angeschlossen; so können mit einer
Leitung alle Motoren gleichzeitig deaktiviert werden.

### Waage

Da die Genauigkeit nicht das entscheidende Kriterium war, wurden hier
einfache 5 kg Wägezellen in Kombination eines HX711 ADCs verwendet. Dies
ist ein 24 Analog Digital Wandler, welcher speziell für Waagesensoren
konzipiert ist. Für diesen gibt es zahlreiche Anleitungen sowie Arduino
Bibliotheken im Internet, was eine einfache Integration ermöglichte. Der
Pin 15 des Chips wurde hierbei auf 5V gelegt, dies ermöglicht ein
Auslesen der Werte ca. alle 50 ms.

### Kameras

Als Kameras wurden kostengünstige Webcams verwendet. Diese waren schon
im Vorfeld verfügbar; insbesondere wurden auch die Bilder der Testdaten
mit diesen aufgenommen.

### Beleuchtung

Zwei Beleuchtungseinheiten wurden an der Erkennungseinheit verbaut. Im
Semesterprojekt wurden diese aus einem älteren Projekt zur Verfügung
gestellt.

Für die Einheit an der senkrechten Kamera wurde dabei die Platinen
Schaltung vermessen. Der Schaltplan ist in Abbildung 93 dargestellt.

<img src="media/image94.png" style="width:4.39463in;height:1.9685in" />

<span id="_Ref57816738" class="anchor"></span>Abbildung 93 Schaltplan
Kameralicht

Da die verwendeten 1W LEDs mit 3,3V betrieben werden, der Raspberry aber
5V liefert, wurde hier ein Wandler in das Kabel eingebaut. Am Ausgang
des 3D Druckteils sind außerdem kleine + und – Symbole eingearbeitet,
die gegen Verpolung helfen sollen.

Die andere Einheit besteht aus zehn 7 mm LEDs, welche auf die Platine,
jeweils mit einem Vorwiderstand, parallel geschalten sind; hier können
die 5V direkt verwendet werden.

### Schnittstelle Arduino Raspberry

Die Schnittstelle soll eine eigens erstellt Platine darstellen. Um die
Produktionskosten dieser möglichst gering zu halten, wurde hier auf eine
Zwei-Lagen Platine gesetzt. Als Kommunikationsschnittstelle wurde hier
die Serielle verwendet; diese ist sowohl software- als auch
hardwaretechnisch leichter zu implementieren als zum Beispiel I2C oder
SPI. Da der Raspberry Pi allerdings auf 3,3V Logikpegel kommuniziert und
der Arduino auf 5V, musste hier eine Übersetzung eingebaut werden.
Mithilfe von zwei Widerständen und einem Transistor kann dies erzielt
werden. Eine solche Schaltung findet man auch häufig bei für eine I2C
Übersetzung angefertigte Platinen. In Abbildung 94 ist dies für eine
Leitung gezeigt. Da die Serielle Kommunikation zwei Leitungen benötigt,
wurden zwei dieser Schaltungen verbaut.

<img src="media/image95.png" style="width:3.0795in;height:1.9685in" />

<span id="_Ref57666467" class="anchor"></span>Abbildung 94 3,3V zu 5V
Übersetzungsschaltung

#### Platinendesign

Zum Erstellen der Platine wurde das kostenlose Programm KiCad 5
verwenden. Dazu wurde zunächst ein Schaltplan mit allen benötigten
Komponenten erstellt. Der Arduino bildet hierbei das Zentrum der
Platine.

##### Schaltplanerstellung

Neben der oben erwähnten Übersetzungsschaltung wurden am Arduino alle
Komponenten, wie in Tabelle 1 zu sehen, angeschlossen.

| Pin | Function                          | Verbunden mit (Platine) | Jetzt                         |
|-----|-----------------------------------|-------------------------|-------------------------------|
| D0  | TX PI                             | BSS138->PI              | -                             |
| D1  | RX PI                             | BSS138->PI              | -                             |
| D2  | Dir Box                           | StepperDriver           | -                             |
| D3  | Step Box                          | StepperDriver           | -                             |
| D4  | Dir Det                           | StepperDriver           | -                             |
| D5  | Step Det                          | StepperDriver           | -                             |
| D6  | Dir Aus                           | StepperDriver           | -                             |
| D7  | Step Aus                          | StepperDriver           | -                             |
| D8  | Dir Klein                         | StepperDriver           | -                             |
| D9  | Step Klein                        | StepperDriver           | -                             |
| D10 | Dir Groß                          | StepperDriver           | -                             |
| D11 | StepGroß                          | StepperDriver           | -                             |
| D12 | Enable alle --- eine Leitung      | AlleStepperDriver       | -                             |
| D13 | unbelegt, nicht nach außen gelegt | NICHT                   | -                             |
|     |                                   |                         |                               |
| A0  | Det-Calib-Sensor                  | Pullup                  | ohne Pullup - 5V.Pin.GND      |
| A1  | Aus-Calib-Sensor                  | Pullup                  | ohne Pullup - 5V.Pin.GND      |
| A2  | SCK Pin, Loadcell                 | Pullup                  | gemeinsam: 5V, DOUT, SCK, GND |
| A3  | DOUT Pin Loadcell                 | Pullup                  |                               |
| A4  | FallDetect                        | Jumper Pullup           | 4Pin- 5V, DATA, GND           |
| A5  | FallDetect                        | Jumper Pullup           | 4Pin- 5V, DATA, GND           |
| A6  | Endstop Kleine                    | Jumper Pullup           | -                             |
| A7  | Endstop Box                       | Jumper Pullup           | -                             |

<span id="_Ref63515430" class="anchor"></span>Tabelle 1 Diagramm
Pinbelegung Arduino

Als Pullup-Widerstände der zunächst für Schalter und die Photodiode
vorgesehenen Analogen Eingänge (A0-A7) wurden 10 Kiloohmwiderstände
verwendet. Bei den Pins A4 bis A7 wurde außerdem die Möglichkeit
eingerichtet, den Widerstand mittels eines Shuntsteckers zu
deaktivieren.

An die Schrittmotortreiber, deren KiCad Bauteile passend auf die TMC2209
Motortreiber entworfen wurden, wurden an die Versorgungsspannung ein
22nF sowie ein 47 uF Kondensator zum Unterdrücken von Spannungsspitzen
angeschlossen. Außerdem wurde die Möglichkeit geschaffen, durch
Shuntstecker die Schrittanzahl pro Umdrehung festzulegen (Abbildung 95).

<img src="media/image97.png" style="width:6.58149in;height:1.9685in" />

<span id="_Ref57667191" class="anchor"></span>Abbildung 95 Microstep
Konfiguration TMC2209 \[9\](grundlagen-literatur#9)

Als Versorgungsleitung wurde ein 24V Stecker mit den Treibereingängen
verbunden. Für die Motoren wurde ein 4Pin Anschluss vorgesehen. Es wurde
zudem ein zusätzlicher Stecker verbaut, mit welchem die 5V Leitung des
Raspberry’s verwendet werden kann, um eventuell andere
Peripherieeinheiten damit zu versorgen.

##### Zuweisung von Gehäusegeometrien der Bauteile

Da beschlossen wurde, die Platine als Aufsteckplatine für den Raspberry
zu designen, wurde für die Verbindung zwischen Raspberry und Platine ein
2x5 Buchsenleiste vorgesehen. Der Anschluss am Raspberry ist ein 2x20
Feld; allerdings reichte ein Ende dieser Leiste aus.

Für alle Widerstände wurden oberflächenmontierte Bauelemente der Größe
1206 gewählt; die BSS138 Transistoren kommen in einem SOT-23. Für die
22nF Kondensatoren wurde die Größe 0603 gewählt und für die großen 47uF
Kondensatoren das Radialformat mit einem Fußabstand von 2 mm.

Für die Schrittmotoransteuerungen wurde eine eigene Geometrie erstellt,
welche zwei Reihen an 2,54 mm Buchsenleisten umfasst, worauf die TMC2209
dann gesteckt werden können. Für den Arduino wurde dasselbe Konzept
gewählt. Dies ermöglicht es, den Arduino oder die Treiber aus der
Fassung nehmen zu können, falls diese ausfallen, oder um den Arduino neu
zu programmieren. Für die ShuntStecker zur Mikroschrittauswahl wurden
1x3 Stiftleisten vorgesehen, sodass hier zwischen GND und 5V entschieden
werden kann.

Für den zusätzlichen 5V Ausgang wurde eine 2x4 Stiftleiste vorgesehen.
Für den 24V Anschluss hingegen ein 2Pin Anschlussterminal mit einem
Fußabstand von 5,08 mm. Für den Anschluss der Schrittmotoren wurde
entschlossen 4 Pin JST XH Stecker zu verwenden.

##### Erstellung der Platine

Die Maße der Platine basieren auf einer Schablone aus dem Internet.
\[15\](grundlagen-literatur#15) Vor allem die Lochpositionierung und die Toleranzen bezüglich der
hohen Bauelemente des Raspberrys wurden hier übernommen. Die Breite
wurde belassen, die Länge allerdings auf 92,5 mm erweitert. Außerdem
wurden zwei der sechs Löcher entfernt, welche nicht am Raspberry Pi
sind. Die Komponenten wurden mit genügend Abstand zueinander platziert,
sodass diese auch mit einem Lötkolben von Hand montierbar sind. Auch
zwischen den Schrittmotortreibern wurde ausreichend Abstand belassen.
Die Shuntstecker für die Schrittmotorsteuerungen wurden unter selbigen
platziert; auch die Kondensatoren wurden nah an den Versorgungspins
angebracht sind. Dabei wurde der 47uF Elektrolyt-Kondensator so verbaut,
dass dieser liegend eingelötet wird. Die Stecker für die Schrittmotoren
wurden nah an den Treibern verbaut. Die Übersetzerschaltung wurde unter
dem Arduino platziert. Die zusätzlichen Anschlüsse wurden auf dem
verbliebenen Platz verteilt. Bei der Verlegung der Leiterbahnen wurde
vor Allem auf die 24V Leitung geachtet. Diese wurde mit einer Breite von
5 mm großzügig ausgelegt. Die Verbindungen zu den Steckern der Motoren
konnte aufgrund von Platzmangel nur mit 0,25 mm Bahnen realisiert
werden. Da aber auch die Treiber selbst Leiterbahnen dafür haben, welche
weitaus kleiner sind und die Strecke nicht allzu lang ist, wurde dies
als ausreichend angesehen. Für fast alle weiteren Verbindungen wurde
ebenfalls 0,25 mm als Breite gewählt. Abschließend wurden Beschriftungen
eingefügt. Das Endergebnis in Abbildung 96 gesehen werden.

Die Platine wurde dann bei JLC PCB gefertigt und per Hand bestückt. Die
Komponenten wurden bei Conrad Elektronik bestellt.

<img src="media/image98.png" style="width:3.21838in;height:1.9685in" />

<span id="_Ref57306046" class="anchor"></span>Abbildung 96 Platine
Vorderseite Unbestückt

### Gehäuse Raspberry mit Platine

Für den Raspberry in Kombination mit der Platine wurde ein Gehäuse
(Abbildung 97) erstellt. In diesem kann der Raspberry befestigt werden,
und Abstandshalter ermöglichen eine sichere Montage der Platine auf
diesem. Außerdem wurde ein Lüfter in das Gehäuse eingebaut, um die
Komponenten zu kühlen. Dieses kann dabei direkt an einem Aluminiumprofil
angebracht werden. Nach oben hin ist das Gehäuse offen, sodass dort die
Sensoren angesteckt werden können.

<img src="media/image99.png" style="width:3.29902in;height:1.9685in" />

<span id="_Ref57835196" class="anchor"></span>Abbildung 97 Gehäuse
Raspberry CAD-Zeichnung

### Kabel und Sensoren

Für den Großteil der Verkabelung wurde Flachbandkabel mit einer
Dimension von 28AWG verwendet. Die Motorkabel wurden dabei aus zwei
vorgekrimpten Steckern (JST-XH 4Pin platinenseitig, JST XH 6 polig
motorseitig), sowie einer mit viel Spiel ausgelegten Verlängerung
realisiert. Zur Stromversorgung wurde ein 24V 2A Netzteil für die
Schrittmotortreiber und ein original 5V 3A Netzteil für den Raspberry
verwendet.

#### Sensoren

An den Sensoren wurden einige Modifikationen vorgenommen, welche im
Folgenden erläutert werden.

##### Endschalter

Um Tastenprellen zu reduzieren wäre hier ein RC Glied an der
Signalleitung zu empfehlen. Da die Platine allerdings nicht mit einem
solchen ausgestattet wurde und dies auch nachträglich schwierig möglich
war, wurde hier nur ein 22nF Kondensator zwischen die Kontakte des
Schalters gelegt, wodurch das Signal deutlich verbessert wurde.

##### Hallsensoren

Da das Ausgangssignal des Sensors eine Oszillation kurz vor und nach den
Flanken beinhaltete wurde wie bei den Schaltern ein 22nF Kondensator
zwischen die Signalleitung und GND gelegt.
