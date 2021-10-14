# Conectando una Raspberry Pi simulada con Azure IoT Hub.
## Descripción.
Esta wiki tiene como objetivo explicar y guiar paso a paso la implementación y uso del simulador online de Raspberry PI ofrecido por Microsoft Azure y su respectiva conexión con el servicio Cloud de Azure para IoT, IoT Hub. Para realizar esta implementación es necesario tener conocimientos en Javascript, más específicamente NodeJS y una cuenta con créditos en Azure para poder crear el IoT Hub de manera correcta.
## Procedimiento de implementación.
Para realizar la implementación de este laboratorio, es necesario contar con una cuenta de Azure con créditos disponibles. En este caso se realiza mediante una cuenta de Azure estudiantil la cual se obtiene de la siguiente manera:
1. Ingresar al [siguiente enlace](https://azure.microsoft.com/es-es/free/students/)
2. Registrarse con su cuenta estudiantil
3. Activar su cuenta mediante un correo de confirmación
Con estos pasos, usted ya habrá registrado su cuenta como estudiantil y tendrá 100$ en créditos para usar en el portal.

Ahora bien, para realizar este taller necesitaremos seguir los siguientes pasos
1. Ingresar al [portal de Azure](https://portal.azure.com/)
2. Crear un nuevo Centro de IoT. Para esto busca Centro de IoT y luego selecciona crear
![Imagen 1](https://i.ibb.co/fVRfmFx/Captura-de-pantalla-de-2021-10-13-22-31-54.png)
![Imagen 2](https://i.ibb.co/WtYmw89/Captura-de-pantalla-de-2021-10-13-22-35-33.png)
  * Seleccionar la suscripción que se usará, en este caso será Azure for students
  * Seleccionar grupo de recursos, si no existe crear uno
  * Seleccionar nombre del centro de IoT
  * Seleccionar la región
3. Configurar datos de acceso, capacidad y oprimir el botón crear
4. Buscar la sección de dispositivos de IoT y oprimir en Añadir dispositivo
![Imagen](https://i.ibb.co/yNmFSHJ/Captura-de-pantalla-de-2021-10-13-22-48-15.png)
5. En esta ventana, escribir el nombre del dispositivo y dejar la configuración por defecto
![](https://i.ibb.co/9Wb2c7h/Captura-de-pantalla-de-2021-10-13-22-49-36.png)
6. Después de crear el dispositivo, saldrá esta ventana. Copiar la cadena de conexión principal
![](https://i.ibb.co/9Wb2c7h/Captura-de-pantalla-de-2021-10-13-22-49-36.png)
7. Abrir el [simulador de Raspberry PI](https://azure-samples.github.io/raspberry-pi-web-simulator/#GetStarted)
8. En la línea con la constante connectionString, eliminar su contenido y pegar la cadena de conexión principal anteriormente copiada
![](https://docs.microsoft.com/en-us/azure/iot-hub/media/iot-hub-raspberry-pi-web-simulator/1-connectionstring.png)
9. En la consola escribir npm start
## Pruebas de funcionamiento.

Para corroborar que está funcionando nuestra implementación, hay que revisar que el led esté prendiendo y apagando cada 2 segundos y además, que en la consola del simulador se generen logs de los mensajes que se mandan al servidor de IoT de lo que el sensor está midiendo en dicho momento
![](https://i.ibb.co/yQs5CQr/Captura-de-pantalla-de-2021-10-13-23-00-19.png)

## Desarrollo y Análisis del sistema.
### Sensores. 
Se hace uso de un sensor BME280 el cual integra en un solo dispositivo sensores de presión atmosférica, temperatura y humedad relativa. Este sensor ofrece datos precisos y un bajo consumo, perfecto para usar en microcontroladores. Gracias a sus características, suele ser usado en dispositivos que necesitan especialmente de medición de altura como los barómetros o incluso algunos drones. De igual forma, se puede usar en medición para hogares con la domótica, o el monitoreo general de las medidas mencionadas anteriormente.
### Sistemas embebidos.
Se tiene como Hardware una Raspberry Pi 3 model B, la cual cuenta principalmente con 4 entradas USB para conectar, por ejemplo, periféricos, 1 puerto Ethernet para conectarse a Internet, 1 puerto HDMI capaz de transmitir a 1080p30, 1 entrada de alimentación micro-USB y 1 salida de Audio. Este Hardware es capaz de correr un Sistema Operativo en tiempo real y cuenta con conexiones inalámbricas como WiFi y Bluetooth. 

En cuanto al Software, aunque la Raspberry Pi 3 es capaz de correr sistemas operativos como Windows o Linux, la forma más óptima de utilizarla es con el SO propio de la compañía, Raspberry Pi OS por lo que seguramente se use dicho SO que, de hecho, puede venir preinstalado en una microSD por parte de la misma compañía.
### Conectividad.
La Raspberry Pi 3 cuenta con las siguientes conexiones físicas:
* 40 pines GPIO
* 4 entradas USB
* 1 puerto de Ethernet
* 1 puerto HDMI
* 1 salida de audio 3.5mm
* 1 puerto para cámara de Raspberry
* 1 puerto para display de Raspberry

Además cuenta con un chip BCM43438 que le permite conectarse a WiFi y Bluetooth de forma integrada

El protocolo de comunicación que se usa en la práctica es el i2c, el cual es un bus de comunicaciones entre circuitos con el que cuenta la Raspberry Pi 3. Gracias a este protocolo es posible conectar la Raspberry Pi al sensor BME280 en este caso, con la dirección por defecto

El protocolo de aplicación en este caso es MQTT y es el protocolo encargado de enviar y recibir mensajes con Azure y permite hacerlo mediante código en lenguaje Python o mediante JavaScript como en este caso
### Análisis de los datos.
Cada vez que el LED parpadea se envía un mensaje al portal IoT de Azure. De momento, como no se ha conectado con un servicio de almacenamiento como una Base de Datos, no se puede acceder directamente al contenido de este de una forma visual. Sin embargo, sí se puede ver lo que se envía desde la simulación gracias a los logs que va guardando la ejecución. Así, se tiene como información un ID del mensaje, un ID del dispositivo (en este caso el cliente Web de la Raspberry Pi), la temperatura y la humedad.
## Conclusión.
Se concluye que la plataforma de Azure ofrece muchas herramientas en torno a la tecnología de IoT, mediante sus servicios se puede implementar soluciones de IoT de manera simulada y manera real mediante diferentes lenguajes de programación como Javascript. La plataforma funciona con diferentes tipos de sensores y tiene un rendimiento óptimo