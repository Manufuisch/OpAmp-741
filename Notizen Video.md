Mitschreiben des Videos (https://www.youtube.com/watch?v=Fvgh5AukfPQ) : (Minute 10:22)

<img width="1218" height="672" alt="grafik" src="https://github.com/user-attachments/assets/6c8e6ece-75bd-4302-a20c-055e12c65fa3" />

<img width="1226" height="597" alt="grafik" src="https://github.com/user-attachments/assets/343a78a9-0f2e-4b52-8a8e-77b70b6a2108" />

1. Input stage:
sensitive front door

2. Intermediate Gain Stage:
the power lifter that does the bulk of the amplification

3. Frequency compensation stage:
a sort of traffic controller that keeps the amplifier stable

4. Push-Pull output stage:
strong delivery service able to drive real world loads

signal floats logicly from one stage to the next

Input Stage gives the difference between the non inverting and inverting input ("differential amplification")

if both inputs go up or down by the same amount, a common mode signal, this stage is designed to ignore it completly ("common mode rejection")

Pulling a tiny meaningful signal out of a noisy environment

Differential Pair:

Emitters are Connected together

Forced to share a limited constant amount of electrical current, provided from below by a current source (Stromspiegel)

the current acts like a fixed budget of water flowing throug a pipe that splits into two paths the current at the basis decides how the current is steered or devided between the two paths

the output of the stage isnt a single voltage, but rather the changing currents flowing through the two transistors

These currents are then passed on the next stage to be converted into a much larger voltage signal

Another KeyFeature: listens to a voltage without disturbing its measurements

very sensitife

Converting the output of the stage into a big voltage signal?/ how did we get that stable, constant current for the differential pair?:

current mirror:

provide the current for the differential pair

acting in the input stage as an active load instead of using resistors because it would be ineficcent on a tiny silicon chip

Push Pull Stage:

The current form Q1 is mirrored into the current mirror the current form Q2 flows into the same point and gets subtraced from the other -> Push Pull action

When the input voltage difference causes more current to flow through Q1 and less through Q2 the output of this stage changes significantly

converts the differential current into a single ended voltage output, also provides some voltage gain itself

Genial -> high gain on little space because resistors need a lot of space transistors as active loads not

convert the collector currents of Q1 and Q2 into voltage -> Q3 and Q4 = active load:

resistors would be inefficient on a tiny silicon chip

Output Stage:

if the input stage was the sensitive ear, this stage is the mighty voice

Task: take the small voltage signal from input stage and amlify it tremendously

<img width="551" height="692" alt="grafik" src="https://github.com/user-attachments/assets/1b31d45d-5551-44fd-88e5-c446d178f2d6" />

high gain amplifier build around a single transistor Q17

configured as a common-emitter-amplifier

The output from the active load of the input stage is fed into the base of 

Video: 12:55
