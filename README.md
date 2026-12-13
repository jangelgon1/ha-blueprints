# 🏠 Home Assistant Blueprints

Colección de planos (*Blueprints*) listos para importar en **Home Assistant** (`2024.12.0+`), diseñados con soporte multilingüe (**Español de España**, **Inglés Británico** y **Euskera**) y optimizados para notificaciones móviles (Android / iOS) y panel de escritorio.

---

## 📋 Blueprints disponibles

### 1. ☀️ Informe Meteorológico Diario AEMET + Meteoalarm (`v1.9.8`)
**Archivo:** `weather_report_aemet_multilang.yaml`

[![Importar plano en Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fjangelgon1%2Fha-blueprints%2Fmain%2Fweather_report_aemet_multilang.yaml)

Genera informes meteorológicos diarios y alertas urgentes en tiempo real combinando la integración oficial de **AEMET** y **Meteoalarm**.

#### ✨ Características principales
* **Soporte multilingüe nativo:** Español (`es`), Inglés Británico (`en`) y Euskera (`eu`).
* **Datos meteorológicos completos:**
  * Estado actual del cielo traducido al idioma seleccionado.
  * Temperatura actual, sensación térmica (`apparent_temperature`), mínima y máxima del día (`°C` o `°F`).
  * Humedad relativa e Índice UV con nivel de riesgo (*Bajo, Moderado, Alto, Muy alto, Extremo*).
  * Viento actual, mínimo y máximo previsto en 24 h (incluyendo racha máxima opcional) con dirección cardinal y grados.
* **Notificaciones inteligentes divididas en móvil (Android / iOS):**
  * **Notificación 1 (Parte diario):** Resumen meteorológico limpio con iconos, avatar e imagen opcional (radar o cámara).
  * **Notificación 2 (Alertas y precipitación):** Se envía únicamente cuando hay previsión de lluvia, nieve o una alerta activa en **Meteoalarm**, con prioridad alta (`time-sensitive` / `high`) en caso de alerta meteorológica.
* **Disparo automático en tiempo real por Meteoalarm:** Si se activa una alerta nueva o cambia su titular/nivel de gravedad fuera de horario, envía un aviso inmediato sin esperar al parte diario.
* **Notificación persistente en Home Assistant:** Formato estructurado en Markdown compatible con el panel web y escritorio.
* **Múltiples disparadores:** Hora programada, etiqueta NFC, interruptor auxiliar (`input_boolean`) o cambio de estado/titular en Meteoalarm.

#### 🚀 Importación manual por URL
```text
https://raw.githubusercontent.com/jangelgon1/ha-blueprints/main/weather_report_aemet_multilang.yaml
```

---

### 2. 🚪 Notificación de Puerta / Ventana Abierta (`v2.0.0`)
**Archivo:** `contact_sensor_left_open_multilang.yaml`

[![Importar plano en Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fjangelgon1%2Fha-blueprints%2Fmain%2Fcontact_sensor_left_open_multilang.yaml)

Notifica cuando una puerta, ventana, frigorífico o sensor de contacto permanece abierto durante un tiempo configurable, eliminando automáticamente el aviso al cerrarse.

#### ✨ Características principales
* **Soporte multilingüe nativo:** Mensajes dinámicos en Español (`es`), Inglés Británico (`en`) y Euskera (`eu`), incluyendo cálculo de minutos transcurridos en recordatorios repetidos.
* **Soporte para grupos de sensores:** Enumera automáticamente las entidades abiertas dentro de un grupo (`binary_sensor` group) con la conjunción propia de cada idioma (`y`, `&`, `eta`).
* **Borrado automático al cerrar:** Retira la notificación del teléfono (y del panel persistente de Home Assistant si está activado) tras cerrarse el sensor.
* **Configuración visual moderna:** Selector directo de dispositivos móviles, secciones colapsables, iconos MDI, colores en Android, niveles de interrupción en iOS y acciones personalizadas al abrir o cerrar.

#### 🚀 Importación manual por URL
```text
https://raw.githubusercontent.com/jangelgon1/ha-blueprints/main/contact_sensor_left_open_multilang.yaml
```

---

### 3. 🤖 Agente Diario IA Multilingüe (`daily_ai_agent_multilang.yaml`)
**Archivo:** `daily_ai_agent_multilang.yaml`

[![Importar plano en Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fjangelgon1%2Fha-blueprints%2Fmain%2Fdaily_ai_agent_multilang.yaml)

Automatización para generar resúmenes diarios personalizados mediante agentes de conversación / IA en Home Assistant con soporte multilingüe.

#### 🚀 Importación manual por URL
```text
https://raw.githubusercontent.com/jangelgon1/ha-blueprints/main/daily_ai_agent_multilang.yaml
```

---

## 🛠️ Requisitos recomendados
* **Home Assistant:** Versión `2024.12.0` o superior (necesario para la sintaxis moderna de disparadores, secciones colapsables y `weather.get_forecasts`).
* **App oficial de Home Assistant** en Android o iOS para recibir notificaciones enriquecidas con iconos, colores, acciones y borrado automático.
* **Integración AEMET OpenData** *(requerida para `weather_report_aemet_multilang.yaml`)* y **Meteoalarm** *(opcional para avisos oficiales)*.

---

## 📝 Historial de versiones
* **`contact_sensor_left_open_multilang.yaml` `v2.0.0` (2026-12-13):** Versión inicial modernizada con soporte multilingüe (`es`, `en`, `eu`), selector visual de dispositivos móviles, secciones colapsables, soporte de notificaciones persistentes en escritorio y borrado automático al cerrar.
* **`weather_report_aemet_multilang.yaml` `v1.9.8` (2026-12-13):** Corregidos los saltos de línea en la notificación persistente del panel web/escritorio de Home Assistant usando separadores HTML seguros (`md_br`), manteniendo el formato móvil y evitando errores de escape YAML.
