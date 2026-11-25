## Der Arbeitspunkt

Was ist ein Arbeitspunkt ?

Beim Einsatz im Wechselspannungsverstärker muss berücksichtigt werden, dass die
Eingangs- und Ausgangsströme des Transistors immer nur in einer Richtung fließen können
(z.B. iB = 0 bzw. iC = 0 beim npn-Transistor). Ein Strom in die entgegengesetzte Richtung
ist nicht möglich. Aus diesem Grunde kann ein Wechselstrombetrieb ausgehend vom
Ruhestrom IB = 0 bzw. IC = 0 nicht stattfinden. Ähnliches gilt für die Basis-Emitter- und
die Kollektor-Emitter-Spannung. Auch hier ist ein Verstärkerbetrieb mit negativen Werten
(npn-Transistor) ausgeschlossen.
Für einen Einsatz als Wechselspannungsverstärker muss der Transistor daher mit einem
hinreichend großen Vorstrom (Ruhestrom / Gleichstrom) und mit einer ausreichend großen
Kollektor-Emitter-Spannung betrieben werden, so dass eine Wechselaussteuerung ohne
Begrenzung durch die Werte iB = 0, iC = 0, uBE = 0 und uCE = 0 möglich wird.
Die gleichstrommäßig eingestellten Werte der Ströme IC , IB , IE und der Spannungen UCE ,
UBE und UCB stellen den Arbeitspunkt des Transistors dar.

### Anforderungen an die Stabilität des Arbeitspunktes

- Der Arbeitspunkt soll bei variablen Umgebungsbedingungen unverändert bleiben.
- Der Arbeitspunkt soll sich nicht zeitabhängig ändern.
- Der Arbeitspunkt soll bei gleichen Schaltungen (Serienfertigung) jeweils gleich sein.
- Der Arbeitspunkt soll beim Austausch von Bauteilen (Reparatur) gleich bleiben.

### Einprägung Ube:

Um einen konstanten Ic und damit auch Uce einzustellen, muss hauptsächlich Ube eingeprägt werden. Ib stellt sich dann durch die Verstärkung des Transistors und dem dementsprechenden Ic ein.
Das Ziel des Spannungsteiler ist es Ube so unabhängig wie möglich von Ib zu machen.
Denn Ib ist stark abhängig von der Verstärkung des jeweiligen Transistors daher macht es keinen Sinn Ib einzuprägen.

<img width="250" height="179" alt="Shit" src="https://github.com/user-attachments/assets/adb6dd37-1288-4c76-9dc4-dbe20e03d751" />

Der belastete Spannungsteiler aus R1 und R2 stellt somit Ube ein. Aufgrund der Belastung des Spannungsteilers durch Ib ist die eingestellte Spannung Ube immernoch leicht abhängig von der
Verstärkung des Transistors. 

Umso niederohmiger der Spannungsteile aus R1 und R2 (bei gleichem Teilungsverhältnis) umso unempfindlicher reagiert die eingestellte Basis-Emitter-Spannung auf änderungen von Ib.
Jedoch führt das auch dazu damit der Transistor im Leerlauf mehr Zweigstrom I2 verbraucht.

Um Ic mittels Ube einzustellen wird jedoch die Spannungssteuerkennlinie Ic= f(Ube) benötigt.

Mathematisch ist das Verhältnis nur für Kleinsignale rund um den Arbeitspunkt darzustellen mittels Kleinsignalwiderstand.

Bei Einprägung der Basis-Emitter-Spannung ist die Stabilität des Arbeitspunktes trotzdem gering.

Wenn sich die Temperatur oder der verwendete Transistor ändert, kann sich die Kennlinie verschieben. Bei derselben eingeprägten Ube kann dann ein deutlich anderer Ic fließen. Umgekehrt braucht ein anderer Transistor oder ein wärmerer Transistor für denselben Ic eine andere Basis-Emitter-Spannung.

### Störfaktoren 

#### Kollektor-Basis-Sperrstrom (Icb)

Auch wenn der Basis-Kollektor-Übergang gesperrt ist, fließt durch ihn ein sehr kleiner Leckstrom vom Kollektor zur Basis. Die Skizze zeigt, dass dieser Strom zur Basis gelangt und sich dort zum äußeren Basisstrom addiert.
Deshalb kann der Leckstrom im Transistor zusätzlich verstärkt werden und hat Einfluss auf die Größe des Kollektorstromes.

Ic = B * Ib + (B + 1) * Icb

<img width="355" height="310" alt="Shit" src="https://github.com/user-attachments/assets/9194d4b5-3031-4add-bcc1-05038ad3bc13" />

Der Kollektor-Basis-Reststrom steigt exponentiell mit der Temperatur, daher erhöht sich der Kollektorstrom mit steigender Temperatur. Näherungsweise kann
von einer Verdoppelung pro 10K ausgegangen werden.

$$
I_{CBO\,\vartheta_2} = I_{CBO\,\vartheta_1}\cdot 2^{\frac{\Delta\vartheta}{10\,\mathrm{K}}}
$$

#### Temperaturabhängigkeit der Basis-Emitter-Spannung

Die Basis-Emitter-Spannung sinkt bei steigender Temperatur.

#### Streuung und Änderung der Stromverstärkung B 

Herstellungstoleranzen fhren zur Streuung des B-Faktors bei der Serienfertigung von Transistoren. Daher ist zu empfehlen den mittelwert von Bmax und Bmin zu verwenden.

Temperaturänderungen und Alterung führen zu Änderungen der Stromverstärkung eines Transistors. Die Temperaturabhängikeit der Stromverstärkung beträgt ca. 1%/K.

### Gegenkopplungsmaßnahmen zur Arbeitspunkt-Stabilisierung bzw. stabilisierung Ic

Ziel der Stabilisierungsmaßnahmen ist das Konstanthalten der Ausgangsgrößen IC/AP und
UCE/AP trotz Schwankungen der verschiedenen Einflussgrößen.

Ein stabiler Arbeitspunkt ist wichtig, damit der Transistor im vorgesehenen aktiven Bereich bleibt und das Signal möglichst unverzerrt verstärken kann.
Verschiebt sich UCE zu weit, kann der Transistor in Richtung Sättigung geraten; verschiebt sich der Arbeitspunkt in die andere Richtung,
bleibt weniger Spielraum für die Ausgangsspannung.

Da IC und UCE in einer gegebenen Schaltungen meist eindeutig voneinander abhängen,
genügt es in der Regel, Maßnahmen zur Stabilisierung einer der beiden Größen vorzusehen.

Im folgenden werden Stabilisierungsmaßnahmen für den Kollektorstrom IC betrachtet.

#### Einprägung des Basispotentials mit Strom-Gegenkopplung (Emitterstromeinprägung)

<img width="188" height="225" alt="Shit" src="https://github.com/user-attachments/assets/aafa90cd-d6a4-4ef1-b27a-58984b5cd3b9" />

Ohne Re würde eine kleine änderung an Ube eine große änderung an Ic bedeuten. Re ist eine Gegenkopplung, er beeinflusst den eingestellten Ic nur gering,
sobald jedoch Ic steigt (Ube Schwankungen/ Temperatur) meldet das Re zurück indem Ue steigt dadurch wird Ube kleiner und Ic wird wieder reguliert.

Dimensionierung der Widerstände:

$$
\begin{aligned}
R_E &= \frac{U_{RE}}{-I_E} \approx \frac{U_{RE}}{I_C}
&\qquad
R_C &= \frac{U_S-U_{CE}-U_{RE}}{I_C}
&\qquad
R_1 &= \frac{U_S-U_{BE}-U_{RE}}{I_{R_2}+I_B}
&\qquad
R_2 &= \frac{U_{BE}+U_{RE}}{I_{R_2}}
\end{aligned}
$$

Empfehlung: Wähle URE = 2V und IR2 = (3 . . . 10)*IB

#### Dimensionierungsvorschriften

Der Kollektorstrom IC ist abhängig von verschiedenen Bauelement-Kennwerten und Schaltungsparametern

Kollektorstrom-Änderungen IC können durch Änderungen dieser Kennwerte und
Parameter verursacht werden:
 *UBE                   , *ICB0                     , *B               , *US                 , *Rx
(*Basis-Emitter-Spannung, *Kollektor-Basis-Reststrom, *Stromverstärkung, *Versorgungsspannung, *Widerstandstoleranzen)

Der Einfluss der einzelnen Parameter lässt sich berechnen, daraus lassen sich ebenfalls Dimensionierungsvorschriften herleiten.

Berechnung Re:

$$
-D_{U_{BE}}\cdot\frac{\Delta\vartheta}{\Delta I_C}
$$

Parameter:
$-D_{U_{BE}}$ : Die Basis-Emitter-Spannung sinkt näherungsweise um ...mV, wenn die Temperatur um 1 K steigt. Das Minuszeichen in der genaueren Formel berücksichtigt diesen Rückgang;
für die erforderliche Widerstandsgröße wird der positive Betrag verwendet. Der standart wert beträgt 2 mv pro 1 K.
$\Delta\vartheta$ : Temperaturänderung. Zum Beispiel sind 25 Grad bis 65 Grad eine Änderung von 40 K. Bei Temperaturunterschieden ist der Zahlenwert in Kelvin und Grad Celsius gleich.
$\Delta I_C$: max. Änderung des Kollektorstroms.

Beispielrechnung (max. $\Delta I_C$: 5%):

$$
-\left(-2\cdot10^{-3}\,\frac{\mathrm{V}}{\mathrm{K}}\right)
\cdot\frac{40\,\mathrm{K}}{0{,}05\cdot0{,}6\cdot10^{-3}\,\mathrm{A}}
= 2667\,\Omega
$$

<img width="597" height="136" alt="Shit" src="https://github.com/user-attachments/assets/fe96e65f-16b9-43f3-8060-ddbd0312f9ec" />

Berechnung R2:

$$
U_{B0} = U_{RE} + U_{BE} \approx I_C \cdot R_E + U_{BE}
$$

$$
R_2 \leq \frac{B^2}{B_{\max}-B_{\min}}\cdot R_E\cdot\frac{U_S}{U_S-U_{B0}}\cdot\frac{\Delta I_C}{I_C}
$$

### Ermittlung Arbeitspunkt

Da der Transitor ein nichtlineares Bauelement ist, wird eine genaue Analyse des
Arbeitspunktes grafisch durchgeführt.

<img width="457" height="280" alt="Shit" src="https://github.com/user-attachments/assets/45609f32-ef32-440a-a6ed-fa71624b58e6" />

Für die Analyse des Arbeitspunktes wird die Schaltung für ug(t) = 0 betrachtet.
Zur Ermittlung des Arbeitspunktes des Transistors zeichnet man die Generatorkennlinie des
Eingangskreises (Arbeitsgerade für US1 und R1) in das Eingangskennlinienfeld, die
Generatorkennlinie des Ausgangskreises (Arbeitsgerade für US2 und R2) in das
Ausgangskennlinienfeld des Transistors ein.
Der Schnittpunkt von Generatorkennlinie und Transistorkennlinie im Eingangskennlinienfeld
ergibt den Arbeitspunkt im Eingangskreis (IB und UBE).
Mit Hilfe der Arbeits-Übertragungskennlinie (siehe Anhang A, Abschnitt A.5.3.2) kann
dieser Arbeitspunkt auf die Generatorkennlinie im Ausgangskennlinienfeld übertragen und
damit der Arbeitspunkt im Ausgangskreis ermittelt werden (IC und UCE).

<img width="691" height="538" alt="Shit" src="https://github.com/user-attachments/assets/3839e9e0-cb57-461c-b3b4-4772560211d1" />
