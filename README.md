# 🏠 Home Assistant Blueprints — AEMET & Agente IA Multilingüe (`ES` / `EN-GB` / `EU`)

[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2024.12%2B-blue.svg?logo=home-assistant)](https://www.home-assistant.io/)
[![Languages](https://img.shields.io/badge/Languages-ES%20%7C%20EN--GB%20%7C%20EU-orange.svg)](#)
[![Blueprints Store](https://img.shields.io/badge/Blueprints%20Store-Compatible-brightgreen.svg)](#)

Colección de **Blueprints avanzados para Home Assistant** diseñados para notificaciones diarias inteligentes, limpias y totalmente localizadas en **Español (`es`)**, **Inglés Británico (`en`)** y **Euskera (`eu`)**.

---

## 📦 Blueprints Incluidos en este Repositorio

| Blueprint | Archivo | Versión | Descripción |
| :--- | :--- | :---: | :--- |
| **🌦️ Informe Meteorológico Diario AEMET** | `weather_report_aemet_multilang.yaml` | `1.9.0` | Parte meteorológico diario detallado con división automática en 2 notificaciones cuando hay lluvia, nieve o alertas de Meteoalarm. |
| **🤖 Agente IA Resumen Diario (Agenda & Tiempo)** | `daily_ai_agent_multilang.yaml` | `2.0.1` | Asistente matinal impulsado por IA (Gemini, OpenAI, Ollama...) que combina previsión del tiempo, recomendaciones de vestimenta, alertas y eventos de calendario. |

---

## 1️⃣ Informe Meteorológico Diario AEMET / Multilingüe (`v1.9.0`)

Optimizado especialmente para la integración oficial de **AEMET OpenData** y **Meteoalarm**, pero compatible con cualquier entidad `weather`.

### ✨ Características
* **🌐 Multilingüe nativo (`ES` / `EN-GB` / `EU`):** Traduce estados del cielo, puntos cardinales del viento, niveles de índice UV y avisos.
* **📱 Sistema inteligente en 2 mensajes (Anti-recorte):**
  * **Mensaje 1 (Siempre):** Parte meteorológico compacto de 7 líneas con estado actual, temperatura, sensación térmica, mínima/máxima, humedad, índice UV y viento (actual, mínimo y máximo previsto con dirección y grados).
  * **Mensaje 2 (Condicional e independiente):** Solo se envía si se esperan **lluvias o nieve** o si hay una **alerta activa en Meteoalarm**, evitando que Android o iOS trunquen el mensaje.
* **🚨 Aviso urgente de Meteoalarm:** Opción para enviar una notificación inmediata en cuanto se active o actualice una alerta oficial fuera de la hora programada.
* **🖼️ Iconos e Imágenes personalizadas:** Soporte para icono de barra de estado (`notification_icon`), avatar lateral (`icon_url`) e imagen desplegable (`image`, ideal para radares de lluvia o cámaras) tanto en el parte diario como en las alertas.

### 🔗 Importar este Blueprint
* **URL Raw para Home Assistant:**
  ```text
  https://raw.githubusercontent.com/jangelgon1/ha-blueprints/main/weather_report_aemet_multilang.yaml
  ```

### 📱 Ejemplo de Salida
> **☀️ El Tiempo en Moreaga**
> ☁️ Estado: Nublado
> 🌡️ Ahora: 12.5°C (Sensación: 13.0°C)
> 🌡️ Mín / Máx: 8.0°C / 14.5°C
> 💧 Humedad: 78% | ☀️ Índice UV: 2.0 (Bajo)
> 💨 Viento:
> • Ahora: 11 km/h (NO 315°)
> • Mín / Máx hoy: 6 (O 270°) / 24 km/h (NO 320°)

---

## 2️⃣ Agente IA Resumen Diario — Agenda & Tiempo (`v2.0.1`)

Asistente personal diario conectado a tu **Conversation Agent** de Home Assistant para empezar el día con un resumen natural, cercano y motivador.

### ✨ Características
* **🤖 Compatible con cualquier Agente de Conversación:** Funciona con **Google Gemini**, **OpenAI (ChatGPT)**, **Ollama** o cualquier agente configurado en Home Assistant.
* **🌐 Prompts integrados en 3 idiomas:** Incluye instrucciones optimizadas por defecto en **Español**, **English (UK)** y **Euskara**, además de permitir escribir un *prompt* personalizado.
* **🌦️ Contexto meteorológico y Meteoalarm:** Recopila estado actual, temperaturas mínima/máxima, humedad, viento, probabilidad de precipitación y alertas activas para recomendar cómo vestirse.
* **📅 Integración con múltiples calendarios:** Extrae y formatea de manera limpia las citas, reuniones, cumpleaños o aniversarios de las próximas horas (configurable).
* **📱 Notificaciones enriquecidas:** Selector visual de dispositivos móviles (`mobile_app`), notificación persistente en Home Assistant, interruptor manual (`input_boolean`) e iconos/imágenes personalizadas.

### 🔗 Importar este Blueprint
* **URL Raw para Home Assistant:**
  ```text
  https://raw.githubusercontent.com/jangelgon1/ha-blueprints/main/daily_ai_agent_multilang.yaml
  ```

### 💡 Nota sobre Google Gemini en Europa
Si utilizas **Google AI Conversation** en España/Europa y recibes el error `429 Too Many Requests (quota_limit_value: 0)` con modelos experimentales o recientes (como `gemini-3.1-flash-lite`), abre la configuración del agente en **Ajustes → Dispositivos y servicios → Google Gemini → ⚙️**, desmarca **Configuración recomendada** y selecciona un modelo con capa gratuita activa en Europa como **`gemini-2.5-flash`** o **`gemini-2.0-flash`**.

---

## 🚀 Instalación General en Home Assistant

### Método 1: Importación directa desde URL
1. En Home Assistant, ve a **Ajustes → Automatizaciones y escenas → Blueprints**.
2. Pulsa en **Importar Blueprint** (abajo a la derecha).
3. Pega la **URL Raw** del blueprint que quieras instalar y haz clic en **Vista previa → Importar**.

### Método 2: Instalación manual
1. Descarga el archivo `.yaml` deseado desde este repositorio.
2. Cópialo dentro de la carpeta `/config/blueprints/automation/` de tu Home Assistant.
3. Recarga las automatizaciones en **Herramientas para desarrolladores → YAML → Automatizaciones**.

---

## 📝 Historial de Versiones

### `weather_report_aemet_multilang.yaml`
* **`1.9.0`**: Soporte para iconos de barra de estado (`notification_icon`), avatar lateral (`icon_url`) e imágenes adjuntas (`image`) en parte diario y alertas.
* **`1.8.1`**: Separación del estado del cielo y la temperatura actual en líneas independientes en el móvil.
* **`1.8.0`**: División en 2 notificaciones independientes cuando hay previsión de lluvia/nieve o alerta de Meteoalarm.

### `daily_ai_agent_multilang.yaml`
* **`2.0.1`**: Corrección de formato en listado de eventos de calendario y configuración de `source_url`.
* **`2.0.0`**: Soporte multilingüe (`ES`, `EN-GB`, `EU`), integración de pronóstico diario, Meteoalarm, selector visual de dispositivos móviles e iconos/imágenes personalizadas.
