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

### Mecanismo para acceder al sistema
## Instalación y configuración
