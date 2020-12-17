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

Trabajando con la board nucleo_f767zi (https://docs.zephyrproject.org/latest/boards/arm/nucleo_f767zi/doc/index.html) no es posible usar DAC ya que no tiene el modulo de Zephyr para DAC. Supuestamente la nucloe_f207 ( https://docs.zephyrproject.org/latest/boards/arm/nucleo_f207zg/doc/index.html) si tiene soporte pero para la 207 no compila el ejemplo que trae Zephyr de DAC: west build -p auto -b nucleo_f207zg samples/drivers/dac sacando el siguiente error:

![](https://media.discordapp.net/attachments/779014627337175090/779015722529587260/unknown.png?width=1230&height=702)

Con la nucleo_l152re (https://docs.zephyrproject.org/latest/boards/arm/nucleo_l152re/doc/index.html) si compila el ejemplo (west build -p auto -b nucleo_l152re samples/drivers/dac):

![](https://cdn.discordapp.com/attachments/779014627337175090/779019303055523930/unknown.png)

Para darle soporte a la placa se requiere realizar los siguientes pasos:

1. En: zephyrproject\zephyr\soc\arm\st_stm32\stm32f7\soc.h

Adicionar:

#ifdef CONFIG_DAC_STM32
#include <stm32f7xx_ll_dac.h>
#endif

2. En: zephyrproject\zephyr\samples\drivers\dac\sample.yaml
Modificar la siguiente linea:

arduino_zero frdm_k64f nucleo_f091rc nucleo_g431rb nucleo_l073rz nucleo_l152re nucleo_F767ZI

3 En: zephyrproject\zephyr\samples\drivers\dac\src\main.c
Adicionar

#if defined(CONFIG_BOARD_NUCLEO_F091RC)  \
    defined(CONFIG_BOARD_NUCLEO_G431RB)  \
    defined(CONFIG_BOARD_NUCLEO_L073RZ)  \
    defined(CONFIG_BOARD_NUCLEO_F767ZI)  \
    defined(CONFIG_BOARD_NUCLEO_L152RE)
4. En zephyrproject/zephyr/drivers/stm32/pinmux_stm32f7.h adicionar:

#define STM32F7_PINMUX_FUNC_PA4_DAC_OUT1  \ 
    STM32_MODER_ANALOG_MODE

De esta manera usando west build -p auto -b nucleo_f767zi samples/drivers/dac ya es posible compilar el codigo:

![](https://cdn.discordapp.com/attachments/779014627337175090/780813686926737448/unknown.png)

Finalmente ya es posible programar la placa mediante west flash. Efectivamente por el pin PA4 sale un voltaje usando el modulo DAC (Empieza en 0V, progresivamente va subiendo hasta 3.3V, vuelve a 0V y repite el proceso):

![](https://cdn.discordapp.com/attachments/779014627337175090/780814153886990367/unknown.png)

**EJEMPLO DAC, ADC, LED E HILOS**

Se procede a hacer lo unión y simplificación de todos los ejemplos de Zephyr para DAC, ADC, LED E HILOS de tal manera que se realiza la integración de todos en un solo ejemplo denominado "adc_dac". Dicho código esta en este repositorio en donde se resalta:

prj.conf: Se activan los componentes a usar:

main.c: Programa principal. El código esta dividido por secciones en donde se muestra que elementos se usan para el DAC, ADC, LED e hilos. Mediante el DAC se genera una señal de diente de sierra la cual puede ser retroalimentada y leida usando el puerto ADC. Mediante el uso de hilos se generar tareas en diferentes para el uso del DAC, ADC y LED. 