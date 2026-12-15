# 🏠 Home Assistant Blueprints

![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2024.12%2B-41BDF5?style=for-the-badge&logo=home-assistant&logoColor=white)
![Idiomas](https://img.shields.io/badge/Idiomas-ES--ES%20%7C%20EN--GB%20%7C%20EU-2EA44F?style=for-the-badge&logo=google-translate&logoColor=white)
![Blueprints](https://img.shields.io/badge/Blueprints-7%20Disponibles-orange?style=for-the-badge&logo=yaml&logoColor=white)
![Android TV](https://img.shields.io/badge/Android%20TV%20%2F%20Fire%20TV-TvOverlay%20UI%20%26%20nfandroidtv-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Blueprints Store](https://img.shields.io/badge/Blueprints%20Store-Compatible-blueviolet?style=for-the-badge)

Colección de planos (*Blueprints*) listos para importar en **Home Assistant** (`2024.12.0+`), diseñados con soporte multilingüe (**Español de España**, **Inglés Británico** y **Euskera**) y optimizados para notificaciones móviles interactivas (Android / iOS), televisores **Android TV / Fire TV** (**TvOverlay UI** y **Notifications for Android TV**) y panel de escritorio.

---

## ⚡ Resumen rápido

| Blueprint | Versión | Descripción breve | Importación directa |
| :--- | :---: | :--- | :---: |
| [☀️ Informe Meteorológico AEMET + Meteoalarm](#1--informe-meteorológico-diario-aemet--meteoalarm-v210) | `v2.1.0` | Parte diario completo (temperatura, sensación térmica, UV, viento, lluvia/nieve), alertas urgentes en tiempo real de Meteoalarm y envío dual a Android TV. | [![Importar plano en Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fjangelgon1%2Fha-blueprints%2Fmain%2Fweather_report_aemet_multilang.yaml) |
| [🚪 Notificación de Puerta / Ventana Abierta](#2--notificación-de-puerta--ventana-abierta-v220) | `v2.2.0` | Aviso multilingüe en móvil y Android TV cuando una puerta, ventana o grupo de sensores queda abierto, con recordatorios y borrado automático al cerrar. | [![Importar plano en Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fjangelgon1%2Fha-blueprints%2Fmain%2Fcontact_sensor_left_open_multilang.yaml) |
| [🤖 Agente IA Resumen Diario / Agenda & Tiempo](#3--agente-ia-resumen-diario--agenda--tiempo-v220) | `v2.2.0` | Briefing matinal redactado por IA (Ollama, Gemini, OpenAI) combinando tiempo, alertas Meteoalarm y eventos de calendario en móvil y TV. | [![Importar plano en Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fjangelgon1%2Fha-blueprints%2Fmain%2Fdaily_ai_agent_multilang.yaml) |
| [🌙 Resumen Nocturno de Seguridad, Energía y Mañana](#4--resumen-nocturno-de-seguridad-energía-y-mañana-v171) | `v1.7.1` | Chequeo antes de acostarse con botones interactivos (apagar luces / armar alarma), consumo eléctrico del día y previsión de mañana en móvil y TV. | [![Importar plano en Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fjangelgon1%2Fha-blueprints%2Fmain%2Fnightly_security_energy_summary.yaml) |
| [📦 Ocupación Inteligente (Wasp in a Box)](#5--ocupación-inteligente--wasp-in-a-box-v120) | `v1.2.0` | Detección precisa de ocupación por puerta y movimiento con sensor de puerta invertido opcional, control automático de luces nocturnas/lux y alertas. | [![Importar plano en Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fjangelgon1%2Fha-blueprints%2Fmain%2Fwasp_in_a_box_occupancy_multilang.yaml) |
| [🧺 Alerta de Electrodoméstico Finalizado](#6--alerta-de-electrodoméstico-finalizado--duración-y-energía-v110) | `v1.1.0` | Detecta inicio y fin por potencia (W), calcula duración, kWh y coste (€), con corte automático de corriente en reposo y recordatorio de descarga. | [![Importar plano en Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fjangelgon1%2Fha-blueprints%2Fmain%2Fappliance_finished_alert_multilang.yaml) |
| [💡 Iluminación Inteligente por Sensor](#7--iluminación-inteligente-por-sensor--luz-nocturna-y-aviso-v100) | `v1.0.0` | Control completo por movimiento/presencia con brillo, Kelvin/RGB, aviso atenuado antes de apagar, modo Luz Nocturna, Bypass y avisos en móvil/TV. | [![Importar plano en Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fjangelgon1%2Fha-blueprints%2Fmain%2Fsensor_light_multilang.yaml) |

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
* **Soporte dual para Android TV / Fire TV:** Permite elegir entre **TvOverlay UI** (`tvoverlay_ui.notify` con los 4 datos clave separados por `|` e identificador estable `target`) y **Notifications for Android TV** (`notify.send_message` con saltos de línea reales), incluyendo opción de enviar solo alertas urgentes de Meteoalarm.
* **Disparo automático en tiempo real por Meteoalarm:** Si se activa una alerta nueva o cambia su titular/nivel de gravedad fuera de horario, envía un aviso inmediato sin esperar al parte diario.
* **Notificación persistente en Home Assistant:** Formato estructurado en Markdown compatible con el panel web y escritorio.

#### 🛠️ Requisitos específicos
* **Integración AEMET OpenData** (o cualquier entidad `weather` compatible con pronósticos diarios y horarios).
* **Integración Meteoalarm** *(opcional, recomendada para avisos meteorológicos oficiales)*.
* **TvOverlay UI** o **Notifications for Android TV / Fire TV** *(opcional)*.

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
* **Soporte dual para Android TV / Fire TV:** Compatible tanto con **TvOverlay UI** (selector de dispositivo o `target` estable e icono externo URL) como con **Notifications for Android TV** (`notify.send_message`).
* **Borrado automático al cerrar:** Retira la notificación del teléfono (y del panel persistente de Home Assistant si está activado) tras cerrarse el sensor.
* **Configuración visual moderna:** Selector directo de dispositivos móviles, secciones colapsables, iconos MDI, colores en Android, niveles de interrupción en iOS y acciones personalizadas al abrir o cerrar.

#### 🛠️ Requisitos específicos
* Al menos una entidad `binary_sensor` (puerta, ventana, frigorífico o grupo de sensores) o `input_boolean`.
* **TvOverlay UI** o **Notifications for Android TV / Fire TV** *(opcional)*.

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
  * Detección de alertas activas de **Meteoalarm** (severidad, titular y descripción) elevando automáticamente la prioridad en móvil (`high`).
  * Lectura y formateo limpio de múltiples **calendarios** (`calendar.get_events`) en un rango horario configurable, destacando citas y cumpleaños u omitiendo la sección si no hay eventos.
* **Notificaciones enriquecidas en móvil y TV:** Selector visual de dispositivos móviles (`mobile_app`), soporte dual para **TvOverlay UI** (resumen compacto de 4 datos clave separado por `|`) y **Notifications for Android TV** (texto completo con saltos de línea), icono, avatar, imagen adjunta y notificación persistente.

#### 🛠️ Requisitos específicos
* **Agente de Conversación (`conversation_agent`)** configurado en Home Assistant (por ejemplo: **Ollama**, **Google Gemini**, **OpenAI** o **Anthropic**). *(Nota: Si usas Ollama en local, se recomienda desactivar el control de dispositivos en ese agente para evitar errores de preparación de API).*
* **Entidad meteorológica (`weather`)** y, opcionalmente, **Meteoalarm** (`binary_sensor`), **Calendarios** (`calendar`) y **TvOverlay UI / Notifications for Android TV**.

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
* **Revisión de seguridad y accesos:** Comprueba puertas, ventanas o cerraduras (`binary_sensor` / `lock`) y el estado del panel de alarma (`Alarmo` / `alarm_control_panel`).
* **Control de luces, enchufes y electrodomésticos:** Lista luces o interruptores encendidos y detecta electrodomésticos en marcha (lavadora, lavavajillas, secadora, horno) mediante sensores de potencia (`W`) con umbral configurable o sensores binarios.
* **Balance eléctrico del día:** Muestra la energía consumida (`kWh`) y el coste acumulado del día (`€`, compatible con PVPC / e-data), además de adelantar opcionalmente el precio mínimo eléctrico para mañana.
* **Adelanto meteorológico para mañana y soporte dual de TV:** Resume el tiempo de mañana y alertas de **Meteoalarm**, enviando a **TvOverlay UI** (4 datos clave separados por `|`) o **Notifications for Android TV** (listado completo con saltos de línea).

#### 🛠️ Requisitos específicos
* Todos los grupos de sensores son opcionales: activa únicamente los bloques que utilices (accesos, alarma, luces, consumo/coste eléctrico, entidad `weather`, `Meteoalarm`, `TvOverlay UI` o `Notifications for Android TV`).

#### 🚀 Importación manual por URL
```text
https://raw.githubusercontent.com/jangelgon1/ha-blueprints/main/nightly_security_energy_summary.yaml
```

---

### 5. 📦 Ocupación Inteligente / Wasp in a Box (`v1.2.0`)
**Archivo:** `wasp_in_a_box_occupancy_multilang.yaml`

[![Importar plano en Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fjangelgon1%2Fha-blueprints%2Fmain%2Fwasp_in_a_box_occupancy_multilang.yaml)

Implementa el principio ***Wasp in a Box*** para detectar de forma fiable si una habitación o estancia sigue ocupada combinando un sensor de puerta y un sensor de movimiento (manteniendo la ocupación activa incluso si el sensor de movimiento deja de detectar actividad mientras la puerta permanezca cerrada).

#### ✨ Características principales
* **Lógica completa *Wasp in a Box* con puerta invertida opcional:** Incluye el interruptor **`Invertir lógica del sensor de puerta`** (`invert_door_sensor`) para sensores que reportan `off` al abrirse y `on` al cerrarse.
* **Control automático de luces nocturnas / poca luz (`lux`):**
  * Enciende las luces o interruptores seleccionados al detectarse ocupación y los mantiene encendidos hasta que la estancia queda libre.
  * Permite restringir el encendido automático únicamente a horas nocturnas (`sun.sun` con minutos de desplazamiento configurables para el **ocaso** y el **amanecer**), por debajo de un umbral de **luminosidad (`lux`)**, o ambos.
* **Notificaciones multilingües (`ES` / `EN-GB` / `EU`) y modo vigilancia:** Permite desactivar avisos, notificar solo al detectarse ocupación o al ocupar y liberar, con filtro opcional para notificar solo cuando el panel de alarma está armado.
* **Soporte dual para TV y acciones extra:** Compatible con **TvOverlay UI**, **Notifications for Android TV**, móviles (`mobile_app`), notificación persistente y acciones personalizadas adicionales.

#### 🛠️ Requisitos específicos
* Un sensor de puerta (`binary_sensor` o `input_boolean`) y un sensor de movimiento (`binary_sensor` o `input_boolean`).
* **Dos ayudantes (Helpers):** Un `input_boolean` para guardar el estado de ocupación de la estancia y un `input_datetime` (fecha y hora) para registrar el último movimiento.

#### 🚀 Importación manual por URL
```text
https://raw.githubusercontent.com/jangelgon1/ha-blueprints/main/wasp_in_a_box_occupancy_multilang.yaml
```

---

### 6. 🧺 Alerta de Electrodoméstico Finalizado / Duración y Energía (`v1.1.0`)
**Archivo:** `appliance_finished_alert_multilang.yaml`

[![Importar plano en Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fjangelgon1%2Fha-blueprints%2Fmain%2Fappliance_finished_alert_multilang.yaml)

Detecta automáticamente el inicio y la finalización de cualquier electrodoméstico (lavadora, lavavajillas, secadora, horno, etc.) mediante su sensor de potencia (`W`) y calcula el tiempo total empleado, la energía consumida (`kWh`) y el coste estimado (`€`).

#### ✨ Características principales
* **Detección inteligente por potencia (`W`):**
  * Confirma el arranque cuando el consumo supera el umbral configurado (ej. `> 10 W` durante `30 s`) y guarda automáticamente la hora de inicio y la lectura inicial del contador eléctrico.
  * Confirma la finalización cuando el consumo cae por debajo del umbral de reposo (ej. `< 4 W` durante `3 min`), evitando falsos avisos durante las pausas normales entre aclarados o centrifugados.
* **Cálculo exacto de duración, consumo y coste:**
  * Muestra el tiempo total empleado (`1 h 42 min`) y la hora exacta de finalización.
  * Calcula los **`kWh` consumidos** durante el ciclo restando la lectura inicial a la lectura actual de tu sensor de energía (`energy`).
  * Si vinculas opcionalmente tu sensor de precio eléctrico (ej. `sensor.pvpc`), calcula también el **coste estimado (`€`)** del lavado.
* **Corte automático de corriente en reposo (Opcional):**
  * Permite desconectar automáticamente un interruptor o enchufe inteligente (`switch`) tras permanecer en reposo durante un tiempo configurable (ej. `10 min`) después de terminar el programa, verificando previamente que el consumo siga bajo y enviando un aviso opcional al móvil.
* **Recordatorio opcional de descarga:** Envía recordatorios periódicos si no se abre la puerta del electrodoméstico tras finalizar, y borra la notificación automáticamente en cuanto abres la puerta (`door_sensor`).
* **Soporte multilingüe (`ES` / `EN-GB` / `EU`) y multicanal:** Compatible con dispositivos móviles (`mobile_app`), panel persistente de Home Assistant, **TvOverlay UI** (resumen separado por `|`), **Notifications for Android TV** (saltos de línea reales) y acciones personalizadas al iniciar o terminar.

#### 🛠️ Requisitos específicos
* Un sensor de potencia (`sensor` con `device_class: power` en `W`) del enchufe inteligente o magnetotérmico del electrodoméstico.
* **Un ayudante obligatorio (`input_datetime`):** De tipo *Fecha y Hora* para almacenar cuándo comenzó el ciclo.
* **Ayudantes y entidades opcionales:** Un `input_number` (mín. `0`, máx. `999999`, paso `0.001`) para calcular los `kWh` consumidos por ciclo, un `input_boolean` para reflejar el estado en marcha y una entidad `switch` si activas el corte automático de corriente.

#### 🚀 Importación manual por URL
```text
https://raw.githubusercontent.com/jangelgon1/ha-blueprints/main/appliance_finished_alert_multilang.yaml
```

---

### 7. 💡 Iluminación Inteligente por Sensor / Luz Nocturna y Aviso (`v1.0.0`)
**Archivo:** `sensor_light_multilang.yaml`

[![Importar plano en Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fjangelgon1%2Fha-blueprints%2Fmain%2Fsensor_light_multilang.yaml)

Control integral y moderno de iluminación por movimiento, presencia o programación horaria en **Español (ES)**, **Inglés Británico (EN-GB)** o **Euskera (EU)**, sin necesidad de ayudantes intermedios complejos.

#### ✨ Características principales
* **Control de brillo, color y escenas:** Soporta múltiples sensores binarios o ayudantes `schedule`, ajuste de brillo (`%`), temperatura de color (`Kelvin`) o color `RGB`, transiciones de encendido/apagado y escenas o scripts opcionales al encender y al apagar.
* **Aviso atenuado antes de apagar (*Dim Before OFF*):** Baja temporalmente el brillo durante unos segundos antes del apagado final para avisar visualmente y darte margen a moverte sin quedarte a oscuras.
* **Modo Luz Nocturna automática:** Permite definir una franja horaria nocturna con iluminación suave, temperatura cálida (ej. `2200 K`), luces alternativas y retardo de apagado más breve.
* **Condiciones ambientales y Bloqueo Manual (*Bypass*):**
  * Filtro opcional por **elevación solar** (`sun.sun`), **sensor de luminosidad (`lux`)** y **zona de presencia** (evitando encendidos por mascotas cuando no hay nadie en casa).
  * Interruptores de bloqueo (**Bypass**) con opción de auto-desactivación automática tras `X` minutos.
* **Notificaciones opcionales en móvil y Android TV:** Permite activar avisos en `mobile_app`, **TvOverlay UI** y **Notifications for Android TV** al activarse la luz o únicamente cuando el panel de alarma está armado.

#### 🛠️ Requisitos específicos
* Al menos un sensor de movimiento/presencia (`binary_sensor`) o programación (`schedule`) y una o varias entidades de luz (`light`) o interruptor (`switch`).
* **Opcional:** Sensor de iluminancia (`lux`), panel de alarma (`alarm_control_panel`), interruptores de bloqueo (`input_boolean` / `switch`) y **TvOverlay UI / Notifications for Android TV**.

#### 🚀 Importación manual por URL
```text
https://raw.githubusercontent.com/jangelgon1/ha-blueprints/main/sensor_light_multilang.yaml
```

---

## ⚙️ Requisitos generales
* **Home Assistant:** Versión `2024.12.0` o superior (necesario para la sintaxis moderna de disparadores, secciones colapsables, `weather.get_forecasts` y `calendar.get_events`).
* **App oficial de Home Assistant** en Android o iOS para recibir notificaciones enriquecidas con iconos, colores, botones interactivos y borrado automático.
* **TvOverlay UI** o **Notifications for Android TV / Fire TV** *(opcional)* para visualizar los avisos directamente en el televisor.

---

## 📝 Historial de versiones
* **`sensor_light_multilang.yaml` `v1.0.0` (2026-12-15):** Nuevo blueprint multilingüe de iluminación inteligente por movimiento/presencia con brillo, Kelvin/RGB, aviso atenuado antes de apagar (*Dim Before OFF*), modo Luz Nocturna, Bypass con auto-apagado y notificaciones opcionales en móvil y Android TV.
* **`appliance_finished_alert_multilang.yaml` `v1.1.0` (2026-12-15):** Añadida sección opcional de **corte automático de corriente en reposo** (`switch.turn_off`) tras un tiempo sin actividad configurable, con verificación de consumo bajo y notificación móvil opcional.
* **`appliance_finished_alert_multilang.yaml` `v1.0.0` (2026-12-15):** Nuevo blueprint multilingüe para detección de fin de ciclo de electrodomésticos por potencia (`W`) con cálculo de duración, energía consumida (`kWh`), coste estimado (`€`), recordatorio de descarga y soporte dual para Android TV.
* **`wasp_in_a_box_occupancy_multilang.yaml` `v1.2.0` (2026-12-14):** Añadido interruptor para invertir la lógica del sensor de puerta (`invert_door_sensor`), control automático de luces por ocaso/amanecer con desplazamiento en minutos o luminosidad (`lux`) y apagado al quedar libre.
* **`nightly_security_energy_summary.yaml` `v1.7.1` (2026-12-13):** Soporte dual para **TvOverlay UI** (4 datos clave separados por `|`) y **Notifications for Android TV** (`notify.send_message` con saltos de línea reales `
`), además de botones interactivos en móvil.
* **`weather_report_aemet_multilang.yaml` `v2.1.0` (2026-12-13):** Integrado soporte dual para **TvOverlay UI** (`tvoverlay_ui.notify`) y **Notifications for Android TV** (`notify.send_message`).
* **`contact_sensor_left_open_multilang.yaml` `v2.2.0` (2026-12-13):** Integrado soporte dual para **TvOverlay UI** (`tvoverlay_ui.notify`) y **Notifications for Android TV** (`notify.send_message`).
* **`daily_ai_agent_multilang.yaml` `v2.2.0` (2026-12-13):** Integrado soporte dual para **TvOverlay UI** (`tvoverlay_ui.notify`) y **Notifications for Android TV** (`notify.send_message`).
