# SSDA: real-time bus stop occupancy

[Español](README.md) · **English**

IoT system that uses cameras to estimate how many people are waiting at each bus stop and shows the result on a display, with a warning when a stop is full.

**Technologies:** C · C++ · STM32 (HAL) · ESP32-CAM · MQTT · HTTP/REST · SPI · ADC · Java 11 · Vert.x · MariaDB

> **My part in this team project:** the STM32 panel firmware, including the MQTT connection over WiFi, the LCD and the button input. *Sirio Randazzo Lecubarri*

## What it does

- **Monitors three stops**, each with its own ESP32-CAM.
- **Processes images on the camera itself:** only a number travels over the network, never the picture.
- **Shows the data on a physical panel:** an STM32 board with an LCD and buttons to switch between stops.
- **Stores the history** in a database, with a weekly counter for each camera.

## How it works

```mermaid
flowchart LR
    A["<b>3 × ESP32-CAM</b><br/>Estimate occupancy"]
    B["<b>Java server</b><br/>REST API"]
    D[("<b>MariaDB</b><br/>History")]
    M["<b>MQTT broker</b>"]
    C["<b>STM32L475</b><br/>LCD and buttons"]
    A -- "WiFi, HTTP + JSON" --> B
    B <--> D
    B -- "MQTT" --> M
    M -- "WiFi, MQTT" --> C
```

1. Each **ESP32-CAM** compares consecutive images, updates its estimate and sends it to the server every 5 seconds.
2. The **server** stores the reading and publishes the state of each stop over MQTT: number of people and whether it is full (more than 10).
3. The **STM32 panel** receives the messages and shows the stop selected with the buttons.

## Technical decisions

### Motion detection on the camera

The algorithm uses no AI models, only simple integer arithmetic on image blocks:

- It captures 320 × 240 greyscale images and averages each block of 8 × 8 pixels.
- It compares the resulting 1200 values with those of the previous image. Motion is detected when more than 10% of the blocks change.
- It stores only those averages: **2.4 KB per image instead of 76.8 KB**.

Occupancy is estimated from motion: it goes up by one person every 3 seconds while there is motion, and down by one every 10 seconds once it stops.

### STM32 panel

- **MQTT over the board's WiFi module.** The Eclipse Paho library is connected to the SPI WiFi driver through [two read and write functions](WiFi_MQTT/Core/Src/main.c) and a [custom timer](WiFi_MQTT/Core/Src/timer.c) based on the system tick.
- **LCD in 4-bit mode**, driven directly through GPIO.
- **Buttons read through a single analog input:** each key produces a different voltage, identified with the 12-bit ADC.

### Communication

- **HTTP to collect data, MQTT to distribute it.** The panel does not poll the server: it receives updates by subscription.
- **Minimal messages for the microcontroller.** The panel receives text such as `12,true` (people and stop full), so it does not need to parse JSON.

## Getting started

<details>
<summary>Requirements and steps</summary>

**Requirements**

- ESP32-CAM (AI Thinker model) and Arduino IDE, with ESP32 support and the ArduinoJson library.
- Board with an STM32L475 and an es-wifi WiFi module, 16 × 2 HD44780 LCD with buttons, and STM32CubeIDE.
- JDK 11 or later, Maven, MariaDB and an MQTT broker, such as Mosquitto, on port 1883.

**Steps**

1. Create the `bd_proyectodad` database and run [`Tablas.sql`](BaseDeDatos/Tablas.sql) and [`Contador_Semanal.sql`](BaseDeDatos/Contador_Semanal.sql).
2. Set the WiFi network in [`codigo_conteo.ino`](Camara/codigo_conteo/codigo_conteo.ino) and [`main.c`](WiFi_MQTT/Core/Src/main.c), the server IP in the former, the broker IP in the latter and in [`MqttClientVerticle.java`](ConexionCamara/src/main/java/dad/ConexionCamara/mqtt/MqttClientVerticle.java), and the database credentials in [`DatabaseService.java`](ConexionCamara/src/main/java/dad/ConexionCamara/DatabaseService.java).
3. Build and start the server:

   ```bash
   cd ConexionCamara
   mvn package -Dmaven.test.skip=true
   java -jar target/ConexionCamara-0.0.1-SNAPSHOT.jar
   ```

4. Flash each camera with its own `id_camara` (1, 2 or 3).
5. Import `WiFi_MQTT` into STM32CubeIDE, build it and flash the board.

**Integration:** each block was uploaded separately, and some names must be aligned before running the whole system: the MQTT topic between `MqttClientVerticle.java` and `main.c`, and some columns between `Tablas.sql` and `DatabaseService.java`. `codigo_conteo.ino` contains two copies of the program; keep only one.

</details>

## Repository structure

| Folder | Contents |
|---|---|
| [`Camara`](Camara/codigo_conteo) | ESP32-CAM firmware |
| [`WiFi_MQTT`](WiFi_MQTT/Core/Src) | STM32 panel firmware |
| [`ConexionCamara`](ConexionCamara/src/main/java/dad/ConexionCamara) | Server: REST API, database and MQTT publishing |
| [`BaseDeDatos`](BaseDeDatos) | Tables, weekly counter trigger and sample data |

## Scope and possible improvements

The system is an academic prototype. The next steps would be:

- Count people directly instead of estimating them from motion.
- Reconnect the panel automatically when the WiFi or the broker is lost.
- Add authentication and encryption to the API and MQTT.
- Configure the network without rebuilding the firmware.

## Authorship and third-party code

Team project at the University of Seville, developed between March and May 2025 by **Sirio Randazzo Lecubarri**, **Sergio Garrido Caballero**, **Antonio Presencio de Olmedo** and **Daniel Salamanca Garrido**. Sirio was responsible for the STM32 panel firmware.

**Third-party code:** the MQTT library is Eclipse Paho; the HAL and WiFi drivers are from STMicroelectronics; the LCD driver adapts an existing one; and `app_httpd.cpp`, `camera_index.h` and `camera_pins.h` come from Espressif's CameraWebServer example. They all belong to their authors and keep their licences.

Contact Sirio: [github.com/siranle](https://github.com/siranle)
