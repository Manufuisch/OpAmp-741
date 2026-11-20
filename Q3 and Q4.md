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
