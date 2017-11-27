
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

Luego se decidió que las resistencia se colocarán de forma circular alrededor de la Fibra Óptica para otener una temperatura lo más homogenea posible. Se colocarón tres pares de resistencias espaciadas 120 grados entre si. Además se posicionó el sensor lo más cerca posible l lugar donde iría la Fibra Óptica para para obtener la temperatura más cercana al sensor. También se colocó el ventilador cerca a la fibra óptica. A continuación se observa la vista laterla de la configuración.

![esquema2](https://user-images.githubusercontent.com/22533525/33248737-8c53222a-d2f4-11e7-8de7-6c6130a53478.png)



### Prototipo

![](https://scontent-bog1-1.xx.fbcdn.net/v/t34.0-12/24099008_1761786987167810_1449887375_n.jpg?oh=312c6b5b0ac5e805de74d49250b1251b&oe=5A1DFF4B)

![](https://scontent-bog1-1.xx.fbcdn.net/v/t34.0-12/24099807_1761786887167820_698917784_n.jpg?oh=11797f86716b00fb7aa6298ed1917015&oe=5A1E5C8D)

![](https://scontent-bog1-1.xx.fbcdn.net/v/t34.0-12/24133594_1761786993834476_2117424428_n.jpg?oh=06313ad05321f6708ab3159b7b1f8f28&oe=5A1E33C8)

![](https://scontent-bog1-1.xx.fbcdn.net/v/t34.0-12/24135286_1761786893834486_1742096828_n.jpg?oh=6c355f2c13fea89cc43aa1312029352f&oe=5A1E0D68)

![](https://scontent-bog1-1.xx.fbcdn.net/v/t34.0-12/24135671_1761786977167811_1956312011_n.jpg?oh=459974938c39e17df947e567100452ca&oe=5A1F3B03)

![]()

