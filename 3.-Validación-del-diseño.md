# Simulación

Para plantear la simulación del diseño se utilizaron los siguientes dispositivos:

* Dispositivos IoT: Un sensor y un actuador para poder visualizar el funcionamiento en el sistema y la conexión con un servidor.
* Servidor IoT y DHCP: Este nos permite asignar el gateway a los dispositivos IoT dentro de la red local además de administrar a estos mismos.
* Pc para verificar la conectividad local con el servidor y a través de internet.
* Routers: permiten crear una red de internet para verificar que el servidor IoT esta conectado fuera de la red local y es posible manipular el sistema desde el exterior

<img width="682" height="348" alt="image" src="https://github.com/user-attachments/assets/e0c6ad28-5abd-4e7c-9db2-e67469ea7f1f" />

## Implementar el diseño
* Se utilizo el protocolo de wifi a través de un access point para simular la conexión entre los dispositivos de IoT con la red WAN.
* Para la parte del internet se conectaron los routers utilizando una ruta estática para darle simplicidad a la configuración.
* El resto de dispositivos se conectaron utilizando cable de cobre.

## Verificar conectividad
Para verificar la conectividad se verifico que se pudiera hacer ping entre los diferentes dispositivos que conforman la red, así se verifico que la red local se pudiera interconectar entre ella misma y luego se realizo ping con el PC0 para verificar que el enrutamiento funcionara correctamente y se conectara con el servidor IoT.

<img width="674" height="226" alt="image" src="https://github.com/user-attachments/assets/09eb04f8-1eae-4666-92cf-d1dfb2ac6391" />

Tambien se valido que se puediera ingresar al servidor IoT desde el PC0 a travez del web browser.

<img width="687" height="309" alt="image" src="https://github.com/user-attachments/assets/360999ce-9099-42ec-8be2-ea99fb6c3384" />

Finalmente se configuro el protocolo MQTT utilizando el servidor IoT como broker y el PC0, la alarma y el medidor de humedad como clientes los cual se se suscribieron a un Topic y al realizar una publicación se observa como esta se recibe por parte de los subscriptores.

<img width="1322" height="672" alt="image" src="https://github.com/user-attachments/assets/7867daeb-a9eb-4952-89b0-7cec76f80342" />

