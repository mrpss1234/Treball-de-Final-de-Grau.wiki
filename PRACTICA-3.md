
# Enunciat:
 L’objectiu d’aquesta pràctica és dissenyar un circuit seqüencial amb entrades i sortides
utilitzant flip-flops.
ESTUDI PREVI
Es vol dissenyar un circuit seqüencial que controli els caràcters a visualitzar en un display
de 7 segments


![](https://github.com/mrpss1234/proba/blob/master/PR3.PNG)

El circuit té un funcionament síncron amb una entrada de rellotge CLK i una entrada de
control P que governa la seqüencia de caràcters a visualitzar en el display de 7 segments.
• Quan l’entrada P val 0 es visualitzarà la seqüencia EPS-EPS-EPS-EPS-.......
• Quan l’entrada P val 1 apareixerà al display la seqüència de caràcters UdL-UdLUdL-........  

![](https://github.com/mrpss1234/proba/blob/master/PR32.PNG)

El sistema també disposa d’una entrada R (reset) asíncrona que permet aturar la seqüència en qualsevol instant.

# Realització de la pràctica:
Aquesta pràctica té moltes maneres de dur-se a terme. En aquest cas la forma de generar les lletres en sequencia E-P-S o U-D-L es fa mitjançant 4 possibles estats, que es generaran de forma sequencial mitjançant dos flip-flops JK.
Aquestos flip-flops generaran 4 possibles valors, que seran 00-01-10-11. Amb aquestos 4 posssibles estats mitjançant Karnaugh podrem activar els pins indicats per formar a cada estat la lletra que volem mitjançant portes logiques.

Les taules de la veritat seran:

| P | Q1 | Q0 |  a | b | c |  d | e | f | g |
| ----- |---- | ------- |------- |------- |------- |------- |------- |------- |------- |
| 0 | 0 | 0 | 1| 0 | 0 | 1 | 1 | 1 |0 |
| 0 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 1 |1 |
| 0 | 1 | 0 |1 | 0 | 1 | 1 | 0 | 1 |1 |
|0  | 1 | 1 |x | x | x | x | x | x |x |
| 1 | 0 | 0 |0 | 1 | 1 | 1 | 1 | 1 |0 |
| 1 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |0 |
| 1 | 1 | 0 |0 | 0 | 1 | 1 | 1 | 1 |0 |
|1  | 1 | 1 |x | x | x | x | x | x |x |

Fent Karnaugh i fican les entrades del display 7-segments en funcio de P, Q1, Q0 ens dona:
- A= (Q0'·P') + (P'·Q1')
- B=(Q1'·Q0) + (P·Q1')
- C= (Q1·Q0')·P' + (P·Q1')
- D=QO'+(P·Q1')
- E= (P·Q0') + Q1'
- F= Q0'+(P'·Q1')
- G= Q0 + P'
