#  Enunciat Pràctica 1:
Mostrar un únic dígit (4 bits en binari) a través del sistema de 4 displays 7-segments multiplexats de la training FPGA-UdL amb selecció de velocitat de refresc /multiplexació dels displays.


#  Connexions a la placa de training FPGA-UdL:
## Introducció del digit:
Per poder introduir el digit s'ha de fer mitjançant la placa de training FPGA-UDL. Per això utilitzem el DIP Switch B de forma que el digit en binari (x3,x2,x1,x0) quedara en funció del valor que nosaltres assignem als 4 polsadors del DIP Switch B quedant d'aquesta forma (4B,3B,2B,1B).
Ara que ja tenim configurada la introducció del digit, falta conectar els pins (4B,3B,2B,1B) amb les entrades que volem utilitzar a la FPGA que en el nostre cas son (D4,D5,D6,D7).

### Les conexions es fan tal i com indica la seguent imatge:
- D4 <-- 4B  
- D5 <-- 3B  
- D6 <-- 2B  
- D7 <-- 1B  

![](https://github.com/mrpss1234/proba/blob/master/entrades.png)

## Conexions per la selecció del clock:
Per seleccionar les diferents velocitats del rellotge utilitzarem un nombre de 2 bits, que estara format per els estats en els que estiguin els push_buttons D i C.
Aquestos dos push_Button podran variar entre el estat 0(ningu l'apreta) i l'estat 1 (l'estan apretant) i formar quatre possibles combinacions, que ens indicaran quina velocitat volem seleccionar.
Un cop tenim conectat els dos push_Buttons, falte portar aquesta senyal de control als pins que nosaltres em indicat que utilitzarem a la nostra FPGA, en aquest cas els pins D12 , D13 i els conectarem amb els push_button tal i com indica la seguent imatge.

- D12 <-- PUSH_D  
- D13 <-- PUSH_C

![](https://github.com/mrpss1234/proba/blob/master/clock.png)

## Selecció del display a mostrar:

Ja que en la pràctica ens demana que anem mostran el digit per els diferents displays, haurem de poder controlar quin idsplay volem que estigui actiu. Per poder fer aixo, la fpga disposa de 4 entrades (7S_B,7S_C,7S_D,7S_E) on cadascuna d'aquestes entrades controla un transistor que activa o desactiva el seu corresponent display.
Per anar variant entre els 4 displays, en aquesta pràctica s'ha obtat per controlar quin display s'activara mitjançant un nombre de 2 bits que estara generat per un flip-flop D. Aquest nombre podra ser entre 0 i 3, sent 00-01-10-11 en binari.
Aquest nombre anira cambiant entre els seus posibles valors de forma sequencial amb cada pulsacio del clock i a cada possible valor anira assignat un display que haura d'encendre.

Per generar el numero de selecció de display, s'utilitzara un flip-flop D, amb el clock que nosaltres haguem seleccionat al apartat anterior. El seu esquema es aquet:
![](https://github.com/mrpss1234/proba/blob/master/flip.PNG)

Aquest flip-flop esta dissenyat perque vagi treient com a sortida la sequencia 00-01-10-11 amb la velocitat del clock introduit.
Un cop tinguem el numero de selecció (Z1,Z0) de display en binari, s'utilitzaran una serie de portes logiques per activar segons cada estat de la sequencia un display diferent tal i com indica a la seguent imatge:
![](https://github.com/mrpss1234/proba/blob/master/control.PNG)

Quan el numero equival al 00 (Z1=0,Z0=0), indicara que volem activar la entrada 7S_E del display, per lo tant necessitarem 2 portes NOT per a transformar el 00 a 11 i activar el transistor amb una porta AND.

| Z1  | Z0 | DISPLAY | 
| ----- |---- | ------- |
| 0 | 0 | 7S_E |
| 0 | 1 | 7S_D |
| 1 | 0 | 7S_C |
|1  | 1 | 7S_B |


Les conexions a la FPGA queden de la seguent forma:
![](https://github.com/mrpss1234/proba/blob/master/display.png)





## Conexions als displays:
La 
La sortida O[3..0] es treu pels pins D8, D9, D10 i D11 de la FPGA i llavors es connecten a l'entrada del xip 4511

- D8 --> B0    
- D9 --> B1  
- D10 --> B2  
- D11 --> B3  
![](https://github.com/mrpss1234/proba/blob/master/salidas.png)

## Realització de la pràctica:
Primer de tot, per evitar tenir que realitzar tantes conexions, treballarem amb un bus de 4 bits que contindra el digit que nosaltres em introduit mitjançant la FPGA. Aquest bus de 4 bits s'obte de la llibreria amb el nom de"Agregador Bus" però es pot dissenyar manualment mitjançant codi Verilog. Aquest agregador Bus esta programat de la seguent forma:

![](https://github.com/mrpss1234/proba/blob/master/Captura1.PNG)

## Selecció del clock:
En aquesta pràctica ens demana mostrar el digit amb 4 velocitats diferents, es a dir que em de utilitzar 4 clocks diferents i anar variant entre ells. De totes les formes possibles que hi ha per fer això, en aquesta pràctica s'ha optat per seleccionar les diferents velocitats mitjançant un multiplexor de 4 a 1. Per fer-ho, es conecta els 4 clocks a les 4 possibles linies de sortida del multiplexor i es selecciona quina d'aquestes linies es vol treure pel multiplexor mitjançant els dos bits de selecció que s'introdueixen mitjançant la conexio amb la FPGA-UDL amb els pins (D13,D12).
D'aquesta manera la sortida quedara en funció del nombre binari "selecció"= (seleccio1, seleccio0).
###  Taula de la veritat selecció del clock:
| seleccio1  | seleccio0 | Sortida | 
| ----- |---- | ------- |
| 0 | 0 | CLK1 |
| 0 | 1 | CLK2 |
| 1 | 0 | CLK3 |
|1  | 1 | CLK4 |

###  Assignació de clocks a les entrades del multiplexor:
| CLKx  | Ix | 
| ----- |---- | 
| CLK1 | I0 | 
| CLK2 | I1 | 
| CLK3 | I2 | 
| CLK4  | I3 | 

### Diagrama conexions Icestudio

![](https://github.com/mrpss1234/proba/blob/master/Captura.PNG)

### Diagrama conexions Icestudio

La part vermella pertany al diagrama de generació de les variables de control Z1,Z0 i el control per seleccionar quin display s'ha d'iluminar.
La part groga pertany al procés per seleccionar el digit a introduir. El bloc de la imatge esta pensat per poder introduir 4 digits de 4 numeros binaris cada un i poder anar-los seleccionant mitjançant les variables de Z1,Z0.
Com a l'enunciat ens indica que nomes hem d'introduir un unic digit de 4 bits, nomes estara en funcionament un unic bus de dades, el XO[3,0].
Aquest digit en binari entrara com a I0 en els 4 multiplexors, de forma que a cada multiplexor hi haura un unic digit binari, es a dir, x3-x2-x1-x0 segons el multiplexor que toqui.
Amb la senyal de selecció Z1,Z0 com a selecció dels multiplexors, aquestos aniran treient els digits que corresponguin segons quin valor de selecció hi ha en aquell moment.
Ja que nomes em introduit un digit, quan selecció valgui un numero diferent de 00, els displays mostraran 0 ja que no hi ha cap altre numero conectat a les altres Ix del multiplexor.
Per tant, quedara aixi:
| Z1  | Z0 | Sortida Mux | 
| ----- |---- | ------- |
| 0 | 0 | x3,x3,x2,x0 |
| 0 | 1 | 0,0,0,0 |
| 1 | 0 | 0,0,0,0|
|1  | 1 | 0,0,0,0 |

![](https://github.com/mrpss1234/proba/blob/master/blog12.PNG)













## Decodificador 7-SEGMENT:
Per a poder mostrar el nostre digit amb binari per un display necessitem abans un decodificador de 7 segments per a que ens transformi el nostre nombre de 4 bits amb un de 7 per a poder-lo conectar al display.
Per a entendre el funcionament del decodificador 7-seg primer de tot em de fer la taula de la veritat amb elc nombre que volem que es mostri i les sortides del decodificador que s'han de activar per a que aquestes formin el numero al display. La taula de la veritat queda tal que aixi: 
![](https://github.com/mrpss1234/proba/blob/master/figura%202-min.png)

Com es pot observar a la imatge, cada numero fa que diferents segments del display s'activin, de forma que necessitarem realitzar 7 mapes de Karnaugh per als diferents segments del display que s'han de activar. Els mapes de Karnaugh queden de forma:
![](https://github.com/mrpss1234/proba/blob/master/figura%203-min.png)

I el esquema de conexions que s'hauria de fer quedaria:
![](https://github.com/mrpss1234/proba/blob/master/figura%204-min.PNG)
