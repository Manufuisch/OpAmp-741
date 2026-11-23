### Der Arbeitspunkt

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

#### Anforderungen an die Stabilität des Arbeitspunktes

- Der Arbeitspunkt soll bei variablen Umgebungsbedingungen unverändert bleiben.
- Der Arbeitspunkt soll sich nicht zeitabhängig ändern.
- Der Arbeitspunkt soll bei gleichen Schaltungen (Serienfertigung) jeweils gleich sein.
- Der Arbeitspunkt soll beim Austausch von Bauteilen (Reparatur) gleich bleiben.

#### Einprägung Ube:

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

#### Störfaktoren 


