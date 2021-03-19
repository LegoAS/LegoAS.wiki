## Elektrotechnisches Konzept

Zunächst wurde entschieden die Steuerung auf zwei Systeme aufzuteilen:
Ein Mikrocontroller, welcher Sensordaten einliest und die Motoren
ansteuert, übergibt die Daten an einen leistungsstärkeren Computer.
Dieser Computer übernimmt dann die Steuerung, die Erkennung sowie das
Benutzerinterface. Um diesen trotzdem klein und energiesparend zu
halten, wird ein Einplatinencomputer verwendet. Derartige Computer
bieten zudem die Möglichkeit, dass Zusatzkomponenten, wie in diesem Fall
der Mikrocontroller, direkt an GPIOs angesteckt bzw. als sogenannten
HATs aufgesteckt werden können.

### Aktuatoren

Als Bewegungsantrieb für alle Funktionen der Lego-Sortieranlage wurde
sich dazu entschieden, NEMA17 Schrittmotoren mit einer Länge von 41 mm
zu verwenden. Diese Entscheidung wurde aus mehreren Gründen getroffen:
Zum einen sind diese sehr kostengünstig. Sie sind aber auch exakt
positionierbar und haben, im Vergleich zu Servos, trotzdem die
Möglichkeit konstante Drehgeschwindigkeiten zu halten. Vor allem durch
die Anforderung bzgl. des Budgets war dies eine nötige Entscheidung, da
diese zudem bereits vorhanden waren. Andere industrielle Antriebe sind
hier üblicherweise deutlich teurer. Ein weiterer Grund ist die
Verfügbarkeit. Dies ist vor allem den in den letzten Jahren ansteigenden
Aufschwung an 3D Druckern zu verdanken, welche ebenfalls diese
Schrittmotoren benutzen. Ein weiteres Kriterium, für alle Mechaniken
denselben Antrieb zu benutzen, ist die Standardisierung. Da alle
angetriebenen Elemente mit denselben Ansteuerungen und Motoren
funktionieren, können diese sehr einfach getauscht werden. Dies ist vor
allem der Grund, warum auf Servomotoren verzichtet wurde. Zwar werden
für die Schrittmotoren spezielle Ansteuerungen benötigt, durch eine
geschickte Auswahl dieser können die Motoren allerdings sowohl sehr
leise als auch sehr energieeffizient und zuverlässig angesteuert werden.

### Sensoren

Um den Verlauf der Legosteine in der Maschine zu verfolgen und die
Maschine selbst kalibrieren zu können, wurden zahlreiche Sensoren
benötigt.

#### Fallerkennung

Um zu erkennen, ob ein Stein in die Erkennungseinheit gefallen ist, wird
ein Sensor benötigt. Dieser muss sehr früh und zuverlässig erkennen,
wenn ein Stein die Vereinzelung verlässt, da sonst mehrere Steine
nacheinander in die Erkennung fallen könnten. Außerdem sollte dieser den
Weg des Steins nicht beeinflussen. Bei der Maschine aus dem
Semesterprojekt Legolas kam hier ein Photowiderstand zum Einsatz,
welcher am Ende einer schwarzen Röhre angebracht wurde, wodurch der
Detektionswinkel beschränkt wurde. Dieses Konzept konnte in der Maschine
allerdings nicht überzeugen. Der stark eingegrenzte Bereich führte beim
neuen Maschinendesign zu vielen nicht erkannten Steinen. Durch die
Pendelbewegung an der zweiten Vereinzelungsstufe ist der Fallpunkt nicht
mehr genau definiert, sodass der Steinfall nicht mehr auf einer Linie,
sondern auf einer Fläche detektiert werden muss. Auf die schwarze Röhre
des Sensors konnte allerdings nicht verzichtet werden aufgrund der sonst
schon schwer einzuschätzenden Anfälligkeit und Abhängigkeit von
Umgebungslicht. Es wurde über Konzepte nachgedacht, mit einem Spiegel
o.ä. den Bereich der Erkennung mit Beibehalt des Photowiderstands zu
vergrößern. Dies war allerdings sehr schwierig umzusetzen. Auch
mechanische Schalter oder Knöpfe konnten nicht verwendet werden, da
diese zum einen den Fall beeinträchtigt hätten, sowie unterschiedliche
Steine unterschiedlich sensible Schalter bzw. Knöpfe benötigen würden.
Eine weitere gute Idee war es, eine Laserlichtschranke zu verwenden. Im
Hobbymarkt sind diese allerdings auch nur mit einem sehr eingegrenzten
Detektionsbereich erhältlich und professionellere Sensoren, welche einen
größeren Bereich abdecken würden, sind sehr teuer.

Das gewinnende Konzept war schließlich, IR Abstandssensoren zu
verwenden. Diese erkennen sehr schnell und sehr zuverlässig, wenn ein
Stein vor ihnen hinabfällt. Außerdem lassen sie sich leicht auf die
gewünschte Sensitivität einstellen.

#### Kalibrierungssensorik

Um die Maschine beim Anschalten nicht manuell kalibrieren zu müssen,
wurden Sensoren an vier der fünf Schrittmotor betriebenen
Bewegungseinheiten verbaut. Die große Röhre benötigt dabei keinen
Sensor. Da die Portionierungseinheit sowie die Pendelröhre in ihrer
Benutzung keine 360° Rotation erfordern, wurde hier mit einfachen
mechanischen Endschaltern gearbeitet. Für den Auswurf und die Erkennung
ist allerdings eine 360° Rotation erforderlich. Ein erstes, auch
funktionierendes System bestand darin, einen mechanischen Endschalter
mit Rolle über eine Nocke laufen zu lassen. Zunächst funktionierte dies
sehr gut. Allerdings zeigte sich schon nach wenigen hundert Rotationen,
dass die Elastizität der Schalter nachlässt und sich die Schaltposition
ändert. Eine weitere Idee war es, optische Endschalter zu verwenden. Da
hier allerdings das Ausgangssignal nicht digital möglich war, wurden
diese nicht verwendet, um diese Ungenauigkeit zu umgehen.

Eine weitere als Endschalter verwendete, sehr verbreitete Lösung ist das
Benutzen von Hall Effekt Transistoren. Diese können Änderungen im
magnetischen Feld erkennen. Mithilfe eines Magneten, welcher an der
Bewegungseinheit angebracht ist, kann man diese erkennen und daraus die
Position der Einheit bestimmen. Diese gibt es bereits mit einem
Komparator verbaut, sodass dieser ein Digitales An/Aus Signal liefert.
Sie bieten damit also das Optimum zwischen Langlebigkeit und
Genauigkeit.

#### Waage

Um die „Ausflussmenge“ der Kippvorrichtung zu steuern, wurde eine Waage
eingebaut. Diese kann direkt das Gewicht der Portioniereinheit messen
und damit auf die Ausflussmenge schließen.

# Realisierung

Nachdem passende Konzepte für die einzelnen Teilbereiche gefunden
wurden, wurden diese umgesetzt. Dazu wurde die Maschine zunächst am
Computer erstellt und anschließend in die Realität übertragen.
