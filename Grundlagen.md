Dieser Artikel beschreibt die Grundlagen des LegoLAS. Es basiert auf den Bachelorarbeiten von Vinzenz Malke und Markus Steuerer und den Vorarbeiten des LegoLAS-Projekt-Teams aus dem Sommersemester 2019



Grundlagen-ML-Auswahl-Technologien
Grundlagen-ML-Bewertung-der-neuronalen-Netze
Grundlagen-ML-Fazit-und-Ausblick
Grundlagen-ML-Schnittstelle-zur-Maschine
Grundlagen-ML-Stand-der-Technik
Grundlagen-ML-Teilfunktion-Erkennen
Grundlagen-MT-Ausblick-Mechatronik
Grundlagen-MT-Elektronik
Grundlagen-MT-Elektrotechnisches-Konzept
Grundlagen-MT-Konzeptfindung
Grundlagen-MT-Mechanik-Konstruieren
Grundlagen-MT-Mechanisches-Konzept
Grundlagen-MT-Realisierung
Grundlagen-MT-Software
Grundlagen-MT-Zusammenbau-und-Inbetriebnahme

# Inhaltsverzeichnis


1. [Mechanisches Konzept](Grundlagen-MT-Mechanisches-Konzept)

1.1. [Teilfunktion: Erkennen](grundlagen-mt-mechanisches-konzept#teilfunktion-erkennen)

1.1.[Teilfunktion: Vereinzeln](grundlagen-mt-mechanisches-konzept#teilfunktion-vereinzeln)

1.1.[Teilfunktion: Portionieren](grundlagen-mt-mechanisches-konzept#teilfunktion-portionieren)

1.1.[Teilfunktion: Lagern](grundlagen-mt-mechanisches-konzept#teilfunktion-lagern)

1.1.[Teilfunktion: Ablegen](grundlagen-mt-mechanisches-konzept#teilfunktion-ablegen)

1.1.[Rahmen](grundlagen-mt-mechanisches-konzept#rahmen)

1.[Elektrotechnisches Konzept](grundlagen-mt-elektrotechnisches-konzept)

1.1.[Aktuatoren](grundlagen-mt-elektrotechnisches-konzept#aktuatoren)

1.1.[Sensoren](grundlagen-mt-elektrotechnisches-konzept#sensoren)

1.[Realisierung der Mechanik](grundlagen-mt-realisierung)

1.1.[Mechanik konstruieren](grundlagen-mt-realisierung#mechanik-konstruieren)

1.1.[Rahmen](grundlagen-mt-realisierung#rahmen-1)

1.1.[Auswurf](grundlagen-mt-realisierung#auswurf)

1.1.[Erkennung](grundlagen-mt-realisierung#erkennung)

1.1.[Kleine Röhre](grundlagen-mt-realisierung#kleine-röhre-1)

1.1.[Große Röhre](grundlagen-mt-realisierung#große-röhre)

1.1.[Portionierung](grundlagen-mt-realisierung#portionierung)

[1.4. Elektronik 35](#elektronik)

[1.4.1. Sensordatenverarbeitung 35](#sensordatenverarbeitung)

[1.4.2. Motoransteuerung 35](#motoransteuerung)

[1.4.3. Waage 35](#waage-1)

[1.4.4. Kameras 36](#kameras)

[1.4.5. Beleuchtung 36](#beleuchtung-1)

[1.4.6. Schnittstelle Arduino Raspberry
37](#schnittstelle-arduino-raspberry)

[1.4.7. Gehäuse Raspberry mit Platine
41](#gehäuse-raspberry-mit-platine)

[1.4.8. Kabel und Sensoren 41](#kabel-und-sensoren)

[1.5. Softwareprogrammierung 42](#softwareprogrammierung)

[1.5.1. Programmcode Arduino Nano 42](#programmcode-arduino-nano)

[1.5.2. Kommunikation Pi Arduino 48](#kommunikation-pi-arduino)

[1.5.3. Programmcode Raspberry Pi 49](#programmcode-raspberry-pi)

[1.6. Zusammenbau und Inbetriebnahme
55](#zusammenbau-und-inbetriebnahme)

[1.6.1. Mechanischer Aufbau 55](#mechanischer-aufbau)

[1.6.2. Elektronik 56](#elektronik-1)

[1.6.3. Inbetriebnahme 56](#inbetriebnahme)

[Ausblick 58](#ausblick)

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
