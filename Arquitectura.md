***
# Periféricos

+ ADC: Un convertidor análogo a digital (ADC) es un dispositivo que convierte una cantidad física continua (usualmente voltaje) a un número digital que representa la amplitud de dicha cantidad.
En el caso de este proyecto es necesario usar dos ADC. El primero se encarga de leer la información (Temperatura) que está proporcionando el sensor. El otro lee la información del detector de lus (Foto detector) para ver la potencia que se está recibiendo del sensor FBG.

+ PWM: La Modulación con Pulsos (PWM) es una técnica usada para transformar un mensaje en ciclo útil de una señal cuadrada. Aunque esta técnica de modulación se puede utilizar para codificar información para transmistirla, su uso principal es controlar las fuentes de alimentación y los dispositivos eléctricos, como motores.
En el caso de este proyecto de utiliza un PWM para variar la potencia del ventilador; de modo que 0% de PWM es mínima potencia en el ventilador y 100% de PWM es máxima potencia.

+ SPI: (Serial Peripheral Interface) es un protocolo de comunicación. Se conforma de una línea de reloj, dato entrante, dato saliente y un pin de chip select, que conecta o desconecta la operación del dispositivo con el que uno desea comunicarse. Este periférico es utilizado para operar la fuente del LASER conectado a la Fibra Óptica.