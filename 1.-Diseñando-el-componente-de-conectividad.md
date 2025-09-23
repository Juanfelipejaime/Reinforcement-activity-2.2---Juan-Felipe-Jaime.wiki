# Diseñando el componente de conectividad
## Identificando el proceso
El proceso se compone de un sistema de IoT mediante el cual a través de múltiples sensores se pueda identificar múltiples condiciones que pueden desencadenar un deslizamiento de tierra y a través de actuadores se de una alarma temprana para la evacuación temprana de las personas del sector afectado.
Además la información debe ser visible por un operador para mantener reporte a las autoridades locales.

Este proceso se beneficiara de a través de un sistema de IoT debido a que los derrumbes de tierra se generan principalmente en áreas rurales en las que la conexión a internet es escasa e intermitente junto a el acceso a una fuente de energía continua y el área donde se puede generar estos fenómenos naturales.

El sistema IoT debe poder abarcar grandes distancias para hacer seguimiento a múltiples áreas con riesgo de derrumbe desde una posición estratégica, debe poder enviar información utilizando una señal de internet intermitente y con baja transferencia de datos al operador y utilizando baja energía con computación e el borde para disminuir la cantidad de información a enviar a través de la red y que el sistema de la alerta sin necesidad de intermediarios.

## Considerando el tipo de red

Se consideran múltiples sensores como:

El módulo MPU6050 combina en un solo dispositivo un acelerómetro triaxial y un giroscopio triaxial, lo que permite medir tanto la aceleración como la velocidad angular en los tres ejes cartesianos. Estas mediciones posibilitan la detección de cambios en la inclinación y desplazamientos anómalos del terreno.

Un Módulo de vibraciones SW-420 utilizado corresponde a un módulo simple de bajo costo que detecta vibraciones o movimientos bruscos. Su funcionamiento es de tipo digital.

Sensor de humedad del suelo FC-28 empleado corresponde a un modelo resistivo básico, compuesto por dos electrodos expuestos que se insertan directamente en el terreno. Su funcionamiento se basa en la variación de la conductividad eléctrica entre ambas placas, la cual depende de la cantidad de agua presente en el suelo.

Los sensores se conectan a un microcontrolador Arduino UNO programado para que lea los datos que provienen de los sensores y que superados unos valores predeterminados se activen las alarmas cuando las condiciones estén dadas para que ocurra un derrumbe, también los datos son transmitidos periódicamente a un observador a través de internet.

La conexión se hará mediante una tecnología de WAN como sigfox ya que se necesita conectar múltiples sensores en grandes areas rurales donde el cableado resultaría altamente costosa e ineficiente la conexión por sigfox nos permite conectar los sensores de manera inalámbrica y la transferencia de datos es suficiente después de los procesos de computación en el borde.