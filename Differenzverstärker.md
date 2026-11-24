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

## Differenzverstärker

### Ruhezustand und Arbeitspunkt

Ohne Eingangssignal liegen beide Basen in dieser Schaltung auf Massepotenzial. Bei den NPN-Transistoren liegt der gemeinsame Emitterknoten darunter. Dadurch sind die Basis-Emitter-Strecken in Durchlassrichtung gepolt.

Die genaue Basis-Emitter-Spannung $U_{BE}$ hängt vom Transistor, seinem Strom und der Temperatur ab. Für die Dimensionierung legt man deshalb zuerst den gewünschten Kollektor-Ruhestrom $I_{C,Q}$ und den Kollektor-Ruhewert $U_{C,Q}$ fest.

Der Kollektorwiderstand wandelt eine Änderung des Kollektorstroms in eine Änderung der Kollektorspannung um:

$$
U_{C,Q}=V_{CC}-I_{C,Q}R_C
$$

Der Kollektor-Ruhewert wird so gewählt, dass genug Spannungshub nach oben und unten möglich ist. Die untere Grenze wird erreicht, wenn der Transistor in Sättigung gerät; die obere Grenze liegt nahe der positiven Versorgungsspannung.

Der gemeinsame Emitterwiderstand $R_E$ legt zusammen mit der Emitterspannung den Gesamtstrom beider Zweige fest. Eine Schwanzstromquelle hält diesen Gesamtstrom besser konstant.

### Gleichtakt- und Differenzanteil der Eingangssignale

Die Differenzeingangsspannung beschreibt den Unterschied zwischen den beiden Basisspannungen:

$$
u_d=u_{B1}-u_{B2}
$$

Die Gleichtaktspannung ist der Mittelwert der Eingangssignale:

$$
u_{cm}=\frac{u_{B1}+u_{B2}}{2}
$$

Jedes Eingangssignal lässt sich aus diesen beiden Anteilen zusammensetzen:

$$
u_{B1}=u_{cm}+\frac{u_d}{2}
$$

$$
u_{B2}=u_{cm}-\frac{u_d}{2}
$$

Das bedeutet: Bei symmetrischer Differenzansteuerung erhält die eine Basis den halben Differenzanteil nach oben und die andere den halben Differenzanteil nach unten. Die gesamte Spannung zwischen den Basen ist trotzdem $u_d$.

Beispiel: Liegen die Basen momentan bei $20\,\text{mV}$ und $50\,\text{mV}$, beträgt die Gleichtaktspannung $35\,\text{mV}$ und die Differenzspannung $-30\,\text{mV}$. Die Basisspannungen setzen sich damit aus dem gemeinsamen Anteil von $35\,\text{mV}$ und den entgegengesetzten Differenzanteilen von jeweils $15\,\text{mV}$ zusammen.

### Bewegung des gemeinsamen Emitterknotens

Da beide Emitter verbunden sind, haben sie immer dieselbe Spannung. Bei einem Gleichtaktsignal bewegen sich beide Basen gemeinsam; der Emitterknoten folgt dieser gemeinsamen Bewegung im idealisierten Kleinsignalbetrieb ungefähr.

Dadurch bleibt der gemeinsame Anteil an den Basis-Emitter-Spannungen klein. Für die Stromaufteilung ist vor allem der Differenzanteil wichtig: Bei symmetrischer Ansteuerung wird die Basis-Emitter-Spannung des einen Transistors ungefähr um die Hälfte der Differenz größer, während sie beim anderen ungefähr um die Hälfte kleiner wird.

Der Emitterknoten liegt dabei nicht zwangsläufig exakt auf dem Mittelwert der Basisspannungen. Sein tatsächlicher Wert ergibt sich aus den beiden Transistorströmen und dem Strom durch den gemeinsamen Emitterzweig. Bei einem einfachen Emitterwiderstand kann er deshalb etwas vom idealen Mittelwert abweichen.

### Stromaufteilung und Kollektorsignale

Liegt die Basis von Q1 höher als die Basis von Q2, wird Q1 leitfähiger und übernimmt mehr Strom. Der Strom durch Q2 wird kleiner. Bei einer Schwanzstromquelle bleibt der Gesamtstrom dabei ungefähr konstant und wird zwischen den Zweigen umverteilt.

Mehr Kollektorstrom bedeutet einen größeren Spannungsabfall am Kollektorwiderstand. Deshalb sinkt die Kollektorspannung des stärker leitenden Transistors. Die Kollektorspannung des anderen Transistors steigt. Bei gleichen Transistoren und Widerständen sind die beiden Kollektorsignale ungefähr gleich groß und gegenphasig.

### Verstärkung und der Faktor zwei

Die Verstärkung eines einzelnen Kollektorausgangs wird üblicherweise auf die **gesamte Differenzeingangsspannung** bezogen. Für kleine Signale gilt näherungsweise:

$$
A_{v,\text{einzeln}}\approx\frac{g_mR_C}{2}
$$

Der Faktor $1/2$ berücksichtigt, dass bei symmetrischer Ansteuerung jede Basis nur die Hälfte der gesamten Differenzspannung als entgegengesetzten Spannungsausschlag erhält.

Bezieht man dieselbe Ausgangsänderung stattdessen auf den halben Spannungsausschlag an nur einer Basis, erscheint die Verstärkung doppelt so groß. Die Schaltung hat dadurch aber keine zusätzliche Verstärkung bekommen; es wurde nur eine andere Eingangsspannung als Bezugsgröße verwendet.

Misst man die Spannung zwischen beiden Kollektoren, addieren sich die gegenphasigen Ausgangssignale. Die differentielle Ausgangsverstärkung ist deshalb ungefähr doppelt so groß wie die Verstärkung eines einzelnen Kollektorausgangs.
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

## Berechnung des Differenzverstärkers

### Vorgaben

- Versorgungsspannung: $V_{CC}=\pm15\,\text{V}$
- Transistoren: BC547B; Datasheet: https://www.alldatasheet.com/view.jsp?Searchword=BC547B&sField=4&gad_source=1&gad_campaignid=169919099&gclid=EAIaIQobChMIz4qikaWgmAMVvZ1oCR2RhDrqEAAYASAAEgJsS_D_BwE
- Stromverstärkung im Simulationsmodell: $\beta=330$
- Kollektor-Ruhestrom je Zweig: $I_{C,Q}=1\,\text{mA}$
- Gesamtstrom durch den gemeinsamen Emitterzweig: $I_T\approx2\,\text{mA}$
- Sättigungsspannung: $U_{CE,\text{sat}}\approx0{,}25\,\text{V}$
- Basis-Emitter-Spannung im Arbeitspunkt: $U_{BE,Q}\approx0{,}67\,\text{V}$
  
  <img width="573" height="455" alt="Shit" src="https://github.com/user-attachments/assets/9d15c912-9a30-4743-bed2-edabe20c96d4" />

### Eingangssignale

Die gleichphasigen Eingangssignale haben die Amplituden $30\,\text{mV}$ und $50\,\text{mV}$. Ihre Differenz hat daher eine Amplitude von $20\,\text{mV}$:

$$
u_d=u_{B1}-u_{B2}
$$

$$
\hat u_d=50\,\text{mV}-30\,\text{mV}=20\,\text{mV}
$$

Das Vorzeichen hängt davon ab, welcher Eingang als $u_{B1}$ beziehungsweise $u_{B2}$ bezeichnet wird. Die Gleichtaktspannung ist der Mittelwert beider Eingangssignale und hat eine Amplitude von $40\,\text{mV}$.

### Kollektor-Ruhewert

Der gemeinsame Emitterknoten liegt im Arbeitspunkt ungefähr bei:

$$
U_{E,Q}\approx -U_{BE,Q}=-0{,}67\,\text{V}
$$

Die untere Kollektorgrenze liegt näherungsweise bei:

$$
U_{C,\min}\approx U_{E,Q}+U_{CE,\text{sat}}
$$

$$
U_{C,\min}\approx -0{,}67\,\text{V}+0{,}25\,\text{V}
\approx -0{,}42\,\text{V}\approx -0{,}5\,\text{V}
$$

Die obere Grenze liegt nahe der positiven Versorgungsspannung. Für einen ungefähr symmetrischen Ausgangshub wird der Kollektor-Ruhewert in die Mitte zwischen diesen Grenzen gelegt:

$$
U_{C,Q}\approx\frac{U_{C,\min}+U_{C,\max}}{2}
$$

$$
U_{C,Q}\approx\frac{-0{,}5\,\text{V}+15\,\text{V}}{2}
=7{,}25\,\text{V}
$$

$U_{C,Q}$ ist die Kollektorspannung gegen Masse. Die Kollektor-Emitter-Ruhe-Spannung beträgt:

$$
U_{CE,Q}=U_{C,Q}-U_{E,Q}
$$

### Kollektorwiderstand $R_C$

Der Kollektorwiderstand wird aus der Versorgung, dem Kollektor-Ruhewert und dem Kollektor-Ruhestrom berechnet:

$$
R_C=\frac{V_{CC}-U_{C,Q}}{I_{C,Q}}
$$

$$
R_C=\frac{15\,\text{V}-7{,}25\,\text{V}}{1\,\text{mA}}
=7{,}75\,\text{k}\Omega
$$

### Gemeinsamer Emitterwiderstand $R_E$

Der Spannungsabfall über $R_E$ reicht vom Emitterknoten bis zur negativen Versorgung:

$$
R_E=\frac{U_{E,Q}-(-15\,\text{V})}{I_T}
$$

$$
R_E=\frac{-0{,}67\,\text{V}+15\,\text{V}}{2\,\text{mA}}
\approx7{,}15\,\text{k}\Omega
$$

### Kleinsignalverstärkung

Die Temperaturspannung beträgt bei Raumtemperatur ungefähr $U_T=25{,}9\,\text{mV}$. Die Transkonduktanz am Arbeitspunkt ist:

$$
g_m=\frac{I_{C,Q}}{U_T}
$$

$$
g_m=\frac{1\,\text{mA}}{25{,}9\,\text{mV}}
\approx38{,}6\,\text{mS}
$$

Für einen einzelnen Kollektorausgang und die Differenzeingangsspannung gilt näherungsweise:

$$
A_v\approx\frac{g_mR_C}{2}
$$

$$
A_v\approx\frac{38{,}6\,\text{mS}\cdot7{,}75\,\text{k}\Omega}{2}
\approx150
$$

Bei einer Differenzeingangsamplitude von $20\,\text{mV}$ ergibt die Kleinsignalrechnung eine Ausgangsamplitude von ungefähr:

$$
\hat u_a\approx A_v\hat u_d
$$

$$
\hat u_a\approx150\cdot20\,\text{mV}=3\,\text{V}
$$

Die Kollektorspannung schwingt damit näherungsweise um ihren Ruhewert von $7{,}25\,\text{V}$. Je nach Eingangspolarität steigt die Spannung an einem Kollektor, während sie am anderen sinkt.

Diese Verstärkungsrechnung ist eine Kleinsignal-Näherung. Bei einer Differenzeingangsamplitude von $20\,\text{mV}$ kann die reale Verstärkung wegen der nichtlinearen Transistorkennlinie bereits davon abweichen.

### Gleichtaktverstärkung

Für den gemeinsamen Emitterwiderstand gilt näherungsweise:

$$
A_{cm}\approx-\frac{R_C}{2R_E}
$$

$$
A_{cm}\approx-\frac{7{,}75\,\text{k}\Omega}{2\cdot7{,}15\,\text{k}\Omega}
\approx-0{,}54
$$

Das Minuszeichen bedeutet, dass die Kollektorspannung bei einer gemeinsamen Erhöhung beider Eingangsspannungen sinkt.

### Dynamischer Basis-Emitter-Widerstand $r_{BE}$

Der dynamische Basis-Emitter-Widerstand am Arbeitspunkt kann näherungsweise berechnet werden mit:

$$
r_{BE}\approx\frac{\beta U_T}{I_{C,Q}}
$$

$$
r_{BE}\approx\frac{330\cdot25{,}9\,\text{mV}}{1\,\text{mA}}
\approx8{,}55\,\text{k}\Omega
$$

### Gleichtaktunterdrückung

Die Gleichtaktunterdrückung ist das Verhältnis aus Differenzverstärkung und Gleichtaktverstärkung. Für diese Näherung gilt:

$$
G\approx\frac{\beta R_E}{r_{BE}}
$$

$$
G\approx\frac{330\cdot7{,}15\,\text{k}\Omega}{8{,}55\,\text{k}\Omega}
\approx276
$$

In Dezibel ergibt sich:

$$
G_{\mathrm{dB}}=20\log_{10}(G)
\approx48{,}8\,\text{dB}
$$

Die tatsächlichen Werte hängen vom verwendeten Transistormodell, den Bauteiltoleranzen und der Temperatur ab.


Updiff: 7,5 V -4,5 V = 3 V

