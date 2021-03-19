# Anwendung der neuronalen Netze

Die neuronalen Netze sind verschieden angewandt. Manche funktionieren
auf bestimmte Ansätze besser als andere. Wo Transfer Learning und Data
Augmentation angewandt ist soll aus Abbildung 114 hervorgehen. Hier soll
verstanden werden, dass die Netze, die durchgestrichen sind, zwar
getestet worden sind, aber keine guten Ergebnisse erzielt hat. Wenn das
Modell nicht in einer Zeile zu finden ist, ist es auch nicht benutzt
worden. Wenn ein Modell nicht durchgestrichen ist, ist es benutzt und
auch ausgewertet worden.

| Data Augmentation      | ~~ResNet-50, InceptionResNetV2, InceptionV3~~ | ~~AlexNet, ResNet-50, InceptionResNet-50~~  | ~~InceptionResNetV2, ResNet-50, InceptionV3~~ | Teilweise AlexNet, teilweise ResNet-50               |
|------------------------|-----------------------------------------------|---------------------------------------------|-----------------------------------------------|------------------------------------------------------|
| Ohne Data Augmentation | ResNet-50, InceptionResNetV2, InceptionV3     | InceptionResNetV2, ResNet-50, ~~VGG16~~     | InceptionResNetV2, ResNet-50, InceptionV3     | LeNet, ResNet-50, AlexNet, InceptionResNetV2         |
|                        |                                               |                                             |                                               |                                                      |
| Transferlearning       | ~~InceptionResNetV2, ResNet-50~~              | ~~InceptionResNetV2,~~ ResNet-50, ~~VGG16~~ | ~~InceptionResNetV2, ResNet-50~~              | ~~InceptionResNetV2,~~ ResNet-50, ~~VGG16~~          |
| Komplett neu trainiert | InceptionResNetV2, ResNet-50, InceptionV3     | Selbstbau (Form + Farbe), InceptionResNetV2 | InceptionResNetV2, ResNet-50                  | InceptionResNetV2, Lenet, AlexNet, Selbstbau (Farbe) |

<span id="_Ref60165829" class="anchor"></span>Abbildung 114 Anwendung
der neuronalen Netze

Als Optimizer ist überwiegend Adam mit einer Lernrate von 0.0001 in
Benutzung. Als BatchSize ist überwiegend 16 gewählt, weil die GPU ab
einer Größe von 32 bei Netzen mit vielen Parametern an ihre
Speicher-Grenze gelangt. Die Modelle lassen sich auf eine angegebene
Bildgröße trainieren, die sich aus Höhe mal Weite (Pixel x Pixel)
zusammensetzt.

Die einzelnen Programmcodes der Modelle sind in den einzelnen
Modellordnern des Umgebungsordners im Anhang 1 und heißen „script.py“.

### Selbstbau Netz

Das Selbstbau Netz findet bei der Farberkennung und bei den
zusammengefügten Bildern Anwendung. Die Bilder sind bei den
zusammengefügten Bildern auf eine Größe von 300 Weite und 100 Höhe über
15 Epochen auf eine BachSize von 16 trainiert. Bei der Farberkennung ist
mit einer BatchSize von 64 auf eine Größe von 100 mal 100 Pixel über 50
Epochen trainiert worden, wobei die Trainingsphase früher mithilfe von
Callbacks gestoppt ist.

### Lenet

Das LeNet ist auf die drei verschiedenen Kameraansichten trainiert.
Jeweils mit Bildgröße von 100 mal 100 und einer BatchSize von 16.
Aktivierungsfunktion ist das mittlerweile von ReLu überholte Tanh.

### AlexNet

Modell ist trainiert auf 50 Epochen auf die drei Ansichten. Die
Oben-Ansicht ist vollständig auf 18.000 Bilder mit teilweise
DataAugmentation trainiert. Die anderen beiden Ansichten sind ohne Data
Augmentation trainiert. Die Bildgröße in AlexNet ist auf 227 mal 227
gesetzt.

### ResNet-50

Das ResNet-50 wird implementiert bei den Netzen der einzelnen Sichten
sowie bei der Farberkennung von oben. Mit Transfer Learning, also mit
dem Einfrieren der Schichten des ResNets, wird das Farberkennungs-Netz
über 30 Epochen mit einer Batch-Size von 64 auf einer Größe von 100 mal
100 auf die Oben-Ansicht trainiert. Die einzelnen Netze der
verschiedenen Ansichten sind über 30 Epochen mit einer Größe von 512 mal
512 sowie mit einer Batch-Size von 16 trainiert.

Vollständig trainiert ist dieses Netz auf die 243 Klassen der
zusammengefügten Bilder sowie auf die einzelnen Sichten (Bildgröße 150
mal 150). Die Programmcodes (im Anhang 1 zu finden) sind in allen
ResNet-Modellen ähnlich aufgebaut.

### InceptionV3

Netz ist getestet und trainiert auf alle Netze. Hat überall mit Transfer
Learning auf dem Anwendungsfall schlechte Leistungen gezeigt, weswegen
es mit Transfer Learning nicht auf Testdaten getestet wird. Jedoch ist
das komplette auf die zusammengefügten Bilder mit 243 Klassen trainiert
und hat dort gute Trainingsergebnisse erzielt. Trainiert ist das Modell
auf 30 Epochen.

### VGG16

Angewandt ist das neuronale Netz auf die 27 und 243 Klassen der
einzelnen Kamerasichten. Größe der Bilder ist auf 150 mal 150 gesetzt.
Durch die schlechte Leistung wird das VGG16 nicht bewertet.

### InceptionResNetV2

Durch die Erzielung guter Trainingsergebnisse findet das
InceptionResNetV2 fast auf jedes Problem Anwendung. Mit einer Bildgröße
von 150 mal 150 hat das Modell eine Trainingsphase von 30 Epochen hinter
sich. Ausschließlich das Trainieren auf das komplette Netz ohne
einfrieren der Schichten hat gute Ergebnisse erzielt. Die BatchSize ist
auch hier auf 16 gesetzt, da der Aufbau des Netzes komplex und mit
vielen Parametern ist.

