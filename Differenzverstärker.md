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

## Gleichtaktverstärkung und Gleichtaktunterdrückung

### Gleichtaktbetrieb

Beim Gleichtaktbetrieb liegt an beiden Eingängen dasselbe Signal an. Die Differenz zwischen den Eingängen bleibt dabei null:

$$
u_d=u_{B1}-u_{B2}=0
$$

Ein idealer Differenzverstärker erzeugt dadurch keine Differenz-Ausgangsspannung. In einer realen Schaltung kann sich die Spannung an einem einzelnen Kollektorausgang trotzdem verändern.

### Gleichtaktverstärkung

Die Gleichtaktverstärkung $A_{cm}$ beschreibt, wie stark sich der Ausgang ändert, wenn sich beide Eingangsspannungen gemeinsam ändern:

$$
A_{cm}=\frac{\Delta u_{a,cm}}{\Delta u_{cm}}
$$

Eine kleine Gleichtaktverstärkung bedeutet, dass ein gemeinsames Signal an beiden Eingängen nur eine kleine Ausgangsänderung verursacht.

Zum Vergleich beschreibt die Differenzverstärkung $A_d$, wie stark sich der Ausgang bei einer Änderung der Differenz zwischen den Eingängen ändert:

$$
A_d=\frac{\Delta u_{a,d}}{\Delta u_d}
$$

### Gleichtaktunterdrückung (CMRR)

Die Gleichtaktunterdrückung, englisch *Common-Mode Rejection Ratio* (CMRR), vergleicht die Differenzverstärkung mit der Gleichtaktverstärkung:

$$
\mathrm{CMRR}=\left|\frac{A_d}{A_{cm}}\right|
$$

Sie sagt aus, **wie viel stärker der Verstärker auf einen Unterschied zwischen den Eingängen reagiert als auf eine gemeinsame Änderung beider Eingänge**.

Man kann die CMRR auch anschaulich bestimmen, indem man zwei Fälle vergleicht:

1. Man legt eine Differenzspannung an und misst die Ausgangsspannung.
2. Dann legt man an beide Eingänge dieselbe Gleichtaktspannung an und sucht den Wert, der ungefähr dieselbe Ausgangsspannung erzeugt.

Wenn dabei dieselbe Ausgangsspannung entsteht, gilt näherungsweise:

$$
\mathrm{CMRR}\approx\frac{U_{cm}}{U_d}
$$

Erzeugen beispielsweise $10\,\text{mV}$ Differenzspannung und $2{,}7\,\text{V}$ Gleichtaktspannung ungefähr dieselbe Ausgangsspannung, dann gilt:

$$
\mathrm{CMRR}\approx\frac{2{,}7\,\text{V}}{10\,\text{mV}}=270
$$

Der Verstärker reagiert in diesem Beispiel etwa 270-mal stärker auf das Differenzsignal als auf das Gleichtaktsignal.

Die CMRR wird oft in Dezibel angegeben:

$$
\mathrm{CMRR}_{\mathrm{dB}}=20\log_{10}(\mathrm{CMRR})
$$

Für eine CMRR von 270 ergibt sich ungefähr $49\,\text{dB}$. Ein größerer dB-Wert bedeutet eine bessere Unterdrückung von Gleichtaktsignalen.

### Warum verbessert eine Schwanzstromquelle die CMRR?

Ein gemeinsamer Emitterwiderstand lässt den Gesamtstrom durch die beiden Transistoren mit der Spannung am Emitterknoten etwas variieren. Dadurch kann ein Gleichtaktsignal die Ströme und Kollektorspannungen verändern.

Ein Stromspiegel wird häufig als Schwanzstromquelle anstelle dieses Widerstands verwendet. Er hält den Gesamtstrom möglichst konstant. Bei einem Gleichtaktsignal bewegen sich beide Basisspannungen gemeinsam; die Schwanzstromquelle verhindert, dass sich dadurch der Gesamtstrom stark ändert. Die Gleichtaktverstärkung wird kleiner und die CMRR steigt.

Für kleine Signale kann der Ausgangswiderstand der Schwanzstromquelle als großer dynamischer Widerstand $R_T$ betrachtet werden. Näherungsweise gilt für einen einzelnen Kollektorausgang:

$$
A_{cm}\approx-\frac{R_C}{2R_T}
$$

Je größer $R_T$, desto kleiner wird $A_{cm}$. Ein realer Stromspiegel hat jedoch einen endlichen Ausgangswiderstand, daher ist die Gleichtaktverstärkung nicht exakt null.

### Dynamischer Basis-Emitter-Widerstand $r_{BE}$

Der dynamische Basis-Emitter-Widerstand beschreibt, wie stark sich der Basisstrom bei einer kleinen Änderung der Basis-Emitter-Spannung ändert. Am Arbeitspunkt gilt:

$$
r_{BE}=\frac{\Delta U_{BE}}{\Delta I_B}
$$

Für einen Bipolartransistor im normalen Verstärkerbetrieb kann man ihn näherungsweise berechnen mit:

$$
r_{BE}\approx\frac{\beta U_T}{I_C}
$$

Dabei ist $I_C$ der Kollektor-Ruhestrom, $\beta$ die Stromverstärkung am Arbeitspunkt und $U_T$ die Temperaturspannung. Bei Raumtemperatur beträgt $U_T$ ungefähr $25{,}9\,\text{mV}$.

$r_{BE}$ ist ein Kleinsignalwert am Arbeitspunkt. Er ist nicht einfach der Quotient aus der absoluten Basis-Emitter-Spannung und dem Basisstrom.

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

Up1: 150 * 20 mV = 3 V; 3 V + 7,25 V = 10,25 V 

Gleichtaktverstärkung:
VuG = -(7,75 kOhm/2 * 7.15kOhm); VuG = -0,541

G = 330 * (7,15 kOhm/ 


Updiff: 7,5 V -4,5 V = 3 V

