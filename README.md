# 🏠 Home Assistant Blueprints

![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2024.12%2B-41BDF5?style=for-the-badge&logo=home-assistant&logoColor=white)
![Idiomas](https://img.shields.io/badge/Idiomas-ES--ES%20%7C%20EN--GB%20%7C%20EU-2EA44F?style=for-the-badge&logo=google-translate&logoColor=white)
![Blueprints](https://img.shields.io/badge/Blueprints-5%20Disponibles-orange?style=for-the-badge&logo=yaml&logoColor=white)
![Android TV](https://img.shields.io/badge/TvOverlay%20UI%20%26%20Android%20TV-Soportado-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Blueprints Store](https://img.shields.io/badge/Blueprints%20Store-Compatible-blueviolet?style=for-the-badge)

Colección de planos (*Blueprints*) listos para importar en **Home Assistant** (`2024.12.0+`), diseñados con soporte multilingüe (**Español de España**, **Inglés Británico** y **Euskera**) y optimizados para notificaciones móviles interactivas (Android / iOS), televisores **Android TV / Fire TV** (soporte dual para **TvOverlay UI** y **Notifications for Android TV**) y panel de escritorio.

---

## ⚡ Resumen rápido

| Blueprint | Versión | Descripción breve | Importación directa |
| :--- | :---: | :--- | :---: |
| [☀️ Informe Meteorológico AEMET + Meteoalarm](#1--informe-meteorológico-diario-aemet--meteoalarm-v210) | `v2.1.0` | Parte diario completo (temperatura, sensación térmica, UV, viento, lluvia/nieve), alertas urgentes de Meteoalarm y envío dual a TvOverlay UI / Android TV. | [![Importar plano en Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fjangelgon1%2Fha-blueprints%2Fmain%2Fweather_report_aemet_multilang.yaml) |
| [🚪 Notificación de Puerta / Ventana Abierta](#2--notificación-de-puerta--ventana-abierta-v220) | `v2.2.0` | Aviso multilingüe en móvil y TvOverlay UI / Android TV cuando una puerta, ventana o grupo queda abierto, con recordatorios y borrado automático al cerrar. | [![Importar plano en Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fjangelgon1%2Fha-blueprints%2Fmain%2Fcontact_sensor_left_open_multilang.yaml) |
| [🤖 Agente IA Resumen Diario / Agenda & Tiempo](#3--agente-ia-resumen-diario--agenda--tiempo-v220) | `v2.2.0` | Briefing matinal redactado por IA (Ollama, Gemini, OpenAI) combinando tiempo, alertas Meteoalarm y eventos de calendario en móvil y TvOverlay UI / TV. | [![Importar plano en Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fjangelgon1%2Fha-blueprints%2Fmain%2Fdaily_ai_agent_multilang.yaml) |
| [🌙 Resumen Nocturno de Seguridad, Energía y Mañana](#4--resumen-nocturno-de-seguridad-energía-y-mañana-v171) | `v1.7.1` | Chequeo antes de acostarse con botones interactivos (apagar luces / armar alarma), consumo eléctrico del día y previsión de mañana en móvil y TvOverlay UI / TV. | [![Importar plano en Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fjangelgon1%2Fha-blueprints%2Fmain%2Fnightly_security_energy_summary.yaml) |
| [🐝 Ocupación de Habitación — Wasp in a Box](#5--ocupación-de-habitación--wasp-in-a-box-v120) | `v1.2.0` | Detección real de ocupación (puerta + movimiento con opción de sensor invertido), encendido nocturno/lux de luces hasta quedar libre y avisos opcionales en móvil/TV. | [![Importar plano en Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fjangelgon1%2Fha-blueprints%2Fmain%2Fwasp_in_a_box_occupancy_multilang.yaml) |

---

## 📋 Documentación detallada

### 1. ☀️ Informe Meteorológico Diario AEMET + Meteoalarm (`v2.1.0`)
**Archivo:** `weather_report_aemet_multilang.yaml`

[![Importar plano en Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fjangelgon1%2Fha-blueprints%2Fmain%2Fweather_report_aemet_multilang.yaml)

Genera informes meteorológicos diarios y alertas urgentes en tiempo real combinando la integración oficial de **AEMET** y **Meteoalarm**, con envío simultáneo a móviles, panel web y televisores Android TV.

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
* **Soporte dual optimizado para Android TV / Fire TV:**
  * **TvOverlay UI (`tvoverlay_ui.notify`):** Envía los 4 datos clave separados por barras (`Estado y temp | Mín/Máx | Lluvia y viento | Meteoalarm o UV`) para una lectura limpia dentro de las 4 líneas de la tarjeta en pantalla, admitiendo selector visual de dispositivos o identificadores estables (`target`) e icono HTTP/HTTPS.
  * **Notifications for Android TV (`notify.send_message`):** Envía el parte meteorológico completo con saltos de línea reales por elemento.
  * Incluye opción para mostrar avisos en TV **únicamente en alertas urgentes de Meteoalarm**.
* **Disparo automático en tiempo real por Meteoalarm:** Si se activa una alerta nueva o cambia su titular/nivel de gravedad fuera de horario, envía un aviso inmediato sin esperar al parte diario.
* **Notificación persistente en Home Assistant:** Formato estructurado en Markdown compatible con el panel web y escritorio.
* **Múltiples disparadores:** Hora programada, etiqueta NFC, interruptor auxiliar (`input_boolean`) o cambio de estado/titular en Meteoalarm.

#### 🛠️ Requisitos específicos
* **Integración AEMET OpenData** (o cualquier entidad `weather` compatible con pronósticos diarios y horarios).
* **Integración Meteoalarm** *(opcional, recomendada para avisos meteorológicos oficiales)*.
* **Integración TvOverlay UI (`tvoverlay_ui`)** o **Notifications for Android TV / Fire TV (`nfandroidtv`)** *(opcional, para mostrar avisos en televisión)*.

#### 🚀 Importación manual por URL
```text
https://raw.githubusercontent.com/jangelgon1/ha-blueprints/main/weather_report_aemet_multilang.yaml
```

---

### 2. 🚪 Notificación de Puerta / Ventana Abierta (`v2.2.0`)
**Archivo:** `contact_sensor_left_open_multilang.yaml`

[![Importar plano en Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fjangelgon1%2Fha-blueprints%2Fmain%2Fcontact_sensor_left_open_multilang.yaml)

Notifica en móvil y televisores Android TV cuando una puerta, ventana, frigorífico o sensor de contacto permanece abierto durante un tiempo configurable, eliminando automáticamente el aviso al cerrarse.

#### ✨ Características principales
* **Soporte multilingüe nativo:** Mensajes dinámicos en Español (`es`), Inglés Británico (`en`) y Euskera (`eu`), incluyendo cálculo de minutos transcurridos en recordatorios repetidos.
* **Soporte para grupos de sensores:** Enumera automáticamente las entidades abiertas dentro de un grupo (`binary_sensor` group) con la conjunción propia de cada idioma (`y`, `&`, `eta`).
* **Soporte dual optimizado para Android TV / Fire TV:** Permite elegir entre **TvOverlay UI** (con selector de dispositivo, identificador estable `target` e icono URL opcional) y **Notifications for Android TV** (`notify.send_message`).
* **Borrado automático al cerrar:** Retira la notificación del teléfono (y del panel persistente de Home Assistant si está activado) tras cerrarse el sensor.
* **Configuración visual moderna:** Selector directo de dispositivos móviles, secciones colapsables, iconos MDI, colores en Android, niveles de interrupción en iOS y acciones personalizadas al abrir o cerrar.

#### 🛠️ Requisitos específicos
* Al menos una entidad `binary_sensor` (puerta, ventana, frigorífico o grupo de sensores) o `input_boolean`.
* **Integración TvOverlay UI (`tvoverlay_ui`)** o **Notifications for Android TV / Fire TV (`nfandroidtv`)** *(opcional)*.

#### 🚀 Importación manual por URL
```text
https://raw.githubusercontent.com/jangelgon1/ha-blueprints/main/contact_sensor_left_open_multilang.yaml
```

---

### 3. 🤖 Agente IA Resumen Diario / Agenda & Tiempo (`v2.2.0`)
**Archivo:** `daily_ai_agent_multilang.yaml`

[![Importar plano en Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fjangelgon1%2Fha-blueprints%2Fmain%2Fdaily_ai_agent_multilang.yaml)

Tu asistente diario impulsado por Inteligencia Artificial en **Español (ES)**, **Inglés Británico (EN-GB)** o **Euskera (EU)**. Combina el pronóstico meteorológico, las alertas de Meteoalarm y tus eventos de calendario para redactar un resumen matinal cercano y motivador en tu móvil y televisor.

#### ✨ Características principales
* **Prompts multilingües optimizados de serie:** Genera el briefing en Español (`es`), Inglés Británico (`en`) o Euskera (`eu`) sin necesidad de configurar instrucciones manualmente, o permite definir un *prompt* personalizado.
* **Contexto diario completo:**
  * Pronóstico meteorológico diario (`weather.get_forecasts`) con estado actual, temperatura actual/mínima/máxima, humedad, viento y probabilidad/cantidad de precipitación.
  * Det detección de alertas activas de **Meteoalarm** (severidad, titular y descripción) elevando automáticamente la prioridad en móvil (`high`).
  * Lectura y formateo limpio de múltiples **calendarios** (`calendar.get_events`) en un rango horario configurable, destacando citas y cumpleaños u omitiendo la sección si no hay eventos.
  * Contextualización geográfica mediante entidad `zone` o nombre de localidad personalizado.
* **Soporte dual optimizado para Android TV / Fire TV:**
  * **TvOverlay UI (`tvoverlay_ui.notify`):** Muestra una tarjeta compacta de 4 datos clave separados por barras (`Tiempo y temp | Lluvia | Agenda del día | Meteoalarm`).
  * **Notifications for Android TV (`notify.send_message`):** Envía el resumen completo redactado por la IA con saltos de línea reales.
* **Notificaciones enriquecidas en móvil y escritorio:** Selector visual de dispositivos móviles (`mobile_app`), servicio adicional opcional, icono de barra de estado, avatar lateral, imagen adjunta y notificación persistente.
* **Disparadores:** Hora programada diaria e interruptor virtual (`input_boolean`) para pruebas o lanzamiento manual.

#### 🛠️ Requisitos específicos
* **Agente de Conversación (`conversation_agent`)** configurado en Home Assistant (por ejemplo: **Ollama**, **Google Gemini**, **OpenAI** o **Anthropic**). *(Nota: Si usas Ollama en local, se recomienda desactivar el control de dispositivos en ese agente para evitar errores de preparación de API).*
* **Entidad meteorológica (`weather`)** y, opcionalmente, **Meteoalarm** (`binary_sensor`), **Calendarios** (`calendar`) y **TvOverlay UI** o **Notifications for Android TV**.

#### 🚀 Importación manual por URL
```text
https://raw.githubusercontent.com/jangelgon1/ha-blueprints/main/daily_ai_agent_multilang.yaml
```

---

### 4. 🌙 Resumen Nocturno de Seguridad, Energía y Mañana (`v1.7.1`)
**Archivo:** `nightly_security_energy_summary.yaml`

[![Importar plano en Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fjangelgon1%2Fha-blueprints%2Fmain%2Fnightly_security_energy_summary.yaml)

Envía un parte nocturno completo antes de acostarse en **Español (ES)**, **Inglés Británico (EN-GB)** o **Euskera (EU)** para comprobar la seguridad de la vivienda, el gasto eléctrico del día y el tiempo de mañana, permitiendo actuar directamente desde el teléfono.

#### ✨ Características principales
* **Botones interactivos inteligentes en móvil (Android / iOS):**
  * **💡 Apagar luces (`Apagar luces` / `Turn off lights` / `Argiak itzali`):** Aparece automáticamente si quedó alguna luz o enchufe vigilado encendido y los apaga con un toque.
  * **🛡️ Armar alarma (`Armar alarma` / `Arm alarm` / `Alarma armatu`):** Aparece si el panel de alarma está desarmado y la arma en el modo elegido (`noche`, `casa` o `ausente`, con soporte opcional de PIN).
  * **🌙 Buenas noches (`Buenas noches` / `Goodnight all` / `Gabon dena egin`):** Si hay luces encendidas y la alarma está desarmada, ejecuta ambas acciones a la vez y confirma en el teléfono.
* **Soporte dual optimizado para Android TV / Fire TV:**
  * **TvOverlay UI (`tvoverlay_ui.notify`):** Muestra un resumen compacto de los 4 datos clave separados por barras (`Accesos | Alarma | Consumo hoy | Mañana`) adaptado al límite de 4 líneas de TvOverlay.
  * **Notifications for Android TV (`notify.send_message`):** Envía el desglose completo con saltos de línea reales por elemento.
* **Revisión de seguridad y accesos:** Comprueba puertas, ventanas o cerraduras (`binary_sensor` / `lock`) y el estado del panel de alarma (`Alarmo` / `alarm_control_panel`). Si detecta algún acceso abierto, alarma desarmada o alerta meteorológica activa, cambia automáticamente el color del aviso a rojo en móvil, el icono a `mdi:shield-alert` y eleva la prioridad a urgente.
* **Control de luces, enchufes y electrodomésticos:** Lista luces o interruptores encendidos y detecta electrodomésticos en marcha (lavadora, lavavajillas, secadora, horno) mediante sensores de potencia (`W`) con umbral configurable o sensores binarios.
* **Balance eléctrico del día:** Muestra la energía consumida (`kWh`) y el coste acumulado del día (`€`, compatible con PVPC / e-data), además de adelantar opcionalmente el precio mínimo eléctrico para mañana.
* **Adelanto meteorológico para mañana:** Resume estado del cielo, temperaturas mínima/máxima y probabilidad de precipitación para el día siguiente junto con avisos activos de **Meteoalarm**.

#### 🛠️ Requisitos específicos
* Todos los grupos de sensores son opcionales: activa únicamente los bloques que utilices (accesos, alarma, luces, consumo/coste eléctrico, entidad `weather`, `Meteoalarm`, **TvOverlay UI** o **Notifications for Android TV**).

#### 🚀 Importación manual por URL
```text
https://raw.githubusercontent.com/jangelgon1/ha-blueprints/main/nightly_security_energy_summary.yaml
```

---

### 5. 🐝 Ocupación de Habitación — Wasp in a Box (`v1.2.0`)
**Archivo:** `wasp_in_a_box_occupancy_multilang.yaml`

[![Importar plano en Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fjangelgon1%2Fha-blueprints%2Fmain%2Fwasp_in_a_box_occupancy_multilang.yaml)

Implementa el principio **"Wasp in a Box"** (*avispa en una caja*) en **Español (ES)**, **Inglés Británico (EN-GB)** o **Euskera (EU)** para detectar de forma fiable si una habitación está ocupada combinando un sensor de puerta y un sensor de movimiento/presencia, encendiendo las luces de noche o con baja luminosidad y manteniéndolas encendidas hasta que la estancia quede libre.

#### ✨ Características principales
* **Lógica precisa *Wasp in a Box* con opción de sensor invertido:**
  * Marca la estancia como ocupada (`on`) al abrirse la puerta o detectarse movimiento.
  * Mantiene la ocupación activa si la puerta está cerrada y hubo movimiento previo dentro de la estancia (evitando que se apaguen las luces aunque permanezcas quieto).
  * Libera la ocupación (`off`) cuando cesa el movimiento con la puerta abierta, tras cerrarse la puerta sin movimiento posterior, o si la puerta queda abierta sin actividad tras un tiempo configurable.
  * Incluye interruptor **`Invertir lógica del sensor de puerta`** para sensores magnéticos cuyo estado interno sea `on` cerrada y `off` abierta.
* **Control automático de iluminación integrado (opcional):**
  * Permite seleccionar luces o interruptores (`light` / `switch`) y definir el porcentaje de brillo inicial.
  * **Filtro solar configurable (`night_only` por defecto):** Enciende las luces únicamente de noche tomando `sun.sun` con desplazamiento personalizable en minutos respecto al **ocaso** (`sunset_offset_minutes`) y al **amanecer** (`sunrise_offset_minutes`), o bien por **sensor de luminosidad (`lux`)**, combinación de ambos o 24 horas.
  * Mantiene las luces encendidas durante toda la ocupación y las apaga automáticamente al liberarse la estancia.
* **Acciones extra personalizadas:** Bloques opcionales para ejecutar acciones adicionales al ocuparse o liberarse la estancia (climatización, música, escenas).
* **Notificaciones inteligentes y modo vigilancia (`ES` / `EN-GB` / `EU`):**
  * **Modos flexibles:** Desactivadas por defecto (ideal para habitaciones de paso), solo al detectarse ocupación, o tanto al ocupar como al liberar.
  * **Filtro opcional de alarma:** Si vinculas un panel `alarm_control_panel`, las notificaciones solo se envían cuando la alarma esté armada.
* **Soporte dual para Android TV / Fire TV:** Compatible tanto con **TvOverlay UI** (`tvoverlay_ui.notify`, con selector visual de dispositivo o identificador estable `target` e icono URL) como con **Notifications for Android TV** (`notify.send_message`).

#### 🛠️ Requisitos específicos
* Un sensor magnético de puerta (`binary_sensor` o grupo) y un sensor de movimiento (`binary_sensor` o grupo).
* Dos ayudantes creados en **Ajustes → Dispositivos y servicios → Ayudantes**:
  * Un **Alternar** (`input_boolean`) para almacenar el estado de ocupación de la habitación.
  * Una **Fecha y/u hora** (`input_datetime` con fecha y hora) para registrar el último movimiento detectado.

#### 🚀 Importación manual por URL
```text
https://raw.githubusercontent.com/jangelgon1/ha-blueprints/main/wasp_in_a_box_occupancy_multilang.yaml
```

---

## ⚙️ Requisitos generales
* **Home Assistant:** Versión `2024.12.0` o superior (necesario para la sintaxis moderna de disparadores, secciones colapsables, `weather.get_forecasts`, `calendar.get_events` y `notify.send_message`).
* **App oficial de Home Assistant** en Android o iOS para recibir notificaciones enriquecidas con iconos, colores, botones interactivos y borrado automático.
* **TvOverlay UI (`tvoverlay_ui`)** *(recomendado)* o **Notifications for Android TV / Fire TV (`nfandroidtv`)** *(opcional)* para visualizar los avisos directamente en el televisor.

---

## 📝 Historial de versiones
* **`wasp_in_a_box_occupancy_multilang.yaml` `v1.2.0` (2026-12-13):** Añadido interruptor para invertir la lógica del sensor de puerta (`invert_door_sensor`), control automático integrado de iluminación con filtro solar (ocaso/amanecer +/- minutos) y luminosidad (`lux`), acciones extra al ocupar/liberar y notificaciones multilingües (*ES / EN-GB / EU*) en móvil y **TvOverlay UI / Notifications for Android TV**.
* **`nightly_security_energy_summary.yaml` `v1.7.1` (2026-12-13):** Soporte dual para Android TV con **TvOverlay UI** (4 datos clave separados por `|`) y **Notifications for Android TV** (`notify.send_message` con saltos de línea reales `
`), además de botones interactivos dinámicos en móvil.
* **`weather_report_aemet_multilang.yaml` `v2.1.0` (2026-12-13):** Añadido soporte dual para **TvOverlay UI** (resumen de 4 datos clave separado por `|`) y **Notifications for Android TV** (`notify.send_message` con saltos de línea reales).
* **`contact_sensor_left_open_multilang.yaml` `v2.2.0` (2026-12-13):** Añadido soporte dual para **TvOverlay UI** (con selector de dispositivo, identificador estable `target` e icono HTTP/HTTPS) y **Notifications for Android TV** (`notify.send_message`).
* **`daily_ai_agent_multilang.yaml` `v2.2.0` (2026-12-13):** Añadido soporte dual para **TvOverlay UI** (resumen de 4 datos clave separado por `|`) y **Notifications for Android TV** (`notify.send_message` con saltos de línea reales).
