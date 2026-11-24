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

### Ruhezustand und Arbeitspunkt

Ohne Eingangssignal liegen beide Basen in dieser Schaltung auf Massepotenzial. Bei den NPN-Transistoren liegt der gemeinsame Emitterknoten darunter. Dadurch entsteht an beiden Transistoren eine Basis-Emitter-Spannung $U_{BE}$, und beide können leiten.

Die genaue Höhe von $U_{BE}$ hängt vom Transistor, seinem Strom und der Temperatur ab. Für das Einstellen des Arbeitspunktes beginnt man deshalb nicht mit einem exakt festen $U_{BE}$, sondern legt zuerst fest, welcher Kollektorstrom durch jeden Transistor fließen soll.

Im Ruhezustand sollen beide Zweige gleich arbeiten. Dann sind die Kollektorströme ungefähr gleich. Der Strom durch den gemeinsamen Emitterzweig ist ungefähr die Summe beider Zweigströme.

Der Kollektorwiderstand $R_C$ wandelt die Änderung des Kollektorstroms in eine Änderung der Kollektorspannung um: Steigt der Kollektorstrom, fällt an $R_C$ mehr Spannung ab und die Kollektorspannung sinkt.

$$
U_{C,Q}=V_{CC}-I_{C,Q}R_C
$$

Der Kollektor-Ruhewert $U_{C,Q}$ wird so gewählt, dass am Kollektor genug Spielraum für das Ausgangssignal nach oben und unten bleibt. Die untere Grenze wird erreicht, wenn der Transistor in Sättigung gerät. Die obere Grenze liegt nahe der positiven Versorgungsspannung.

Der gemeinsame Emitterwiderstand $R_E$ legt zusammen mit der Emitterspannung den Gesamtstrom beider Transistoren fest. Eine Stromquelle anstelle von $R_E$ hält diesen Gesamtstrom besser konstant.

### Differenzansteuerung

Ein Differenzverstärker reagiert vor allem darauf, wie stark sich die beiden Eingangsspannungen voneinander unterscheiden:

$$
u_d=u_{B1}-u_{B2}
$$

Da die Emitter der Transistoren verbunden sind, beeinflusst eine Änderung an einer Basis auch die Basis-Emitter-Spannung des jeweils anderen Transistors. Für den Vergleich gilt:

$$
U_{BE1}-U_{BE2}=U_{B1}-U_{B2}
$$

Liegt die Basis von Q1 höher als die Basis von Q2, übernimmt Q1 mehr Strom und Q2 weniger. Dadurch sinkt die Kollektorspannung von Q1; die von Q2 steigt. Ist Q2 höher angesteuert, passiert es umgekehrt.

Wenn beide Eingänge genau dieselbe Spannung erhalten, ist ihre Differenz null. Dann teilen sich gleiche Transistoren den Strom gleichmäßig auf. In der Praxis können beide Kollektorspannungen trotzdem gemeinsam etwas wandern, weil ein Widerstand $R_E$ den Gesamtstrom nicht vollkommen konstant hält.

Bei zwei gleichphasigen Eingangssignalen mit unterschiedlichen Amplituden sind beide Eingänge zwar gleichzeitig positiv oder negativ, aber nicht gleich groß. Zum Beispiel haben Signale mit $20\,\text{mV}$ und $50\,\text{mV}$ Amplitude eine Differenz von $30\,\text{mV}$ Amplitude. Diese Differenz steuert die Stromaufteilung.

### Ausgangssignale und Verstärkung

Jeder Kollektor liefert ein Ausgangssignal gegen Masse. Bei gleichen Transistoren und Kollektorwiderständen sind die beiden Signale bei einer reinen Differenzansteuerung ungefähr gleich groß, aber gegenphasig: Wenn die Spannung an OUT1 fällt, steigt sie an OUT2.

Der Kollektorwiderstand beeinflusst die Spannungsverstärkung: Ein größerer $R_C$ erzeugt bei derselben Stromänderung eine größere Änderung der Kollektorspannung. Gleichzeitig verändert $R_C$ aber auch den Kollektor-Ruhewert. Deshalb müssen gewünschte Verstärkung und verfügbarer Ausgangshub gemeinsam berücksichtigt werden.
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

