### Der Differenzverstärker

<img width="699" height="585" alt="Shit" src="https://github.com/user-attachments/assets/3254096b-df7a-442a-8d6f-9d602cad2b96" />

Der Differenzverstärker besteht aus zwei identischen Transistoren in der Emitterschaltung. Beide Transistoren haben einen gemeinsamen Emitterwiderstand und jeder einen eigenen Kollektor Arbeitswiderstand.
Die Schaltung hat mit ihren zwei Basisanschlüssen zwei Eingänge und je nach beschaltung einen oder zwei Ausgänge.

Unsymmetrische Auskopplung:
Es können beide Ausgänge auf Massepotenzial der Schaltung bezogen und verwendet werden.

Symmetrische Auskopplung:
Das Ausgangssignal kann auch massefrei zwischen den Kollektoranschlüssen als Brückenspannung oder Differenzspannung genutzt werden.

Wegen des geringeren schaltungstechnischen Aufwandes für die Weiterverarbeitung wird
trotz der geringeren Größe des Ausgangssignals in der Regel die unsymmetrische
Auskopplung angewandt.

Oft wird die Schaltung mit zwei symmetrischen Betriebsspannungen versorgt.
Die Arbeitspunkte der Transistorzweige sind dann so berechnet, dass bei fehlender Signalansteuerung die Basisanschlüsse das Bezugs- oder Massepotenzial haben.
Die Schaltung hat keinen Basisspannungsteiler, der ein Eingangssignal belasten würde. 
Die Eingangsimpedanz eines Differenzverstärkers ist hochohmiger als die eines einfachen Transistorverstärkers in Emitterschaltung.
Mit symmetrischen DC-Betriebsspannungen liegen die nicht angesteuerten Eingänge auf Massepotenzial.
Die Eingangssignale können ohne Koppelkondensatoren direkt angelegt werden.
Der Differenzverstärker verstärkt folglich auch DC-Signale. 

Funktion Differenzansteuerung:

Es gibt unterschiedliche Möglichkeiten einen Differenzverstärker anzusteuern. Es kann die Basis des Transistors K2 konstant auf Massepotenzial gehalten werden.
Wird das Basispotenzial von K1 um +30 mV positiver gesteuert, so beginnt dieser Transistor zu leiten. Er wird niederohmiger und sein Emitterstrom nimmt zu.
Die Spannung am gemeinsamen Emitterwiderstand wird größer. In Abhängigkeit dazu wird für den nicht angesteuerten Transistor K2 das Emitterpotenzial positiver.
Der Transistor K2 wird hochohmiger und sein Emitterstrom verringert sich. Bei dieser unsymmetrischen Ansteuerung ändern sich die Kollektorströme gegensinnig.
Das Ausgangspotenzial des Transistors K1 nimmt ab und das von K2 nimmt zu. 
Zwischen Eingangs- und Ausgangssignal besteht wie bei jeder Emitterschaltung eine 180°-Phasenumkehr oder Invertierung.

Für das Ausgangssignal arbeitet der Transistor K1 in Emitterschaltung mit dem Kollektorwiderstand als Arbeitswiderstand.
Der Transistor K2 wird vom Emittersignal des K1 angesteuert. Für ihn wäre K1 eher eine Kollektorschaltung.
Da die Basis des rechten Zweigs auf Signalmasse liegt und die Ansteuerung am Emitter erfolgt, arbeitet K2 aber in Basisschaltung ohne Phasendrehung.

Für den angesteuerten Transistor K1 ist die niederohmige Eingangsimpedanz der Basisschaltung K2 der eigentlich wirksame Emitterwiderstand.
Da 
Die Signalverstärkung der Emitterschaltung wird folglich nicht durch die Stromgegenkopplung des hochohmigen RE Emitterwiderstands gemindert. 

Dimensionierung/ Layout:

Falls vorhanden sollte der Emitterwiderstand hochohmig sein, um der Schaltung einen Konstantstrom einzuprägen.

Haben im Schaltungslayout beide Transistoren mit gleichen Eigenschaften einen engen Wärmekontakt, dann wirken sich Temperaturschwankungen auf das Ausgangssignal kaum aus.
Die temperaturbedingten Kollektorstromänderungen werden von der Stromgegenkopplung eines ausreichend groß dimensionierten Emitterwiderstands minimiert. 

Prinzipiell sollten beide Kollektorwiderstände gleich dimensioniert und kleiner als der Emitterwiderstand sein.


