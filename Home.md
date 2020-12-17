**Ejemplo DAC, ADC, LED, e hilos compilado con sistema operativo Zephyr para board nucleo_f767zi**

https://docs.zephyrproject.org/latest/boards/arm/nucleo_f767zi/doc/index.html
https://docs.zephyrproject.org/latest/boards/arm/nucleo_f207zg/doc/index.html

Para entender el proceso se va a hacer la explicación de los módulos usados por aparte:

**ADC**

Zephyr si tiene soporte nativo para el ADC,  por lo tanto se va a trabajar con el ejemplo que se puede encontrar en: tests/drivers/adc/adc_api. Dentro de ese ejemplo encontramos el archivo scr/test_adc.c en donde tiene una lista de boards compatibles. La nucleo_f767zi no esta disponible pero existe una board baste similar (nucleo_f746ZG) por lo tanto se adiciona la siguiente linea de código para darle soporte a la placa con la que se va a trabajar: 

defined(CONFIG_BOARD_NUCLEO_F767ZI) || \

La nucleo_f767zi tiene 24 canales ADC de 12 bits. Para saber con cual pin va a trabajar Zephyr vamos al archivo boards/arm/nucleo_f767zi/pinmux.c y encontramos la siguiente información:
 
#if DT_NODE_HAS_STATUS(DT_NODELABEL(adc1), okay) && CONFIG_ADC
    { STM32_PIN_PA0, STM32F7_PINMUX_FUNC_PA0_ADC123_IN0 },
#endif

Por lo tanto concluimos que Zephyr tiene soporte nativo tan solo para usar uno de los 24 canales que trae la board. El pin es el PA0.

Posteriormente buscamos en donde queda dicho pin en: https://os.mbed.com/platforms/ST-Nucleo-F767ZI/

El ejemplo del ADC usa el puerto serial virtual que trabaja con el mismo USB con que se conecta al PC. Por lo tanto procedemos en una consola a ejecutar:

minicom -D /dev/ttyACM0

![](https://media.discordapp.net/attachments/781845445273845770/783363623774715954/unknown.png)

Procedemos a compilar el ejemplo: (Yo hice una copia del ejemplo llamada adc_api2)
**DAC**