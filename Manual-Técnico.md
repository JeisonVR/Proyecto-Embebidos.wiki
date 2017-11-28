# Índice

* Descripción del sistema y su finalidad
    * Requisitos previos necesarios para usar el sistema
        * Conocimientos mínimos del usuario
    * Requisitos técnicos previos
        * Capacidades técnicas mínimas del equipo
        * Software asociado necesario
    * Mecanismo para acceder al sistema
* Instalación y configuración

## Descripción del sistema y su finalidad


## Requisitos previos necesarios para usar el sistema
## Conocimientos mínimos del usuario
### Programación

Se necesita tener conocimientos de programación básica, debido a que el Código de Programación del proyecto es Open Source, por lo que es posible que el usuario utilice, modifique o mejore el código para está aplicación u otras necesidades.

El Código de Programación compartido en esta Wiki está escrito en lenguaje C y lenguaje Python, que aunque requieren cierto conocimiento, no es estrictamente necesario si se conoce el Funcionamiento del Dispositivo en esencia.

# Requisitos técnicos previos
## Capacidades técnicas mínimas del equipo

### [Linux](https://www.getgnulinux.org/es/linux/)
Linux es un Sistema Operativo, una una gran pieza de software que maneja un computador. Es similar a Microsoft Windows, per es enteramente libre.
Linux no es el producto de una compañia, pero un número de compañias y grupos de personas contribuyen con él. 
De hecho, el sistema Linux es un componente central, que se ramifica en muchos productos diferentes. Se llaman distribuciones.

![](https://www.linuxadictos.com/wp-content/uploads/Mejores-Distribuciones-Linux-2012.jpg)

Las distribuciones cambian completamente la apariencia de Linux. Van desde sistemas completos grandes y totalmente compatibles (respaldados por empresas) a sistemas ligeros que caben en una memoria USB o que funcionan con computadores viejos (a menudo desarrolladas por voluntarios).
Linux no es más difícil de usar que Windows y tiene muchas más capacidades, además del hecho de que es posible instalar Linux junto con Windows en el mismo computador. Solo lleva unos cuantos minutos familiarizarse con una distribución como las que recomendamos a los recién llegados, que vienen con muchos programas instalados. Algunas de las distribuciones de Linux más usadas son:
* [Mint](https://linuxmint.com/): Sistema con una apariencia muy similar a la de Windows, por lo que es sencillo familiarizarse
* [Ubuntu](https://www.ubuntu.com/)
* [Fedora](https://getfedora.org/es/)

### Software asociado necesario

Es necesario instalar en el equipo ["Sourcery CodeBench"](https://sourcery.mentor.com/GNUToolchain/release2635) que es un conjunto de utilidades, librerias y compiladores entre otras cosas, que permiten operar el dispositivo. Se trabaja con procesadores ARM (v. 2013.11.24 o 2011.09.49). Para el STM32 (Microcontrolador) no se puede utilizar las mismas herramientas de desarrollo de Linux ya que no se tiene un sistema operativo como tal.

La versión es de 32 bits y hay que instalar las librerias necesarias para correr paquetes de 64 bits si es el caso.
Esto se puede encontrar en: [https://sourcery.mentor.com/GNUToolchain/kbentry62](https://sourcery.mentor.com/GNUToolchain/kbentry62)

```txt
sudo apt-get update
sudo apt-get install libgtk2.0-0:i386 libxtst6:i386 gtk2-engines-murrine:i386 lib32stdc++6 libxt6:i386 libdbus-glib-1-2:i386 libasound2:i386
sudo dpkg --add-architecture i386
```

Para instalar el "Sourcery CodeBench" se debe ingresar a la página web de Mentor Graphics["Sourcery CodeBench Lite 2013.11-24 for ARM EABI"](https://sourcery.mentor.com/GNUToolchain/release2635) y descargar:

* IA32 GNU/Linux Installer

Luega hay que dirigirse a la carpeta dónde se descargó y teclear en la consola de Linux:

```txt
sh nombre_del_archivo.bin
```
Para el caso de la versión v. 2013.11.24

```txt
sh arm-2013.11-24-arm-none-eabi.bin
```
Lo cuál abrirá el Asistente Gráfico para instalarlo. Las herramientas que serán instaladas son:

* Complete GNU Toolchain, incluyendo:
    * CodeSourceryCommon Startup Code Sequence
    * GNU Binary Utilities (Binutils)
    * GNU C Compiler (GCC)
    * GNU C++ Compiler (G++)
    * GNU C++ Runtime Library (Libstdc++)
    * GNU Debugger (GDB)
    * Newlib C Library
* Java SE Runtime Environment

## ChibiOS

![](http://www.chibios.org/dokuwiki/lib/exe/fetch.php?cache=&media=logo.png)

ChibiOS es un completo entorno de desarrollo para aplicaciones integradas que incluyen RTOS, HAL, controladores de periféricos, archivos de soporte y herramientas.
ChibiOS también integra componentes externos de código abierto para ofrecer una solución completa para dispositivos integrados.
Los componentes de ChibiOS están disponibles bajo licencias de código abierto, GPL3 o Apache 2.0, también hay varias opciones de licencia comercial.

Pagina Oficial: [http://www.chibios.org/dokuwiki/doku.php](http://www.chibios.org/dokuwiki/doku.php)

## [ChibiOS Technical Wiki](http://wiki.chibios.org/dokuwiki/doku.php?id=start)
Esta wiki es la principal fuente de contenido técnico relacionado con ChibiOS.  En ella se encuentra información que ayudará a entender qué es ChibiOS/RT y qué ofrece en un mundo con productos similares.
En esta, se encontrará información como:

* Documentación y guías
* Descargas 
* Soporte

## Descarga de ChibiOS

ChibiOS puede ser descargado desde la página web [https://sourceforge.net/projects/chibios/](https://sourceforge.net/projects/chibios/)

En la carpeta descargada se puede encontrar:

* Huella de memoria pequeña, alto rendimiento, fácil de transportar, limpia y legible.
* Arquitectura estática confiable.
* Compatibilidad con los simuladores ARM, ARM-CM0, ARM-CM3, ARM-CM4, PowerPC, STM8, MSP430, AVR, ColdFire, H8S, Linux / Win32 / MacOS.
* El componente HAL que hace que las aplicaciones sean portátiles en las plataformas compatibles.
* Soporte HAL para modelos de controlador de dispositivo: Puerto Serie, ADC, CAN, DAC, EXT, GPT, I2C, I2S, ICU, MAC, MMC, PWM, RTC, SDC, SPI, UART, USB, WDG.

ChibiOS cuenta además con el trabajo colaborativo con páginas hermanas como "[Play Embedded](http://www.playembedded.org/blog/en/)", "[STMicroelectronics](http://www.st.com/content/st_com/en.html)", "[WolfSSL](https://www.wolfssl.com/)" y "[µGFX](https://ugfx.io/)":

## Play Embedded
Se puede encontrar recursos útiles para comenzar con los sistemas integrados: también se proporcionan medios, ejemplos y descripciones precisas. Este recurso está muy centrado en ChibiOS con muchos ejemplos, videos y guías.

Ejemplos útiles para la realización del proyecto:

* [Sampling and dimming (ADC and PWM)](http://www.playembedded.org/blog/en/2015/02/16/sampling-and-dimming/): Se detalla como funcionan los Convertidores Análogo-Digital (ADC), la Modulación por Ancho de Pulsos (PWM) y cómo se pueden utilizar en aplicaciones.
* [From 0 to STM32](http://www.playembedded.org/blog/en/2017/07/17/from-0-to-stm32/): Se explica con detalle la arquitectura ARM y los microcontroladores STM32.
* [A close look to ChibiOS demos for STM32](http://www.playembedded.org/blog/en/2017/08/24/demos-chibios-stm32/): En este artículo se echa un vistazo profundo a los demos de ChibiOS y se explica cómo funcionan. También se ve cómo crear un nuevo proyecto y cómo modificarlo para crear aplicaciones propias.

## Placa de Desarrollo

### [Onion Omega2+](https://onion.io/omega2/)

La Onion Omega 2+ es un computador Linux diseñado especificamente para construir aplicaciones conectadas por hardware. Esta combina el pequeño tmaño y la eficiencia energética del Arduino, con la potencia y la flexibilidad del Raspberry Pi.

![](https://onion.io/wp-content/uploads/2017/04/32a0000c21857bacc875a6b5c47c75b7_original.png)

Características
Cuenta con un microprocesador System-on-a-chip, memoria DRAM DDR2, memoria flash, antena de chip y componentes adicionales.

![caracteristica](https://user-images.githubusercontent.com/22533525/33327963-bea09018-d426-11e7-909e-6662f4ee00c6.png)

La documentación acerca de esta tarjeta puede ser encontrada en: [https://docs.onion.io/](https://docs.onion.io/omega2-docs/index.html)

### [STM32F100](http://www.st.com/en/microcontrollers/stm32f100rb.html#sw-tools-scroll)

Los microcontroladores STM32F100 incorporan el núcleo RISC ARM®Cortex®-M3 de 32 bits de alto rendimiento que funciona a una frecuencia de 24 MHz, memorias integradas de alta velocidad (memoria Flash de hasta 128 Kbytes y SRAM de hasta 8 Kbytes), y una amplia gama de periféricos mejorados. Todos los dispositivos ofrecen interfaces de comunicación estándar (hasta dos I2C, dos SPI, un HDMI CEC y hasta tres USART), un ADC de 12 bits, dos DAC de 12 bits, hasta seis temporizadores de 16 bits de uso general y un temporizador PWM de control avanzado.

Estas características hacen que estos microcontroladores sean adecuados para una amplia gama de aplicaciones, como control de aplicaciones e interfaces de usuario, equipos médicos y portátiles, periféricos de PC y juegos, plataformas GPS, aplicaciones industriales, PLC, inversores, impresoras, escáneres, sistemas de alarma y video  intercomunicadores.

[Datasheet STM32F100](http://www.st.com/content/ccc/resource/technical/document/datasheet/dd/87/fd/2a/fb/3f/48/5c/CD00251732.pdf/files/CD00251732.pdf/jcr:content/translations/en.CD00251732.pdf)

## Mecanismo para acceder al sistema
