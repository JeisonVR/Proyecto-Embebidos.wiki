***
## HAL (Capa de Abstracción de Hardware)

Configuración de HAL

El archivo halconf.h contiene la configuración de alto nivel para todos los controladores compatibles con HAL. Los ajustes de bajo nivel, dependientes de la plataforma, están contenidos en el archivo mcuconf.h y se describen en los manuales de referencia de varias plataformas.

### [ADC Driver](http://chibios.sourceforge.net/html/group___a_d_c.html)

Este módulo implementa un controlador genérico ADC (convertidor analógico a digital) que admite una variedad de modos de búfer y conversión.

#### Máquinas de Estado

![](http://chibios.sourceforge.net/html/dot_inline_dotgraph_6.png)

ADC Conversion Groups:
ADCConversionGroup es el objeto que especifica una operación de conversión física. Esta estructura contiene algunos campos estándar y varios campos dependientes de la implementación.
Los campos estándar definen el modo CG, el número de canales que pertenecen al CG y las devoluciones de llamada opcionales.

Funciones:
* void adcStart (ADCDriver *adcp, const ADCConfig *config)
 Configura y activa el periférico ADC.
* void adcStop (ADCDriver *adcp)
 Desactiva el periférico ADC.
* void adcStartConversion (ADCDriver *adcp, const ADCConversionGroup *grpp, adcsample_t *samples, size_t depth)
 Inicia una conversión de ADC.

Variables
ADCDriver ADCD1
 Identificador de controlador ADC1.

### [PWM Driver](http://chibios.sourceforge.net/html/group___p_w_m.html)

This module implements a generic PWM (Pulse Width Modulation) driver. 

#### Máquina de Estados

![](http://chibios.sourceforge.net/html/dot_inline_dotgraph_13.png)

### [Serial Driver](http://chibios.sourceforge.net/html/group___s_e_r_i_a_l.html)

![](http://chibios.sourceforge.net/html/dot_inline_dotgraph_14.png)

### [SPI Driver](http://chibios.sourceforge.net/html/group___s_p_i.html)
Este módulo implementa un controlador genérico SPI (Interfaz de periféricos seriales) que permite transferencias bidireccionales y monodireccionales.

#### Máquina de Estados
![](http://chibios.sourceforge.net/html/dot_inline_dotgraph_16.png)

### [cfprintf](http://chibios.sourceforge.net/html/group__chprintf.html): System formatted print
Este módulo implementa la función similar a printf () capaz de enviar datos a cualquier módulo que implemente una interfaz BaseSequentialStream. 

