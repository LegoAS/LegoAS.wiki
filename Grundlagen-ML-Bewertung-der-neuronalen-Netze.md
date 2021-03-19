# Bewertung der neuronalen Netze

Die Bewertung in nachfolgender Abbildung 115 ist eine Mischung der
Ergebnisse der Vorhersagen auf vorhandene, aber ungesehene Testdaten vom
gleichen Datensatz sowie auf neue Testdaten der „realen“ Welt. Die
Bedeutung der Bewertungszahlen geht von 1 = schwache Leistung bzw.
Wahrscheinlichkeit des Ratens über 2 = mittlere Leistung bzw. besser als
Raten bis 3 = gute Leistung bzw. sehr gute Vorhersage (&gt;0.75).
Dahinter wird die Genauigkeit der Vorhersage auf neue Testdaten
angegeben. Die Vorhersagen für die Farbe sind separat unten in der
Tabelle angegeben. Im Entscheidungsbaum ist bei den 3 einzelnen Netzen
für die drei Sichten die Kombination der Ausgaben der drei Netze
angegeben und wo die Kombination der Outputs keine validierbaren
Ergebnisse gebracht hat, ist der Mittelwert der drei Sichten angegeben.
Ein Minus bedeutet, dass das Modell keine auswertbaren Ergebnisse
erbracht hat bzw. nicht getestet ist.

| Selbstbau-Netz    | \-         | 1 \[0.04\] \* | \-         | \-            |
|-------------------|------------|---------------|------------|---------------|
| LeNet             | \-         | \-            | \-         | 1 \[0.05\] \* |
| AlexNet           | \-         | \-            | \-         | 1 \[0.05\] \* |
| ResNet-50         | 2 \[0.16\] | 2 \[0.07\] \* | 3 \[0.09\] | 3 \[0.16\] \* |
| InceptionV3       | 2 \[0.15\] | \-            | \-         | \-            |
| VGG16             | \-         | \-            | \-         | \-            |
| InceptionResNetV2 | 2 \[0.07\] | 2 \[0.53\] \* | 1 \[0.06\] | 1 \[0.06\] \* |
|                   |            |               |            |               |
| \*Selbstbau-Farbe |            | \[0.84\]      |            | \[0.84\]      |
| ResNet-50-Farbe   |            | \[0.84\]      |            | \[0.84\]      |

<span id="_Ref60308268" class="anchor"></span>Abbildung 115 Bewertung
der neuronalen Netze

Es wird bei der folgenden Bewertung auch die Wahrscheinlichkeit des
Ratens zum Vergleich gezogen, was 1/27 = 3,70% bei 27 Klassen
entspricht. Bei 243 Klassen wären das 0,4%.

Getestet wird auf 55 verschiedene Legosteine (55 \* 3 Sichten = 165
Bilder). Wie in Abbildung 116 zu sehen ist ein deutlicher Unterschied
von Testdaten (links) zu Trainingsdaten (rechts) zu sehen.

|                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <img src="media\image115.jpg" style="width:1.9685in;height:1.47638in" alt="Ein Bild, das rot, drinnen enthält. Automatisch generierte Beschreibung" /><img src="media\image116.jpg" style="width:1.9685in;height:1.47632in" /><img src="media\image117.jpg" style="width:1.9685in;height:1.47638in" alt="Ein Bild, das drinnen enthält. Automatisch generierte Beschreibung" /><img src="media\image118.jpg" style="width:1.9685in;height:1.47632in" /><img src="media\image119.jpg" style="width:1.9685in;height:1.47638in" alt="Ein Bild, das drinnen, rot, Szene, Konferenzraum enthält. Automatisch generierte Beschreibung" /><img src="media\image120.jpg" style="width:1.9685in;height:1.47632in" /> |

<span id="_Ref60308290" class="anchor"></span>Abbildung 116 Vergleich
Testdaten (links) mit Trainingsdaten (rechts)

Es fällt bei diesen Bildern auf, dass die generierten Trainingsdaten
(rechts) einen recht dominanten Hintergrund haben. Bei Betrachtung aller
Trainingsdaten fällt außerdem auf, dass je nach Tageszeit die Bilder
verschieden hell sind und sich dadurch der Hintergrund verändert.

## Die neuronalen Netze im Einsatz

Die Bewertung gliedert sich in zwei Bewertungen auf:

-   Evaluierung (mithilfe des Evaluate\_Generators) auf Bilder vom
    selben Datensatz, die aber das Modell noch nicht gesehen hat

-   Evaluierung auf neue, ungesehene Bilder vom Raspberry Pi auf der
    Maschine

**Der Evaluate\_Generator** nimmt ungesehene Testbilder, sagt eine
Klasse voraus und gleicht dieses Ergebnis ab mit der richtigen Klasse.
Das Ergebnis ist \[Loss, Accuracy\]. In dieser Form sind die Ergebnisse
angegeben.

**Beim Test auf reale Daten** wird das Ergebnis folgendermaßen
angegeben: Top (Oben), Front (Vorne) und Side (Seite) aufgezählt und
dann dahinter \[richtig klassiert, Richtige in Prozent, Anzahl
getesteter Bausteine\]. Der Testdatensatz ist derselbe für jedes
getestete Modell.

Die Zahlen sind mit zwei Stellen hinter dem Komma angegeben.

### Selbstbau Netz

Das neuronale Netz, angewandt auf die **27 Klassen der zusammengefügten
Bilder**, weist in der Trainingsphase einen guten und gesunden Verlauf
ohne Schwankungen auf (Abbildung 117). Auf ungesehene Daten des
Rohdatensatzes wirft der Evaluate\_generator einen Score von \[loss =
0.036, accuracy = 0.990\] aus, was solide ist.

|                                                                                                                                                    |
|----------------------------------------------------------------------------------------------------------------------------------------------------|
| <img src="media\image121.png" style="width:2.28819in;height:1.66667in" /><img src="media\image122.png" style="width:2.36181in;height:1.74003in" /> |

> <span id="_Ref60166771" class="anchor"></span>Abbildung 117 Selbstbau
> Genauigkeit und Verlust; Graph zeigt Verläufe trainiert auf die
> zusammengefügten Bilder

Auf Test-Bilder erzielte das Modell folgende Ergebnisse:

\[right: 2 , right in %: 3.64 %, All classifications: 55 \]

Das Modell kommt nicht über die Wahrscheinlichkeit des Ratens raus.

Die Ergebnisse auf die Test-Bilder **für die Farberkennung** sind
folgendermaßen:

\[right: 41 , right in %: 74.54 %, All classifications: 55 \]

### LeNet

Das einfache LeNet mit der „Tanh“-Funktion weist im Trainingsprozess
(siehe Abbildung 118) einen nicht ganz optimalen Verlauf auf. Das Modell
beginnt nach ein paar Epochen zu overfitten, was sich an der
Validierungsgenauigkeit (im Graphen „test“) zeigt. Denn ab ca. Epoche
drei performt das Modell auf das Validierungsset schlechter als auf
Trainingsdaten. Der Validierungs-Verlust schwankt ebenfalls.

|                                                                                                                                                  |
|--------------------------------------------------------------------------------------------------------------------------------------------------|
| <img src="media\image123.png" style="width:2.4147in;height:1.81102in" /><img src="media\image124.png" style="width:2.4147in;height:1.81102in" /> |

<span id="_Ref60308318" class="anchor"></span>Abbildung 118 LeNet
Genauigkeit und Verlust; Graph zeigt Verläufe trainiert auf Vorne-Bilder

Die Modelle für Oben und Seite weisen auch ein leichtes Overfitting auf.
Hier die Ergebnisse des Evauate\_Generators:

-   Top: \[Loss: 0.02, Accuracy: 0.96\]

-   Front: \[0.39, 0.93\]

-   Side: \[0.10, 0.95\]

    Ergebnisse auf neue Test-Bilder:

-   Top: \[right: 4 , right in %: 7.27 %, All classifications: 55\]

-   Front: \[1, 1.81 %, 55 \]

-   Side: \[3, 5.45 %, 55\]

    Das Modell kommt bei der Kombination der Ergebnisse nicht über die
    Wahrscheinlichkeit des Ratens hinaus.

    Durch die schwache Einzelleistung auf neue Testdaten der einzelnen
    Modelle fällt das LeNet für schwierigere Klassierungen (243 Klassen)
    raus.

### AlexNet

In den Graphen des Netzes, abgebildet in Abbildung 119, ist nach 35 von
50 Epochen bei AlexNet keine Verbesserung zu beobachten. Die
Train-Genauigkeit weist einen sehr guten Trainingsverlauf vor,
wohingegen die Validierungs-Genauigkeit Schwankungen beinhaltet, was auf
sehr unterschiedlich-beschaffene Validierungsbilder zurückzuführen sein
kann.

Auf Testdaten, die das Modell nicht gesehen hat, die jedoch Teil des
Datensatzes sind, hat es eine Genauigkeit von 0,94 erzielt.

|                                                                                                                                                    |
|----------------------------------------------------------------------------------------------------------------------------------------------------|
| <img src="media\image125.png" style="width:2.45217in;height:1.83913in" /><img src="media\image126.png" style="width:2.46018in;height:1.77557in" /> |

<span id="_Ref59794071" class="anchor"></span>Abbildung 119 AlexNet
Genauigkeit und Verlust; Modell trainiert auf Oben-Bilder

Die Modelle für die Ansichten Seite und Vorne weisen ähnliche Verläufe
auf. Bei Evaluierung der Testbilder aus dem gleichen Datensatz ergeben
sich folgende Ergebnisse:

-   Top: \[Loss: 0.00, Accuracy: 0.99\]

-   Front: \[0.17, 0.94\]

-   Side: \[0.08, 0.99\]

Bei Anwendung auf neue, ungesehene Bilder performen die drei Modelle
folgendermaßen:

-   Top: \[right: 2, right in %: 3.64 %, All classifications: 55 \]

-   Front: \[6, 10.91 %, 55\]

-   Side: \[1, 1.82 %, 55\]

    Beim Kombinieren der Ergebnisse kommen keine richtigen Vorhersagen
    raus. Auffallend hierbei ist, dass meistens der gleiche Stein in der
    Vorhersage steht. Insgesamt keine gute Leistung. Die Modelle können
    nicht bis wenig auf Bilder generalisieren und fallen daher für
    weitere Tests raus.

### ResNet-50

Die Trainingsverläufe (in Abbildung 120) bei den ResNet-50-Modellen
**der drei Ansichten** **mit 27 Klassen** weisen alle einen guten
Verlauf bereits nach wenigen Epochen auf.

|                                                                                                                                                    |
|----------------------------------------------------------------------------------------------------------------------------------------------------|
| <img src="media\image127.png" style="width:2.39403in;height:1.79545in" /><img src="media\image128.png" style="width:2.40909in;height:1.80675in" /> |

<span id="_Ref60308352" class="anchor"></span>Abbildung 120 ResNet-50
Genauigkeit und Verlust; Graph zeigt Verläufe trainiert auf Seite-Sicht

Auf die Testdaten erzielt auf die einzelnen Sichten folgende Ergebnisse:

-   Top: \[right: 18 , right in %: 32.73 %, All classifications: 55 \]

-   Front: \[4 , 7.27 %, 55 \]

-   Side: \[4 , 7.27 %, 55 \]

Auffallend bei diesen Ergebnissen ist, dass das Modell für die Sicht
oben deutlich besser klassiert als bei den Sichten Vorne und Seite.
Kombiniert ist kein validierbares Ergebnis ausgegeben worden. Die
ResNet-50 klassieren die Bausteine sehr oft mit Wahrscheinlichkeit 1.
Wenn alle Sichten aufsummiert und durch drei geteilt werden, kommen oft
Fehleinschätzungen vor, da durch die Kombination oft mehrere
verschiedene Bausteine die gleiche Wahrscheinlichkeit haben. Dadurch
lässt sich schwer der richtige Baustein entnehmen, weshalb die
Kombination im Fall des ResNet-50 nichts weiterhilft.

Bei der **Farberkennung** hat das ResNet gute Ergebnisse bei der
Klassierung des Testdatensatzes gezeigt:

\[right: 46 , right in %: 83.63 %, All classifications: 55 \]

Bei den **zusammengefügten Bildern mit 243 Klassen** ergeben sich
folgende Ergebnisse:

\[right: 9 , right in %: 16.36 %, All classifications: 55 \]

Es kommt zwar über die Wahrscheinlichkeit des Ratens hinaus, ist aber
trotzdem weit unter einer guten Vorhersage.

Auf die **drei einzelnen Sichten mit 243 Klassen** ergeben sich folgende
Ergebnisse:

-   Top: \[right: 10 , right in %: 18.18 %, All classifications: 55 \]

-   Front: \[5 , 9.09 %, 55 \]

-   Side: \[0 , 0.0 %, 55 \]

    Auffallend ist hier beim Sichten der einzelnen Ergebnisse, dass das
    Modell für die Seite-Bilder nur zwei verschiedene Bausteine
    vorhersagt. Bei den anderen beiden Modellen fällt vor allem auf,
    dass beide oft ziemlich nah am richtigen Baustein liegen, jedoch
    Kleinigkeiten verschieden sind. Beim kombinieren der Ergebnisse
    ergibt sich das gleiche Problem wie oben beschrieben.

    Auf die **27 Klassen mit den zusammengefügten Bildern** ergibt sich
    folgendes Ergebnis:

    \[right: 4 , right in %: 7.27 %, All classifications: 55 \]

### InceptionV3

Das mit Transfer Learning trainierte InceptionV3 hat, wie im vorherigen
Kapitel angemerkt, keine guten Trainingsverläufe (siehe Abbildung 121)
gezeigt. Weder Validierungsverlust noch Trainingsverlust verbessern
sich. Auch die Genauigkeit kommt nicht über 0.06 hinaus. Dadurch geht
hervor, dass das Modell keinen Lernprozess durchläuft.

|                                                                                                                                                  |
|--------------------------------------------------------------------------------------------------------------------------------------------------|
| <img src="media\image129.png" style="width:2.3623in;height:1.77165in" /><img src="media\image130.png" style="width:2.3623in;height:1.77165in" /> |

<span id="_Ref60308490" class="anchor"></span>Abbildung 121 InceptionV3
Genauigkeit und Verlust; Graph zeigt Verläufe trainiert auf Oben-Sicht

Komplett trainiert auf die **zusammengefügten Bilder** **mit 243
Klassen** zeigt das Modell jedoch einen guten Trainingsverlauf
(abgebildet in Abbildung 122) ohne große Schwankungen. Der vom
Evaluate\_Generator erzeugte Score ist \[0.00, 0.99\].

|                                                                                                                                                  |
|--------------------------------------------------------------------------------------------------------------------------------------------------|
| <img src="media\image131.png" style="width:2.3623in;height:1.77165in" /><img src="media\image132.png" style="width:2.3623in;height:1.77165in" /> |

<span id="_Ref60570185" class="anchor"></span>Abbildung 122 InceptionV3
Genauigkeit und Verlust; Graph zeigt Verläufe auf die zusammengefügten
Bilder

Auf die Testdaten angewendet ergeben sich folgende Ergebnisse:

\[right: 8 , right in %: 14.55 %, All classifications: 55 \]

### VGG16

Die Trainingsverläufe in Abbildung 123 zeigen keine Verbesserung der
Genauigkeit und des Verlustes bei mehreren Versuchen mit verschiedenen
Ansätzen. Daher kein weiteres Testen und auch keine Bewertung auf neue
Bilder.

|                                                                                                                                                  |
|--------------------------------------------------------------------------------------------------------------------------------------------------|
| <img src="media\image133.png" style="width:2.3623in;height:1.77165in" /><img src="media\image134.png" style="width:2.3623in;height:1.77165in" /> |

<span id="_Ref60308506" class="anchor"></span>Abbildung 123 VGG16
Genauigkeit und Verlust; Graph zeigt Verläufe trainiert auf Seite-Sicht

### InceptionResNetV2

Der Trainingsverlauf (abgebildet in Abbildung 124) für die **243 Klassen
der einzelnen Sichten** ist im linken Graphen optimal. Er nähert sich
einer guten Genauigkeit ohne Schwankungen an. Der Validierungsverlust
(im Graph orange) hat leichte Schwankungen. Endet jedoch mit einem
niedrigen Verlust.

|                                                                                                                                                  |
|--------------------------------------------------------------------------------------------------------------------------------------------------|
| <img src="media\image135.png" style="width:2.3623in;height:1.77165in" /><img src="media\image136.png" style="width:2.3623in;height:1.77165in" /> |

<span id="_Ref60153744" class="anchor"></span>Abbildung 124
InceptionResNetV2 Genauigkeit und Verlust, Graph zeigt Verläufe
trainiert auf Vorne-Sicht

mit 243 Klassen

Der evaluate\_Generator hat folgende Werte für die drei Sichten mit 243
Klassen erzeugt:

-   Top: \[0.0, 0.99\]

-   Front: \[0.0, 0.99\]

-   Side: \[0.0, 0.99\]

Auf den Testdatensatz erzielt das Modell folgende Ergebnis:

-   Top: \[right: 6 , 10.91 %, All classifications: 55 \]

-   Front: \[1 , 1.81 %, 55 \]

-   Side: \[0 , 0.0 %, 55 \]

    Auffällig beim Sichten der Einzelergebnisse ist, dass zwar oft die
    Bausteinform richtig erkannt worden ist, jedoch die Farbe falsch
    klassiert ist. Kombiniert ergibt sich bei den **243 Klassen der
    einzelnen Sichten** folgendes Ergebnis:

    \[right: 3 , right in %: 5.45 %, All classifications: 55 \]

    In Abbildung 125 ist ein Trainingsverlauf (auf Oben-Sicht) der
    Modelle für **27 Klassen der einzelnen Sichten** abgebildet. Nach
    bereits wenigen Epochen stellt sich die Verbesserung des Modells
    ein. Ähnliche Verläufe zeigen sich bei der Seite-Sicht und
    Vorne-Sicht.

|                                                                                                                                                  |
|--------------------------------------------------------------------------------------------------------------------------------------------------|
| <img src="media\image137.png" style="width:2.3623in;height:1.77165in" /><img src="media\image138.png" style="width:2.3623in;height:1.77165in" /> |

<span id="_Ref60570766" class="anchor"></span>Abbildung 125
InceptionResNetV2 Genauigkeit und Verlust, Graph zeigt Verläufe
trainiert auf Oben-Sicht

mit 27 Klassen

Auf den Testdatensatz erzielt das Modell für **27 Klassen der einzelnen
Sichten** folgende Ergebnisse:

-   Top: \[right: 6 , right in %: 10.91 %, All classifications: 55 \]

-   Front: \[11, 20.0 %, 55 \]

-   Side: \[2 , 3.64%, 55 \]

    Sowohl die Vorhersage auf die oben-Sicht als auch auf die
    Vorne-Sicht erzielen ähnliche Ergebnisse. Die Vorhersage für die
    Seite-Bilder kommt über die Wahrscheinlichkeit des Ratens nicht
    hinaus. Beim Kombinieren dieser Ergebnisse hat sich folgendes
    ergeben:

    \[right: 3 , right in %: 5.45 %, All classifications: 55 \]

    Bei den **243 Klassen der zusammengefügten Bilder** erzielt das
    Modell folgendes Ergebnis:

    \[right: 4 , right in %: 7.27 %, All classifications: 55 \]

    Im Vergleich zu ResNet-50 (9 richtig) und InceptionV3 (8 richtig)
    schneidet das InceptionResNetV2 schlechter ab.

    Bei den **27 Klassen der zusammengefügten Bilder** erzielt das
    Modell dieses Ergebnis:

    \[right: 29 , right in %: 52.72 %, All classifications: 55 \]

    Von allen Modellen für die zusammengefügten Bilder der 27 Klassen
    wird bei diesem Modell das beste Ergebnis erzielt – bei Weitem.
