SESIÓN 1

# Estudio del Arduino Mega 2560 (microcontrolador, interrupciones, e/s digital, pwm, uarts, IIc) y el  cableado entre el resto de dispositivos.
___ 

## Estudio inicial.

Para comenzar con el estudio del arduino Mega 2560, partiré de la observación de este, distinguiendo las distintas partes que tiene. Tras haber identificado cada una de sus partes realizaré un estudio acerca del funcionamiento de cada una de ellas.

Para el estudio recurriré al pinout del arduino Mega 2560, y a su datasheet.


![image](https://github.com/user-attachments/assets/05bbc591-64b4-4776-8abf-1e0d4af845be)


En ellas se identifican como partes principales del arduino Mega2560, y características de estos: 
----
Microcontrolador: ATmega2560

Tensión de alimentación: 5V

Tensión de entrada recomendada: 7-12V

Límite de entrada: 6-20V

54 entradas y salidas digitales :

				* 15 PWM

				* 4 puertos seriales por hardware

				* Cristal 16MHz

				* Conexión USB

				* Conector de alimentación

				* Conector ICSP

				* Botón de reset

Entradas analógicas: 16

Corriente máxima por pin: 40 mA

Corriente máxima para el pin 3.3V: 50 mA

Memoria flash: 256 KB

SRAM: 8 KB

EEPROM: 4 KB

Velocidad de reloj: 16 MHz

Dimensiones:  101.52 mm x 53.3 mm

Peso: 37 gramos

Pines para interrupciones.
----


Para que el arduino funcione hemos de alimentarlo dentro del rango requerido. Si la fuente de voltaje que disponemos para alimentar el arduino es mayor a la que es capaz de asimilar, se recurrirá a divisores de corriente.

Como se puede observar, el arduino tiene una corriente máxima pequeña, así que en el caso de requerir más corriente para el funcionamiento de un dispositivo externo, se puede recurrir a un transistor o a un relé. 


___ 

## Funcionamiento de las partes del ArduinoMega2560.

1. *Microcontrolador ATmega2560* : su función es procesar la lógica necesaria para realizar cada una de las tareas que se han programado: lee las entradas, ejecuta el código, se comunica con otros dispositivos, genera señales y gestiona interrupciones. Lo llaman el cerebro del Arduino.

2. *Pines*, cabe distinguir entre pines de entrada (digitales, analógicos), pines de salida (digital, pwm) y pines asociados a interrupciones. Cabe destacar que los pines asociados a interrupciones pueden coincidir con pines de salida y según como los asociemos funcionará de una manera u otra.

----
Pines de entrada: permiten que el microcontrolador lea las señales externas. Es decir, si queremos que el piero detecte alguna señal externa, como un movimiento, deberemos conectar un sensor de movimiento a nuestro pin de entrada. Esta información será leida y luego más tarde por el microprocesador.
A las entradas digitales conectaremos sensores como botones, que solo lean si están activados o desactivados con valores 0 (LOW) y 1 (HIGH).
Mientras que si queremos trabajar con sensores que trabajen dentro de un rango de valores, como podría ser un sensor de temperatura, hemos de conectarlo a una pin de entrada analógica.
Esto puede ser posible debido a que el arduino incorpora conversores analógico - digitales que trasforman el valor del voltaje leido a un valor digital. El rango de valores comprende  0 a 1023, donde 0 corresponde a 0V y 1023 a 5V.

Conclusión: si una salida PWM queremos que tenga una entrada física esa entrada debe 	estar conectada a un pin de entrada analógica que mediante un conversor a/d convertirá la 	señal en digital para ser leida y procesada por el microprocesasdor.

Pines de salida:  Dan lugar a una acción, es decir, si pretendemos que nuestro piero encienda 	un led, o mueva un motor, la conexión a dicho led o dicho motor, debe ir a un pin de salida.
- Conexión pwm: También generará una respuesta, pero esta vez con modulación de ancho 	de pulso, se realizará una conexión pwm cuando queramos regular la intensidad de un led, o 	controlar la velocidad de un motor.

La diferencia entre los pines de salidas y los pines PWM es que mientras las salidas toman 	valores 0% o 100%,  los pines PWM tomaran valores regulados por ejemplo  0% 25 % 	50% 	75% 100%.

----

3.*Memoria flash*: 256 KB -- > Aquí se guarda el programa el sketch que se carga desde el IDE.

4.*SRAM*: 8 KB -- > Almacena las variables y datos temporales que el programa ejecuta.

5.*EEPROM*: 4 KB --> Los datos se conservan al apagar el Arduino, y se pueden modificar en cualquier momento.

Velocidad de reloj: 16 MHz --> es la velocidad a la que funciona el reloj del microprocesador.
16 millones de ciclo por segundo. Es rápido para las tareas de control que realizaremos en clase, pero lento en comparación con un microprocesador de un ordenador actual. 

___ 

## Conclusión para el debate de expertos.

*Pregunta 1. ¿Cuales son las partes y características físicas de un Arduino Mega 2560?*

Microcontrolador: ATmega2560
Tensión de alimentación: 5V
Tensión de entrada recomendada: 7-12V
Límite de entrada: 6-20V
Pines digitales: 54 (14 con PWM)
Entradas analógicas: 16
Corriente máxima por pin: 40 mA
Corriente máxima para el pin 3.3V: 50 mA
Memoria flash: 256 KB
SRAM: 8 KB
EEPROM: 4 KB
Velocidad de reloj: 16 MHz
Dimensiones:  101.52 mm x 53.3 mm
Peso: 37 gramos

*Pregunta 2. ¿Qué puedo hacer si necesito más corriente en un dispositivo de la que puede suministrarme el arduino, 40mA según máxima corriente por pin?*
En el caso de requerir más corriente, se puede recurrir a un transistor o a un relé. 

*Pregunta 3. ¿Que son las interrupciones?*
Son aquellas acciones que definimos para que interrumpan el curso natural del programa ante un estimulo externo que debe ser accionado.

Por ejemplo: Configuramos un programa que active el motor del piero y vaya en linea recta.
Si sigue el curso del programa, en el caso de que el piero encuentre un obstaculo, este se chocaría.
Para que no ocurra, configuramos una interrupción que haga que en el caso que el piero encuentre un objeto delante, gire, y por tanto, deje de seguirse el curso natural del programa.

*Pregunta 4. ¿Qué tipos de interrupciones hay y a que pines van conectadas?*
·  Interrupciones Externas: Son interrupciones generadas por dispositivos externos al arduino, como pueden ser un sensor un teclado, un botón, en el momento que hay un cambio en ellas de high a low o viceversa, se ejecuta la interrupción según esta esté configurada.

INT0: Pin digital 2
INT1: Pin digital 3
INT2: Pin digital 21
INT3: Pin digital 20
INT4: Pin digital 19
INT5: Pin digital 18
INT6: Pin digital 17
INT7: Pin digital 16

·  Interrupciones de Temporizador: Son interrupciones generadas por el temporizador (reloj) del arduino, cada cierto tiempo o para cierto tiempo, se ejecuta una interrupción independientemente de los estimulos externos que pueda haber. 


·  Interrupciones de Comunicación (UART, SPI, I2C): Estas interrupciones son generadas por los periféricos de comunicación y permiten manejar datos de comunicación en serie.

UART (Serial): RX0 (Pin 0), TX0 (Pin 1)
UART (Serial1): RX1 (Pin 19), TX1 (Pin 18)
UART (Serial2): RX2 (Pin 17), TX2 (Pin 16)
UART (Serial3): RX3 (Pin 15), TX3 (Pin 14)
SPI (Serial Peripheral Interface): MOSI (Pin 51), MISO (Pin 50), SCK (Pin 52)
I2C (Inter-Integrated Circuit): SDA (Pin 20), SCL (Pin 21)

*Pregunta 5. ¿Qué es el microcontrolador?* 

Su función es procesar la lógica necesaria para realizar cada una de las tareas que se han programado: lee las entradas, ejecuta el código, se comunica con otros dispositivos, genera señales y gestiona interrupciones. Lo llaman el cerebro del Arduino.

*Pregunta 6. ¿Para que sirven los pines de entradas y los de salida?*

Pines de entrada: permiten que el microcontrolador lea las señales externas. Es decir, si queremos que el piero detecte alguna señal externa, como un movimiento, deberemos conectar un sensor de movimiento a nuestro pin de entrada. Esta información será leida y luego más tarde por el microprocesador.

Pines de salida:  Dan lugar a una acción, es decir, si pretendemos que nuestro piero encienda un led, o mueva un motor, la conexión a dicho led o dicho motor, debe ir a un pin de salida.


*Pregunta 7. ¿Qué diferencia hay entre los pines analógicos y digitales?*

Entradas
- A las entradas digitales conectaremos sensores como botones, que solo lean si están activados o desactivados con valores 0 (LOW) y 1 (HIGH).

- Mientras que si queremos trabajar con sensores que trabajen dentro de un rango de valores, como podría ser un sensor de temperatura, hemos de conectarlo a una pin de entrada analógica.
Esto puede ser posible debido a que el arduino incorpora conversores analógico - digitales que trasforman el valor del voltaje leido a un valor digital. El rango de valores comprende  0 a 1023, donde 0 corresponde a 0V y 1023 a 5V.

Salidas 
-Salida digital: Acepta el valor de 1 y de 0, es decir abierto o cerrado, se ejecuta una acción o no se ejecuta.
- Conexión pwm: generará una respuesta con  modulación de ancho o de pulso, la respuesta tendrá un rango mayor de valores .
Se realizará una conexión pwm cuando queramos regular la intensidad de un led, o controlar la 	velocidad de un motor.

*Pregunta 8. ¿Qué puedo hacer si el voltaje máximo del arduino es menor que la fuente de voltaje que yo poseo?*

Utilizar divisores de tensión a la entrada del arduino.

*Pregunta 9. ¿En qué se diferencian las memorias del microprocesador?*

Memoria flash: 256 KB -- > Aquí se guarda el programa el sketch que se carga desde el IDE.
SRAM: 8 KB -- > Almacena las variables y datos temporales que el programa ejecuta.
EEPROM: 4 KB --> Los datos se conservan al apagar el Arduino, y se pueden modificar en cualquier momento.

*Pregunta 10. ¿Qué es la velocidad de reloj?* 

Velocidad de reloj: 16 MHz --> es la velocidad a la que funciona el reloj del microprocesador.
16 millones de ciclo por segundo. Es rápido para las tareas de control que realizaremos en clase, pero lento en comparación con un microprocesador de un ordenador actual.  Podriamos medir el tiempo de la gestión de tareas que hemos de realizar con diferentes cálculos, pero no será necesario ya que para las tareas de control que se realizarán en el aula 16MHz es suficiente.

___

# Bibliografía


https://lab.bricogeek.com/tutorial/guia-de-modelos-arduino-y-sus-caracteristicas/arduino-mega-2560


https://store.arduino.cc/en-es/products/arduino-mega-2560-rev3

https://www.arduino.cc/

https://www.arduino.cc/reference/es/





