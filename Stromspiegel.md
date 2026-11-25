### Einfacher Stromspiegel

<img width="291" height="282" alt="grafik" src="https://github.com/user-attachments/assets/c2260ca8-23d8-48e3-addd-e696d4ee0c6f" />

Der Stromspiegel besteht aus zwei paarweise gleichen Transistoren, deren Basis-
Emitterstrecken parallel geschaltet sind. Bei einem der beiden Transistoren (T2) sind
Kollektor- und Basisanschluss verbunden; der Transistor arbeitet mit UCB = 0 V und
UCE = UBE an der Sättigungsgrenze (Uce -> 0).
Fast die gesamte Versorgungsspannung liegt an dem Widerstand Rk; diese konstante
Spannung bewirkt zusammen mit Rk den konstanten Strom Ik.
Der Strom Ik teilt sich auf in den Kollektorstrom IC2 des Transistors T2 und in den Basisstrom
der beiden Transistoren. Am Transistor T2 stellt sich automatisch die für den Basisstrom IB
bzw. den Kollektorstrom IC2 erforderliche Basis-Emitterspannung ein.
Wegen der parallel geschalteten Basis-Emitter-Strecken nimmt der Transistor T1 den gleichen
Basisstrom und damit den gleichen Kollektorstrom auf wie T2. Damit prägt T1 der Last den
konstanten Strom IC1 ein.

$$
I_L = I_{C1} \approx I_{C2} = \frac{U_S - U_{BE}}{R_k}\cdot\frac{B}{B+2} \approx \text{konstant}
$$

Die relative Abweichung des Laststromes IL vom eingeprägten Strom Ik beträgt 2/B.
Voraussetzung dafür, dass sich gleiche Kollektorströme einstellen, sind völlig identische
Eigenschaften der beiden Transistoren. Dies setzt neben identischen Daten auch bestmögliche
thermische Kopplung der beiden Transistoren voraus. Wegen der u.U. sehr unterschiedlichen
Verlustleistungen der beiden Transistoren würden anderenfalls unterschiedliche
Kristalltemperaturen und dementsprechend unterschiedliche Transistoreigenschaften
auftreten.

Der Kollektorstrom des Transistors T1 ist trotz des konstanten Basisstromes IB1 in geringem
Maße von der Spannung UCE1 am Transistor T1 (also von der Größe des Lastwiderstandes)
abhängig. Dies bedeutet, dass der Innenwiderstand (= Ausgangswiderstand) Ra der
Stromquelle endlich ist. 

Während sich daher bei der Spannung UCE1 der Strom IC1 einstellt, ergibt sich bei einer
höheren Spannung UCE1* bei demselben Basisstrom IB1 ein höherer Strom IC1*(Earlyeffekt: siehe Datasheet Kennlinie Ic/Uce).

Berechnung differentieller Widerstand rce:

$$
R_a = r_{CE} = \frac{\Delta U_{CE}}{\Delta I_C}
$$

### Widlar Stromspiegel

<img width="521" height="601" alt="Widlar_Stromspiegel" src="https://github.com/user-attachments/assets/ff78bb82-0391-451a-974c-ab821b0aac46" />

Die Grundfunktion des einfachen Stromspiegels bleibt erhalten, jedoch wird zusätzlich an Transistor Q2 am Emitter ein Widerstand hinzugefügt.
Dies führt dazu, dass die Basis-Emitter-Spannung (= Ube_2) verkleinert wird und damit auch der Kollektorstrom (=Ic_2), jedoch besteht weiterhin ein Verhältnis zwischen den beiden Kollektorströmen der Transistoren Q1 und Q2.
Also mithilfe des Kollektorstrom des Transistors Q1 wird weiterhin der Kollektorstrom des Lasttransistors Q2 gesteuert.
Die Kollektorströme sind nur eben nicht mehr gleich groß, sondern in einem Verhältnis zueinander.


