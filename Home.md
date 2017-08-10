# Validación de sensores de temperatura por FBG

Se pretende desarrollar un sistema  económico de  caracterización para sensores de temperatura ópticos, de funcionamiento remoto que reporte el estado en tiempo real.

***
## ¿De qué trata el proyecto?
![bloques](https://user-images.githubusercontent.com/18532071/29152270-2c6d4ca8-7d4c-11e7-94e7-da6358f1608d.png)

Usando comunicación vía wifi el usuario puede ver en tiempo real la característica potencia óptica  vs el cambio en temperatura de forma controlada o por barrido. Lo anterior se lleva a cabo usando la propiedad de los sensores FBG (Fiber Bragg Grating) de cambiar la longitud de onda reflejada en concordancia con la variación de temperatura en el ambiente, al tener control de la temperatura a la que se somete el sensor es posible determinar su responsividad.
***
* Control de Corriente: Necesario para el funcionamiento del SLED 
![adn8810-fbl](https://user-images.githubusercontent.com/18532071/29152388-d0e28c44-7d4c-11e7-81fc-477eb65b4085.png)
Se usa una interfaz SPI para cambiar corriente del SLED
* Control de Temperatura
***
## REFERENCIAS
1. National Instruments, Fundamentos de la Detección Óptica FBG. Disponible en: [http://www.ni.com](http://www.ni.com/white-paper/11821/es/)
