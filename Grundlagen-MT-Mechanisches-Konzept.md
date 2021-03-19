## Mechanisches Konzept

Um einen groben Überblick über die Funktionsweise zu bekommen, wurde
zunächst eine grobe mechanische Funktionsanalyse durchgeführt.

Dabei wurde die Mechanik in fünf grobe Teilfunktionen unterteilt: 1.
Lagern, 2. Portionieren, 3. Vereinzeln, 4. Erkennen, 5. Ablegen.

Zusätzlich zu diesen Teilfunktionen war es nötig, ein Konzept für den
Rahmen der Maschine zu entwickeln, sodass es möglich ist, alle Teile der
Maschine zu verbinden. Mithilfe eines morphologischen Kastens wurden
dann Ideen gesammelt, welche die einzelnen Teilfunktionen umsetzen
könnten. Dafür wurden sowohl eigene Ideen gesucht als auch bewährte
Konzepte aus der Verpackung und Automatisierungstechnik notiert,
analysiert und verglichen. Wie im Kapitel Aktuatoren (Seite 20)
beschrieben wird, war ein wichtiger Punkt, dass alle Teilfunktionen mit
jeweils einem Motor derselben Art betrieben werden können.

Auch wenn der Weg der Steine der Nummerierung des oberen Absatzes folgt,
ergibt es Sinn die Teilfunktionen nicht in Reihenfolge, sondern um den
Kernbaustein, der Erkennungseinheit, herum zu erklären.

### Teilfunktion: Erkennen

Die Erkennung ist der Kern einer Legosortieranlage. Die Anforderungen
Sortiermodus/Sortiergegenstand legen hier fest, dass nahezu alle Steine,
oder mindestens 150 verschiedene, der Legoproduktpalette erkannt werden
sollen. Hier ist ein auf *Machine Learning* basierendes System das
Mittel zum Ziel. Auf die Verwendung von Kameras kann hier also nicht
verzichtet werden. Es wurde entschieden drei Kameras zu realisieren, da
es bei einem 2D Bild passieren kann, dass Informationen über den Stein
im Bild nicht vorhanden sind, welche jedoch zur Klassifizierung
notwendig sind (z.B. Stein ist senkrecht zur Kamera).

Nun besteht die Aufgabe allerdings darin, einen Stein entweder ins
Sichtfeld der Kameras zu rücken oder die Kameras zum Stein. Es wurde
aber früh beschlossen generell auf Förderbänder zu verzichten, da diese
schwer zu handeln sind. Im Semesterprojekt wurde schon ein sehr gutes
alternatives Konzept entwickelt, welches daher übernommen wurde. Dabei
wird in eine Plexiglasröhre mittig ein Zwischenboden eingebracht. Die
Lage des Zwischenbodens wird zugleich die Rotationsachse des Zylinders
über seine Hochachse.

<img src="media/image2.png" style="width:3.0197in;height:1.9685in" />

<span id="_Toc66795123" class="anchor"></span>Abbildung 1 Konzept
Erkennung Plexiglasröhre CAD-Zeichnung

Wenn die Röhre senkrecht steht, kann von oben ein Stein einfallen, die
Röhre kann dann etwas zur Seite gedreht werden, um den Stein ins
Sichtfeld der Kamera zu bewegen. Anschließend kann die Röhre
weitergedreht werden, um den Stein auszuwerfen, und um dann wieder in
der senkrechten Position zu stehen. Die Kombination aus
Erkennungsplattform, gleichzeitigen Weitertransport und eine sehr
flexible Annahme machen dieses Konzept zum zentralen Bestandteil der
Maschine.

### Teilfunktion: Vereinzeln

Die Vereinzelung ist die Einheit vor der Erkennung. Ihre Aufgabe ist es
demnach, immer nur einen einzelnen Stein in die Erkennungseinheit zu
befördern. Da die Vereinzelungsanlage der alten Maschine, eine
exzentergetriebene Rüttelrinne, sehr laut und nicht betriebssicher war,
wurde auch hier ein neues und besser geeignete Lösungskonzept, ohne
Vibration, entwickelt. Ein Grundsatz beim Vereinzeln hat sich schon im
Semesterprojekt Legolas gezeigt: Es wird Wegstrecke benötigt, um eine
gute Vereinzelung zu erzielen. Außerdem ist viel Bewegung der zu
vereinzelnden Gegenstände nötig.

Es wurde hier entschlossen die Vereinzelung in zwei Stufen aufzuteilen.
Dies flexibilisiert den Auswurf und bietet die Möglichkeit,
aufeinanderliegende Steine durch einen Fall voneinander zu trennen.

Für die erste Stufe wurde sehr schnell eine Lösung gefunden: ein großes,
sich drehendes, leicht geneigtes Rohr. Die Idee kam dabei aus der
Verpackungsindustrie. Sie bewährte sich dadurch, dass sie sehr leise zu
betreiben ist. Außerdem sind Rohre in verschiedensten Größen überall
erhältlich. Dadurch, dass ein Rohr im Gegensatz zu einer Rinne an der
Unterseite nicht spitz zuläuft, kommt es allerdings oft vor, dass Steine
nebeneinander aus dieser herausfallen. Um dieses Problem zu lösen, ist
der Einsatz einer zweiten Stufe notwendig.

Für die zweite Stufe wurden insgesamt drei verschiedene
Funktionsprinzipien getestet:

#### Spindelrinne

Am Boden einer V-Förmigen Rinne wird eine Spindel (im Bild grau)
eingesenkt (Abbildung 2)

<img src="media/image3.png" style="width:2.72833in;height:1.9685in" />

<span id="_Ref57372170" class="anchor"></span>Abbildung 2 Konzept
Vereinzelung Spindelrinne Schnitt CAD-Zeichnung

Dabei sollte die Spindel angetrieben werden, und somit die Steine nach
vorne befördern. Hierbei war die Hoffnung, dass bei zwei Steinen
übereinander nur der untere bewegt wird, während der obere liegen
bleiben sollte. Dies führte allerdings zu mehreren Problemen: 1. Steine
mit einer Breite von 2 oder größer konnten sich über die Spindel legen
und somit einen Kontakt mit dieser verhindern. 2. Die aus PLA gedruckte
Spindel war so glatt, dass die Steine von dieser nicht mitgenommen
wurden, vor allem, wenn diese mit der glatten Seite nach unten lagen.
Einige dieser Probleme können unter Umständen mit einer Spindel mit
höherer Steigung und tieferen Kerbung gelöst werden. Die Tendenz der
Steine, sich enorm leicht zu verkeilen, hinderte allerdings diese
Problemlösung und machte dadurch dieses Konzept nicht umsetzbar.

#### Schieberrinne

Ein weiteres Konzept, die zweite Stufe der Vereinzelungseinheit
umzusetzen, bestand darin, eine Blechrinne mithilfe eines Exzenters vor
und zurückzubewegen und dadurch eine Rüttelbewegung zu erzeugen, wodurch
die Steine nach vorne transportiert und vereinzelt werden sollten.
(Abbildung 3) Im Semesterprojekt Legolas konnte sich die Rinne, damals
aber noch mit einem Exzenter-Rüttel-Motor angetrieben, bewähren. Die
Hoffnung war es, durch die Vor und Zurückbewegung die Lautstärke
deutlich zu reduzieren.

<img src="media/image4.png" style="width:3.4804in;height:1.9685in" />

<span id="_Ref53921693" class="anchor"></span>Abbildung 3 Konzept
Vereinzelung Schieberinne CAD-Zeichnung

Dies funktionierte auf einem Teststand zunächst sehr gut, da dort andere
Schrittmotorsteuerungen verwendet wurden, welche eine höhere
Geschwindigkeit und dadurch Rüttelfrequenz zuließen. Nachdem das System
jedoch anschließend in die Maschine mit den neuen
Schrittmotorsteuerungen eingebaut wurde, war die Rüttelgeschwindigkeit
nicht mehr ausreichend, um einen Transport entlang der Rinne
hervorzurufen. Es wurde versucht die geringere Geschwindigkeit mithilfe
von geriffelten Platten, welche eine zusätzliche Schüttelbewegung
herbeiführen sollten, zu kompensieren. Diese verklemmten sich aber eher,
als dass diese den gewünschten Effekt hervorriefen. Ein weiterer
Nachteil, welcher das Konzept durchfallen ließ, war die trotzdem noch
sehr hohe Lautstärke, welche durch das Rütteln entstand.

#### Kleine Röhre

Ein weiteres Konzept die zweite Vereinzelungsstufe zu bilden war es,
ähnlich der großen Röhre in Stufe 1, eine kleinere Röhre drehen zu
lassen. Der Innendurchmesser der Röhre muss sehr klein gewählt werden,
damit Steine nicht zu häufig nebeneinander liegen. Es konnte keine
Mittelachse verwendet werden, da aufgrund des kleinen Innendurchmessers
dann große Platten nicht mehr in die Röhre passen. Daher musste die
Rotationsbewegung über das Ende der Röhre in diese eingeleitet werden.
Dies führte allerdings zu einem Problem bei der Einführung der Steine in
diese.

Zunächst wurde dies mit einer voll ummantelten Röhre geprüft, welche ein
Loch an der Oberseite hatte, um Steine einzuführen. (Abbildung 4)

<img src="media/image5.png" style="width:2.96092in;height:1.9685in" />

<span id="_Ref53922568" class="anchor"></span>Abbildung 4 Konzept
Vereinzelung Kleine Röhre Schnitt CAD-Zeichnung

Aufgrund der geringen Toleranz zwischen Mantel und Röhre, welche gewählt
werden musste, um auch kleine Steine vor dem Verkannten zu hindern,
entstand sehr viel Reibung an der Kontaktfläche, welche die
Schrittmotoren nicht überwinden konnten. Eine Schmierung war nicht
möglich, da Steine an die Kontaktfläche geraten können und diese dann
verunreinigt werden würde.

Ein zweiter Ansatz für die Befüllung der Röhre war eine Art
Gitterstruktur an deren Eingang mit einem Mittläufer in der Mitte,
welche die Steine in die Röhre lenken sollte. (Abbildung 5)

<img src="media/image6.png" style="width:4.44175in;height:1.9685in" />

<span id="_Ref53923054" class="anchor"></span>Abbildung 5 Konzept
Vereinzelung Käfig und Mitläufer CAD-Zeichnung

Leider ergaben sich zwei Probleme bei der Ausführung: Es prallten viele
Steine an den drei Stäben ab und oft wurden Steine von der Umlenkung so
stark axial der Röhre beschleunigt, dass sie über die Erkennungseinheit
hinaus befördert wurden.

Eine weitere Idee war es, die Röhre an der Oberseite in einem Winkel von
ca. 140° zu öffnen (Abbildung 6) und dafür die Röhre nichtmehr
vollständig zu drehen, sondern diese in eine Pendelbewegung zu
versetzten.

<img src="media/image7.png" style="width:4.06486in;height:1.9685in" />

<span id="_Ref53923715" class="anchor"></span>Abbildung 6 Konzept
Vereinzelung Aufgeschnittene Röhre CAD-Zeichnung

Dies führte zum gewollten Ergebnis und konnte sowohl Steine vereinzeln
als auch transportieren. Durch die umkehrende Drehrichtung fallen Steine
allerdings an zwei verschiedenen Positionen in die Erkennungseinheit.
Dies erschwert die Fallerkennung, wodurch auch diese Lösung nicht
optimal ist, allerdings eine solide und durchaus taugliche Lösung für
die zweite Vereinzelungsstufe darstellt.

### Teilfunktion: Portionieren

Die Teilfunktion *Portionieren* hat zur Aufgabe, kleine Portionen
Legosteine aus dem Lagermodul in die Vereinzelung weiterzugeben, da sich
bereits im Semesterprojekt herausgestellt hat, dass Vereinzelungsmodule
besonders gut funktionieren, wenn diese nicht überfüllt werden. In der
alten Maschine war diese Funktion nicht nötig, da dort die Lagerung und
Vereinzelung kombiniert war. Allerdings war damit die Lagerkapazität
stark beschränkt. Um diese zu erhöhen (Anforderung Losgröße), musste
also ein Portionierungskonzept entwickelt werden, welches aus einer
Kiste mit vielen Legosteinen einzelne Portionen (handgroß) in die
Vereinzelung gibt.

#### Spiralbox

Eine der ersten Ideen war dabei eine Spirale an die Unterseite der Box
zu montieren, welche gezielt eine Anzahl an Steinen herausfördern
könnte. (Abbildung 7)

<img src="media/image8.png" style="width:3.74557in;height:1.9685in" />

<span id="_Ref53925615" class="anchor"></span>Abbildung 7 Konzept
Portionierung Spirale Schnitt CAD-Zeichnung

Dies scheiterte allerdings hauptsächlich daran, dass die Steine beim
Drehen einen viel zu hohen Widerstand hatten und sich Steine in der
Konstruktion ständig verklemmen würden.

#### Kolbenheber

Ein zweiter Ansatz war deshalb eine Art Kolben zu verwenden, welcher
sich an der Ecke einer Box auf und abwärts bewegen sollte und damit bei
der Abwärtsbewegung Steine einsammeln und bei der Aufwärtsbewegung diese
über die Kante werfen sollte. Es wurde auch an Konzepten gefeilt, ein
Rohr in der Mitte der Box zu bewegen, ähnlich wie bei einem
Überlaufschutz eines Dammes. Einen zuverlässigen Linearaktuator zu
konstruieren, welcher genügend Verfahrweg hat und auf Basis eines
Schrittmotors basiert, stellte sich allerdings als äußerst schwierig
heraus und somit wurde auch diese Idee verworfen.

#### Falltür

Ein weiteres Linearaktuator getriebenes Konzept bestand darin, eine
stark geneigte Röhre am Ende mit einer losen Platte zu schließen, welche
verfahren werden konnte. Dadurch sollte die „Durchflussmenge“
einstellbar sein. Zunächst bewährte sich dieses Konzept und in ersten
Versuchen funktionierte dies auch zufriedenstellend. Zwei Probleme
traten aber sehr schnell auf: 1. Auch wenn die Menge an Steinen
verhältnismäßig gut einstellbar war, war die Streuung dieser Menge doch
sehr hoch. 2. Schrittmotoren besitzen keinen geschlossenen Regelkreis.
Konkret bedeutet dies: Haben diese einmal ihre Position verloren, kann
die aktuelle Position nicht mehr bestimmt werden. Es kann also nicht
mehr genau gesagt werden, wie weit die Öffnung ist. Zudem wäre das
häufige Ausbremsen des Motors nicht vorteilhaft für dessen Lebensdauer.
Dadurch musste auch dieses Konzept verworfen werden.

<img src="media/image9.png" style="width:2.35458in;height:1.9685in" />

<span id="_Toc66795130" class="anchor"></span>Abbildung 8 Konzept
Portionierung Linearaktuator CAD-Zeichnung

Die letzten zwei Konzepte zeigen, dass ein linear getriebenes System
sehr schwierig umzusetzen ist. Deshalb wurde weiter an rotatorisch
getriebenen Systemen experimentiert.

#### Auswurftrommel

Ein weiteres Konzept bestand aus einer aufgeschnittenen Röhre an einer
Box (Abbildung 9). Diese sollte sich langsam drehen und sich dabei bei
jeder Drehung füllen und die Steine außerhalb der Box auswerfen. Die Box
auf der Trommelseite zu schließen, ohne dass Steine sich verklemmen
konnten, stellte allerdings ein derart großes Problem dar, dass auch
dieses Konzept verworfen werden musste.

<img src="media/image10.png" style="width:2.94816in;height:1.9685in" />

<span id="_Ref57376378" class="anchor"></span>Abbildung 9 Konzept
Portionierung Auswurftrommel CAD-Zeichnung

#### Müslirad

Ein vermutlich jedem geläufiges Konzept, Portionen aus einer großen
Menge zu erzielen, ist ein Rad mit flexiblen radial angebrachten
Abtrennungen, wie sie oft in Müslispender verbaut werden (siehe
Abbildung 10 ). Ein solches Rad aber ohne Verklemmen der Legosteine zu
betreiben, ist vermutlich unmöglich: Entweder sind die Abtrennungen zu
starr und verklemmen zu häufig oder sie sind zu weich und lassen die
Steine einfach hindurchrutschen. Auch dieses Konzept wurde daher
verworfen.

<img src="media/image11.png" style="width:1.80128in;height:1.9685in" />

<span id="_Ref56503007" class="anchor"></span>Abbildung 10 Konzept
Portionierung Müslirad CAD-Zeichnung

#### Kipper

Ein sehr einfaches Konzept, bei dem es keineswegs zu Verklemmungen der
Legosteine kommen kann, ist das Kippen einer Box. Lediglich die Momente
vom Gewicht der Box und den Steinen war hierbei ein Hindernis. Eine
große Übersetzung mithilfe von Zahnrädern machte dieses Konzept
letztendlich jedoch zum Besten. Um die Steine in die Röhre zu lenken,
können diese einfach in einen großen Auffangtrichter geleitet werden.

<img src="media/image12.png" style="width:2.2742in;height:1.9685in" />

<span id="_Toc66795133" class="anchor"></span>Abbildung 11 Konzept
Portionierung Kipper CAD-Zeichnung

### Teilfunktion: Lagern

Mithilfe des Kipper-Konzepts aus der Teilfunktion Portionieren war das
Konzept zum Lagern bereits vorgegeben. Es gab Überlegungen, statt einer
Box einen Eimer oder eine halbe Röhre zu benutzen, um die Auswurfdynamik
zu optimieren. Eine Box zeigte sich allerdings am leichtesten umsetzbar.
Auch die Losgrößen Anforderung konnte hier flexibel erfüllt werden.

### Teilfunktion: Ablegen

Die Teilfunktion Ablegen hat die Aufgabe einen erkannten Stein so
abzulegen, dass dieser danach mit einer Gruppe gleicher Steine vom
Bediener aus der Maschine genommen werden kann. Hier gibt es sehr viele
verschiedene Varianten, welche alle Vor- und Nachteile haben. Auf Basis
von nur einem Motor aber dennoch ohne Förderband funktioniert die
Ablegeeinheit von Akiyukis Maschine, welche einen großen Ring an Eimern
besitzt, die dann an die korrekte Position gedreht werden.

Im Semesterprojekt Legolas wurde dieses Konzept umgedreht, dass nicht
der Ring an Eimern, sondern eine mittig angeordnete Auswurfröhre sich
dreht und die Steine verteilt. Dieses Konzept wurde, da es sich
bezüglich Zuverlässigkeit und Geschwindigkeit bewährt hatte,
beibehalten.

### Rahmen

Es wurde entschieden den größten Teil der Maschine aus 30x30 mm
Aluminiumprofilen zu bauen. Diese sind sehr flexibel einsetzbar, bieten
einen stabilen Aufbau und es ist leicht, einzelne Anbauteile entlang der
Nuten zu verschieben.
