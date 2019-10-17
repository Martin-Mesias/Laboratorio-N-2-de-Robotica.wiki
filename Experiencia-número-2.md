
En el laboratorio se trabajó con un placa Arduino UNO, las especificaciones técnicas están en el siguiente link :(https://arduino.cl/arduino-uno/))

1) Encender y apagar un led.

El primer circuito que se armó consistió de : 
* Un led
* Una resistencia
* Cables

Se propuso el siguiente diagrama eléctrico:
[Diagrama 1](https://github.com/Martin-Mesias/Laboratorio-N-2-de-Robotica/blob/master/prende%20y%20apaga%20led.png)

Una vez hecha las conexiones se procede a crear el código en la interfaz de Arduino, para ello se ha de dirigir a archivos, luego a ejemplos, basics y finalmente a Blink, se abrirá unas lineas de código predeterminadas que permiten encender el led, se define que pin se usó como salida, ademas se modificarán los tiempos de delay para poder apreciar de mejor manera el encendido y apagado del led.

El código de este diagrama y sus comentarios están en el siguiente link: [Código 1](https://github.com/Martin-Mesias/Laboratorio-N-2-de-Robotica/blob/master/Codigo_1_enciende_y_apaga_led_.ino)

2) Variar la intensidad de un led (ciclo for).

El segundo circuito que se armó consistió de : 
* Un led
* Una resistencia
* Cables

Se propuso el siguiente diagrama eléctrico:
[Diagrama 2](https://github.com/Martin-Mesias/Laboratorio-N-2-de-Robotica/blob/master/ciclo%20for%20in.png)

Solo se ha de modificar el código anterior, puesto que se usaron los mismos materiales, para hacer que el led varié su intensidad de forma automática se usó el ciclo for, para el primer ciclo se le entrega un valor inicial de valor igual a cero, el cual se incrementó hasta el valor máximo(255), que es donde el led alcanza el tope de brillo, a partir de ese punto se debe salir del primer ciclo e ingresar al segundo que inicia de un valor máximo(255) y se decrementa hasta 0, volviendo así, al primer ciclo, esto se repite sucesivamente.

El código de este diagrama y sus comentarios están en el siguiente link: [Código 2](https://github.com/Martin-Mesias/Laboratorio-N-2-de-Robotica/blob/master/Brillo_Led_Ciclo_for.ino)

3) Variar la intensidad de un led (Potenciómetro).

El segundo circuito que se armó consistió de : 
* Un led
* Una resistencia
* Cables
* Un potenciómetro

Se propuso el siguiente diagrama eléctrico:
[Diagrama 3](https://github.com/Martin-Mesias/Laboratorio-N-2-de-Robotica/blob/master/Potenciometro.png)

Para este objetivo se ha de usar un potenciómetro, que permite, en términos simples, dividir el voltaje de forma manual. Al momento de armar el código se ha de tener en cuenta que para leer el valor del potenciómetro se usará analogRead, cuyo rango de lectura es de 0 a 1023 y para usar este valor en analogWrite se ha de dividir el valor en 4, ya que analogWrite solo permite valores entre 0 y 255.

El código de este diagrama y sus comentarios están en el siguiente link:[Código 3](https://github.com/Martin-Mesias/Laboratorio-N-2-de-Robotica/blob/master/Brillo_Led_potenciometro.ino)

Durante la experiencia surgieron preguntas acerca de los componentes utilizados, las cuales fueron:

1.¿Que es un led, como funciona y potencia de funcionamiento?

Un led es un diodo, por lo que solamente permite el paso de la corriente eléctrica en un único sentido, en el sentido en que su conexión permite pasar la corriente se comporta como un interruptor cerrado y en el sentido contrario de conexión, como un interruptor abierto. Consta de dos terminales (ánodo y cátodo), la conexión mas larga corresponde al positivo y la mas corta al negativo. Para que pase la corriente y emita luz se debe conectar la patilla larga al polo positivo y la corta al negativo. En caso contrario la corriente no pasará y no emitirá luz.

Funcionamiento del Diodo Emisor de Luz (LED)
Cuando la electricidad pasa a través de un diodo, los átomos de uno de los materiales (contenido en un chip-reflector) son excitados a un mayor nivel. Los átomos en el primer material retienen mucha energía y requieren liberarla. Esta energía libera electrones al segundo material dentro del chip-reflector y, durante esta liberación, se produce la luz.

En otras palabras, la electro luminiscencia se da cuando, estimulados por un diferencial de voltaje, las cargas eléctricas negativas (electrones) y las cargas eléctricas positivas, al combinarse entre sí, dan como resultado la liberación de energía en forma de fotones.

Los led trabajan a tensiones más o menos de 2V (dos voltios). Si queremos conectarlos a otra tensión diferente deberemos conectar una resistencia en serie con él para que parte de la tensión se quede en la resistencia y al led solo le queden los 2V.

2.¿Que es la velocidad reloj?

Al momento de seleccionar un modelo de Arduino, existen varios elementos a considerar, ya sea el numero de pines, micro controlador, parámetros de voltaje y corriente , velocidad reloj, esta última en dispositivos basados en microcontroladores/microprocesadores debe ser cuantificada, para ello necesitan un oscilador que les permita llevar a cabo las tareas en tiempo de ejecución. Este oscilador es el responsable del conteo del tiempo. Entre más alta sea la frecuencia de oscilación, contaremos con un procesamiento más rápido de la información.(Los Arduinos normalmente trabajan en 16 MHz, aunque esto no es una regla).

3.¿Que es un oscilador de cristal?

Un oscilador de cristal es un oscilador electrónico que utiliza la resonancia mecánica de un cristal vibratorio de material piezoeléctrico para crear una señal eléctrica con una frecuencia precisa.​ Esta frecuencia se utiliza comúnmente para controlar el tiempo, como en los relojes de cuarzo, para proporcionar una señal de reloj estable para circuitos integrados digitales y para estabilizar las frecuencias de los transmisores y receptores de radio. El tipo más común de resonador piezoeléctrico utilizado es el cristal de cuarzo, por lo que los circuitos osciladores que los incorporan se conocieron como osciladores de cristal.