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

