###  Enunciat Pràctica 1:
Mostrar un únic dígit (4 bits en binari) a través del sistema de 4 displays 7-segments multiplexats de la training FPGA-UdL amb selecció de velocitat de refresc /multiplexació dels displays.


###  Connexions a la placa de training FPGA-UdL:
## Introducció del digit:
Per poder introduir el digit s'ha de fer mitjançant la placa de training FPGA-UDL. Per això utilitzem el DIP Switch B de forma que el digit en binari (x3,x2,x1,x0) quedara en funció del valor que nosaltres assignem als 4 polsadors del DIP Switch B quedant d'aquesta forma (D7,D6,D5,D4).

- D4 <-- 1B  
- D5 <-- 2B  
- D6 <-- 3B  
- D7 <-- 4B  

## Selecció del clock:
Per seleccionar la velocitat del rellotge s'utilitza un nombre de 2 bits binaris, que s'utilitzara per a poder multiplexar les velocitats de clock. Aquestos dos bits s'introdueixen mitjançant els push_button D i C, de forma que el nombre de selecció en binari serà (D13,D12).

## Conexions als displays:
La sortida O[3..0] es treu pels pins D8, D9, D10 i D11 de la FPGA i llavors es connecten a l'entrada del xip 4511

- D8 --> B0    
- D9 --> B1  
- D10 --> B2  
- D11 --> B3  

## Realització de la pràctica:
Primer de tot, per evitar tenir que realitzar tantes conexions, treballarem amb un bus de 4 bits que contindra el digit que nosaltres em introduit mitjançant la FPGA. Aquest bus de 4 bits s'obte de la llibreria amb el nom de"Agregador Bus" però es pot dissenyar manualment mitjançant codi Verilog. Aquest agregador Bus esta programat de la seguent forma:

![](https://github.com/mrpss1234/proba/blob/master/Captura.PNG)
