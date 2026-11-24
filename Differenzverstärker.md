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

Ruhezustand:

Im Ruhezustand befinden sich die beiden Eingänge auf Massepotential. Falls der Differenzverstärker mit symetrischer Versorgungsspannung betrieben wird, 
hat der Emitter ein kleineres Potential als die Basis. Dadurch stellt sich eine Basis-Emitter-Spannung ein, diese ist Abhängig von dem jeweils eingestellten Kollektorstrom.
Zur Dimensionierung des Arbeitspunktes sind hauptsächlich der gewählte Ic der beiden Transistoren und deren Uc entscheidend.
Ic sollte niedrig gewählt werden, damit der Einfluss der thermischen Effekte reduziert wird. Zudem ermöglichen niedrige Ströme bessere Energieeffizienz.
Uc entscheided hingegen über den Spannungshub der Verstärker Stufe er wird normalerweise in der mitte zwischen der Positiven Versorgunspannung und Ube der Transistoren gewählt.
Es ist jedoch zu beachten damit das Verstärkte Signal nicht kleiner als die Basis-Emitter-Spannung um Sättigung zu vermeiden.
Anschließend schwingen die Verstärkten Signale am Kollektor um den eingestellten Uc herum.

Funktion Differenzansteuerung:

Es gibt zwei Eingänge Q1 als nichtinvertierender und Q2 als invertierender Eingang, die Schaltung kann in AC wie auch im DC Betrieb verwendet werden.

Differenzansteuerung:

In einem idealen Differenzverstärker fließt während des gesamten Betriebs derselbe Emitterstrom Ic1 + Ic2 = Ie.

Der Arbeitspunkt der Emitterspannung wurde auf Ue = - 0,63 V eingestellt. Dadurch erhalten wir an beiden Transistoren im Ruhezustand eine Ube von 0,63 V und im idealfall fließen
an beiden Transistoren dieselben Kollektorströme. 
Angenommen wir legen nun den nichtinvertierenden Eingang ein Signal von 20 mV an und an Q2 ein Signal von 50 mV.
Das Signal Q2 erhöht nun diesen Emitterstrom, das Signal Q1 ist jedoch 30 mV kleiner.
Daher sinkt Ube von Q1 während Ube von Q2 steigt beide Signale sind quasi invertiert.
Wenn das Signal von Q2 jedoch abfällt auf ein negatives Potential dann ist das Signal von Q1 größer als das von Q2.
Dadurch ist Ube von Q1 größer und Ic steigt.

Da während des gesamten idealen Betriebs Ie gleich bleiben muss teilt sich der Strom immer zwischen den Transistoren auf.
Wenn Q1 leitfähiger ist wie Q2 fließt ein größerer Strom über Q1 und über Q2 wird er kleiner.
Wenn Q2 leitfähiger ist wie Q1 fließt ein größerer Strom über Q2 und über Q1 wird er kleiner.

Der Strom der fließt wenn Q1 leitfähiger ist, ist aber genauso groß wie der Strom wenn Q2 leitfähiger ist.
Die beiden Arbeitswiderstände Rc sind auch gleich groß, daher sind die Output Signale bei unsymetrischer Auskopplung identisch jedoch invertiert.

Differenz zwischen den beiden Signalen wenn Q1 größer ist oder Q2 bleibt jedoch immer bei 30 mV.
Dadurch stehen die Strom unterschiede trotzdem in einem Verhältniss zu der differenz und OUT1 = OUT2 = UIn.diff * ß


Dimensionierung/ Layout:

Falls vorhanden sollte der Emitterwiderstand hochohmig sein, um der Schaltung einen Konstantstrom einzuprägen.

Haben im Schaltungslayout beide Transistoren mit gleichen Eigenschaften einen engen Wärmekontakt, dann wirken sich Temperaturschwankungen auf das Ausgangssignal kaum aus.
Die temperaturbedingten Kollektorstromänderungen werden von der Stromgegenkopplung eines ausreichend groß dimensionierten Emitterwiderstands minimiert. 

Prinzipiell sollten beide Kollektorwiderstände gleich dimensioniert und kleiner als der Emitterwiderstand sein.

Berechnung:

Signal 1: Uamp. = 30mV, 1kHz
Signal 2: Uamp. = 50mV, 1kHz

Ic: 2mV

Vcc: +/- 15V

Eingangs-Differenzspannung: 50 mV - 30 mV = 20 mV

Transistors: BC547B

ß = 330

Uce(sat): 0,25 V

Ube: 0,67 V

Spannungshub: -0,5 V - 15 V

Ruhezustand:

Uce: -0,5 V - 15 V = 15,5 V; 15,5 V / 2 = 7,75 V; 7,75 - 0,5 V; Uce = 7,25 V

Rc = 15 V - 7,25 V/ 1mA; Rc = 7,75 kOhm

Re = -15V - 0,67V/ 2mA; Re = 7,15 kOhm

gm = 1 mA/ 25,9 mV; gm = 38,61 mS

Av = 38,61 mS * 7,75 kOhm/2; Av = 150

Up1: 150 * 30 mV = 4,5 V; 4,5 V + 7,25 V = 11,75 V 
Up2: 150 * 50 mV = 7,5 V; 7,5 V + 7,25 V = 14,75V

Updiff: 7,5 V -4,5 V = 3 V

