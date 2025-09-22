# Incorporación de MQTT
El protocolo MQTT (Message Queuing Telemetry Transport) es un protocolo de comunicación que no requiere de muchos recursos de conexión o almacenamiento y esta completamente optimizado para IoT.
Se da la incorporación de este protocolo de comunicación ya que desde su creación se enfocado en IoT y en ser eficiente para conectividades con acho de banda limitado y consumir pequeñas cantidades de energía por lo que lo hace perfecto para ubicaciones remotas.
MQTT se basa en el patrón de mensajería publicación-suscripción. Este modelo desacopla a los clientes (dispositivos) entre sí, lo que facilita una arquitectura flexible y escalable.

Se conforma de:
* Broker (Agente o Servidor): Es el nodo central que recibe todos los mensajes de los clientes y se encarga de distribuirlos a los clientes de destino apropiados
* Cliente: Es cualquier dispositivo (desde un microcontrolador hasta un servidor completo) que se conecta al broker. Los clientes pueden actuar como publicadores y suscriptores simultáneamente, lo que permite la comunicación bidireccional
* Tópico (Topic): Es una cadena utilizada por el broker para filtrar mensajes para los clientes conectados, organizando la información en una jerarquía.
