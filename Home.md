# Validación de sensores de temperatura por FBG

Se pretende desarrollar un sistema  económico de  caracterización para sensores de temperatura ópticos, de funcionamiento remoto que reporte el estado en tiempo real.

***
## Aplicación
*** 
## Especificaciones del sistema
### Elementos del sistema
### Restricciones
### Funciones encontradas
*** 
## Modelo del sitema
### Bloques básicos
### Diseños previos
*** 
## Arquitectura del sistema
### Funcionalidad de los periféricos
*** 
## Prototipado y pruebas
### Diseño de la planta
### Consideraciones
### Trabajos previos (Otras plantas)
*** 
## Documentación
*** 
## ¿De qué trata el proyecto?

Debido a que los sensores FBG son sensibles a cambios de temperatura y tensión, pretendemos crear una cámara que nos permita caracterizar el sensor ante cambios de temperatura, que resulte económico, ya que un dispositivo comercial de este tipo puede tener un precio de $4000 dolares.

![red](https://user-images.githubusercontent.com/22533525/29154070-33a205a8-7d57-11e7-8939-33fca7585b63.jpg)

Usando comunicación vía wifi el usuario puede ver en tiempo real la característica potencia óptica vs el cambio en temperatura de forma controlada o por barrido. Lo anterior se lleva a cabo usando la propiedad de los sensores FBG (Fiber Bragg Grating) de cambiar la longitud de onda reflejada en concordancia con la variación de temperatura en el ambiente, al tener control de la temperatura a la que se somete el sensor es posible determinar su responsividad.

***
## ¿Cómo funciona nuestro proyecto?

Lo anterior se realizará por medio de un barrido en temperatura sobre el sensor, obteniendo así en cada una la potencia de la señal óptica reflejada por el sensor.

### Diagrama de bloques
![bloques](https://user-images.githubusercontent.com/18532071/29152270-2c6d4ca8-7d4c-11e7-94e7-da6358f1608d.png)

### Prototipo

![embebidos](https://user-images.githubusercontent.com/22533525/29154069-31578d9a-7d57-11e7-969d-a581dcdf8c69.jpg)


***
## REFERENCIAS
1. National Instruments, Fundamentos de la Detección Óptica FBG. Disponible en: [http://www.ni.com](http://www.ni.com/white-paper/11821/es/)
