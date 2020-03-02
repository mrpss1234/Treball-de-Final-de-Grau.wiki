# Disseny
A continuació es detallen els passos seguits durant la realització
de la plaça i els resultats finals obtinguts.

- Un cop disposem de tots els elements electrònics que s’utilitzaran
durant projecte, passem a crear l’arxiu esquema dins el programa
de software escollit, llavors es dibuixen i creen els circuits que
tindrà la PCB, a demés de crear les llibreries amb els elements
electrònics necessaris, les seves característiques, dimensions i
connexions. 

- Es munta el prototip en una placa protoboard [Figura 28], amb
l'objectiu de tenir una primera presa de contacte amb els
components, i localitzar-los i testejar-los en l’espai. Això resulta de
gran utilitat a l'hora de conèixer les necessitats que podrien sorgir
quant a espai, connexions respecte amb altres elements, errors de
disseny, etc.

![](https://github.com/mrpss1234/proba/blob/master/Captura3.PNG)

- A l’acabar de testejar el prototip en la placa protoboard, passem al
disseny de la placa PCB a partir dels esquemàtics [Figura 29].
![](https://github.com/mrpss1234/proba/blob/master/Captura4.PNG)

Per al disseny de la PCB es van tenir en consideració els paràmetres de
disseny que es van aprendre durant el grau:
- Minimitzar tot el possible la longitud de les pistes i evitar que
es formin angles de 90º: d'aquesta forma s’evita la caiguda
de tensió a les pistes, el que implicaria una pitjor transmissió
de senyal, aquestes han de ser el més curts possibles i en
cap cas formar 90º, per a la placa s’utilitzaran angles de 45º
o corbes, en cas que siguin necessàries.

- Les pistes han de tenir una amplada adequada: 0.6 mm per
a les pistes de senyal i per a les pistes d'energia 0.9 mm.
Això ajuda en el procés de fabricació de la plaça i a l'hora de
soldar dels components.
- Utilitzar plans de terra, les seccions sense pla de terra poden
causar problemes operatius amb el PMIC (Power
management integrated circuits), ja que la impedància de la
terra és massa alta.
- Distàncies adequades: la distància entre pista i pista o pista i
pla de massa, és 0.5 mm per facilitar posteriorment la
soldadura.
- Les vies entre capes seran de un diàmetre entre 0.25 – 0.5
mm amb drills entre 0.20 – 0.40 mm.

Una altra característica important que s’ha incorporat a la placa, és que
les connexions entre la FPGA i els diferents elements digitals és comunicaran
mitjançant pin headers i cables, ja que la FPGA només disposa de 20
connexions d’entrada/sortida i si és vol aprofitar al màxim la placa
d’entrenament per a realització de pràctiques, aquesta idea esdevé la millor
solució.
L’alimentació dant de placa com de la FPGA es realitzarà mitjançant un
transformador de corrent, aquest corrent passarà per un convertidor continuacontinua que reduirà el voltatge fins a 5V, i així alimenta tots els diferents
elements digitals