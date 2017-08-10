# ¿Que es y como funciona un sensor FBG?

![](http://img.directindustry.com/images_di/photo-g/101517-3948053.jpg)

Los sensores eléctricos han sido por décadas el mecanismo estándar para medir fenómenos físicos y mecánicos. FBG es el acrónimo de Fiber Bragg Gratting (Sensores de Rejilla de Bragg) y es un sensor de fibra óptica que refleja una longitud de onda de luz que se transmite, en respuesta a variaciones en temperatura y/o tensión. [1]

## ¿Cómo funciona un sensor de rejilla de Bragg?

![fbg](https://user-images.githubusercontent.com/26826268/29154063-14e15590-7d81-11e7-9650-5fcbad4f8522.png)


Como se observa en la imagen anterior, un sensor de rejilla de Bragg basa su funcionamiento en la perturbación periódica del indice de refracción en el núcleo de una fibra óptica. Dicha perturbación conlleva a que una vez ingrese la señal de luz a la fibra, determinadas longitudes de onda serán reflejadas, mientras otras se transmiten sin problema alguno. Se establecen entonces las longitudes de onda reflejadas de referencia, para así poder observar el cambio en la reflexión de la luz incidente, cuando la fibra del sensor es expuesta a cambios de temperatura o deformación. Por lo anterior, los sensores de rejilla de Bragg son utilizados en aplicaciones que requieren mediciones de presión, temperatura, vibración, entre otras; las cuales no pueden ser realizadas por sensores eléctricos o mecánicos convencionales, ya sea por la presencia de ruído electromagnético o por la necesidad de una alta velocidad de sensado.


***
## ¿Cuál es el proyecto?
Debido a que estos sensores son sensibles a cambios de temperatura y tensión, pretendemos crear una cámara que nos permita caracterizar el sensor ante cambios de temperatura, que resulte económico, ya que un dispositivo comercial de este tipo puede tener un precio de $4000 dolares.

![red](https://user-images.githubusercontent.com/22533525/29154070-33a205a8-7d57-11e7-8939-33fca7585b63.jpg)

Además, queremos que exista una comunicación inalámbrica con dispositivos móviles para ver lo que está sucediendo.

***
## ¿Cómo funciona nuestro proyecto?

Lo anterior se realizará por medio de un barrido en temperatura sobre el sensor, obteniendo así en cada una la potencia de la señal óptica reflejada por el sensor.

### Diagrama de bloques

### Prototipo

![embebidos](https://user-images.githubusercontent.com/22533525/29154069-31578d9a-7d57-11e7-969d-a581dcdf8c69.jpg)

***
## REFERENCIAS
1. National Instruments, Fundamentos de la Detección Óptica FBG. Disponible en: [http://www.ni.com](http://www.ni.com/white-paper/11821/es/)
