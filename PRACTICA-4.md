![](https://github.com/mrpss1234/proba/blob/master/images/P4_1.PNG)


![](https://github.com/mrpss1234/proba/blob/master/images/P4_2.PNG)


![](https://github.com/mrpss1234/proba/blob/master/images/PR4__3.PNG)

![](https://github.com/mrpss1234/proba/blob/master/images/PR4__4.PNG)

# Realització Pràctica 4:

## Carrega de dades:

Per a realitzar la carrega dels 8 bits del puk o dels 4 bits del codi segons el mode de funcionament en el que estiguem no podem fer-ho únicament amb portes lògiques, en aquests casos fa falta un registre de desplaçament, en aquest cas un registre de desplaçament de carrega en paral·lel.

## Registres de desplaçament:

Un registre de desplaçament es un circuit digital seqüencial (es a dir, que els valors de les seves sortides depenen de les entrades i dels seus valors anteriors) consistent en una sèrie de biestables, normalment aquest biestables son de tipus D, connectats en cascada, que funcionen de manera síncrona amb la mateixa senyal de rellotge. Segons les connexions entre els biestables del registre es pot aconseguir un desplaçament cap a l’esquerra o cap a la dreta de la informació emmagatzemada.
Cal destacar que desplaçar cap a la dreta un conjunt de bits equival a multiplicar per dos i desplaçar cap a la dreta equival a dividir entre 2.
També existeixen registres bidireccionals, que poden funcionar en ambos sentits.
Depenent del tipus d’entrades i sortides, els registres de desplaçament es poden classificar com:
- Sèrie-Sèrie: Nomes són accessibles externament la entrada del primer flip-flop i la sortida de l’últim.
- Paral·lel-Sèrie: Són accessibles les entrades de tots els flips-flops però nomes la sortida de l’últim. Aquest tipus s’utilitza per convertir dades sèrie en paral·lel i a la inversa.
- Sèrie-Paral·lel: Al contrari que l’anterior, són accessibles totes les sortides dels flips-flops però només la primera entrada.
- Paral·lel-Paral·lel: Tant les entrades com les sortides son accessibles, s’utilitzen per càlculs aritmètics.

Aplicacions:

- Generador Pseudoaleatori
- Multiplicador en sèrie
- Registre de aproximacions successives
- Retardador de bits

## Introducció Codi PIN:

Un cop que el tècnic de l’operador de mòbil ha fixat mitjançant les senyals PukProg i CodeProg el mode I de funcionament s’ha introduir el codi PIN format per un nombre de 4 bits.
Per poder emmagatzemar el codi PIN s’utilitza un registre format per 4 biestables de tipus D connectats en cascada.
El valor del codi PIN introduit pel tècnic només es quedarà emmagatzemat al registre quan el valor de DATAIN serà de 0. Això provocarà que el codi PUK es quedi gravat al sistema.
Per controlar que el codi es quedi emmagatzemat quan l’operari esta en el mode 1, controlem la senyal de rellotge del registre amb una porta AND de 3 entrades, assegurant-nos que només funcionarà aquest registre quan el valor de les senyals PukProg i CodeProg siguin “0,1” respectivament i DATAIN generi un 0.

![](https://github.com/mrpss1234/proba/blob/master/images/CODEPIN.png)

## Introducció del Puk:
El Puk que volem introduir és un nombre binari que esta format per 8 bits, per tant necessitarem construir un registre per poder emmagatzemar el seu valor quan el operari estigui en Mode 2
Per realitzar-ho, construirem el registre mitjançant 8 flip-flops connectats en cascada, on el seu valor D per cada flip-flop serà el corresponent dígit en binari del Puk.
Volem que el codi Puk nomes quedi enregistrat com ens diu el enunciat quan el valor de PukProg sigui “1” i CodeProg sigui “0”. Per tant, mitjançant lògica binaria connectem aquestes dos entrades (PukProg i CodeProg) mitjançant una porta AND de 3 entrades.
Quan el operari premi el polsador de DATAIN, la senyal activarà la porta AND i arribarà un 1 a la senyal de rellotge del registre, de manera que el bit assignat a cada flip-flop quedarà enregistrat.

![](https://github.com/mrpss1234/proba/blob/master/images/CODEPUK.png)