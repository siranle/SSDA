# SSDA: ocupación de paradas de autobús en tiempo real

**Español** · [English](README.en.md)

Sistema IoT que estima con cámaras cuánta gente espera en cada parada de autobús y muestra el resultado en una pantalla, con aviso de parada llena.

**Tecnologías:** C · C++ · STM32 (HAL) · ESP32-CAM · MQTT · HTTP/REST · SPI · ADC · Java 11 · Vert.x · MariaDB

> **Mi parte en este proyecto de equipo:** el firmware del panel STM32, con la conexión MQTT por WiFi, la pantalla LCD y la lectura de botones. *Sirio Randazzo Lecubarri*

## Qué hace

- **Vigila tres paradas**, cada una con una ESP32-CAM.
- **Procesa la imagen en la propia cámara:** por la red solo viaja un número, nunca la foto.
- **Muestra los datos en un panel físico:** una placa STM32 con pantalla LCD y botones para cambiar de parada.
- **Guarda el histórico** en una base de datos, con un contador semanal por cámara.

## Cómo funciona

```mermaid
flowchart LR
    A["<b>3 × ESP32-CAM</b><br/>Estiman la ocupación"]
    B["<b>Servidor Java</b><br/>API REST"]
    D[("<b>MariaDB</b><br/>Histórico")]
    M["<b>Broker MQTT</b>"]
    C["<b>STM32L475</b><br/>LCD y botones"]
    A -- "WiFi, HTTP + JSON" --> B
    B <--> D
    B -- "MQTT" --> M
    M -- "WiFi, MQTT" --> C
```

1. Cada **ESP32-CAM** compara imágenes consecutivas, actualiza su estimación y la envía al servidor cada 5 segundos.
2. El **servidor** guarda el dato y publica por MQTT el estado de cada parada: número de personas y si está llena (más de 10).
3. El **panel STM32** recibe los mensajes y muestra la parada elegida con los botones.

## Decisiones técnicas

### Detección de movimiento en la cámara

El algoritmo no usa modelos de IA, sino aritmética entera sencilla sobre bloques de imagen:

- Captura en escala de grises a 320 × 240 y calcula la media de cada bloque de 8 × 8 píxeles.
- Compara los 1200 valores resultantes con los de la imagen anterior. Hay movimiento si cambia más del 10 % de los bloques.
- Guarda solo esas medias: **2,4 KB por imagen en lugar de 76,8 KB**.

La ocupación se estima a partir del movimiento: sube una persona cada 3 segundos mientras lo hay y baja una cada 10 segundos cuando cesa.

### Panel con STM32

- **MQTT sobre el módulo WiFi de la placa.** La biblioteca Eclipse Paho se conecta al driver WiFi por SPI mediante [dos funciones de lectura y escritura](WiFi_MQTT/Core/Src/main.c) y un [temporizador propio](WiFi_MQTT/Core/Src/timer.c) basado en el reloj del sistema.
- **Pantalla LCD en modo de 4 bits**, controlada directamente por GPIO.
- **Botones leídos con una sola entrada analógica:** cada tecla produce una tensión distinta, que se identifica con el ADC de 12 bits.

### Comunicación

- **HTTP para recoger datos y MQTT para repartirlos.** El panel no consulta al servidor: recibe los cambios por suscripción.
- **Mensajes mínimos para el microcontrolador.** El panel recibe texto como `12,true` (personas y parada llena) y no necesita interpretar JSON.

## Puesta en marcha

<details>
<summary>Requisitos y pasos</summary>

**Requisitos**

- ESP32-CAM (modelo AI Thinker) y Arduino IDE, con el soporte para ESP32 y la biblioteca ArduinoJson.
- Placa con STM32L475 y módulo WiFi es-wifi, pantalla LCD HD44780 de 16 × 2 con botones, y STM32CubeIDE.
- JDK 11 o superior, Maven, MariaDB y un broker MQTT, como Mosquitto, en el puerto 1883.

**Pasos**

1. Crear la base de datos `bd_proyectodad` y ejecutar [`Tablas.sql`](BaseDeDatos/Tablas.sql) y [`Contador_Semanal.sql`](BaseDeDatos/Contador_Semanal.sql).
2. Ajustar la red WiFi en [`codigo_conteo.ino`](Camara/codigo_conteo/codigo_conteo.ino) y en [`main.c`](WiFi_MQTT/Core/Src/main.c), la IP del servidor en el primero, la IP del broker en el segundo y en [`MqttClientVerticle.java`](ConexionCamara/src/main/java/dad/ConexionCamara/mqtt/MqttClientVerticle.java), y el acceso a la base de datos en [`DatabaseService.java`](ConexionCamara/src/main/java/dad/ConexionCamara/DatabaseService.java).
3. Compilar y arrancar el servidor:

   ```bash
   cd ConexionCamara
   mvn package -Dmaven.test.skip=true
   java -jar target/ConexionCamara-0.0.1-SNAPSHOT.jar
   ```

4. Grabar cada cámara con su propio `id_camara` (1, 2 o 3).
5. Importar `WiFi_MQTT` en STM32CubeIDE, compilar y grabar la placa.

**Integración:** cada bloque se subió por separado y quedan nombres por unificar antes de ejecutar el sistema completo: el tema MQTT entre `MqttClientVerticle.java` y `main.c`, y algunas columnas entre `Tablas.sql` y `DatabaseService.java`. `codigo_conteo.ino` contiene dos copias del programa; hay que conservar una.

</details>

## Estructura del repositorio

| Carpeta | Contenido |
|---|---|
| [`Camara`](Camara/codigo_conteo) | Firmware de la ESP32-CAM |
| [`WiFi_MQTT`](WiFi_MQTT/Core/Src) | Firmware del panel STM32 |
| [`ConexionCamara`](ConexionCamara/src/main/java/dad/ConexionCamara) | Servidor: API REST, base de datos y publicación MQTT |
| [`BaseDeDatos`](BaseDeDatos) | Tablas, disparador del contador semanal y datos de ejemplo |

## Alcance y posibles mejoras

El sistema es un prototipo académico. Los siguientes pasos serían:

- Contar personas de forma directa, en lugar de estimarlas por el movimiento.
- Reconectar automáticamente el panel si se pierde el WiFi o el broker.
- Añadir autenticación y cifrado a la API y a MQTT.
- Configurar la red sin recompilar el firmware.

## Autoría y código de terceros

Proyecto en equipo de la Universidad de Sevilla, desarrollado entre marzo y mayo de 2025 por **Sirio Randazzo Lecubarri**, **Sergio Garrido Caballero**, **Antonio Presencio de Olmedo** y **Daniel Salamanca Garrido**. Sirio se encargó del firmware del panel STM32.

**Código de terceros:** la biblioteca MQTT es Eclipse Paho; los drivers HAL y WiFi son de STMicroelectronics; el controlador del LCD adapta uno ya existente; y `app_httpd.cpp`, `camera_index.h` y `camera_pins.h` proceden del ejemplo CameraWebServer de Espressif. Todos pertenecen a sus autores y conservan sus licencias.

Contacto de Sirio: [github.com/siranle](https://github.com/siranle)
