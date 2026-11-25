### Q10 und Q11 als Widlar-Stromspiegel

Q10 und Q11 bilden zusammen einen Widlar-Stromspiegel. Q11 ist der Referenztransistor; Q10 liefert den verkleinerten Spiegelstrom.
Der Widerstand R5 trägt dazu bei, den Referenzstrom festzulegen: Über Q12 und R5 wird der Strom bestimmt, der durch den referenzgebenden Transistor Q11 fließt.

Der Emitterwiderstand R4 liegt nur im Emitterzweig von Q10. An ihm fällt eine Spannung ab, die die Emitterspannung von Q10 gegenüber der von Q11 anhebt.
Da die Basen von Q10 und Q11 verbunden sind, ist dadurch die Basis-Emitter-Spannung von Q10 kleiner.
Sein Kollektorstrom fällt deshalb kleiner aus als der Referenzstrom von Q11. Näherungsweise gilt für gleiche Transistoren:

$U_T \ln\left(\frac{I_{C11}}{I_{C10}}\right) \approx I_{E10}R_4$

Dabei ist $U_T$ die Temperaturspannung.
Der von R5 festgelegte Referenzstrom wird also nicht direkt als Strom für die Eingangsstufe verwendet: R4 reduziert den Strom durch Q10.
Der Biasstrom der Eingangsstufe steht dadurch in einem Verhältnis zum Referenzstrom und hängt außerdem von den Eigenschaften der Transistoren ab.

### Q10 als Stromsenke und Basisspannung von Q3 und Q4

Q10 arbeitet näherungsweise als Konstantstromsenke.
Sein Kollektor ist zugleich mit den Basen von Q3 und Q4 verbunden.
Der Kollektor von Q10 hat einen hohen Ausgangswiderstand: Änderungen der Kollektorspannung bewirken im aktiven Bereich nur eine vergleichsweise kleine Änderung des Kollektorstroms.

Der hohe Ausgangswiderstand bedeutet aber auch, dass sich die Kollektorspannung und damit die gemeinsame Basisspannung von Q3 und Q4 ändern kann, wenn sich der Strom verändert, den dieser Knoten aufnehmen oder liefern muss.
Bei einem hohen wirksamen Widerstand können daher bereits kleine Stromänderungen größere Spannungsänderungen hervorrufen.
Q10 stabilisiert seinen Strom näherungsweise; das allein hält die Spannung an seinem Kollektor jedoch nicht fest.

Eine Änderung der gemeinsamen Basisspannung ist für Q3 und Q4 dann unkritisch, wenn ihre Emitter-Basis-Spannung weiterhin ungefähr dem Wert entspricht, der für den gewünschten Arbeitspunkt benötigt wird.
Für die PNP-Transistoren Q3 und Q4 kann man die vorwärts gerichtete Spannung als $U_{EB}=U_E-U_B$ schreiben. Bleibt $U_{EB}$ passend, bleiben Q3 und Q4 im gewünschten Arbeitspunkt. Eine ausreichend große Spannung, bei der sie lediglich noch leiten, garantiert allerdings nicht automatisch, dass ihr Strom unverändert bleibt.

Zusätzlich muss Q10 selbst genügend Kollektor-Emitter-Spannung $U_{CE}$ haben, damit er im aktiven Bereich bleibt und weiterhin als Stromsenke arbeiten kann.

### Q8 und Q9

Q8 und Q9 bilden einen PNP-Stromspiegel. Q8 ist der Referenztransistor; Q9 spiegelt den durch den Referenzzweig vorgegebenen Strom näherungsweise.
Der Referenzstrom hängt mit den Strömen in der Eingangsstufe zusammen. Dabei fließen auch die Basisströme von Q8 und Q9 über den Eingangsstufenzweig.
Sie sind Teil der Strombilanz und tragen dazu bei, den Einfluss der Basisströme von Q3 und Q4 auszugleichen.

Die Lateraltransistoren benötigen Basisstrom.
Ohne Berücksichtigung dieses Basisstroms würde sich die Strombilanz der Eingangsstufe mit der Stromverstärkung $\beta$ von Q3 und Q4 ändern.
Durch die Stromspiegel-Schaltung mit Q8 und Q9 wird dieser Einfluss kompensiert.
Der Strom durch die Eingangsstufe wird dadurch weitgehend unabhängiger von der Stromverstärkung der lateralen Transistoren. 
Die Kompensation ist in der realen Schaltung nicht vollkommen, weil die Stromverstärkungen und elektrischen Eigenschaften der Transistoren nicht exakt gleich sind.

Der Kollektor von Q9 ist mit dem gemeinsamen Basisknoten von Q3 und Q4 verbunden.
An diesem Knoten trifft der von Q9 gelieferte Strom auf den Strom, den die Konstantstromsenke Q10 aufnimmt.
Die Differenz der beiden Ströme stellt näherungsweise den Basisstrom für Q3 und Q4 bereit:

$I_{C9} \approx I_{C10} + I_{B3} + I_{B4}$

Q10 und Q11 legen zusammen mit R4 und R5 den Strom der Konstantstromsenke fest.
Bei der Dimensionierung wird berücksichtigt, dass am gemeinsamen Basisknoten von Q3 und Q4 Basisstrom benötigt wird.
Deshalb muss der von Q9 gelieferte Strom nicht allein den Strom für die Eingangsstufe liefern; die Ströme von Q9 Q3 und Q4 bestimmen gemeinsam die Strombilanz an diesem Knoten.

Die Schaltung wirkt außerdem als Rückkopplung für den Arbeitspunkt.
Steigt der Strom in einem Zweig der Eingangsstufe, steigt auch der von Q8 erfasste Strom und damit näherungsweise der von Q9 gespiegelte Strom.
Dadurch verändert sich die Strombilanz am gemeinsamen Basisknoten von Q3 und Q4.
Die Basisspannung verschiebt sich so, dass der Strom von Q3 und Q4 und damit auch der Strom der Eingangsstufe wieder in Richtung des vorherigen Arbeitspunkts geregelt wird.
Sinkt der Strom der Eingangsstufe, wirkt die Rückkopplung entsprechend in die andere Richtung.



