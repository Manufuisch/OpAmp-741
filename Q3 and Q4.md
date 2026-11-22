Verhalten der Transistoren Q3 und Q4:

Common‑Base‑Stufe/ Literaltransistoren:

<img width="329" height="108" alt="grafik" src="https://github.com/user-attachments/assets/1154a81a-91e3-4d67-a0e3-0e47f0d3a33f" />

Q1 und Q2 bestimmen hauptsächlich, wie sich der Strom bei einem Differenzsignal auf die beiden Zweige verteilt. Q3 und Q4 übertragen diese Zweigströme über ihre Kollektoren zur aktiven Last.
Der Bias legt den Arbeitspunkt fest; den verfügbaren Gesamtstrom bestimmen aber auch die Stromquellen und die übrige Schaltung. Bei gleichen Eingängen sind die Ströme ungefähr gleich. Bei einem Differenzsignal wird einer größer und der andere kleiner.
Die Spannung am Kollektor kann sich durch Q5–Q7 durchaus stark ändern. Q3 und Q4 sorgen dafür, dass diese Änderung weniger auf ihre Emitter und damit zurück auf Q1 und Q2 wirkt. Das ist die Entkopplung

Q3 und Q4 sind quasi Impedanzwandler für Stromsignale ("Strompuffer") sie sind wie zwei Basischaltungen welche sich das selbe Basen Bias teilen

Fragen meinerseits:

warum wird durch die ungewünschte rückgabe der quasi signalumwandlung von Q5 - Q7 nur verringert und nicht komplett eleminiert? 

Bei Gleichspannung hängt der Kollektorstrom leicht von der Kollektorspannung ab. Ändert Q5–Q7 diese Spannung, kann sich dadurch der Strom durch Q3 oder Q4 ein wenig ändern.
Bei hohen Frequenzen koppeln kleine innere Kapazitäten des Transistors Signaländerungen zurück. Auch der Bias-Anschluss ist keine perfekte, völlig starre Spannungsquelle.
Zusätzlich gibt es Kopplungen über gemeinsame Versorgungsleitungen und andere parasitäre Effekte.

Basisschaltung:

Kennwerte:

re = Kleinsignalwiderstand:
### kein fest eingebauter Widerstand

Man nennt ihn dynamischen oder Kleinsignalwiderstand, weil er beschreibt, wie stark sich Spannung und Strom bei kleinen Änderungen um den Arbeitspunkt zueinander verhalten

Der Transistor hat eine gekrümmte, exponentielle Strom-Spannungs-Kennlinie. An einem bestimmten Arbeitspunkt kann man diese Kurve für kleine Änderungen durch eine Gerade annähern. Deren Steigung hat die Einheit Ohm und lässt sich deshalb wie ein Widerstand verwenden

re = Vt/Ie (Ie = unser AP)

Konkret bedeutet re hier: In der Nähe des Arbeitspunkts ändert sich die Spannung am Emitter ungefähr um ... mV je ... mA Stromänderung

Vt:
In der Transistorkennlinie legt Vt fest, wie stark sich der Strom bei einer Änderung von Ube verändert.
Legt die form und steilheit der Transistorkenlinie fest

Widerholung Basischaltung:

<img width="683" height="542" alt="grafik" src="https://github.com/user-attachments/assets/b8be2104-b77c-479e-8789-599d9e270615" />
## PNP-Basisschaltung

### Eigenschaften

Die Basisschaltung hat einen niedrigen Eingangswiderstand und einen hohen Ausgangswiderstand. Sie kann deshalb einen kleinen Eingangsstrom auf eine größere Last übertragen.

Der Kollektorstrom ist ungefähr so groß wie der Emitterstrom, aber ein kleines Stück kleiner:

$$
I_C \approx \alpha I_E
$$

Dabei ist $\alpha$ knapp kleiner als $1$. Fließt zum Beispiel ein Signalstrom von ungefähr $1\,\text{mA}$ durch eine Last von $100\,\Omega$, entsteht daran ungefähr diese Spannung:

$$
U_L=I_LR_L=(1\,\text{mA})(100\,\Omega)=0{,}1\,\text{V}
$$

Das funktioniert nur, solange der Transistor richtig arbeitet und das Signal nicht zu groß wird.

### Ausgangshub und Verzerrungen

Der Ausgangshub beschreibt, wie weit sich die Ausgangsspannung verändern kann, bevor das Signal verzerrt wird.

Damit der PNP-Transistor normal verstärkt, muss seine Spannung ungefähr so verteilt sein:

$$
U_E>U_B>U_C
$$

Wird die Kollektorspannung zu hoch und kommt der Basisspannung zu nahe, kann der Transistor in Sättigung geraten. Wird die Spannung zwischen Emitter und Basis zu klein, sperrt der Transistor. In beiden Fällen wird das Signal verzerrt.

Der Kollektor selbst bleibt im Spannungsbereich der Versorgung. Hinter dem Ausgangskondensator kann das Wechselspannungssignal aber auch unter $0\,\text{V}$ gehen. Entscheidend ist also nicht einfach, ob ein Signal unter null liegt, sondern ob der Transistor noch richtig arbeiten kann.

### Funktion der Bauteile

- **$R_1$ und $R_2$** stellen die Gleichspannung an der Basis ein.
- **Der Basiskondensator $C_B$** sorgt dafür, dass die Basis für das Wechselspannungssignal möglichst fest bleibt. Für Gleichspannung ist der Kondensator kein Masseanschluss.
- **Der Emitterwiderstand $R_E$** stellt den Gleichstrom-Arbeitspunkt ein. Steigt der Strom, steigt auch der Spannungsabfall an $R_E$. Das bremst den Stromanstieg und hilft, den Arbeitspunkt stabil zu halten.
- **Der Kollektorwiderstand $R_C$** bietet dem Kollektorstrom einen Gleichstrompfad und beeinflusst die Kollektor-Ruhespannung. Außerdem wirkt er sich auf das Wechselspannungssignal aus.
- **Der Eingangskondensator $C_{in}$** lässt das Wechselspannungssignal zum Emitter durch und hält Gleichspannung von der Signalquelle fern.
- **Der Ausgangskondensator $C_{out}$** lässt das Wechselspannungssignal zur Last durch und hält den Gleichspannungs-Arbeitspunkt vom Ausgang fern.

### Wie das Eingangssignal wirkt

Das Eingangssignal gelangt über $C_{in}$ zum Emitter. Die Basis bleibt für das Wechselspannungssignal durch $C_B$ annähernd auf einem festen Potenzial.

Beim PNP-Transistor gilt:

$$
U_{EB}=U_E-U_B
$$

Steigt die Emitterspannung, wird $U_{EB}$ größer und der Transistorstrom steigt. Sinkt die Emitterspannung, wird $U_{EB}$ kleiner und der Strom nimmt ab.

Die Stromänderung am Kollektor erzeugt eine Spannungsänderung. Der Ausgangskondensator leitet den Wechselspannungsanteil davon zur Last weiter.

Das Eingangssignal liegt dabei auf dem Gleichstrom-Arbeitspunkt. Es darf nicht so groß werden, dass der Transistor sperrt oder in Sättigung gerät.

### Dimensionierung

Wenn $R_C$ und $R_L$ für das Wechselspannungssignal beide einen Weg nach Masse bieten, teilt sich der Strom auf diese Wege auf. Ist $R_C$ deutlich größer als $R_L$, fließt mehr vom Signalstrom durch die Last:

$$
R_C \gg R_L
$$

Mit einer Spule kann man erreichen, dass der Kollektor für Gleichstrom einen Pfad hat, die Spule aber bei der Signalfrequenz einen hohen Widerstand darstellt. Der Widerstand einer Spule für ein Wechselspannungssignal ist:

$$
X_L=2\pi fL
$$

Je größer $X_L$ gegenüber dem Lastwiderstand ist, desto weniger Signalstrom fließt durch die Spule. Die Spule ersetzt aber nicht automatisch alle Aufgaben von $R_C$. Der Gleichstrom-Arbeitspunkt muss weiterhin passen.

Für eine erste Näherung kann man den Emitterstrom so berechnen:

$$
I_E\approx\frac{U_{CC}-U_B-U_{EB}}{R_E}
$$

Beim PNP-Transistor liegt der Emitter im Arbeitspunkt ungefähr um $U_{EB}$ über der Basis:

$$
U_E\approx U_B+U_{EB}
$$

Für den Spannungsteiler sollte gelten, dass sein Strom deutlich größer als der Basisstrom ist. Dann verändert der Basisstrom die Basisspannung weniger stark:

$$
I_{div}\gg I_B
$$

Auch der Arbeitspunkt muss so gewählt werden, dass das Signal noch in beide Richtungen schwingen kann, ohne dass der Transistor sperrt oder in Sättigung gerät.
## Dimensionierung und Berechnung der PNP-Basisschaltung

### Gegebene Schaltung

- Versorgung: $V_{CC}=5\,\text{V}$
- Basis-Spannungsteiler: $R_1=2{,}5\,\text{k}\Omega$, $R_2=2{,}5\,\text{k}\Omega$
- Emitterwiderstand: $R_E=360\,\Omega$
- Kollektorwiderstand: $R_C=250\,\Omega$
- Eingangswiderstand des Generators: $R_S=1\,\text{k}\Omega$
- Eingangskondensator: $C_{in}=530\,\text{nF}$
- Basiskondensator: $C_B=1{,}6\,\text{mF}$
- Ausgangskondensator: $C_{out}=1\,\text{mF}$
- Lastwiderstand: $R_L=100\,\Omega$
- Spule im Kollektorzweig: $L=1\,\text{H}$
- Signalfrequenz: $f=1{,}5\,\text{kHz}$

Für die Näherungsrechnung werden $\beta=100$ und $V_{EB}=0{,}7\,\text{V}$ angenommen.

---

### 1. Basis-Spannungsteiler dimensionieren

Die Basis soll ungefähr auf der halben Versorgungsspannung liegen:

$$
V_B \approx \frac{V_{CC}}{2}=2{,}5\,\text{V}
$$

Für den Spannungsteiler gilt:

$$
V_B=V_{CC}\frac{R_2}{R_1+R_2}
$$

Für $V_B=2{,}5\,\text{V}$ bei $V_{CC}=5\,\text{V}$ müssen die Widerstände gleich groß sein:

$$
R_1=R_2
$$

Die beiden Widerstände wurden mit $2{,}5\,\text{k}\Omega$ gewählt. Der unbelastete Spannungsteilerstrom ist:

$$
I_{div}=\frac{5\,\text{V}}{2{,}5\,\text{k}\Omega+2{,}5\,\text{k}\Omega}
=1\,\text{mA}
$$

Der Spannungsteiler soll deutlich mehr Strom liefern als der Basisstrom, damit die Basis-Spannung nicht stark durch den Transistor verändert wird.

Der Thevenin-Ersatz des Spannungsteilers lautet:

$$
V_{Th}=2{,}5\,\text{V}
$$

$$
R_{Th}=R_1\parallel R_2
=2{,}5\,\text{k}\Omega\parallel2{,}5\,\text{k}\Omega
=1{,}25\,\text{k}\Omega
$$

---

### 2. Emitterwiderstand aus dem gewünschten Ruhestrom bestimmen

Als Ziel wird ein Emitterstrom von ungefähr $5\,\text{mA}$ gewählt.

Beim PNP-Transistor liegt der Emitter ungefähr $V_{EB}$ über der Basis:

$$
V_E\approx V_B+V_{EB}
$$

$$
V_E\approx2{,}5\,\text{V}+0{,}7\,\text{V}
=3{,}2\,\text{V}
$$

Am Emitterwiderstand liegen damit ungefähr:

$$
V_{R_E}=V_{CC}-V_E
=5\,\text{V}-3{,}2\,\text{V}
=1{,}8\,\text{V}
$$

Der benötigte Emitterwiderstand ist:

$$
R_E=\frac{V_{R_E}}{I_E}
=\frac{1{,}8\,\text{V}}{5\,\text{mA}}
=360\,\Omega
$$

Daher wurde $R_E=360\,\Omega$ gewählt.

---

### 3. Ruhestrom unter Berücksichtigung des Basisstroms berechnen

Der Basisstrom belastet den Spannungsteiler. Für den PNP-Transistor gilt näherungsweise:

$$
I_B=\frac{I_E}{\beta+1}
$$

Die tatsächliche Basisspannung ist:

$$
V_B=V_{Th}-I_B R_{Th}
$$

Daraus folgt für den Emitterstrom:

$$
I_E=
\frac{V_{CC}-V_{Th}-V_{EB}}
{R_E-\frac{R_{Th}}{\beta+1}}
$$

Mit den angenommenen Werten:

$$
I_E=
\frac{5-2{,}5-0{,}7}
{360-\frac{1250}{101}}
\approx5{,}18\,\text{mA}
$$

Der Basisstrom ist:

$$
I_B=\frac{5{,}18\,\text{mA}}{101}
\approx51\,\mu\text{A}
$$

Der Kollektorstrom ist:

$$
I_C=I_E-I_B
\approx5{,}18\,\text{mA}-0{,}051\,\text{mA}
\approx5{,}13\,\text{mA}
$$

Die tatsächliche Basisspannung beträgt damit ungefähr:

$$
V_B=2{,}5\,\text{V}-(51\,\mu\text{A})(1{,}25\,\text{k}\Omega)
\approx2{,}44\,\text{V}
$$

Die tatsächliche Emitterspannung beträgt:

$$
V_E\approx V_B+0{,}7\,\text{V}
\approx3{,}14\,\text{V}
$$

---

### 4. Kollektorwiderstand dimensionieren und Arbeitspunkt prüfen

Bei Gleichstrom ist die Spule näherungsweise ein Kurzschluss. Der Ausgangskondensator sperrt Gleichstrom.

Für einen gewünschten Kollektor-Ruhewert von ungefähr $1{,}25\,\text{V}$ ergibt sich:

$$
R_C=\frac{V_C}{I_C}
\approx\frac{1{,}25\,\text{V}}{5\,\text{mA}}
=250\,\Omega
$$

Der Kollektor-Ruhewert mit dem berechneten Strom ist:

$$
V_C=I_C R_C
=(5{,}13\,\text{mA})(250\,\Omega)
\approx1{,}28\,\text{V}
$$

Die Spannung zwischen Emitter und Kollektor beträgt:

$$
V_{EC}=V_E-V_C
\approx3{,}14\,\text{V}-1{,}28\,\text{V}
\approx1{,}86\,\text{V}
$$

Der Transistor hat damit genügend Spannung zwischen Emitter und Kollektor, um im aktiven Bereich zu arbeiten.

---

### 5. Temperaturgegenkopplung durch den Emitterwiderstand

Der Emitterwiderstand stabilisiert den Ruhestrom:

$$
I_E\approx\frac{V_{CC}-V_B-V_{EB}}{R_E}
$$

Steigt die Temperatur, sinkt die benötigte Basis-Emitter-Spannung $V_{EB}$. Ohne Gegenkopplung würde dadurch der Strom steigen.

Der höhere Strom erzeugt am Emitterwiderstand einen größeren Spannungsabfall. Dadurch steigt die Emitterspannung, und der Anstieg der wirksamen Basis-Emitter-Spannung wird gebremst. Das wirkt dem Stromanstieg entgegen.

Die Gegenkopplung stabilisiert den Arbeitspunkt, hält ihn aber nicht vollständig konstant.

---

### 6. Kondensatoren für die Signalfrequenz prüfen

Der kapazitive Blindwiderstand lautet:

$$
X_C=\frac{1}{2\pi f C}
$$

#### Eingangskondensator

Für $C_{in}=530\,\text{nF}$ bei $1{,}5\,\text{kHz}$:

$$
X_{C,in}
=\frac{1}{2\pi(1500)(530\,\text{nF})}
\approx200\,\Omega
$$

Die grobe untere Grenzfrequenz aus Eingangswiderstand und Transistoreingang ist:

$$
f_{c,in}\approx
\frac{1}{2\pi C_{in}(R_S+R_{in})}
$$

Mit $R_S=1\,\text{k}\Omega$ und $R_{in}\approx5\,\Omega$:

$$
f_{c,in}\approx
\frac{1}{2\pi(530\,\text{nF})(1005\,\Omega)}
\approx299\,\text{Hz}
$$

Die Signalfrequenz von $1{,}5\,\text{kHz}$ liegt deutlich darüber. Der Eingangskondensator lässt das Signal daher weitgehend durch.

#### Basiskondensator

Für $C_B=1{,}6\,\text{mF}$:

$$
X_{C,B}
=\frac{1}{2\pi(1500)(1{,}6\,\text{mF})}
\approx0{,}066\,\Omega
$$

Die Basis liegt für das Wechselstromsignal dadurch nahezu auf Masse. Das ermöglicht den Betrieb als Basisschaltung.

#### Ausgangskondensator

Für $C_{out}=1\,\text{mF}$:

$$
X_{C,out}
=\frac{1}{2\pi(1500)(1\,\text{mF})}
\approx0{,}106\,\Omega
$$

Dieser Blindwiderstand ist gegenüber dem Lastwiderstand von $100\,\Omega$ sehr klein. Das Wechselstromsignal gelangt nahezu ungedämpft zur Last; Gleichstrom wird gesperrt.

Mit einer konservativen Gesamtwiderstandsannahme $R_C+R_L=350\,\Omega$ liegt die Ausgangs-Grenzfrequenz ungefähr bei:

$$
f_{c,out}\approx
\frac{1}{2\pi C_{out}(R_C+R_L)}
\approx0{,}45\,\text{Hz}
$$

---

### 7. Spule im Kollektorzweig

Der induktive Blindwiderstand lautet:

$$
X_L=2\pi f L
$$

Für $L=1\,\text{H}$ bei $1{,}5\,\text{kHz}$:

$$
X_L=2\pi(1500)(1\,\text{H})
\approx9{,}42\,\text{k}\Omega
$$

Die Spule ist für Gleichstrom nahezu ein Kurzschluss, aber bei der Signalfrequenz hochohmig. Dadurch fließt der Wechselstrom hauptsächlich über den Ausgangskondensator und die $100\,\Omega$-Last.

Als grobe Auswahlregel könnte man fordern, dass der Spulenblindwiderstand mindestens zehnmal größer als $R_C$ ist:

$$
X_L\ge10R_C=2{,}5\,\text{k}\Omega
$$

Daraus folgt:

$$
L\ge\frac{2{,}5\,\text{k}\Omega}{2\pi(1500)}
\approx0{,}27\,\text{H}
$$

Die gewählte Spule mit $1\,\text{H}$ erfüllt diese Bedingung.

---

### 8. Kleinsignalverstärkung bei $1{,}5\,\text{kHz}$

Bei Raumtemperatur gilt näherungsweise $V_T\approx25{,}9\,\text{mV}$.

Der dynamische Emitterwiderstand ist:

$$
r_e\approx\frac{V_T}{I_E}
=\frac{25{,}9\,\text{mV}}{5{,}18\,\text{mA}}
\approx5\,\Omega
$$

Die Transkonduktanz ist:

$$
g_m\approx\frac{I_C}{V_T}
=\frac{5{,}13\,\text{mA}}{25{,}9\,\text{mV}}
\approx0{,}198\,\text{S}
$$

Bei $1{,}5\,\text{kHz}$ ist die wirksame Kollektorlast ungefähr $100\,\Omega$. Die grobe Spannungsverstärkung vom Emitter zum Kollektor ist damit:

$$
|A_v|\approx g_m R_L
\approx(0{,}198)(100)
\approx19{,}8
$$

Das Eingangssignal wird durch den Generatorwiderstand von $1\,\text{k}\Omega$ und den kleinen Eingangswiderstand der Basisschaltung stark abgeschwächt. Für eine Generatoramplitude von $1\,\text{V}$ ergibt sich näherungsweise:

$$
|V_E|\approx
1\,\text{V}\cdot
\frac{5\,\Omega}
{\sqrt{(1000\,\Omega+5\,\Omega)^2+(200\,\Omega)^2}}
\approx4{,}9\,\text{mV}
$$

Damit:

$$
|V_{out}|\approx19{,}8(4{,}9\,\text{mV})
\approx97\,\text{mV}
$$

Der Laststrom wäre ungefähr:

$$
|I_L|\approx\frac{97\,\text{mV}}{100\,\Omega}
\approx0{,}97\,\text{mA}
$$

Der im Falstad-Bild angezeigte Wert von ungefähr $-0{,}95\,\text{mA}$ liegt in derselben Größenordnung. Das Vorzeichen hängt von der Richtung des Strommessgeräts ab. Für einen exakten Vergleich müssen Generatoramplitude und Transistormodell übereinstimmen.

---

### 9. Ergebnis und Modellgrenzen

Die berechneten Werte ergeben ungefähr:

- $V_B\approx2{,}44\,\text{V}$
- $V_E\approx3{,}14\,\text{V}$
- $I_E\approx5{,}18\,\text{mA}$
- $I_C\approx5{,}13\,\text{mA}$
- $V_C\approx1{,}28\,\text{V}$
- $V_{EC}\approx1{,}86\,\text{V}$
- $r_e\approx5\,\Omega$
- $|A_v|\approx20$ vom Emitter zum Kollektor

Die Werte $V_{EB}$, $\beta$, Transistor-Ausgangswiderstand und Signalverlauf hängen vom Falstad-Transistormodell ab. Die Rechnung ist daher eine Näherung und muss für genaue Werte mit dem verwendeten Transistormodell abgeglichen werden.

Hinweis: Die Einheiten im Schaltbild sind in Falstad als `mF` dargestellt. $1\,\text{mF}=1000\,\mu\text{F}$.

---

### Q3 und Q4 als Basispaar im 741

<img width="349" height="503" alt="grafik" src="https://github.com/user-attachments/assets/ed5787be-6280-40de-bf22-282ebd9d1459" />

Vorab: Transistoren kann man nicht einfach wie Widerstände behandeln. Für diese vereinfachte Erklärung hilft der Vergleich aber dabei, die Stromwege in der Schaltung besser zu verstehen.

Q3 und Q4 arbeiten als Basistransistoren. Ihre Basen sind miteinander verbunden und haben eine gemeinsame Vorspannung. Die Eingangssignale kommen vom Differenzpaar Q1 und Q2. Q3 und Q4 nehmen die Änderungen aus diesen beiden Zweigen auf und leiten sie an die Lastschaltung mit Q5, Q6 und Q7 weiter.

Der Biaszweig um Q8 und die weiteren Bias-Transistoren stellt den Ruhestrom für die Eingangsstufe ein. Im Ruhezustand teilen Q1 und Q2 diesen Strom ungefähr gleich auf. Liegt ein Eingangssignal an, verschiebt sich die Aufteilung: Durch den einen Zweig fließt mehr Strom, durch den anderen weniger. Die gesamte Stromsumme bleibt dabei ungefähr gleich.

Auch die Basen von Q3 und Q4 sind miteinander verbunden. Da sich die Stromsumme durch die beiden Zweige nur wenig ändert, ändert sich auch die gemeinsame Basis-Spannung $U_B$ nur wenig. Zusätzlich hält die Bias-Schaltung diese Spannung auf dem passenden Wert.

Für das Wechselspannungssignal wirkt die gemeinsame Basis deshalb fast wie ein fester Bezugspunkt. Sie ist keine echte Masse und liegt nicht unbedingt bei $0\,\text{V}$. Sie hat einen Gleichspannungswert, der sich durch das Signal nur wenig verändert. In diesem Sinn kann man sie als virtuelle AC-Masse bezeichnen. Jedoch ist zu beachten damit das Bias hauptsächlich den Stromfluss stabil hält, jedoch kann der Stromfluss Ib trotzdem nicht perfekt gehalten werden wodurch er im AC Betrieb sehr leicht
mitschwingt. Da Ub am Kollektor von Q10 entsteht und dieser als Stromspiegel verschalten ist, ist dessen Kollektor-Emitter-Strecke hochohmig wodurch der Kollektor sehr empfindlich auf kleine Stromschwankungen reagiert welche demensprechend zu größeren
Spannungschwankungen von Ub führen können. Solange die Potentialdifferenz zwischen dem AC Signal am Emitter von Q3 und Q4 und deren Ub jedoch groß genug bleibt ist das nich sonderlich schlimm.

In der einfachen Basisschaltung stellt der Emitterwiderstand $R_E$ den Arbeitspunkt ein. In unserem Falstad-Beispiel sorgt er zum Beispiel für einen Emitter-Ruhestrom von ungefähr $5\,\text{mA}$. Das Eingangssignal verändert den Strom um diesen Arbeitspunkt herum.

Im 741 gibt es an dieser Stelle keinen einzelnen Emitterwiderstand wie in unserem Falstad-Beispiel. Die Bias- und Stromquellenschaltung stellt stattdessen die Ruheströme der einzelnen Stufen ein. Der differentielle Signalanteil entsteht dadurch, dass Q1 und Q2 den vorhandenen Ruhestrom unterschiedlich aufteilen.

Die doppelte Versorgung des 741 ermöglicht, dass Eingang und Ausgang um $0\,\text{V}$ schwingen können. Sie hebt die Ruheströme im Inneren aber nicht auf. Bei einer Einzelversorgung müsste man das Signal auf eine passende Gleichspannung legen, zum Beispiel ungefähr die halbe Versorgung. Dann kann es relativ zu dieser Spannung positiv und negativ schwingen, ohne dass die tatsächliche Spannung am Eingang unter $0\,\text{V}$ fällt.

Die Transistoren im 741 liegen dicht beieinander auf demselben Chip. Dadurch verhalten sie sich bei Temperaturänderungen ähnlich, was hilft, Unterschiede zwischen ihnen klein zu halten. Ganz gleiche Eigenschaften oder einen völlig konstanten Arbeitspunkt kann man dadurch aber nicht garantieren.

### Schutz bei großer Eingangsdifferenz

Bei einer einfachen Differenzstufe mit gemeinsamem Emitterknoten kann eine große Eingangsdifferenz dazu führen, dass ein Transistor leitet und der andere sperrt. Der gemeinsame Emitterknoten folgt dann ungefähr dem leitenden Transistor. Die Basis-Emitter-Strecke des gesperrten Transistors kann dadurch in Sperrrichtung belastet werden. Wird ihre zulässige Sperrspannung überschritten, kann sie durchbrechen und beschädigt werden.

Zum Beispiel: Liegt die eine Basis bei 0 V und die andere bei 6 V wäre der gemeinsame Emitterknoten grob bei 5,4 V. Am gesperrten Transistor lägen dann etwa 5,4 V rückwärts über Basis und Emitter. Die Basis-Emitter-Strecke ist empfindlich: Wird ihre zulässige Sperrspannung überschritten, kommt es zum Durchbruch und der Transistor kann Schaden nehmen. TI zeigt diesen Mechanismus an einem vereinfachten Beispiel mit 5 V Basis-Emitter-Durchbruchspannung; zusammen mit der vorwärts gerichteten Ube von etwa 0,6 V ergibt sich dort eine Grenze von ungefähr 5,6 V Differenzeingangsspannung.

Q3 und Q4 helfen, die Eingangstransistoren vor dieser Belastung zu schützen: Als laterale PNP-Transistoren besitzen sie eine höhere Basis-Emitter-Durchbruchspannung und liegen in Reihe mit Q1 und Q2. Dadurch kann die Eingangsstufe eine größere Differenzspannung überstehen, ohne dass die empfindlicheren Basis-Emitter-Strecken von Q1 und Q2 durchbrechen. Das ist keine präzise Spannungsbegrenzung; die Transistoren sollen nicht dauerhaft im Durchbruch arbeiten.

Für einen diskreten Nachbau ist dafür der Datenblattwert \(V_{EBO}\) relevant, also die zulässige Basis-Emitter-Sperrspannung. Er ist nicht mit \(V_{CEO}\), der Kollektor-Emitter-Spannungsfestigkeit, gleichzusetzen. Außerdem sind die lateralen Transistoren im Chip spezielle Bauelemente; gewöhnliche diskrete PNP-Transistoren sind nicht automatisch gleichwertig. TI gibt für den integrierten LM741 eine maximale Differenzeingangsspannung von \(\pm30\,\text{V}\) an. Das ist ein absoluter Grenzwert des ICs und gilt nicht automatisch für einen diskreten Nachbau.er $0\,\text{V}$ fällt.

Die Transistoren im 741 liegen dicht beieinander auf demselben Chip. Dadurch verhalten sie sich bei Temperaturänderungen ähnlich, was hilft, Unterschiede zwischen ihnen klein zu halten. Ganz gleiche Eigenschaften oder einen völlig konstanten Arbeitspunkt kann man dadurch aber nicht garantieren.

Q3 und Q4 haben außerdem eine Schutzfunktion bei großer Eingangsdifferenzspannung. In einer einfachen Differenzstufe kann bei großer Differenz ein Eingangstransistor abschalten, während der gemeinsame Emitterknoten dem anderen Zweig folgt. Dadurch kann die Basis-Emitter-Strecke des abgeschalteten Transistors in Sperrrichtung belastet werden. Überschreitet die Spannung ihre zulässige Grenze, kann die Basis-Emitter-Strecke durchbrechen und der Transistor beschädigt werden. 

Zum Beispiel: Liegt die eine Basis bei \(0\,\text{V}\) und die andere bei \(6\,\text{V}\), wäre der gemeinsame Emitterknoten grob bei \(5{,}4\,\text{V}\). Am gesperrten Transistor lägen dann etwa \(5{,}4\,\text{V}\) rückwärts über Basis und Emitter. Die Basis-Emitter-Strecke ist empfindlich: Wird ihre zulässige Sperrspannung überschritten, kommt es zum Durchbruch und der Transistor kann Schaden nehmen. TI zeigt diesen Mechanismus an einem vereinfachten Beispiel mit \(5\,\text{V}\) Basis-Emitter-Durchbruchspannung; zusammen mit der vorwärts gerichteten \(V_{BE}\) von etwa \(0{,}6\,\text{V}\) ergibt sich dort eine Grenze von ungefähr \(5{,}6\,\text{V}\) Differenzeingangsspannung.

In der hier beschriebenen Kaskodenstruktur liegen komplementäre Lateraltansistoren in Reihe mit den Eingangstransistoren. Ihre Basis-Emitter-Strecken besitzen eine höhere Durchbruchspannung und können deshalb einen größeren Teil der Spannungsbelastung aufnehmen. Dadurch kann die Eingangsstufe eine größere Differenzspannung überstehen, bevor die empfindlichen Eingangstransistoren beschädigt werden. Das ist keine präzise Spannungsbegrenzung und kein normaler Betriebsbereich: Die Transistoren sollen nicht dauerhaft im Durchbruch arbeiten.

Für einen diskreten Nachbau ist deshalb die Basis-Emitter-Sperrspannung \(V_{EBO}\) der gewählten Transistoren relevant. Sie darf nicht mit der Kollektor-Emitter-Spannung \(V_{CEO}\) verwechselt werden. Außerdem sollte man eine Sicherheitsreserve zur Datenblattgrenze einplanen. Die ±30 V, die TI für den LM741 als absolute Differenzeingangsgrenze angibt, gelten für den integrierten LM741 und lassen sich nicht automatisch auf einen diskreten Nachbau übertragen.
