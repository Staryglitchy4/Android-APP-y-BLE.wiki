# **Android APP y Bluetooth BLE**

Integrantes

* García Rodríguez Javier Rodrigo
* Náchez Sánchez Haziel Enrique
* Montes Arellano Hiram David
* Zanella Camacho Ana Paula

## Descripción General
Este proyecto utiliza un ESP32 para recolectar datos de un sensor MPU6050 (giroscopio) y un sensor DHT11 (temperatura y humedad). Los datos se transmiten mediante Bluetooth Low Energy (BLE) y se grafican en tiempo real en una aplicación móvil desarrollada en MIT App Inventor o Kodular.

El ESP32 actúa como un periférico BLE, enviando los datos cada dos segundos. La aplicación móvil visualiza los datos mediante gráficos intuitivos.

## Requisitos

### Hardware

* ESP32-C3
* MPU6050 (Conexión I2C).
* DHT11 (Conexión digital).
* Pulsador (para entrar en modo Deep Sleep).

<img src="https://github.com/user-attachments/assets/21756d84-2436-4de6-8144-7ad0f428823e" width=50% height=50% alt="Arreglo">

### Software

IDE Arduino con las siguientes bibliotecas:

* Wire.h: Comunicación I2C.
* Adafruit_MPU6050.h: Manejo del giroscopio.
* DHT.h: Sensor de temperatura y humedad.
* BLEDevice.h: Funcionalidad BLE del ESP32.
* MIT App Inventor/Kodular: Desarrollo de la app móvil.

## Configuración del Firmware

El ESP32 utiliza BLE para transmitir datos a la aplicación. Se define un servicio BLE con UUID específicos para el manejo de características:

```
const char *serviceUUID = "051fce07-b1b0-4186-a0af-5047a8fa4e89";
const char *characteristicUUID = "05427c7f-810b-4acf-8845-85ec759938f1";
```

Se inicializan los sensores MPU6050 y DHT11 en sus respectivas configuraciones:

```
#define DHTPIN 2
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);
Adafruit_MPU6050 mpu;
```

## Funciones Principales

### Recolección de Datos
Se leen los datos del giroscopio y del sensor DHT11. Si el dispositivo está conectado mediante BLE, los valores se envían en formato separado por comas:

```
void loop() {
  sensors_event_t a, g, temp;
  mpu.getEvent(&a, &g, &temp);

  String dataBuffer = String(g.gyro.x, 2) + "," +
                      String(g.gyro.y, 2) + "," +
                      String(g.gyro.z, 2) + "," +
                      String(dht.readTemperature(), 2);
  pCharacteristic->setValue(dataBuffer.c_str());
  pCharacteristic->notify();
  delay(2000);
}
```

### Modo Deep Sleep
Si se presiona el botón configurado, el ESP32 entra en modo de bajo consumo para ahorrar energía:

```
if (digitalRead(1) == LOW) {
  esp_deep_sleep_start();
}
```

## Aplicación Móvil
La aplicación móvil permite:

* Escanear dispositivos BLE cercanos.
* Conectarse al ESP32.
* Mostrar gráficos de los datos en tiempo real.

### Bloques de la Aplicación
La lógica de la app fue desarrollada en MIT App Inventor/Kodular. Los bloques configuran la conexión BLE, procesan los datos recibidos y los grafican.

<img src="https://github.com/user-attachments/assets/5a0ffd21-b37c-4043-8514-7c537d39428c" width=70% height=70% alt="Captura de bloques MIT App Inventor">

## Funcionamiento
1. Conexión BLE
El ESP32 inicia publicidad BLE.
La aplicación móvil escanea dispositivos cercanos y se conecta al ESP32.

2. Visualización de Datos
Los gráficos de giroscopio y temperatura se actualizan en tiempo real en la aplicación móvil.
Gráficos del Giroscopio y Temperatura

<img src="https://github.com/user-attachments/assets/5221edd2-0d60-4fcd-9e33-427a205c2b63" width=25% height=25% alt="Graficos">