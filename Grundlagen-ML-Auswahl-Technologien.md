# Auswahl Technologien

Es gibt eine breite Menge an verschiedenen neuronalen Netzen. Viele
komplexe neuronale Netze mit vielen Schichten, aber auch einige einfach
gehaltene wie das LeNet. Über viele Jahre hat sich der Aufbau der CNNs
deutlich verändert, um deutlich bessere Ergebnisse zu erzielen.

## Ansätze

Die Grundidee ist der Vergleich zwischen der Performance dreier
zusammengefügter Bilder (Beispiel siehe Abbildung 110) zu Einem und
dreier Netze für die jeweilige Sicht auf den Lego-Stein.

<img src="media\image109.jpg" style="width:4.51969in;height:1.13005in" alt="Ein Bild, das Text enthält. Automatisch generierte Beschreibung" />

<span id="_Ref63529133" class="anchor"></span>Abbildung 110 Beispiel für
ein zusammengefügtes Bild

Unter den zwei Ansätzen gehen jeweils zwei weitere Ansätze hervor. Es
soll ein Vergleich zwischen der Klassierung auf die Bausteinform + Farbe
(27 Formen \* 9 Farben = 243 Klassen) und der Zerlegung des Ansatzes in
Klassierung in Form (27 Klassen) + anschließend in Farbe (9 Klassen)
gezogen werden. Somit ergeben sich vier Ansätze, welche in Abbildung 111
veranschaulicht sind.

|     |
|-----|
|     |

<span id="_Ref60308140" class="anchor"></span>Abbildung 111
Entscheidungsbaum Ansätze

## Auswahl der neuronalen Netze

Es gibt eine Vielzahl an Netzen, die bereits erprobt und trainiert sind,
die von Keras selbst oder auch von etwaigen anderen Quellen kopiert oder
modifiziert angewandt werden können. Die Netze (zum großen Teil die
unten genannten) können entweder mithilfe Keras Applications komplett
trainiert werden oder es können auch die Schichten des mit Transfer
Learning trainierten Netzes eingefroren werden, damit sie nicht
trainiert werden. Dann werden bereits im Vorfeld trainierte Gewichte
benutzt und nur der „Schwanz“ mit den am Ende hinzugefügten Schichten
wird trainiert. Dies geschieht mit dem Parameter include\_top=False, der
der von Keras geladenen Applikation mitgegeben wird. Am Ende wird eine
Schluss-Schicht mit den Zielklassen sowie der Softmax-Funktion
angehängt. \[19\](grundlagen-literatur#19)

Es gibt einen von Image Net ins Leben gerufenen Wettbewerb, bei dem
unter anderem diese trainierten Netze in den oberen Rängen auftauchen.
Dieser Wettbewerb bzw. die Challenge heißt Large Scale Visual
Recognition Challenge (LSVRC). \[20\](grundlagen-literatur#20)

## Ansatz mit Bilder-Rendering

Angelehnt an Daniel Wests Lego-Projekt \[21\](grundlagen-literatur#21) sowie am Paper „Domain
Randomization“ \[22\](grundlagen-literatur#22) ist ein Ansatz getestet worden, bei dem die Bilder
individualisiert werden, sodass jedes Bild verschieden aussieht, Noise
(Verändern von Pixeln) hinzugefügt wird und das Bild immer einen anderen
Winkel zur Kamera hat. Mit Hilfe von Blender \[23\](grundlagen-literatur#23) ist dies realisiert.
Es sind dadurch von jeder Klasse 1.000 Bilder erstellt worden. In
Abbildung 112 sind Beispiele für diese „Blender“-Bilder abgebildet.
Besonderheit bei diesen Bildern ist die Individualität. Keines gleicht
dem anderen und somit wird das Modell gezwungen, den Baustein und seine
Merkmale zu lernen.

|                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <img src="media\image110.png" style="width:1.31234in;height:0.98425in" alt="Ein Bild, das blau enthält. Automatisch generierte Beschreibung" /><img src="media\image111.png" style="width:1.31234in;height:0.98425in" alt="Ein Bild, das gelb enthält. Automatisch generierte Beschreibung" /><img src="media\image112.png" style="width:1.31234in;height:0.98425in" alt="Ein Bild, das schließen enthält. Automatisch generierte Beschreibung" /><img src="media\image113.png" style="width:1.31234in;height:0.98425in" alt="Ein Bild, das grün enthält. Automatisch generierte Beschreibung" /> |

<span id="_Ref60308182" class="anchor"></span>Abbildung 112 vier
Beispiele für gerenderte Bilder mit Blender

Zu Beginn sind ausschließlich gerenderte Bilder in elf Klassen (ohne
Lego-Platten) trainiert worden. Durch die anfangs schlechten Ergebnisse,
die aus den Tests auf ungesehene Bilder hervorgehen, ist dieser
Datensatz mit den Oben-Bildern im nahezu gleichen Verhältnis (750
Blender, 630 Oben-Bilder) erweitert worden. Nach dem Training dieses
Datensatzes ist eine Genauigkeit von 60-65% richtige Einstufung der
Klassen als Ergebnis entstanden. In Abbildung 113 wird dies deutlich:
Links darin der getestete Ordner, daneben der zu vorhersagende Baustein,
die dritte Zahl sind die richtig eingestuften Bausteine und rechts die
falsch eingestuften Bausteine.

Bei Kombination der Wahrscheinlichkeiten von drei Kameras entsteht eine
Wahrscheinlichkeit von ca. 70%, den Baustein richtig einzuordnen.

|                                                                            |
|----------------------------------------------------------------------------|
| <img src="media\image114.jpeg" style="width:0.84849in;height:2.06042in" /> |

> <span id="_Ref60308205" class="anchor"></span>Abbildung 113 Ergebnisse
> des Tests auf ungesehene Bilder
