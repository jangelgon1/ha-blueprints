# 🌦️ Informe Meteorológico Diario AEMET / Multilingüe para Home Assistant

[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2024.12%2B-blue.svg?logo=home-assistant)](https://www.home-assistant.io/)
[![Version](https://img.shields.io/badge/Version-1.9.0-green.svg)](#)
[![Languages](https://img.shields.io/badge/Languages-ES%20%7C%20EN--GB%20%7C%20EU-orange.svg)](#)

Blueprint avanzado para **Home Assistant** diseñado para enviar partes meteorológicos diarios completos, limpios y multilingües (**Español**, **Inglés Británico** y **Euskera**), optimizado especialmente para la integración oficial de **AEMET** y **Meteoalarm**, pero compatible con cualquier entidad `weather`.

---

## ✨ Características Principales

* **🌐 Multilingüe nativo:** Redacta el informe, los puntos cardinales, los niveles de índice UV y el estado del cielo en **Español (`es`)**, **English UK (`en`)** o **Euskara (`eu`)**.
* **📱 Notificaciones inteligentes en 2 mensajes (Anti-recorte):**
  * **Mensaje 1 (Siempre):** Parte meteorológico compacto de 7 líneas con estado del cielo, temperatura actual, sensación térmica, mínima/máxima, humedad, índice UV y viento (actual, mínimo y máximo previsto con dirección cardinal y grados).
  * **Mensaje 2 (Condicional e independiente):** Solo se envía si se esperan **precipitaciones (lluvia o nieve)** o si hay una **alerta activa en Meteoalarm**, evitando que Android o iOS trunquen el texto.
* **🚨 Disparador urgente de Meteoalarm:** Opción para recibir un aviso inmediato en cuanto se active o actualice una alerta meteorológica oficial fuera de la hora programada.
* **🖼️ Iconos e Imágenes personalizadas:** Soporte para icono de barra de estado en Android (`notification_icon`), avatar lateral (`icon_url`) e imagen desplegable (`image`, ideal para radares de lluvia o cámaras meteorológicas).
* **🔄 Compatible con Blueprints Store / Updater:** Incluye metadatos de versión y `source_url` para detectar y aplicar actualizaciones automáticamente.

---

## 📋 Requisitos Previos

1. **Home Assistant `2024.12.0` o superior.**
2. Una entidad del dominio `weather` (recomendado: integración oficial de **AEMET OpenData**).
3. *(Opcional)* Integración **Meteoalarm** (`binary_sensor.meteoalarm`) para alertas meteorológicas oficiales.
4. *(Opcional)* App oficial **Home Assistant Companion** en Android o iOS para recibir notificaciones enriquecidas.

---

## 🚀 Instalación

### Opción 1: Importación directa en Home Assistant
1. Copia la URL `raw` de este archivo YAML:
   ```text
   https://raw.githubusercontent.com/TU_USUARIO/TU_REPOSITORIO/main/weather_report_aemet_multilang.yaml
   ```
2. En Home Assistant, ve a **Ajustes → Automatizaciones y escenas → Blueprints**.
3. Pulsa en **Importar Blueprint**, pega la URL y guarda.

### Opción 2: Instalación manual
1. Descarga `weather_report_aemet_multilang.yaml`.
2. Cópialo en la carpeta `/config/blueprints/automation/` de tu servidor Home Assistant.
3. Recarga las automatizaciones en **Herramientas para desarrolladores → YAML → Automatizaciones**.

---

## ⚙️ Parámetros de Configuración

| Sección | Parámetro | Descripción |
| :--- | :--- | :--- |
| **Idioma** | `language` | Idioma de la notificación (`es`, `en` o `eu`). |
| **Meteorología** | `weather_entity` | Entidad principal del tiempo (ej. `weather.aemet`). |
| | `custom_location_name` | Nombre personalizado de tu municipio o zona. |
| | `temp_unit` | Unidad de temperatura (`°C` o `°F`). |
| | `apparent_temp_sensor` | *(Opcional)* Sensor externo de sensación térmica. |
| | `uv_index_sensor` | *(Opcional)* Sensor externo de Índice UV. |
| | `wind_max_sensor` | *(Opcional)* Sensor de racha máxima de viento. |
| | `meteoalarm_entity` | *(Opcional)* Sensor binario de Meteoalarm. |
| **Notificación** | `enable_persistent` | Crea una notificación persistente en el panel lateral de HA. |
| | `notify_devices` | Lista de móviles/tablets con la app Companion. |
| | `custom_notify_service` | *(Opcional)* Servicio extra (ej. `notify.familia` o Telegram). |
| | `notification_icon` | *(Opcional)* Icono MDI en barra de estado Android (ej. `mdi:weather-partly-cloudy`). |
| | `notification_icon_url` | *(Opcional)* Imagen cuadrada lateral (`/local/icono.png` o URL HTTPS). |
| | `notification_image_url` | *(Opcional)* Imagen grande adjunta al desplegar (`/local/radar.gif` o URL HTTPS). |
| | `alert_image_url` | *(Opcional)* Imagen específica para el segundo mensaje de lluvia/alerta. |
| **Disparadores** | `notification_time` | Hora programada del parte diario (por defecto `07:30:00`). |
| | `auto_trigger_meteoalarm` | Envía aviso urgente al activarse Meteoalarm fuera de hora. |
| | `nfc_tag` / `helper_trigger` | *(Opcional)* Etiqueta NFC o `input_boolean` para lanzamiento manual. |
| **Enlaces** | `dashboard_path` | Vista de Home Assistant que se abrirá al pulsar la notificación. |
| | `external_url` | Enlace web externo (ej. ficha municipal de AEMET) con botón de acción. |

---

## 📱 Ejemplo de Notificación en el Móvil

**Mensaje 1 (Parte Diario):**
> **☀️ El Tiempo en Moreaga**
> ☁️ Estado: Nublado
> 🌡️ Ahora: 12.5°C (Sensación: 13.0°C)
> 🌡️ Mín / Máx: 8.0°C / 14.5°C
> 💧 Humedad: 78% | ☀️ Índice UV: 2.0 (Bajo)
> 💨 Viento:
> • Ahora: 11 km/h (NO 315°)
> • Mín / Máx hoy: 6 (O 270°) / 24 km/h (NO 320°)

**Mensaje 2 (Solo si hay lluvia/nieve o alerta activa):**
> **🌧️ Aviso de Precipitación - Moreaga**
> 🌧️ Sí, se espera lluvia (85%).

---

## 📝 Historial de Versiones

* **`1.9.0`**: Soporte para iconos de barra de estado (`notification_icon`), avatar lateral (`icon_url`) e imágenes adjuntas (`image`) tanto para el parte diario como para alertas.
* **`1.8.1`**: Separación del estado del cielo y la temperatura actual en líneas independientes en el móvil.
* **`1.8.0`**: División automática en 2 notificaciones independientes cuando hay previsión de precipitación o alerta de Meteoalarm y soporte para control de versiones.
