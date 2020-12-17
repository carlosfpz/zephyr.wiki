**EJEMPLO DAC, ADC, LED E HILOS USANDO SISTEMA OPERATIVO ZEPHYR USANDO BOARD NUCLE F767ZI**

https://docs.zephyrproject.org/latest/boards/arm/nucleo_f767zi/doc/index.html


Para entender el proceso se va a hacer la explicación de los módulos usados por aparte:

**ADC**

Zephyr si tiene soporte nativo para el ADC:

https://docs.zephyrproject.org/latest/boards/arm/nucleo_f207zg/doc/index.html

Por lo tanto se va a trabajar con el ejemplo que se puede encontrar en: tests/drivers/adc/adc_api. Dentro de ese ejemplo encontramos el archivo scr/test_adc.c en donde tiene una lista de boards compatibles. La nucleo_f767zi no esta disponible pero existe una board baste similar (nucleo_f746ZG) por lo tanto se adiciona la siguiente linea de código para darle soporte a la placa con la que se va a trabajar: 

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

Procedemos a compilar el ejemplo: (Se hizo una copia del ejemplo "adc_api" y se nombro como "adc_api2")

![](https://cdn.discordapp.com/attachments/781845445273845770/783364168392245318/unknown.png)

Unimos el pin PA0 con GND. Grabamos la placa y obtenemos la siguiente información:

![](https://cdn.discordapp.com/attachments/781845445273845770/783365092438835260/unknown.png)

Se resalta que en la información obtenida aparecen errores que tan solo aparecen al puentear el pin con GND.

Unimos el pin PA0 con 3.3V. Grabamos la placa y obtenemos la siguiente información:

![](https://cdn.discordapp.com/attachments/781845445273845770/783365629364142141/unknown.png)

Se resalta que un ADC de 12 bits da como maximo un valor de 4095 en decimal o FFF en hexadecimal. Para este caso en la prueba one_channel obtuvimos un valor 0xFFC correspondiente a un valor de 4092 en decimal lo cual es bastante aproximado al valor esperado.

Como ultimo ejemplo se realiza un divisor de tensión para ingresar un valor aproximado a la mitad de VCC (1.65V) y se procede a programar la placa obteniendo:

![](https://cdn.discordapp.com/attachments/781845445273845770/783366781955866664/unknown.png)

Se obtiene un valor de 0x07bf = 1983 en decimal. El resultado esperado es igual a (4095 / 2 ) = 2047. No se hizo el ajuste del voltaje con un potenciómetro sino se hizo un divisor de voltaje con resistencias las cuales no son muy precisas por lo tanto da esa diferencia de lectura. Por lo tanto podemos comprobar que efectivamente el ADC funciona correctamente.

**DAC**