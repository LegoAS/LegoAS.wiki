# Fazit und Ausblick

Der Vergleich der recherchierten Modelle hat ergeben, dass die ResNet-50
und die InceptionResNetV2 die besten Ergebnisse erzielt hatten. Auf die
Oben-Sicht ist zum Beispiel beim ResNet-50 mit 32% die besten Ergebnisse
bei den Modellen für einzelne Bilder zu verzeichnen.

Bei den 27 Klassen der zusammengefügten Bilder ist bei InceptionResNetV2
(siehe 7.1.7) ein Ergebnis von 53% zu verzeichnen, worauf aufgebaut
werden kann.

Die Kombination der Ergebnisse der einzelnen Sichten bedarf noch einer
Optimierung, da durch die eindeutige (Fehl-)Zuordnung häufig viele
verschiedene Bausteine gleich von der Wahrscheinlichkeit vorhergesagt
werden und dadurch die Vorhersage im Allgemeinen keine Aussagefähigkeit
mehr hat. Die Farberkennung mit 85% richtiger Vorhersage ist nicht
schlecht, aber unterhalb unserer Anforderung von 99%.

Insgesamt eine nicht den Anforderungen entsprechende Leistung der
neuronalen Netze auf unseren Anwendungsfall Legolas. Besonders
auffallend ist der Unterschied der Leistung zwischen der richtigen
Vorhersage des neuen Testdatensatzes und des Testdatensatzes der
Rohdaten (generiert vom Evaluate\_generator). Das deutet unter anderem
auf zu große Unterschiede der Bilder hin, weil das Modell auf die
Hintergründe der Trainingsdaten trainiert ist, aber die Hintergründe der
erstellten Testdaten (siehe Abbildung 116) anders aussehen. Die
schlechte Generalisierung der Modelle im Allgemeinen auf neue Daten
scheint ein großes Problem zu sein.

Zur Verbesserung könnte die Möglichkeit getestet werden, homogene
Hintergründe bei den Trainingsdaten bereitzustellen. Auch der
Kamerawinkel könnte bei den Vorne-Ansichten und Seite-Ansichten
verändert und die Trainingsergebnisse verglichen werden. In Daniel Wests
LegoSorter \[21\](grundlagen-literatur#21) wird ein Objektdetektor und ein neuronales Netz zur
Erkennung des Lego-Steins benutzt. Dort könnte eingehakt werden. Wenn
die Lego-Steine mit Objekterkennung erkannt werden und dadurch der
Hintergrund wegfällt, könnte dieser Ansatz, gefolgt von einem
Convolutional Neural Network, gute Ergebnisse erzielen.

Aber auch aufbauend auf den Ansatz des Bild-Renderings könnten die
Bilder mithilfe des „Blenders“ optimiert werden, da dieser Ansatz
gemischt mit Oben-Bildern bereits zu Beginn gute Ergebnisse erzielt hat
(siehe 5.3). Dieser Ansatz mit den gerenderten „Blender“-Bildern,
angelehnt an das Thema „Domain Randomization“ \[22\](grundlagen-literatur#22) (der Übertragung
der Bilder der Simulation in die reale Welt) und der Ansatz mit
Objekterkennung gefolgt von einem Convolutional Neural Network könnte in
weiterführenden Arbeiten untersucht werden.
