# ☀️ Informe Meteorológico Diario AEMET & Multilingüe para Home Assistant

[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-Blueprint-41BDF5?logo=home-assistant&logoColor=white)](https://www.home-assistant.io/)
[![Idiomas](https://img.shields.io/badge/Idiomas-ES%20%7C%20EN--GB%20%7C%20EU-2ea44f)](#idiomas-soportados)
[![Integración](https://img.shields.io/badge/Optimizado%20para-AEMET%20%26%20Meteoalarm-orange)](#requisitos-previos)

**Blueprint de automatización para Home Assistant** que genera y envía partes meteorológicos diarios detallados y alertas urgentes en **Español (ES)**, **Inglés Británico (EN-GB)** o **Euskera (EU)**.

Está diseñado y optimizado para trabajar de forma nativa con la **integración oficial de AEMET** y **Meteoalarm**, enviando informes tanto al panel interno de notificaciones persistentes de Home Assistant como a dispositivos móviles mediante la **Home Assistant Companion App** (Android e iOS).

---

## ✨ Características principales

* 🌐 **Soporte Multilingüe Nativo:** Redacta el informe completo, los estados del cielo, los niveles de índice UV y los puntos cardinales del viento en **Español**, **English (UK)** o **Euskara**.
* 🌡️ **Datos Meteorológicos Completos (AEMET):**
  * Estado actual del cielo traducido.
  * Temperatura actual, mínima y máxima del día (con conversión opcional a `°F`).
  * **Sensación térmica** (`apparent_temperature`) y **Humedad relativa**.
  * **Índice UV** (`uv_index`) con clasificación automática de riesgo (*Bajo, Moderado, Alto, Muy alto, Extremo*).
* 💨 **Análisis Completo de Viento:**
  * Velocidad y dirección (punto cardinal + grados) actuales.
  * Cálculo automático de **viento mínimo y máximo en las próximas 24 horas** usando el pronóstico horario de AEMET, complementado opcionalmente con el sensor de racha máxima (`sensor.*_wind_max_speed`).
* 🌧️ **Predicción de Lluvia y Nieve:** Resumen claro con probabilidad de precipitación (`%`).
* 🚨 **Alertas Inmediatas de Meteoalarm:**
  * Muestra el estado de alertas activas en el parte diario.
  * **Disparador automático fuera de horario:** Envía una notificación urgente de alta prioridad (`ttl: 0`, `priority: high`) al instante cuando se activa una alerta de Meteoalarm o cambia su titular/nivel de severidad.
* 📱 **Doble Canal de Notificación:**
  * **Notificación persistente** en la barra lateral de Home Assistant con formato enriquecido.
  * **Notificación Push móvil** en texto limpio para uno o varios teléfonos/tablets (o grupos como `notify.familia`), con acceso directo al dashboard y botón de acción hacia la web de AEMET.
* ⚡ **Múltiples Disparadores (Triggers):** Hora programada diaria, etiqueta NFC, interruptor virtual (`input_boolean`) o activación automática de alerta Meteoalarm.

---

## 📋 Requisitos previos

1. **Home Assistant** versión `2024.6` o superior (compatible con `weather.get_forecasts` y la sintaxis moderna `action:`).
2. **Integración Meteorológica:**
   * Recomendado: [Integración oficial de AEMET](https://www.home-assistant.io/integrations/aemet/) (`weather.aemet`).
   * Compatible con cualquier otra entidad `weather.*` estándar (OpenWeatherMap, Met.no, AccuWeather, etc.).
3. **Opcional – Alertas Oficiales:** [Integración Meteoalarm](https://www.home-assistant.io/integrations/meteoalarm/) (`binary_sensor.meteoalarm`) para recibir avisos meteorológicos oficiales.
4. **Opcional – Notificaciones Móviles:** App oficial **Home Assistant Companion** instalada y configurada en tu dispositivo Android o iOS.

---

## 🚀 Instalación

### Opción 1: Importación manual (Recomendada)

1. Descarga el archivo [`weather_report_aemet_multilang-v3.yaml`](./weather_report_aemet_multilang-v3.yaml) de este repositorio.
2. Cópialo dentro de la carpeta de blueprints de tu servidor Home Assistant:
   ```text
   /config/blueprints/automation/weather_report_aemet_multilang-v3.yaml
   ```
3. En Home Assistant, ve a **Ajustes → Automatizaciones y escenas → Blueprints**.
4. Haz clic en **Importar Blueprint** (o recarga las automatizaciones desde **Herramientas para desarrolladores → YAML**) y selecciona **Informe Meteorológico Diario AEMET / Multilingüe**.

### Opción 2: Importación mediante URL de GitHub

1. Ve a **Ajustes → Automatizaciones y escenas → Blueprints**.
2. Pulsa el botón azul **Importar Blueprint** en la esquina inferior derecha.
3. Pega la URL directa (`Raw`) del archivo `.yaml` de tu repositorio de GitHub y haz clic en **Vista previa**.

---

## ⚙️ Configuración del Blueprint

| Sección | Parámetro | Descripción |
| :--- | :--- | :--- |
| **Idioma** | `Idioma de la notificación` | Elige entre Español (`es`), English UK (`en`) o Euskara (`eu`). |
| **Meteorología** | `Entidad del Tiempo (AEMET)` | Tu entidad principal, por ejemplo `weather.aemet`. |
| | `Nombre personalizado` | *(Opcional)* Nombre de tu municipio para el encabezado del informe. |
| | `Unidad de Temperatura` | Celsius (`°C`) o Fahrenheit (`°F`). |
| | `Sensor sensación térmica` | *(Opcional)* Ej. `sensor.aemet_apparent_temperature`. |
| | `Sensor de Índice UV` | *(Opcional)* Ej. `sensor.aemet_uv_index`. |
| | `Sensor racha máxima` | *(Opcional)* Ej. `sensor.aemet_wind_max_speed`. |
| | `Entidad de Meteoalarm` | *(Opcional)* Ej. `binary_sensor.meteoalarm`. |
| **Destinos** | `Notificación persistente` | Activa/desactiva el aviso en el panel lateral de Home Assistant. |
| | `Dispositivos móviles` | Selector múltiple de teléfonos/tablets con la app de Home Assistant. |
| | `Servicio adicional` | *(Opcional)* Grupo de notificación (ej. `notify.familia`) o Telegram. |
| **Disparadores** | `Hora programada diaria` | Hora de envío automático del parte diario (por defecto `07:30:00`). |
| | `Aviso inmediato Meteoalarm` | Envía notificación urgente al instante si se activa una alerta. |
| | `Etiqueta NFC` / `Ayudante` | *(Opcional)* Lanza el parte manualmente al escanear un tag o pulsar un botón. |
| **Enlaces** | `Ruta interna dashboard` | *(Opcional)* Vista que se abrirá al pulsar la notificación (ej. `/lovelace/tiempo`). |
| | `Enlace externo` | *(Opcional)* URL a la predicción municipal en la web de AEMET. |

---

## 📱 Ejemplo de notificación generada

### Notificación en App Móvil (Español)

> **☀️ El Tiempo en Moreaga**
>
> ✅ Meteoalarm: Sin alertas activas.
> 🌡️ Parcialmente nublado | Ahora: 11.4°C (Sensación: 10.2°C) | Mín/Máx: 6.0°C/14.5°C
> 💧 Humedad: 78% | ☀️ Índice UV: 2.0 (Bajo)
> 🌧️ Sí, se espera lluvia (65%).
> 💨 Viento:
> • Ahora: 14 km/h (NO 315°)
> • Mín / Máx hoy: 5 km/h (O 270°) / 28 km/h (NO 320°)

### Alerta Urgente Fuera de Horario

> **🚨 Nueva Alerta Meteoalarm - Moreaga**
>
> 🚨 ALERTA (MODERATE): Aviso amarillo por lluvias acumuladas en 12 horas...

---

## 🛠️ Solución de problemas

* **Algunos sensores opcionales de AEMET no aparecen en el desplegable:** AEMET desactiva por defecto algunas entidades secundarias en Home Assistant. Ve a **Ajustes → Dispositivos y servicios → AEMET → Entidades**, busca las entidades deshabilitadas (como sensación térmica o índice UV) y habilítalas.
* **No recibo notificaciones en el móvil:** Comprueba que el dispositivo aparece bajo la integración *Mobile App* y que los permisos de notificaciones están activos en los ajustes de tu teléfono.

---

## 📄 Licencia

Este proyecto se distribuye bajo la licencia **MIT**. Puedes modificarlo, adaptarlo y compartirlo libremente.
