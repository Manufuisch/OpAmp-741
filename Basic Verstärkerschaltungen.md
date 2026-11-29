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
