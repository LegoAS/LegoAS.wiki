Dieser Artikel beschreibt die Grundlagen des LegoLAS. Er basiert auf den Bachelorarbeiten von Vinzenz Malke und Markus Steuerer und den Vorarbeiten des LegoLAS-Projekt-Teams aus dem Sommersemester 2019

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
1. [Einleitung Teilfunktion Erkennen](Grundlagen-ML-Teilfunktion-Erkennen)
    1. [Funktionsstruktur](Grundlagen-ML-Teilfunktion-Erkennen#funktionsstruktur)
1. [Stand der Technik](Grundlagen-ML-Stand-der-Technik)
    1. [Bibliotheken und Frameworks](Grundlagen-ML-Stand-der-Technik#bibliotheken-und-frameworks)
    1. [Lokales Framework für das Erstellen eines neuronalen Netzes](Grundlagen-ML-Stand-der-Technik#lokales-framework-für-das-erstellen-eines-neuronalen-netzes)
1. [Schnittstelle zur Maschine](Grundlagen-ML-Schnittstelle-zur-Maschine)
1. [Auswahl Technologien](Grundlagen-ML-Auswahl-Technologien)
    1. [Ansätze](Grundlagen-ML-Auswahl-Technologien#ansätze)
    1. [Auswahl der neuronalen Netze](Grundlagen-ML-Auswahl-Technologien#auswahl-der-neuronalen-netze)
    1. [Ansatz mit Bilder-Rendering](Grundlagen-ML-Auswahl-Technologien#ansatz-mit-bilder-rendering)
1. [Anwendung der neuronalen Netze](Grundlagen-ML-Anwendung-der-neuronalen-Netze)
    1. [Selbstbau Netz](Grundlagen-ML-Anwendung-der-neuronalen-Netze#selbstbau-netz)
    1. [Lenet](Grundlagen-ML-Anwendung-der-neuronalen-Netze#lenet)
    1. [AlexNet](Grundlagen-ML-Anwendung-der-neuronalen-Netze#alexnet)
    1. [ResNet-50](Grundlagen-ML-Anwendung-der-neuronalen-Netze#resnet-50)
    1. [InceptionV3](Grundlagen-ML-Anwendung-der-neuronalen-Netze#inceptionv3)
    1. [VGG16](Grundlagen-ML-Anwendung-der-neuronalen-Netze#vgg16)
    1. [InceptionResNetV2](Grundlagen-ML-Anwendung-der-neuronalen-Netze#inceptionresnetv2)
1. [Bewertung der neuronalen Netze](Grundlagen-ML-Bewertung-der-neuronalen-Netze)
    1. [Die neuronalen Netze im Einsatz](Grundlagen-ML-Bewertung-der-neuronalen-Netze#die-neuronalen-netze-im-einsatz)
    1. [Selbstbau Netz](Grundlagen-ML-Bewertung-der-neuronalen-Netze#selbstbau-netz-1)
    1. [LeNet](Grundlagen-ML-Bewertung-der-neuronalen-Netze#lenet-1)
    1. [AlexNet](Grundlagen-ML-Bewertung-der-neuronalen-Netze#alexnet-1)
    1. [ResNet-50](Grundlagen-ML-Bewertung-der-neuronalen-Netze#resnet-50-1)
    1. [InceptionV3](Grundlagen-ML-Bewertung-der-neuronalen-Netze#inceptionv3-1)
    1. [VGG16](Grundlagen-ML-Bewertung-der-neuronalen-Netze#vgg16-1)
    1. [InceptionResNetV2](Grundlagen-ML-Bewertung-der-neuronalen-Netze#inceptionresnetv2-1)
1. [Fazit und Ausblick](Grundlagen-ML-Fazit-und-Ausblick)




### Legosteine

Die Marke Lego® ist geschützt. Diese Arbeit steht in keinerlei
Zusammenhang mit der LEGO Gruppe. Es wird lediglich der Begriff Lego als
Synonym für Klemmbausteine verwendet.

### 3D Druck

Für dieses Projekt wurde dabei ein Prusa i3 MK3s verwendet. Dieser ist
durch ein gutes Preis-Leistungs-Verhältnis unangefochtener Sieger in
seiner Klasse.

Als Filament wurde hauptsächlich PLA von DAS FILAMENT
(https://www.dasfilament.de/) in der Farbe „Königsblau“ verwendet.

### Onshape

Für die Entwicklung im CAD wurde entschieden, das im Internet frei
verfügbare CAD-Tool Onshape zu verwenden. Onshape ist ein Web-basiertes
Programm. Dies erleichtert es, von verschiedenen Seiten darauf
zuzugreifen. Dadurch sind die Daten zudem immer vorhanden und es ist
leicht, auch Dritte in die Produktentwicklung einzubeziehen.
