Dieser Artikel beschreibt die Grundlagen des LegoLAS. Es basiert auf den Bachelorarbeiten von Vinzenz Malke und Markus Steuerer und den Vorarbeiten des LegoLAS-Projekt-Teams aus dem Sommersemester 2019



Grundlagen-ML-Auswahl-Technologien
Grundlagen-ML-Bewertung-der-neuronalen-Netze
Grundlagen-ML-Fazit-und-Ausblick
Grundlagen-ML-Schnittstelle-zur-Maschine
Grundlagen-ML-Stand-der-Technik
Grundlagen-ML-Teilfunktion-Erkennen



# Inhaltsverzeichnis
1. [Mechanisches Konzept](Grundlagen-MT-Mechanisches-Konzept)
    1. [Teilfunktion: Erkennen](Grundlagen-MT-Mechanisches-Konzept#teilfunktion-erkennen)
    1. [Teilfunktion: Vereinzeln](Grundlagen-MT-Mechanisches-Konzept#teilfunktion-vereinzeln)
    1. [Teilfunktion: Portionieren](Grundlagen-MT-Mechanisches-Konzept#teilfunktion-portionieren)
    1. [Teilfunktion: Lagern](Grundlagen-MT-Mechanisches-Konzept#teilfunktion-lagern)
    1. [Teilfunktion: Ablegen](Grundlagen-MT-Mechanisches-Konzept#teilfunktion-ablegen)
    1. [Rahmen](Grundlagen-MT-Mechanisches-Konzept#rahmen)
1. [Elektrotechnisches Konzept](Grundlagen-MT-Elektrotechnisches-Konzept)
    1. [Aktuatoren](Grundlagen-MT-Elektrotechnisches-Konzept#aktuatoren)
    1. [Sensoren](Grundlagen-MT-Elektrotechnisches-Konzept#sensoren)
1. [Realisierung der Mechanik](Grundlagen-MT-Mechanik-Konstruieren)
    1. [Mechanik konstruieren](Grundlagen-MT-Mechanik-Konstruieren#mechanik-konstruieren)
    1. [Rahmen](Grundlagen-MT-Mechanik-Konstruieren#rahmen-1)
    1. [Auswurf](Grundlagen-MT-Mechanik-Konstruieren#auswurf)
    1. [Erkennung](Grundlagen-MT-Mechanik-Konstruieren#erkennung)
    1. [Kleine Röhre](Grundlagen-MT-Mechanik-Konstruieren#kleine-röhre-1)
    1. [Große Röhre](Grundlagen-MT-Mechanik-Konstruieren#große-röhre)
    1. [Portionierung](Grundlagen-MT-Mechanik-Konstruieren#portionierung)
1. [Elektronik](Grundlagen-MT-Elektronik)
    1. [Sensordatenverarbeitung](Grundlagen-MT-Elektronik#sensordatenverarbeitung)
    1. [Motoransteuerung](Grundlagen-MT-Elektronik#motoransteuerung)
    1. [Waage](Grundlagen-MT-Elektronik#waage-1)
    1. [Kameras](Grundlagen-MT-Elektronik#kameras)
    1. [Beleuchtung](Grundlagen-MT-Elektronik#beleuchtung-1)
    1. [Schnittstelle Arduino Raspberry](Grundlagen-MT-Elektronik#schnittstelle-arduino-raspberry)
    1. [Gehäuse Raspberry mit Platine](Grundlagen-MT-Elektronik#gehäuse-raspberry-mit-platine)
    1. [Kabel und Sensoren](Grundlagen-MT-Elektronik#kabel-und-sensoren)
1. [Softwareprogrammierung 42](Grundlagen-MT-Software)
    1. [Programmcode Arduino Nano](Grundlagen-MT-Software#programmcode-arduino-nano)
    1. [Kommunikation Pi Arduino](Grundlagen-MT-Software#kommunikation-pi-arduino)
    1. [Programmcode Raspberry Pi](Grundlagen-MT-Software#programmcode-raspberry-pi)
1. [Zusammenbau und Inbetriebnahme](Grundlagen-MT-Zusammenbau-und-Inbetriebnahme)
    1. [Mechanischer Aufbau](Grundlagen-MT-Zusammenbau-und-Inbetriebnahme#mechanischer-aufbau)
    1. [Elektronik](Grundlagen-MT-Zusammenbau-und-Inbetriebnahme#elektronik-1)
    1. [Inbetriebnahme](Grundlagen-MT-Zusammenbau-und-Inbetriebnahme#inbetriebnahme)
1. [Ausblick Mechatronik](Grundlagen-MT-Ausblick-Mechatronik)














[2. Einleitung Teilfunktion Erkennen](#einleitung-teilfunktion-erkennen)

[2.1. Funktionsstruktur 60](#funktionsstruktur)

[3. Stand der Technik 61](#stand-der-technik)

[3.1. Bibliotheken und Frameworks 61](#bibliotheken-und-frameworks)

[3.2. Lokales Framework für das Erstellen eines neuronalen Netzes
61](#lokales-framework-für-das-erstellen-eines-neuronalen-netzes)

[4. Schnittstelle zur Maschine 63](#schnittstelle-zur-maschine)

[5. Auswahl Technologien 67](#auswahl-technologien)

[5.1. Ansätze 67](#ansätze)

[5.2. Auswahl der neuronalen Netze 67](#auswahl-der-neuronalen-netze)

[5.3. Ansatz mit Bilder-Rendering 68](#ansatz-mit-bilder-rendering)

1. [Anwendung der neuronalen Netze](Grundlagen-ML-Anwendung-der-neuronalen-Netze)

1.1. [Selbstbau Netz](Grundlagen-ML-Anwendung-der-neuronalen-Netze#selbstbau-netz)

1.1. [Lenet](Grundlagen-ML-Anwendung-der-neuronalen-Netze#lenet)

1.1. [AlexNet](Grundlagen-ML-Anwendung-der-neuronalen-Netze#alexnet)

1.1. [ResNet-50](Grundlagen-ML-Anwendung-der-neuronalen-Netze#resnet-50)

1.1. [InceptionV3](Grundlagen-ML-Anwendung-der-neuronalen-Netze#inceptionv3)

1.1. [VGG16](Grundlagen-ML-Anwendung-der-neuronalen-Netze#vgg16)

1.1. [InceptionResNetV2](Grundlagen-ML-Anwendung-der-neuronalen-Netze#inceptionresnetv2)

[7. Bewertung der neuronalen Netze 73](#bewertung-der-neuronalen-netze)

[7.1. Die neuronalen Netze im Einsatz
74](#die-neuronalen-netze-im-einsatz)

[7.1.1. Selbstbau Netz 75](#selbstbau-netz-1)

[7.1.2. LeNet 75](#lenet-1)

[7.1.3. AlexNet 76](#alexnet-1)

[7.1.4. ResNet-50 77](#resnet-50-1)

[7.1.5. InceptionV3 78](#inceptionv3-1)

[7.1.6. VGG16 79](#vgg16-1)

[7.1.7. InceptionResNetV2 80](#inceptionresnetv2-1)

[8. Fazit und Ausblick 82](#fazit-und-ausblick)




### Legosteine \[11\]

Die Marke Lego® ist geschützt. Diese Arbeit steht in keinerlei
Zusammenhang mit der LEGO Gruppe. Es wird lediglich der Begriff Lego als
Synonym für Klemmbausteine verwendet. \[12\]

#### 3D Druck

Für dieses Projekt wurde dabei ein Prusa i3 MK3s verwendet. Dieser ist
durch ein gutes Preis-Leistungs-Verhältnis unangefochtener Sieger in
seiner Klasse.

Als Filament wurde hauptsächlich PLA von DAS FILAMENT
(https://www.dasfilament.de/) in der Farbe „Königsblau“ verwendet.

#### Onshape

Für die Entwicklung im CAD wurde entschieden, das im Internet frei
verfügbare CAD-Tool Onshape zu verwenden. Onshape ist ein Web-basiertes
Programm. Dies erleichtert es, von verschiedenen Seiten darauf
zuzugreifen. Dadurch sind die Daten zudem immer vorhanden und es ist
leicht, auch Dritte in die Produktentwicklung einzubeziehen.
