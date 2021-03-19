# Ausblick

Auch wenn die Maschine in vielen Bereiche große Fortschritte zu ihrem
Vorgänger machen konnte, fielen im Laufe des Zusammenbaus und während
der Testphase noch viele Dinge auf, welche daran verbessert werden
könnten oder sollten. Im Folgenden möchte ich auf diese eingehen.

1.  Mehr Sensoren: Um den Verlauf der Steine besser überprüfen zu
    können, wäre es hier hilfreich auch in der Vereinzelung Sensoren zu
    verbauen, welche einen Füllstand in diesen bewerten können. Dadurch
    könnte vor allem die Taktzeit stark beschleunigt werden. Aber auch
    die Zuverlässigkeit würde hier stark erhöht werden.

2.  Raspberry Pi Alternativen: Vor Allem in der Kameraverarbeitung
    zeigte sich hier, dass der Raspberry Pi über nicht genügend
    Ressourcen verfügt, drei Kameras gleichzeitig zu verarbeiten. Ein
    Einplatinencomputer wie der Nvidia Jetson Serie wäre für den
    Einsatzzweck eine sicher bessere Alternative.

3.  Montage Erkennungsröhre: Dadurch, dass die Erkennungsröhre von zwei
    Seiten gelagert, zwischen diesen aber keine Verbindung angebracht
    ist, besteht die Gefahr, dass diese leicht absacken. Dadurch kann
    die Röhre sich an der Kamerahalterung verklemmen.

4.  Die Wägezellen sind fest auf dem HX711 verlötet und die Kabel führen
    durch das 3D-Druckteil, wodurch diese Wägezellen nur mit sehr viel
    Aufwand gewechselt werden können. Hier würde eine kleine Änderung an
    der Halterungsgeometrie schon starke Verbesserung hervorrufen.

5.  Schrittmotortreiber: Die AccelStepper Bibliothek ermöglicht es zwar,
    viele Motoren gleichzeitig anzusteuern; sie kommt allerdings mit
    fünf Motoren stark an ihre Grenzen. Dies liegt zwar mehr an dem
    gewählten Mikrocontroller, allerdings würde eine Ansteuerung der
    Treiber über SPI viele dieser Probleme lösen. Dadurch würden auch
    mehr GPIOs frei werden, wie in Punkt 1 vorgeschlagen.

6.  Erkennungsdynamik: Die sich vollständig drehende Erkennungsröhre ist
    zwar bei langsamen Geschwindigkeiten kein Problem, bei schnelleren
    Geschwindigkeiten kommt der hier gewählte Schrittmotor jedoch
    leistungstechnisch an seine Grenzen. Eine Idee für ein Konzept wäre
    es, nicht die komplette Röhre zu drehen, sondern nur den Boden in
    dieser.

7.  Portionierungsbox: Bzgl. der Form der in die Portionierungseinheit
    eingehängten Lagerungsmöglichkeit wurde zwar eine Rechteckige Box
    gewählt. Es stellt sich allerdings die Frage, ob zum Beispiel eine
    aufgeschnittene Röhre oder ein Eimer hier die Kräfte reduzieren
    könnten und die „Ausfalldynamik“ verbessert würde, wodurch zum einen
    eine exaktere Portionierung möglich wäre, zum anderen aber auch auf
    den großen Trichter verzichtet werden könnte.

8.  Die Maße der Maschine sind im Vergleich zu den vorgestellten
    Maschinen doch weitaus größer. Würde man auf den vorderen Teil des
    Rahmens verzichten, könnte hier viel Platz eingespart werden. Ohne
    Veränderung der Portionierungseinheit ist an der Höhe der Maschine
    jedoch nur wenig Veränderung möglich.
