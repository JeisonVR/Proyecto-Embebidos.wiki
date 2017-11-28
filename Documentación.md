***
# ChibiOS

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

ChibiOS cuenta además con el trabajo colaborativo con páginas hermanas como "[Play Embedded](http://www.playembedded.org/blog/en/)", "[STMicroelectronics](http://www.st.com/content/st_com/en.html)", "[WolfSSL](https://www.wolfssl.com/)" y "[µGFX](https://ugfx.io/)":

## Play Embedded
Se puede encontrar recursos útiles para comenzar con los sistemas integrados: también se proporcionan medios, ejemplos y descripciones precisas. Este recurso está muy centrado en ChibiOS con muchos ejemplos, videos y guías.

Ejemplos útiles para la realización del proyecto:

* [Sampling and dimming (ADC and PWM)](http://www.playembedded.org/blog/en/2015/02/16/sampling-and-dimming/): Se detalla como funcionan los Convertidores Análogo-Digital (ADC), la Modulación por Ancho de Pulsos (PWM) y cómo se pueden utilizar en aplicaciones.
* [From 0 to STM32](http://www.playembedded.org/blog/en/2017/07/17/from-0-to-stm32/): Se explica con detalle la arquitectura ARM y los microcontroladores STM32.
* [A close look to ChibiOS demos for STM32](http://www.playembedded.org/blog/en/2017/08/24/demos-chibios-stm32/): En este artículo se echa un vistazo profundo a los demos de ChibiOS y se explica cómo funcionan. También se ve cómo crear un nuevo proyecto y cómo modificarlo para crear aplicaciones propias.

## Periféricos utilizados:
### ADC
El periférico ADC convierte una señal de entrada análoga a una señal digital de voltaje con valores de 0 a 4095, correspondientes a 0V y 5V. En éste caso, se utilizó un ADC con 2 canales de muestreo, para obtener el dato de temperatura y el de potencia reflejada por el sensor. A continuación se muestran las configuraciones y funciones más importantes del periférico implementado:

#### ADCConversionGroup
En dicho arreglo se configuran los registros propios del ADC. Una explicación detallada del significado de cada uno de estos registros puede ser encontrada en [ADC in ChibiOS](https://github.com/ashfaqfarooqui/CaroloCup/wiki/ADC-in-ChibiOS). El ADCConversionGroup implementado para el funcionamiento del equipo fué el siguiente:

```C
/*
* ADC conversion group.
* Mode:        Continuous, 1 samples of 1 channels, SW triggered.
* Channels:    IN1.
*/
static const ADCConversionGroup adcgrpcfg5 = {
  FALSE,
  ADC_NUM_CHANNELS,
  NULL,
  NULL,
  0,                                 /* CR1 */
  ADC_CR2_JEXTTRIG,                   /* CR2 */
  0,                                 /* SMPR1 */
  ADC_SMPR2_SMP_AN1(ADC_SAMPLE_1P5) |
  ADC_SMPR2_SMP_AN1(ADC_SAMPLE_1P5), /* SMPR2 */
  ADC_SQR1_NUM_CH(ADC_NUM_CHANNELS), /* SQR1 */
  0,                                 /* SQR2 */
  ADC_SQR3_SQ1_N(ADC_CHANNEL_IN0) | ADC_SQR3_SQ2_N(ADC_CHANNEL_IN4)    /* SQR3 */
};
```
Del aparte de código anterior, se destaca la especificación del número de canales del ADC en una constante llamada ADC_NUM_CHANNELS (definida previamente), además de los canales de muestreo en la línea correspondiente   SQR3, los cuales fueron definidos en base a las funciones predeterminadas de los pines de conexión del STM32.  

#### adcStart y adcStartConversion 
```C
adcStart(&ADCD1, NULL);
adcStartConversion(&ADCD1, &adcgrpcfg5, (adcsample_t*) samples, ADC_BUF_DEPTH);
```
La función adcStart habilita el driver del ADC1 con el que cuenta la STM32. Dicha función debe llamarse antes de cualquier otra función del periférico. La función adcStartConversion es la que realiza la conversión de la señal análoga de voltaje a un valor entre 0 y 4095. En dicha función se especifican el driver a utilizar, la configuración realizada en el ADCConversionGroup, el buffer donde se guardaran los datos (adcsample_t*) samples) y la cantidad de muestras por canal(ADC_BUF_DEPTH).     

### PWM-ICU
Los periféricos PWM-ICU se utilizan para obtener señales de PWM de salida, con las cuales se controlan la  temperatura de las resistencias y la potencia del ventilador. El ciclo útil de las señales de PWM de salida se controla mediante un controlador PID implementado en C.     
```C
static PWMConfig pwmcfg2 = {
  10000,                                    /* 10kHz PWM clock frequency.   */
  10000,                                    /* Initial PWM period 1S.       */
  pwmpcb2,
  {
   {PWM_OUTPUT_ACTIVE_HIGH, pwmc1cb2},
   {PWM_OUTPUT_DISABLED, NULL},
   {PWM_OUTPUT_DISABLED, NULL},
   {PWM_OUTPUT_DISABLED, NULL}
  },
  0,
  0,
#if STM32_PWM_USE_ADVANCED
  0
#endif
};
```
De manera similar al  periférico ADC, se realiza un arreglo con la configuración del PWM, resaltando la frecuencia de reloj del PWM y el periodo inicial. Las funciones utilizadas para utilizar el periférico se muestran a continuación:
```C
pwmStart(&PWMD1, &pwmcfg);
  pwmEnablePeriodicNotification(&PWMD1);
  palSetPadMode(GPIOA, 8, PAL_MODE_STM32_ALTERNATE_PUSHPULL);
  icuStart(&ICUD4, &icucfg);
  icuStartCapture(&ICUD4);
  icuEnableNotifications(&ICUD4);   
```
La función pwmStart habilita el driver 1 del PWM, pwmEnablePeriodicNotification genera un callback por cada periodo de la señal, con palSetPadMode se habilita determinado pin de salida de la STM32 como timer para el periférico ICU (Input Capture Unit), icuStart habilita el driver del ICU que captura el PWM generado con la función icuStartCapture. El periférico ICU captura el PWM generado en software, para después asignar una señal de salida del STM32. 

### Serial
El periférico serial se utiliza para realizar la conexión OnionOmega2-STM32. Con éste periférico, se pueden observar los datos en pantalla recogidos por el ADC, además de la señal de PWM generada por el PID. Lo anterior se realiza por medio de la función chprintf:

```C
sdStart(&SD3 , NULL);
BaseSequentialStream * chp = (BaseSequentialStream *) &SD3;
chprintf(chp, "%u,%u,%u\r\n", samples[0][0], salida, 10000-salida);
```
Antes de utilizar la función chprintf, se debe habilitar el driver a utilizar del periférico serial, en éste caso se utiliza el driver para la USART3, que es la que físicamente está conectada al puerto serial ttyS1 de la OnionOmega2. BaseSequentialStream * chp indica el canal a utilizar para escribir en el puero serial de la STM32, para que la función chprintf esciba en el canal chp con determinado formato ("%u,%u,%u\r\n"). Los argumentos posteriores al formato constituyen los datos a escribir.    

![pinout](https://user-images.githubusercontent.com/26826268/33346622-578b6564-d45e-11e7-9054-1b554d7ec4dd.png)
 
![img_opt](https://user-images.githubusercontent.com/26826268/33349143-f0c5eaee-d466-11e7-86e3-51da27a429b2.png)
