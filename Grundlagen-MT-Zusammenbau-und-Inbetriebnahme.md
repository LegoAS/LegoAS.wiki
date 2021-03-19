## Zusammenbau und Inbetriebnahme

Nachdem die Maschine am Computer fertig erstellt wurde, wurde das Modell
in die Realität übertragen. Die Schritte hierfür werden in diesem
Kapitel erläutert.

### Mechanischer Aufbau

Alle Bauteile wurden mittels des 3D Druckers nacheinander gedruckt. Da
darauf Wert gelegt wurde, dass die CAD Daten vollständig und ohne
weitere Hilfsmittel wie Heißkleber zusammengebaut werden kann, stellte
der Zusammenbau keine große Herausforderung dar. Um M3 Schrauben in den
Drehteller schrauben zu können, wurde hier mithilfe eines 2 mm Bohrers
das Loch vorgebohrt. Die Beleuchtungsplatine sowie die Box wurden mit
einem 3 mm Bohrer vorgebohrt, sodass diese mit M3 Schrauben befestigt
werden können. Da die verwendeten Nutensteine nicht seitlich in die
Profile eingesteckt werden können, muss hier darauf geachtet werden,
dass diese frühzeitig einzubringen sind. Auch bei den Achsen muss auf
die richtige Reihenfolge geachtet werden, damit alle Lager und
Halterungen korrekt angebracht sind.

Dennoch gab es einige Punkte, welche manuelle Nacharbeit oder einer
gewissen Improvisation bedurften.

1.  Da die Klemmringe am Drehteller etwas zu eng angebracht wurden,
    mussten an den Joghurtbechern der Rand an manchen Stellen etwas
    abgeschnitten werden.

2.  Damit die Steine von der Portionierungseinheit zuverlässig in den
    Trichter der großen Röhre fallen, wurde hier ein Hilfstrichter aus
    Karton, Papier und Heißkleber angebracht.

### Elektronik

Alle Lötverbindungen wurden mit Schrumpfschlauch isoliert. An der
Platine musste an den Sensoreingängen einiges modifiziert werden, damit
dort die gewünschten Ausgänge vorhanden sind. Die IR Sensoren wurden
grob auf den Steinfall mittels des Trimmpotentiometers eingestellt. Hier
ist allerdings, um auf der sicheren Seite zu bleiben, die Sensitivität
so gering wie möglich zu belassen. Die Hallsensoren wurden ebenso mit
Hilfe der Potentiometer eingestellt. Da die im Arduino hinterlegten
Versatzwerte auf diese Sensitivität ausgelegt wurden, sollten diese
nicht verstellt werden.

### Inbetriebnahme

In der Thonny IDE kann die Datei *main.py* ausgeführt werden; dies
startet alle Fenster. Im Einstellungsmenü sollten nun die verwendeten
Modelle ausgewählt sowie die Schaltfläche „Kalibrieren“ gedrückt werden.
Nun kann mithilfe der Schaltfläche „Finished“ das Hauptanzeigefenster
als Vollbild in den Vordergrund geholt werden. Anschließend kann mit
„Start sorting“ der Sortierprozess gestartet werden.

Es kann passieren, dass ein Kamerafehler während der Kalibrierung oder
des Ladens der Modelle vorkommt; dies hat zur Folge, dass das Programm
neu gestartet werden muss.

Falls Änderungen in den Parametern vorgenommen werden wollen, kann dies
im Einstellungsfenster getan werden. Um neue Modelle einzuladen, sollte
der Sortierprozess allerdings kurzzeitig unterbrochen werden.
