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
