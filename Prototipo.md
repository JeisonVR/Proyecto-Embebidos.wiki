
*** 
## Prototipado y pruebas
### Diseño de la planta
### Consideraciones

Los  efectos  del  calor  sobre  los  materiales  pueden  ser  varios  y  producir  cambios  en muchas  de  sus  propiedades. Precisamente los sensores FBG se ven alterados por los cambios de temperatura.

En primer lugar es importante que la Recámara donde se va a caracterizar el sensor tenga una tempertura lo más uniforme posible, por lo que se escogió Poliestireno Expandido (ICOPOR en Colombia) para recubrir las paredes internas de una caja transparente de acrílico.

![red](http://aislaciones-termicas.com/wp-content/uploads/2016/07/poliestireno-expandido.jpg)

Luego se escogió que actuadores controlables se usarían para aumentar y disminuir la temperatura.

* Subir temperatura: Se eligió usar resistencias de potencia debido a su bajo precio y la facilidad de variar el voltage que cae sobre ellas haciendo uso de un transistor.

![red](https://ae01.alicdn.com/kf/HTB1SqGwRXXXXXbPXFXXq6xXFXXXo/10x-De-Cer&aacute;mica-Resistencia-Cemento-Energ&iacute;a-5-W-font-b-1-b-font-font-b-ohm.jpg)

Además se planteó el uso de resistencia embobinada, pero se descartó debido a que el control requiere usar un circuito de potencia AC, siendo de mayor complejidad que en el anterior caso.

![red](http://controlesyservicios.com.mx/wp-content/uploads/2014/11/Resistencias-de-control.jpg)

* Disminuir temperatura: Se observó que la forma más fácil de disminuir la temperatura es usar un ventilador. Además se escogió uno que funcionara con voltajes DC para trabajar en conjunto con las resistencias de potencia sin la necesidad de involucrar circuitos de potencia AC. Se buscó además que el ventilador tuviera un puerto para conectar un PWM y controlar la potencia de éste directamente desde la Placa de Desarrollo.

![red](http://www.playembedded.org/blog/wp-content/uploads/2016/04/tut_06_duty.gif)
### Trabajos previos (Otras plantas)