
En el laboratorio se trabajó con un placa Arduino UNO, las especificaciones técnicas están en el siguiente link :(https://arduino.cl/arduino-uno/))

1) Encender y apagar un led.

El primer circuito que se armó consistió de : 
* Un led
* Una resistencia
* Cables

Se propuso el siguiente diagrama eléctrico:
[Diagrama 1](https://github.com/Martin-Mesias/Laboratorio-N-2-de-Robotica/blob/master/prende%20y%20apaga%20led.png)

Una vez hecha las conexiones se procede a crear el código en la interfaz de Arduino, para ello se ha de dirigir a archivos, luego a ejemplos, basics y finalmente a Blink, se abrirá unas lineas de código predeterminadas que permiten encender el led, pero se ha de definir que pin se usó como salida, ademas se modificarán los tiempos de delay para poder apreciar de mejor manera el encendido y apagado del led.

El código de este diagrama y sus comentarios están en el siguiente link: [Código 1](https://github.com/Martin-Mesias/Laboratorio-N-2-de-Robotica/blob/master/Codigo_1_enciende_y_apaga_led_.ino)

2) Variar la intensidad de un led (ciclo for).

El segundo circuito que se armó consistió de : 
* Un led
* Una resistencia
* Cables

Se propuso el siguiente diagrama eléctrico:
[Diagrama 2](https://github.com/Martin-Mesias/Laboratorio-N-2-de-Robotica/blob/master/ciclo%20for%20in.png)

Solo se ha de modificar el código anterior, puesto que se han de usar los mismos materiales, para hacer que el led varié su intensidad de forma automática se ha de usar el ciclo for, para el primer ciclo se le entrega un valor inicial de cero, el
cual se ha de incrementar hasta el valor máximo(255), que es donde el led alcanza el tope de brillo, a partir de ese punto se debe salir del primer ciclo e ingresar al segundo que inicia de un valor máximo(255) y se decremento hasta 0 volviendo así al primer ciclo y así sucesivamente.

El código de este diagrama y sus comentarios están en el siguiente link: [Código 2](https://github.com/Martin-Mesias/Laboratorio-N-2-de-Robotica/blob/master/Brillo_Led_Ciclo_for.ino)

3) Variar la intensidad de un led (Potenciometro).

El segundo circuito que se armó consistió de : 
* Un led
* Una resistencia
* Cables
* Un potenciómetro

Se propuso el siguiente diagrama eléctrico:
[Diagrama 3](https://github.com/Martin-Mesias/Laboratorio-N-2-de-Robotica/blob/master/Potenciometro.png)

Para este objetivo se ha de usar un potenciómetro que permite en términos simples dividir el voltaje manualmente, al momento de armar el código se ha de tener en cuenta que para leer el valor del potenciómetro se usará analogRead, cuyo rango de lectura es de 0 a 1023 y para usar este valor en analogWrite se ha de dividir el valor en 4, ya que analogWrite solo permite valores entre 0 y 255.

El código de este diagrama y sus comentarios están en el siguiente link:[Código 3](https://github.com/Martin-Mesias/Laboratorio-N-2-de-Robotica/blob/master/Brillo_Led_potenciometro.ino)

Durante la experiencia surgieron preguntas acerca de los componentes utilizados, las cuales fueron:

1.¿Que es un led, como funciona y potencia de funcionamiento?


2.¿Que es la velocidad reloj?
