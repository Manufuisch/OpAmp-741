# Kollektorschaltung

Die Kollektorschaltung von der Basis aus gesteurt, das Ausgangssignal wird am Emitter abgegriffen.

Die Schaltung zeichnet sich durch eine Spannungsverstärkung > 1 aus, dafür bietet sie jedoch eine große Stromverstärkung.

- **$R_1$ und $R_2$** stellen die Gleichspannung an der Basis ein.
- **Der Basiskondensator $C_B$** lässt das Wechselspannungssignal zur Basis durch und hält Gleichspannung von der Signalquelle fern.
- **Der Emitterwiderstand $R_E$** Re legt den Arbeitspunkt mit fest und sorgt für Gegenkopplung.
- **Der Ausgangskondensator $C_{out}$** lässt das Wechselspannungssignal zur Last durch und hält den Gleichspannungs-Arbeitspunkt vom Ausgang fern.

In der Emitterschaltung wird Re als Rückkoplungswiderstand verwendet, parallel zu diesem Widerstand folgt meist ein Kondensator.
Das hat den Grund dass hauptsächlich der DC-Arbeitspunkt Stabil gehalten werden soll und die Verstärkung ohne diesen sinken würde.

In der Kollektorschaltung macht man sich genau das zu nutzen, sobald am Basisknoten die Wechselspannung anliegt wird Ube größer.
Dadurch steigt Ic durch den Rückkoplungswiderstand entsteht ein größere Spannung, Ic steigt solange an bis Ue am Emitterwiderstand wieder so groß ist, 
dass Ube wieder an seinen Ursprünglichen Arbeitspunkt ist ("Ue folgt Ub bis knapp unter Ube").
Damit das der fall ist muss Ue = Ub - Ube, so kommt daher auch die Verstärkung > 1 zustande.

Der parallel liegende Lastwiderstand Rl kann sehr klein diemensioniert sein, die Spannungsverstärkung wird bei > 1 bleiben während die Stromverstärkung großer wird.
Jedoch ist auch dieser Schaltung eine grenze gesetzt weshalb man darauf achten muss dass der Transistor nicht in den Sperr- oder Sättigungsbereich gerät.

Aufgrund der Eigenschaft eines hohen Eingangswiderstandes und einem kleinem Ausgangswiderstand wird die Schaltung auch als Impedanzwandler bezeichnet.

---

# PNP-Basischaltung

<img width="683" height="542" alt="grafik" src="https://github.com/user-attachments/assets/b8be2104-b77c-479e-8789-599d9e270615" />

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
