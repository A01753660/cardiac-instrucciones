# Cardiac · Brazalete Equipo 9

Guía para montar el sistema desde cero en otra computadora: base de datos, PHP, puente MQTT, dashboard y (si hace falta) el ESP32.

> **Lo más importante:** si usas el **modo MQTT** (el que se usa en el Tec), **no tienes que volver a programar el ESP32**. Ese modo no depende de la computadora: el brazalete manda los datos al broker de internet y la computadora nueva solo tiene que correr el puente. Solo se reprograma el ESP32 si usas el **modo HTTP**.

---

## Índice

0. [Qué necesitas](#0-qué-necesitas)
1. [Instalar programas](#1-instalar-programas)
2. [Encender XAMPP](#2-encender-xampp)
3. [Base de datos (phpMyAdmin)](#3-base-de-datos-phpmyadmin)
4. [Los PHP](#4-los-php)
5. [Python](#5-python)
6. [Conectar el brazalete](#6-conectar-el-brazalete)
   - [6A. Modo MQTT](#6a-modo-mqtt)
   - [6B. Modo HTTP](#6b-modo-http)
7. [Dashboard](#7-dashboard)
8. [Usarlo con batería](#8-usarlo-con-batería)
9. [Solución de problemas](#9-solución-de-problemas)

---

## 0. Qué necesitas

- `Cardiac_eq09_brazalete_v3.zip`, con las carpetas `cardiac` y `dashboard`.
- `cardiac_equipo9.sql`.
- El sketch final **"Antebrazo v2"**, guardado en una carpeta llamada `Cardiac_Brazalete_eq09`.

## 1. Instalar programas

1. **XAMPP** — [apachefriends.org](https://www.apachefriends.org).
2. **Python 3** — [python.org](https://www.python.org). En el instalador marca **"Add python.exe to PATH"**.
3. **Arduino IDE** *(solo si vas a reprogramar el ESP32)*:
   - Instala el paquete **esp32 de Espressif** y usa la placa **ESP32 Dev Module**.
   - Instala las librerías:
     - SparkFun MAX3010x
     - MPU9250_asukiaaa
     - OneWire
     - DallasTemperature
     - ArduinoJson 7.x
     - ArduinoMqttClient

## 2. Encender XAMPP

1. Abre el **XAMPP Control Panel** y dale **Start** a **Apache** y **MySQL**.
2. **Anota el puerto de Apache** (columna *Port(s)*):
   - Si dice `80` → la dirección es `http://localhost/...`
   - Si dice otro, por ejemplo `8081` → es `http://localhost:8081/...`

> En el resto de esta guía, `[:puerto]` significa: agrega `:puerto` solo si no es 80.

## 3. Base de datos (phpMyAdmin)

1. Abre `http://localhost[:puerto]/phpmyadmin`.
2. Clic en **Nueva**, escribe `cardiac_equipo9`, elige `utf8mb4_general_ci` y dale **Crear**.
3. **Haz clic en `cardiac_equipo9` en el panel izquierdo.** Si te lo saltas, sale el error `#1046`.
4. En la pestaña **Importar**, sube `cardiac_equipo9.sql`.
5. En la pestaña **SQL**, pega el contenido de `datos_iniciales.sql` y dale **Continuar**.
6. *(Opcional)* Haz un respaldo con **Exportar** y luego corre `cambios_recomendados.sql` para que se guarden los decimales.

## 4. Los PHP

1. Copia la carpeta **`cardiac`** dentro de `C:\xampp\htdocs\`. Debe quedar así:
   ```
   C:\xampp\htdocs\cardiac\registrar.php
   ```
   > Si la carpeta se llama `cardiac_php` (u otro nombre), vas a tener un error 404.
2. Abre `http://localhost[:puerto]/cardiac/iniciar_sesion.php`. Debe mostrar:
   ```json
   {"ok":false,"error":"Usa POST con un cuerpo JSON"}
   ```
3. Si en esa computadora MySQL tiene contraseña, ponla en `$DB_CLAVE` dentro de `conexion.php`.

## 5. Python

1. Abre la carpeta `dashboard` en el Explorador de archivos.
2. Haz clic en la barra de dirección, escribe `cmd` y presiona Enter.
3. Instala las dependencias:
   ```
   py -m pip install pymysql matplotlib paho-mqtt
   ```
   Si `py` no funciona, usa `python`.
4. Si MySQL tiene contraseña, ponla también en `MYSQL = {... "password": ...}` dentro de `dashboard_cardiac.py`.

## 6. Conectar el brazalete

| | Modo MQTT | Modo HTTP |
|---|---|---|
| **Cuándo usarlo** | En el Tec (ESP32 en `Tec-IoT`, laptop en cualquier red) | ESP32 y laptop en la misma red (casa u hotspot) |
| **¿Reprogramar ESP32?** | No | Sí |

### 6A. Modo MQTT

1. **No toques el ESP32.** El sketch ya tiene `Tec-IoT`, `ENVIO_MQTT` y el tópico configurados.
2. Conecta la laptop a cualquier red con internet.
3. En la `cmd` de la carpeta `dashboard`, corre el puente:
   ```
   py puente_mqtt.py --php http://localhost:PUERTO/cardiac
   ```
   Cambia `PUERTO` por el del [paso 2](#2-encender-xampp); si es 80, quita `:PUERTO`. **Deja esa ventana abierta.**
4. Debe salir:
   ```
   XAMPP responde en ...
   Conectado a broker.hivemq.com:1883
   ```
5. Prende el brazalete. En el puente debe aparecer, en orden:
   - `Brazalete: online`
   - `Sesión N abierta`
   - `BD OK` cada 5 s

### 6B. Modo HTTP

1. En `cmd` escribe `ipconfig` y copia la **IPv4** del adaptador que usas (Wi-Fi o Ethernet).
   > **No uses `192.168.56.1`**: es una red virtual.
2. En el sketch cambia:
   ```cpp
   const char WIFI_NOMBRE[] = "tu red";
   const char WIFI_CLAVE[]  = "tu clave";
   const ModoEnvio MODO_ENVIO = ENVIO_HTTP;
   const char URL_SERVIDOR[] = "http://IP:PUERTO/cardiac";   // sin :PUERTO si es 80
   ```
3. Firewall de Windows:
   - Pon la red como **Privada**.
   - En **Permitir una aplicación**, marca **Apache HTTP Server** en *Privada*.
4. Pruébalo desde el celular, conectado a esa misma red: `http://IP:PUERTO/cardiac/iniciar_sesion.php` debe mostrar el JSON.
5. Sube el sketch con **Upload Speed 115200**. Antes, cierra el monitor serie y desconecta la batería.
6. Si usas el hotspot del iPhone:
   - Activa **"Maximizar compatibilidad"**.
   - **Conecta la laptop antes que el ESP32**, para que su IP no cambie.

## 7. Dashboard

En otra `cmd`, dentro de la carpeta `dashboard`:

```
py dashboard_cardiac.py
```

| Opción | Qué hace |
|---|---|
| `--minutos 30` | Muestra más historial |
| `--sesion N` | Muestra una sesión anterior |
| `--captura dashboard.png` | Guarda una imagen (útil para el reporte) |

## 8. Usarlo con batería

- El ESP32 arranca solo al recibir energía; no necesita el monitor serie.
- El **LED azul** indica el estado:

  | LED | Estado |
  |---|---|
  | Parpadeo lento | Buscando el Wi-Fi |
  | Parpadeo rápido | Ya tiene Wi-Fi, pero no ha conectado al broker o a la base |
  | Fijo | Enviando datos |

- Si no arranca, presiona **EN**.
- ⚠️ **No conectes una LiPo directo a 3V3.** Usa un power bank por USB, o un elevador a 5 V conectado a **VIN**.

## 9. Solución de problemas

| Síntoma | Solución |
|---|---|
| `#1046` al importar | Selecciona la base en el panel izquierdo antes de **Importar** |
| 404 en `/cardiac/...` | La carpeta no se llama `cardiac`, o falta el puerto en la URL |
| Puente: `No se pudo conectar a http://localhost...` | Apache apagado o puerto equivocado en `--php` |
| Puente: `No se pudo abrir sesión (HTTP 404) ... brazalete` | Falta correr `datos_iniciales.sql` |
| Puente conectado pero nunca sale `Brazalete: online` | El ESP32 no llega al broker. Revisa en el monitor serie el Wi-Fi y si sale `Conectando al broker... falló`. Si falla, usa 8883 + TLS: `MQTT_PUERTO = 8883`, `MQTT_TLS = true` y `py puente_mqtt.py --tls` |
| ESP32: `HTTP -1 connection refused` (modo HTTP) | IP equivocada, Apache apagado o firewall |
| La subida al ESP32 se corta (`No more data to read`) | Upload Speed 115200, sin batería, otro cable u otro puerto USB |
| Dashboard: "Sin conexión a MySQL" | MySQL apagado, o tiene contraseña ([paso 5](#5-python)) |
| FC o SpO2 en `--` | Brazo quieto 10–15 s y sensor firme y tapado de la luz; la línea `PPG:` del monitor serie dice el motivo |
