Verhalten der Transistoren Q3 und Q4:

PNP-Transistoren:

<img width="185" height="544" alt="grafik" src="https://github.com/user-attachments/assets/30798c9c-3482-41ec-8b17-b2f9cfdbf8c6" />

Problem:

Transistor ist in Sättigung bedeutung:

Der Resistor Rb ist zu klein dadurch fließt soviel Strom damit der Transistor quasi ein geschlossener schalter ist und nurnoch die Resistors selbst im Stromkreis den Strom begrenzen die Verstärkung ist dann vernachlässigbar

Formeln:

Ib = Ic/ß

Ie = Ic + Ib

Ueb ~ 0,7 V für genauere infos Datasheet

Common‑Base‑Stufe:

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

Die Basisschaltung Zeichnet sich durch eine niedrige Eingangsimpedanz und hohe Ausgangsimpedanz aus.
Das bedeutet der Ausgangslast wird quasi immer der Input Ie aufgezwungen, je nachdem welchen Widerstand die Last dann hat ändert sich dann die Spannung um den jeweiligen Strom zu erzwingen in unserem bsp. 100 * 1mA = 0,1 V.
Wie groß diese Spannung maximal werden kann hängt von dem Spannungshub ("Ausgangshub") ab, dieser beschreibt wie hoch die Spannung Uc durch die angeschlossene Last werden kann ohne Signal verzerrung.
Diese Verzerrung kann durch verschiedene eigenschaften Auftreten, einerseit darf Uc welcher durch die parallelen Widerstände Rc und Rl entsteht nicht größer als Ue (Ue > Uc) da der Transistor sonst sperrt.
Andererseits darf der Transistor nicht in Sättigung geraten wenn die Energie am Kollektor zu groß wird und die Kennlinie des Transistors nicht mehr linear steigt.
Eine verzerrung kann aber auch auftretten wenn das Signal in negative Richtung zu groß wird und ins negative geht der Transistor kann nur von 5V bis 0V versärken alles unter 0 wird geklippt

Funktion:

R1 und R2 halten die Basisspannung Ub konstant der 1,6 mF Kondensator sorgt dafür, dass das AC Signal Ub nicht verschiebt und ist eine physikalische Masse für AC.
Re ist einerseits für die Temperaturkompensation mittels Rückkoplung gedacht andererseit oder hautpsächlich stellt er den DC Arbeitspunkt ein auf dem das Input Signal quasi Reitet.
Rc ist hauptächlich als DC seitige masse zuständig wenn man diesen durch eine Spule ersetzt erhält man die eigenschaft das DC seitig es wie eine virtuelle masse ist, das ist aber effizienz technisch auch ein Nachteil.
Der 1 mF kondensator Filtert das AC Signal welches anschließend zur Last geleitet wird.
Daraus ergibt sich die funktion dass die gesamte Verstärkung über den Emitter gesteurt wird sobald ein Input Signal eingespeist wird fließt dieses über den 530 nF Kondensator welcher dafür sorgt damit der DC Offset die Quelle nicht belastet,
hin zum Emitter dadurch steigt Ue da Ub gleich ist wird dadurch die Basis-Emitter-Spannung kleiner was dazu führt damit Ic genauso erfolgt es auch aus negativer richtung. Das ist die gesamte hauptfunktion dieser Grundschaltung!

Dimensionierung:

Wenn keine Spule zum Einsatz kommt ist es wichtig damit Rc viel größer ist als Rl da der Strom sich immer den geringsten Widerstand folgt. Sonst würde das AC Signal auch über Rc abfließen. Der Spannungshub aus RL und Rc muss beachtet werden.
Der DC Offset über Re sollte immer mit einer gewissen Toleranz zum Eingangssignal dimensioniert werden. Ub muss so dimensioniert werden damit im Ruhezustand Ub = Ue - Ube. Für der Zweigstrom I2 sollte um ein weites größer sein wie Ib um Toleranzen auszugleichen und den Arbeitspunkt stabil zu halten.
## Dimensionierung und Berechnung der PNP-Basisschaltung

### Gegebene Schaltung

- Versorgung: \(V_{CC}=5\,\text{V}\)
- Basis-Spannungsteiler: \(R_1=2{,}5\,\text{k}\Omega\), \(R_2=2{,}5\,\text{k}\Omega\)
- Emitterwiderstand: \(R_E=360\,\Omega\)
- Kollektorwiderstand: \(R_C=250\,\Omega\)
- Eingangswiderstand des Generators: \(R_S=1\,\text{k}\Omega\)
- Eingangskondensator: \(C_{in}=530\,\text{nF}\)
- Basiskondensator: \(C_B=1{,}6\,\text{mF}\)
- Ausgangskondensator: \(C_{out}=1\,\text{mF}\)
- Lastwiderstand: \(R_L=100\,\Omega\)
- Spule im Kollektorzweig: \(L=1\,\text{H}\)
- Signalfrequenz: \(f=1{,}5\,\text{kHz}\)

Für die Näherungsrechnung werden \(\beta=100\) und \(V_{EB}=0{,}7\,\text{V}\) angenommen.

---

### 1. Basis-Spannungsteiler dimensionieren

Die Basis soll ungefähr auf der halben Versorgungsspannung liegen:

\[
V_B \approx \frac{V_{CC}}{2}=2{,}5\,\text{V}
\]

Für den Spannungsteiler gilt:

\[
V_B=V_{CC}\frac{R_2}{R_1+R_2}
\]

Für \(V_B=2{,}5\,\text{V}\) bei \(V_{CC}=5\,\text{V}\) müssen die Widerstände gleich groß sein:

\[
R_1=R_2
\]

Die beiden Widerstände wurden mit \(2{,}5\,\text{k}\Omega\) gewählt. Der unbelastete Spannungsteilerstrom ist:

\[
I_{div}=\frac{5\,\text{V}}{2{,}5\,\text{k}\Omega+2{,}5\,\text{k}\Omega}
=1\,\text{mA}
\]

Der Spannungsteiler soll deutlich mehr Strom liefern als der Basisstrom, damit die Basis-Spannung nicht stark durch den Transistor verändert wird.

Der Thevenin-Ersatz des Spannungsteilers lautet:

\[
V_{Th}=2{,}5\,\text{V}
\]

\[
R_{Th}=R_1\parallel R_2
=2{,}5\,\text{k}\Omega\parallel2{,}5\,\text{k}\Omega
=1{,}25\,\text{k}\Omega
\]

---

### 2. Emitterwiderstand aus dem gewünschten Ruhestrom bestimmen

Als Ziel wird ein Emitterstrom von ungefähr \(5\,\text{mA}\) gewählt.

Beim PNP-Transistor liegt der Emitter ungefähr \(V_{EB}\) über der Basis:

\[
V_E\approx V_B+V_{EB}
\]

\[
V_E\approx2{,}5\,\text{V}+0{,}7\,\text{V}
=3{,}2\,\text{V}
\]

Am Emitterwiderstand liegen damit ungefähr:

\[
V_{R_E}=V_{CC}-V_E
=5\,\text{V}-3{,}2\,\text{V}
=1{,}8\,\text{V}
\]

Der benötigte Emitterwiderstand ist:

\[
R_E=\frac{V_{R_E}}{I_E}
=\frac{1{,}8\,\text{V}}{5\,\text{mA}}
=360\,\Omega
\]

Daher wurde \(R_E=360\,\Omega\) gewählt.

---

### 3. Ruhestrom unter Berücksichtigung des Basisstroms berechnen

Der Basisstrom belastet den Spannungsteiler. Für den PNP-Transistor gilt näherungsweise:

\[
I_B=\frac{I_E}{\beta+1}
\]

Die tatsächliche Basisspannung ist:

\[
V_B=V_{Th}-I_B R_{Th}
\]

Daraus folgt für den Emitterstrom:

\[
I_E=
\frac{V_{CC}-V_{Th}-V_{EB}}
{R_E-\frac{R_{Th}}{\beta+1}}
\]

Mit den angenommenen Werten:

\[
I_E=
\frac{5-2{,}5-0{,}7}
{360-\frac{1250}{101}}
\approx5{,}18\,\text{mA}
\]

Der Basisstrom ist:

\[
I_B=\frac{5{,}18\,\text{mA}}{101}
\approx51\,\mu\text{A}
\]

Der Kollektorstrom ist:

\[
I_C=I_E-I_B
\approx5{,}18\,\text{mA}-0{,}051\,\text{mA}
\approx5{,}13\,\text{mA}
\]

Die tatsächliche Basisspannung beträgt damit ungefähr:

\[
V_B=2{,}5\,\text{V}-(51\,\mu\text{A})(1{,}25\,\text{k}\Omega)
\approx2{,}44\,\text{V}
\]

Die tatsächliche Emitterspannung beträgt:

\[
V_E\approx V_B+0{,}7\,\text{V}
\approx3{,}14\,\text{V}
\]

---

### 4. Kollektorwiderstand dimensionieren und Arbeitspunkt prüfen

Bei Gleichstrom ist die Spule näherungsweise ein Kurzschluss. Der Ausgangskondensator sperrt Gleichstrom.

Für einen gewünschten Kollektor-Ruhewert von ungefähr \(1{,}25\,\text{V}\) ergibt sich:

\[
R_C=\frac{V_C}{I_C}
\approx\frac{1{,}25\,\text{V}}{5\,\text{mA}}
=250\,\Omega
\]

Der Kollektor-Ruhewert mit dem berechneten Strom ist:

\[
V_C=I_C R_C
=(5{,}13\,\text{mA})(250\,\Omega)
\approx1{,}28\,\text{V}
\]

Die Spannung zwischen Emitter und Kollektor beträgt:

\[
V_{EC}=V_E-V_C
\approx3{,}14\,\text{V}-1{,}28\,\text{V}
\approx1{,}86\,\text{V}
\]

Der Transistor hat damit genügend Spannung zwischen Emitter und Kollektor, um im aktiven Bereich zu arbeiten.

---

### 5. Temperaturgegenkopplung durch den Emitterwiderstand

Der Emitterwiderstand stabilisiert den Ruhestrom:

\[
I_E\approx\frac{V_{CC}-V_B-V_{EB}}{R_E}
\]

Steigt die Temperatur, sinkt die benötigte Basis-Emitter-Spannung \(V_{EB}\). Ohne Gegenkopplung würde dadurch der Strom steigen.

Der höhere Strom erzeugt am Emitterwiderstand einen größeren Spannungsabfall. Dadurch steigt die Emitterspannung, und der Anstieg der wirksamen Basis-Emitter-Spannung wird gebremst. Das wirkt dem Stromanstieg entgegen.

Die Gegenkopplung stabilisiert den Arbeitspunkt, hält ihn aber nicht vollständig konstant.

---

### 6. Kondensatoren für die Signalfrequenz prüfen

Der kapazitive Blindwiderstand lautet:

\[
X_C=\frac{1}{2\pi f C}
\]

#### Eingangskondensator

Für \(C_{in}=530\,\text{nF}\) bei \(1{,}5\,\text{kHz}\):

\[
X_{C,in}
=\frac{1}{2\pi(1500)(530\,\text{nF})}
\approx200\,\Omega
\]

Die grobe untere Grenzfrequenz aus Eingangswiderstand und Transistoreingang ist:

\[
f_{c,in}\approx
\frac{1}{2\pi C_{in}(R_S+R_{in})}
\]

Mit \(R_S=1\,\text{k}\Omega\) und \(R_{in}\approx5\,\Omega\):

\[
f_{c,in}\approx
\frac{1}{2\pi(530\,\text{nF})(1005\,\Omega)}
\approx299\,\text{Hz}
\]

Die Signalfrequenz von \(1{,}5\,\text{kHz}\) liegt deutlich darüber. Der Eingangskondensator lässt das Signal daher weitgehend durch.

#### Basiskondensator

Für \(C_B=1{,}6\,\text{mF}\):

\[
X_{C,B}
=\frac{1}{2\pi(1500)(1{,}6\,\text{mF})}
\approx0{,}066\,\Omega
\]

Die Basis liegt für das Wechselstromsignal dadurch nahezu auf Masse. Das ermöglicht den Betrieb als Basisschaltung.

#### Ausgangskondensator

Für \(C_{out}=1\,\text{mF}\):

\[
X_{C,out}
=\frac{1}{2\pi(1500)(1\,\text{mF})}
\approx0{,}106\,\Omega
\]

Dieser Blindwiderstand ist gegenüber dem Lastwiderstand von \(100\,\Omega\) sehr klein. Das Wechselstromsignal gelangt nahezu ungedämpft zur Last; Gleichstrom wird gesperrt.

Mit einer konservativen Gesamtwiderstandsannahme \(R_C+R_L=350\,\Omega\) liegt die Ausgangs-Grenzfrequenz ungefähr bei:

\[
f_{c,out}\approx
\frac{1}{2\pi C_{out}(R_C+R_L)}
\approx0{,}45\,\text{Hz}
\]

---

### 7. Spule im Kollektorzweig

Der induktive Blindwiderstand lautet:

\[
X_L=2\pi f L
\]

Für \(L=1\,\text{H}\) bei \(1{,}5\,\text{kHz}\):

\[
X_L=2\pi(1500)(1\,\text{H})
\approx9{,}42\,\text{k}\Omega
\]

Die Spule ist für Gleichstrom nahezu ein Kurzschluss, aber bei der Signalfrequenz hochohmig. Dadurch fließt der Wechselstrom hauptsächlich über den Ausgangskondensator und die \(100\,\Omega\)-Last.

Als grobe Auswahlregel könnte man fordern, dass der Spulenblindwiderstand mindestens zehnmal größer als \(R_C\) ist:

\[
X_L\ge10R_C=2{,}5\,\text{k}\Omega
\]

Daraus folgt:

\[
L\ge\frac{2{,}5\,\text{k}\Omega}{2\pi(1500)}
\approx0{,}27\,\text{H}
\]

Die gewählte Spule mit \(1\,\text{H}\) erfüllt diese Bedingung.

---

### 8. Kleinsignalverstärkung bei \(1{,}5\,\text{kHz}\)

Bei Raumtemperatur gilt näherungsweise \(V_T\approx25{,}9\,\text{mV}\).

Der dynamische Emitterwiderstand ist:

\[
r_e\approx\frac{V_T}{I_E}
=\frac{25{,}9\,\text{mV}}{5{,}18\,\text{mA}}
\approx5\,\Omega
\]

Die Transkonduktanz ist:

\[
g_m\approx\frac{I_C}{V_T}
=\frac{5{,}13\,\text{mA}}{25{,}9\,\text{mV}}
\approx0{,}198\,\text{S}
\]

Bei \(1{,}5\,\text{kHz}\) ist die wirksame Kollektorlast ungefähr \(100\,\Omega\). Die grobe Spannungsverstärkung vom Emitter zum Kollektor ist damit:

\[
|A_v|\approx g_m R_L
\approx(0{,}198)(100)
\approx19{,}8
\]

Das Eingangssignal wird durch den Generatorwiderstand von \(1\,\text{k}\Omega\) und den kleinen Eingangswiderstand der Basisschaltung stark abgeschwächt. Für eine Generatoramplitude von \(1\,\text{V}\) ergibt sich näherungsweise:

\[
|V_E|\approx
1\,\text{V}\cdot
\frac{5\,\Omega}
{\sqrt{(1000\,\Omega+5\,\Omega)^2+(200\,\Omega)^2}}
\approx4{,}9\,\text{mV}
\]

Damit:

\[
|V_{out}|\approx19{,}8(4{,}9\,\text{mV})
\approx97\,\text{mV}
\]

Der Laststrom wäre ungefähr:

\[
|I_L|\approx\frac{97\,\text{mV}}{100\,\Omega}
\approx0{,}97\,\text{mA}
\]

Der im Falstad-Bild angezeigte Wert von ungefähr \(-0{,}95\,\text{mA}\) liegt in derselben Größenordnung. Das Vorzeichen hängt von der Richtung des Strommessgeräts ab. Für einen exakten Vergleich müssen Generatoramplitude und Transistormodell übereinstimmen.

---

### 9. Ergebnis und Modellgrenzen

Die berechneten Werte ergeben ungefähr:

- \(V_B\approx2{,}44\,\text{V}\)
- \(V_E\approx3{,}14\,\text{V}\)
- \(I_E\approx5{,}18\,\text{mA}\)
- \(I_C\approx5{,}13\,\text{mA}\)
- \(V_C\approx1{,}28\,\text{V}\)
- \(V_{EC}\approx1{,}86\,\text{V}\)
- \(r_e\approx5\,\Omega\)
- \(|A_v|\approx20\) vom Emitter zum Kollektor

Die Werte \(V_{EB}\), \(\beta\), Transistor-Ausgangswiderstand und Signalverlauf hängen vom Falstad-Transistormodell ab. Die Rechnung ist daher eine Näherung und muss für genaue Werte mit dem verwendeten Transistormodell abgeglichen werden.

Hinweis: Die Einheiten im Schaltbild sind in Falstad als `mF` dargestellt. \(1\,\text{mF}=1000\,\mu\text{F}\).
