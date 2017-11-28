***
# Índice
* Introducción
    * Descripción del sistema y su finalidad
    * Requisitos previos necesarios para usar el sistema
        * Conocimientos mínimos del usuario
        * Requisitos técnicos previos
            * Capacidades técnicas mínimas del equipo
            * Software asociado necesario
        * Mecanismo para acceder al sistema
* Instalación y configuración
* Principales funciones del sistema (Funciones básicas)
* Posibles errores o problemas que pueden surgir
* Preguntas frecuentes.
* Dónde encontrar más ayuda, y datos de contacto
***
## Introducción
aaaaaaaaaaaaaaaaaa
aaaaaaaaaaaaaaaa
aaaaaaaaaaaa
aaaaaaaaaaaa

## Descripción del sistema y su finalidad

Este proyecto consta de una recámara donde es posible depositar un sensor FBG de Fibra Óptica para caracterizar su Responsividad (Potencia vs Temperatura).
Usando comunicación wifi el usuario obtiene el comportamiento de la potencia óptica con el cambio en temperatura y tiempo. Los sensores FBG (Rejilla de fibra de Bragg) están diseñados para su uso en aplicaciones de medición e instrumentación. Basan su principio de funcionamiento en la variación de la longitud de onda que refleja dependiendo los cambios de temperatura o furza sobre el sensor. Estos sensores se encuentran dentro de tramos de Fibra Óptica.

## Requisitos previos necesarios para usar el sistema
### Conocimientos mínimos del usuario

El proyecto hace uso de sensores de Fibra Óptica por lo que en primer lugar es necesario tener las nociones básicas acerca de esta tecnología usada ampliamente en comunicaciones.

### ¿Qué es fibra óptica?
La fibra óptica se compone de filamentos de vidrio, aunque algunas veces se pueden encontrar de plástico. La forma de enviar información a través de la fibra óptica es a través de haces de luz, los cuales viajan dentro de ella. En telecomunicaciones, es el medio de transmisión más utilizado gracias a la gran capacidad que tiene de enviar información, ya que a través de un hilo de fibra óptica se pueden enviar millones de bits por segundo (bps) y acceder a servicios de manera simultánea con gran velocidad y calidad.

![](http://www.eluniversal.com.co/sites/default/files/201409/optical-fiber-ethernet-cable.jpg)

### ¿Por qué se usa?
Gracias a su composición, la fibra óptica permite adaptarse a diferentes tipos de condiciones geográficas, ya que el cable de fibra óptica es más liviano, lo cual permite una fácil instalación sobre redes de energía, viales y de gasoductos, entre otras, con importantes características técnicas para su funcionamiento, además, como es la inmunidad al ruido y a las interferencias electromagnéticas.

Para más información consultar el [ABC de la Fibra Óptica](http://www.mintic.gov.co/portal/vivedigital/612/w3-article-5342.html)

En segundo lugar se necesita tener conocimientos de programación básica, debido a que el Código de Programación del proyecto es Open Source, por lo que es posible que el usuario utilice, modifique o mejore el código para está aplicación u otras necesidades.

El Código de Programación compartido en esta Wiki está escrito en lenguaje C y lenguaje Python, que aunque requieren cierto conocimiento, no es estrictamente necesario si se conoce el Funcionamiento del Dispositivo en esencia.

# Requisitos técnicos previos
## Capacidades técnicas mínimas del equipo

### [Linux](https://www.getgnulinux.org/es/linux/)
Linux es un Sistema Operativo, una una gran pieza de software que maneja un computador. Es similar a Microsoft Windows, per es enteramente libre.
Linuxno es el producto de una compañia, pero un número de compañias y grupos de personas contribuyen con él. 
De hecho, el sistema Linux es un componente central, que se ramifica en muchos productos diferentes. Se llaman distribuciones.
Las distribuciones cambian completamente la apariencia de Linux. Van desde sistemas completos grandes y totalmente compatibles (respaldados por empresas) a sistemas ligeros que caben en una memoria USB o que funcionan con computadores viejos (a menudo desarrolladas por voluntarios).
Linux no es más difícil de usar que Windows y tiene muchas más capacidades, además del hecho de que es posible instalar Linux junto con Windows en el mismo computador. Solo lleva unos cuantos minutos familiarizarse con una distribución como las que recomendamos a los recién llegados, que vienen con muchos programas instalados. Algunas de las distribuciones de Linux más usadas son:
* [Mint](https://linuxmint.com/): Sistema con una apariencia muy similar a la de Windows, por lo que es sencillo familiarizarse
* [Ubuntu](https://www.ubuntu.com/)
* [Fedora](https://getfedora.org/es/)

### Software asociado necesario

Es necesario instalar en el equipo ["Sourcery CodeBench"](https://sourcery.mentor.com/GNUToolchain/release2635) que es un conjunto de utilidades, librerias y compiladores entre otras cosas, que permiten operar el dispositivo.

Para instalarlo se debe ingresar a la página web de Mentor Graphics["Sourcery CodeBench Lite 2013.11-24 for ARM EABI"](https://sourcery.mentor.com/GNUToolchain/release2635) y descargar:

* IA32 GNU/Linux Installer

Luega hay que dirigirse a la carpeta dónde se descargó y teclear en la consola de Linux:

```txt
sh nombre_del_archivo.bin
```
Lo cuál abrirá el Asistente Gráfico para instalarlo.


### Mecanismo para acceder al sistema
## Instalación y configuración
## Principales funciones del sistema (Funciones básicas)
## Posibles errores o problemas que pueden surgir
## Preguntas frecuentes.
## Dónde encontrar más ayuda, y datos de contacto
