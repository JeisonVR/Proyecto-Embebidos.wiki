***
Se realiza un barrido controlado de la temperatura de la "Cámara de Caracterización" y se registra el comportamiento del sensor. Adicionalmente se registra la potencia de un detector de luz conectado a la fibra óptica obteniendo información de la respuesta del sensor a la temperatura.

![red](https://user-images.githubusercontent.com/22533525/33242506-24d9e2fa-d2a4-11e7-999b-fa7f6b859a09.png)

* Especificaciones del sistema
    * Funciones
        * Procedimiento
    * Restricciones
    * Antecedentes
    * Elementos del sistema
        * Recámara de caracterización
            * Sensor
            * Actuadores
                * Resistencias de Potencia
                * Ventilador
        * Placa de Desarrollo
        * Alimentación


## Especificaciones del sistema

### Funciones

El dispositivo permite caracterizar la responsividad (Curva Potencia vs Temperatura) de cualquier sensor FBG. Para esto la Cámara de Caracterización de Temperatura está diseñada de forma que es fácil colocar el sensor en la posición para realizar las mediciones.
#### Procedimiento
+ Es necesario que se abra la tapa superior del dispositivo.
+ A continuación se abre el tubo de material PVC, por la parte donde se encuentra el ventilador.
+ Se coloca el sensor FBG, entre las resistencias cerca al sensor.
+ Se cierra el tubo.
+ Se cierra la caja de caracterización. 

### Restricciones
Debido a que la Cámara de caracterización usa resistencias de potencia, las mediciones se realizan a intervalos relativamente largos de tiempo, pudiendose demorar unos cuantos minutos. Además el calentamiento de las resistencias no es uniforme, lo que hace que se pueda gastar más tiempo en llegar a determinada temperatura.

### Antecedentes

[Validación de sensores basados en redes de difracción de bragg (fbgs) para deformación y temperatura.](http://www.scielo.org.co/pdf/itec/v11n2/v11n2a07.pdf)
Universidad Nacional de Colombia
Universidad Politécnica de Valencia
*Resumen:* Se determinaron los coeficientes característicos para redes de difracción de Bragg simples; usadas como sensores de  deformación y temperatura en estructuras metálicas. Diferentes experimentos fueron realizados para establecer la relación entre la longitud de onda filtrada por una red de difracción simple y la temperatura y deformación a las cuales es sometida la fibra óptica. Se compara el desempeño de los sensores ópticos contra sensores eléctricos  convencionalmente usados, bajo condiciones normales de operación de las estructuras metálicas. Se obtuvo el valor de la relación constante para valores de temperatura de 20°C a 70°C y de deformación en un rango de cero a 1800 με . Se obtuvo una mayor velocidad de respuesta en los sensores ópticos  FBG  frente  a  galgas  extensiométricas  o  termopares. Los sensores FBG muestran un mayor rango de funcionamiento  en  pruebas  de  deformación  destructivas.

### Elementos del sistema
* Cámara de Caracterización:

El sistema se compone básicamente de 3 etapas. En la primera un LASER envía una señal (Luz) a través de un cable de Fibra Óptica hacia la Cámara de Caracterización de Temperatura donde se reflejará una parte. Esta parte de luz reflejada llega al Circulador que permite desviar la luz hacia un detector (Fotodetector) para medir la potencia y posteriormente obtener la gráfica de interés, Potencia vs. Temperatura.

![red](https://user-images.githubusercontent.com/22533525/33242500-1e960f18-d2a4-11e7-8250-b4a9aa32e0fc.png)

* Cámara de Caracterización:

Dentro de la cámara de Caracterización se procederá a controlar la temperatura del ambiente haciendo uso de resistencias de potencia (Para aumentar la temperatura) y un ventilador (Para disminuir la temperatura). La cámara se aisla termicamente usando un recubrimiento de poliestireno expandido (Más conocido en Colombia como ICOPOR), para evitar que factores externos modifiquen la medición..

![red](https://user-images.githubusercontent.com/22533525/33242510-2c0b4af0-d2a4-11e7-8f74-8dff54bb18ec.png)

   + Sensor:
Se utiliza el sensor de temperatura LM35 que tiene una precisión calibrada de 1 °C. Su rango de medición abarca desde -55 °C hasta 150 °C. La salida es lineal y cada grado Celcius equivale a 10 mV. Para mayor información, consultar la Hoja de Datos (Datasheet): [LM35](http://www.ti.com/lit/ds/symlink/lm35.pdf)

![](https://user-images.githubusercontent.com/22533525/33242508-2817c932-d2a4-11e7-90f9-e6b167444209.png)

Dentro de sus características están:
* Tiene un rango de temperatura de -55 °C a 150 °C.
* Opera con alimentación de 4 a 30 Voltios (La placa de desarrollo tiene salidas de 5 V).
* Cuenta con una salida serial (1-wire).

   + Actuadores:
       - Resistencias de Potencias: Son elementos con la forma de tizas blancas duras, que se oponen al paso de corriente. Cuando la corriente es alta, disipan energía en forma de calor. Debido a esta característica, se utilizan para aumentar la temperatura en la Cáma de Caracterización.

       - Ventilador: Se utiliza un ventilador alimentado por 12 voltios de 18 vatios de potencias, para disminuir la temperatura de la Cámara de Caracterización. 

* Placa de desarrollo: Se utiliza una placa que integra un microcontrolador STM32F100 y una Onion Omega 2+. La Onion Omega 2+ es un computador Linux diseñado especificamente para contruir aplicaciones cenectadas por Hardware. Para utilizar esta placa se utiliza el entorno de desarrollo ChibiOs.

* Alimentación: Para alimentar el sistema se utiliza el cargador de un computador que proporciona un voltaje de 19 voltios y una corriente máxima de 4 amperios.