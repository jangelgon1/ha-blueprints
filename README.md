# 🏠 Home Assistant Blueprints — `jangelgon1/ha-blueprints`

Colección de planos (*Blueprints*) listos para importar en **Home Assistant** (`2024.12.0+`), diseñados con soporte multilingüe (**Español de España**, **Inglés Británico** y **Euskera**) y optimizados para notificaciones móviles (Android / iOS) y panel de escritorio.

---

## 📋 Blueprints disponibles

### 1. ☀️ Informe Meteorológico Diario AEMET + Meteoalarm (`v1.9.8`)
**Archivo:** `weather_report_aemet_multilang.yaml`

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

#### 🚀 Importación rápida en Home Assistant
Pega la siguiente URL en **Ajustes → Automatizaciones y escenas → Planos → Importar plano**:

```text
https://raw.githubusercontent.com/jangelgon1/ha-blueprints/main/weather_report_aemet_multilang.yaml
```

*(Si ya lo tenías importado anteriormente y quieres forzar la descarga de la última versión sin caché, añade `?v=198` al final de la URL).*

---

### 2. 🤖 Agente Diario IA Multilingüe (`daily_ai_agent_multilang.yaml`)
**Archivo:** `daily_ai_agent_multilang.yaml`

Automatización para generar resúmenes diarios personalizados mediante agentes de conversación / IA en Home Assistant con soporte multilingüe.

#### 🚀 Importación rápida en Home Assistant
```text
https://raw.githubusercontent.com/jangelgon1/ha-blueprints/main/daily_ai_agent_multilang.yaml
```

---

## 🛠️ Requisitos recomendados
* **Home Assistant:** Versión `2024.12.0` o superior (necesario para `weather.get_forecasts`).
* **Integración AEMET OpenData** configurada en Home Assistant.
* **Integración Meteoalarm** *(opcional, recomendada para avisos meteorológicos oficiales)*.
* **App oficial de Home Assistant** en Android o iOS para recibir notificaciones enriquecidas con botones de acción e imágenes.

---

## 📝 Historial de versiones (`weather_report_aemet_multilang.yaml`)
* **`v1.9.8` (2026-12-13):** Corregidos los saltos de línea en la notificación persistente del panel web/escritorio de Home Assistant usando separadores HTML seguros (`md_br`), manteniendo el formato móvil y evitando errores de escape YAML.
* **`v1.9.5` – `v1.9.7`:** Separación de notificaciones móviles en parte diario y alertas/precipitación, disparo urgente por cambios en Meteoalarm y optimización de saltos de línea para Android/iOS.
