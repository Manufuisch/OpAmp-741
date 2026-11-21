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

Dimensionierungsregeln:

Wenn keine Spule zum Einsatz kommt ist es wichtig damit Rc viel größer ist als Rl da der Strom sich immer den geringsten Widerstand folgt. Sonst würde das AC Signal auch über Rc abfließen. Der Spannungshub aus RL und Rc muss beachtet werden.
Der DC Offset über Re sollte immer mit einer gewissen Toleranz zum Eingangssignal dimensioniert werden. Ub muss so dimensioniert werden damit im Ruhezustand Ub = Ue - Ube. Für der Zweigstrom I2 sollte um ein weites größer sein wie Ib um Toleranzen auszugleichen und den Arbeitspunkt stabil zu halten.

$$
I_B = \frac{I_C}{\beta}
$$
