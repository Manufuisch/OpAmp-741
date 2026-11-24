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

## Ruhezustand und Arbeitspunkt

Bei symmetrischer Versorgung und ohne Eingangssignal liegen beide Basen im Ruhezustand auf Massepotenzial. Bei zwei NPN-Transistoren liegt der gemeinsame Emitterknoten unterhalb der Basen. Dadurch sind die Basis-Emitter-Strecken in Durchlassrichtung gepolt.

Die Basis-Emitter-Spannung $U_{BE,Q}$ hängt vom Arbeitspunkt, vom Transistor und von der Temperatur ab. Für eine erste Abschätzung kann ein ungefährer Wert angenommen werden. Der Arbeitspunkt wird hauptsächlich durch den gewünschten Kollektorstrom $I_{C,Q}$ und die gewünschte Kollektorspannung $U_{C,Q}$ bestimmt.

Für gleiche Transistoren und gleiche Kollektorwiderstände gilt im Ruhezustand näherungsweise:

$$
I_{C1,Q}=I_{C2,Q}=I_{C,Q}
$$

Der Gesamtstrom durch den gemeinsamen Emitterzweig beträgt ungefähr:

$$
I_T=I_{E1,Q}+I_{E2,Q}\approx 2I_{C,Q}
$$

Die Kollektorspannung ergibt sich aus der Versorgungsspannung, dem Kollektorstrom und dem Kollektorwiderstand:

$$
U_{C,Q}=V_{CC}-I_{C,Q}R_C
$$

Daraus folgt für den Kollektorwiderstand:

$$
R_C=\frac{V_{CC}-U_{C,Q}}{I_{C,Q}}
$$

Für einen möglichst großen, annähernd symmetrischen Ausgangshub wird $U_{C,Q}$ ungefähr zwischen der oberen und unteren Grenze des Kollektors gewählt. Die untere Grenze liegt näherungsweise bei:

$$
U_{C,\min}\approx U_{E,Q}+U_{CE,\text{sat}}
$$

Die obere Grenze liegt nahe der positiven Versorgungsspannung:

$$
U_{C,\max}\approx V_{CC}
$$

Damit ergibt sich als grobe Wahl für den Kollektor-Ruhewert:

$$
U_{C,Q}\approx\frac{U_{C,\min}+U_{C,\max}}{2}
$$

Die Emitterspannung im Ruhezustand ist:

$$
U_{E,Q}=U_{B,Q}-U_{BE,Q}
$$

Bei einem gemeinsamen Emitterwiderstand $R_E$ zur negativen Versorgung $-V_{EE}$ gilt:

$$
R_E=\frac{U_{E,Q}-(-V_{EE})}{I_T}
=\frac{U_{E,Q}+V_{EE}}{I_T}
$$

Der Kollektor-Ruhewert $U_{C,Q}$ ist die Spannung des Kollektors gegen Masse. Die Kollektor-Emitter-Spannung lautet:

$$
U_{CE,Q}=U_{C,Q}-U_{E,Q}
$$

### Differenzansteuerung

Die Differenzeingangsspannung ist die Spannungsdifferenz zwischen den beiden Basen:

$$
u_d=u_{B1}-u_{B2}
$$

Die Gleichtakteingangsspannung ist der Mittelwert der beiden Eingangsspannungen:

$$
u_{cm}=\frac{u_{B1}+u_{B2}}{2}
$$

Da beide Emitter verbunden sind, gilt für die Basis-Emitter-Spannungen:

$$
u_{BE1}-u_{BE2}=u_{B1}-u_{B2}=u_d
$$

Liegt die Basis von Q1 höher als die Basis von Q2, ist $u_{BE1}$ größer. Q1 übernimmt mehr Strom, während der Strom durch Q2 sinkt. Dadurch fällt an $R_{C1}$ eine größere Spannung ab und die Kollektorspannung von Q1 sinkt. Am Kollektor von Q2 steigt die Spannung.

Bei umgekehrter Eingangsdifferenz tauschen die Transistoren ihre Rollen. Der Gesamtstrom bleibt bei einer idealen Schwanzstromquelle ungefähr konstant:

$$
I_{E1}+I_{E2}=I_T
$$

Für große Stromverstärkung gilt näherungsweise:

$$
I_{C1}+I_{C2}\approx I_T
$$

Bei einem gemeinsamen Emitterwiderstand statt einer idealen Stromquelle kann sich der Gesamtstrom durch Gleichtaktsignale etwas ändern.

### Ausgangssignale und Spannungsverstärkung

Für kleine Signale, gleiche Transistoren und gleiche Kollektorwiderstände ergeben sich an den einzelnen Kollektoren näherungsweise gleich große, gegenphasige Signaländerungen:

$$
\Delta u_{C1}\approx-\frac{g_mR_C}{2}u_d
$$

$$
\Delta u_{C2}\approx+\frac{g_mR_C}{2}u_d
$$

Die Transkonduktanz $g_m$ hängt vom Kollektor-Ruhestrom ab:

$$
g_m=\frac{I_{C,Q}}{U_T}
$$

Dabei ist $U_T$ die Temperaturspannung; bei Raumtemperatur beträgt sie ungefähr $25{,}9\,\text{mV}$.

Wird die Ausgangsspannung zwischen den beiden Kollektoren gemessen, addieren sich die gegenphasigen Signaländerungen:

$$
\Delta u_{C2}-\Delta u_{C1}\approx g_mR_Cu_d
$$

Die Kollektorsignale schwingen um ihre jeweiligen Ruhewerte. Der mögliche Spannungshub wird durch die Versorgungsspannungen und den notwendigen Abstand zur Sättigung begrenzt.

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

