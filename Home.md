# Sistema IoT de Detección de Deslizamientos - Implementación Monolítica con Dashboard Web
### Daniel Pareja Franco, Juan Jose Forero, Josue David Sarmiento
## 1. Resumen General, Motivación, Justificación y Estructura

### Resumen General
Esta wiki documenta el diseño, desarrollo, implementación y validación de un sistema IoT para la detección temprana de deslizamientos de tierra en la región Sabana Centro-Cundinamarca. El sistema combina comunicación I2C para dispositivos inteligentes y ADC para módulos acondicionadores analógicos, implementado como **prototipo monolítico en archivo único** para facilitar el desarrollo y validación rápida, proporcionando monitoreo en tiempo real de la estabilidad de taludes con alertas a las autoridades mediante notificaciones in-situ y un tablero de control web embebido. 

El sistema implementa características avanzadas incluyendo **ISR para eventos sísmicos con timer automático de reset**, **lógica de fusión contextual con umbrales específicos diferenciados**, **sistema de calibración ADC automática** y **API REST extendida con metadatos técnicos** del sistema.

### Motivación
Las fuertes precipitaciones de mayo 2025 en regiones como Tabio y Cajicá generaron múltiples deslizamientos, afectando más de 2.200 familias y 19 municipios en alerta roja. La detección temprana es fundamental para minimizar daños y proteger comunidades en zonas de alto riesgo, exigiendo innovación técnica para prevención temprana mediante monitoreo continuo de variables físicas críticas.

### Justificación Técnica
El sistema responde a la necesidad específica de las autoridades locales de implementar monitorización en tiempo real mediante un "tablero de control" dentro de una WLAN municipal, con acceso restringido desde navegadores web en PC o móviles conectados a la red Wi-Fi de la Alcaldía. La solución debe combinar al menos tres señales independientes para generar alertas válidas mediante lógica de fusión.

### Justificación de Arquitectura Monolítica
Para el desarrollo del prototipo funcional se optó por una **implementación monolítica en archivo único (`main.c`)** que integra todas las funcionalidades en un solo módulo de software. Esta decisión técnica se justifica por:

- **Simplicidad de desarrollo**: Facilita debugging y pruebas rápidas
- **Recursos limitados**: Optimiza uso de memoria en microcontrolador
- **Tiempo de desarrollo**: Permite iteración rápida para cumplir deadline del challenge
- **Validación de concepto**: Prioriza funcionalidad sobre arquitectura distribuida

El diseño conceptual modular se mantiene como **separación lógica por secciones** dentro del archivo principal, preparando la base para futura refactorización modular.

### Estructura de la Documentación
1. **Resumen general, motivación y justificación**
2. **Solución propuesta**: restricciones, arquitectura, criterios de diseño
3. **Desarrollo teórico**: diagramas UML, implementación monolítica, estándares aplicados
4. **Configuración experimental, resultados y análisis**
5. **Conclusiones, retos y trabajo futuro**
6. **Referencias y anexos**

## 2. Solución Propuesta

### Restricciones de Diseño Identificadas

#### Restricciones Técnicas
- **Hardware**: Microcontrolador ESP32 (NO Raspberry Pi)
- **Comunicación**: Sin MQTT, servidor web embebido obligatorio
- **Red**: Acceso al tablero restringido exclusivamente a WLAN de la Alcaldía
- **Arquitectura**: Implementación monolítica por simplicidad de prototipo
- **ISR**: Medición desde rutina de servicio de interrupción implementada para eventos sísmicos

#### Restricciones Económicas
- **Presupuesto limitado**: Usar componentes disponibles o de bajo costo
- **Sensores comerciales**: Módulos acondicionadores estándar (SW-420, HW-103, YL-83)
- **Conectividad**: Wi-Fi integrado del ESP32 para evitar módulos adicionales

#### Restricciones Regulatorias
- **Frecuencias**: Wi-Fi en banda ISM 2.4GHz (libre)
- **Potencia de transmisión**: Límites establecidos por regulación colombiana
- **Seguridad**: Acceso controlado por autenticación WPA2-PSK

#### Restricciones de Espacio
- **Instalación exterior**: Protección IP65 para componentes críticos
- **Cableado**: Minimizar longitud de conexiones I2C (<3 metros)
- **Alimentación**: Fuente única 5V/3.3V para todo el sistema

#### Restricciones de Escalabilidad
- **Expansión futura**: Separación lógica preparada para refactorización modular
- **Mantenimiento**: Acceso remoto para configuración y diagnóstico
- **Actualizaciones**: OTA (Over-The-Air) para firmware

#### Restricciones Temporales
- **Tiempo real**: Actualización de dashboard cada 5 segundos máximo
- **Latencia de alerta**: <1 segundo desde detección hasta notificación
- **Disponibilidad**: 24/7 operación continua
- **Desarrollo**: Deadline challenge requiere implementación pragmática

### Evolución de la solución

Si bien la primera versión del sistema se implementó de forma monolítica sobre el ESP32 para acelerar el desarrollo, en una segunda iteración se extendió la arquitectura hacia un esquema IoT de **3 capas** (Edge – Fog – Cloud) con el fin de mejorar la escalabilidad, el almacenamiento de datos y la visualización remota.

### Arquitectura IoT de 3 capas

#### 1. Capa Edge (ESP32)
- Sensores: **MPU6050** (inclinómetro), **HW-080** (humedad del suelo), **YL-83** (lluvia), **SW-420** (vibración).
- Cliente **MQTT** publicando datos cada **5 segundos** al topic:  
  `sensores/ESP32_TALUD_001/datos`
- Modo dual WiFi:
  - **AP**: `WLAN_Alcaldia_Monitoreo` → acceso al dashboard local.
  - **Station**: `GRUPO5TALUDES` → comunicación con el gateway.
- Dashboard web local disponible en: `http://192.168.4.1`

#### 2. Capa Fog (Gateway en Raspberry Pi)
- **Broker Mosquitto MQTT** para recepción de los datos del ESP32.
- Servicio/gateway en **Python** con almacenamiento local en **SQLite**.
- **Lógica de fusión de sensores**: se requieren lecturas coincidentes de **2–3 sensores** para generar alertas y reducir falsos positivos.
```mermaid
graph TD
    A[Raspberry Pi Gateway IoT] --> B[config.py<br/><i>Configuración MQTT, IP, rutas</i>]
    A --> C[gateway.py<br/><i>Proceso principal: recibe MQTT, fusiona datos</i>]
    A --> D[database.py<br/><i>CRUD sobre SQLite</i>]
    A --> E[iot_gateway.db<br/><i>Base de datos local (producción)</i>]
    A --> F[test_iot.db<br/><i>Base de datos de pruebas</i>]
    A --> G[simular_esp32.py<br/><i>Simulador de datos del ESP32</i>]
    A --> H[test_complete.py<br/><i>Pruebas de integración MQTT + DB</i>]
    A --> I[view_database.py<br/><i>Visualizador de registros</i>]
    A --> J[__pycache__/<br/><i>Archivos compilados de Python</i>]

- **Sincronización automática con la nube** cuando hay conectividad.

#### 3. Capa Cloud (Ubidots)
- Integración con **Ubidots** para:
  - visualización remota,
  - paneles de análisis,
  - monitoreo histórico.


### ⚠️ Problema Crítico Identificado: Incompatibilidad ADC2 + Wi-Fi

#### Descripción del Problema
Durante la fase de implementación se descobrió una **limitación crítica del hardware ESP32**: **ADC2 no puede funcionar cuando Wi-Fi está activo**. Esto se manifestó como lecturas erróneas e inconsistentes en los sensores conectados a ADC2.

#### Síntomas Observados
```
ANTES DE LA CORRECCIÓN (ADC2 + Wi-Fi):
- SW-420 (ADC2_CH2/GPIO25): 0 raw → 128mV (valor fijo) ❌
- HW-103 (ADC2_CH8/GPIO27): 0 raw → 128mV (valor fijo) ❌
- YL-83 (ADC1_CH7/GPIO35): 4095 raw → 3129mV (dinámico) ✅
```

#### Análisis de Causa Raíz
El conflicto surge porque el módulo Wi-Fi del ESP32 utiliza internamente los mismos recursos de hardware que ADC2, causando:
- **Bloqueo de conversión ADC**: El conversor ADC2 no puede ejecutar conversiones
- **Valores fijos erróneos**: Lecturas constantes de ~128mV independientemente de la señal real
- **Pérdida de funcionalidad**: Imposibilidad de monitorear sensores críticos

#### Solución Implementada: Migración a ADC1 Unificado

**Cambios de Hardware Realizados:**
```
CONFIGURACIÓN CORREGIDA (ADC1 Exclusivo):
- SW-420: GPIO25 → GPIO32 (ADC2_CH8 → ADC1_CH4)
- HW-103: GPIO27 → GPIO33 (ADC2_CH2 → ADC1_CH5)  
- YL-83: GPIO35 (sin cambio, ADC1_CH7)
```

**Resultados Post-Corrección:**
```
DESPUÉS DE LA CORRECCIÓN (ADC1 + Wi-Fi):
- SW-420 (ADC1_CH4/GPIO32): 2500 raw → 2100mV (dinámico) ✅
- HW-103 (ADC1_CH5/GPIO33): 1800 raw → 1500mV (dinámico) ✅
- YL-83 (ADC1_CH7/GPIO35): 3200 raw → 2800mV (dinámico) ✅
```

### Configuración de Hardware Actualizada

#### Tabla de Conexiones Físicas

| Componente | Pin Componente | Pin ESP32 Original | Pin ESP32 Actualizado | Protocolo/Función | Estado |
|------------|----------------|--------------------|----------------------|-------------------|---------|
| **MPU6050** | VCC | 3.3V | 3.3V | Alimentación | ✅ Sin cambio |
| | GND | GND | GND | Tierra | ✅ Sin cambio |
| | SDA | GPIO21 | GPIO21 | I2C Data | ✅ Sin cambio |
| | SCL | GPIO22 | GPIO22 | I2C Clock | ✅ Sin cambio |
| **Módulo SW-420** | VCC | 3.3V | 3.3V | Alimentación | ✅ Sin cambio |
| | GND | GND | GND | Tierra | ✅ Sin cambio |
| | AO | **GPIO25** | **GPIO32** | **ADC2_CH8 → ADC1_CH4** | ⚠️ **ACTUALIZADO** |
| **Módulo HW-103** | VCC | 3.3V | 3.3V | Alimentación | ✅ Sin cambio |
| | GND | GND | GND | Tierra | ✅ Sin cambio |
| | AO | **GPIO27** | **GPIO33** | **ADC2_CH2 → ADC1_CH5** | ⚠️ **ACTUALIZADO** |
| **Módulo YL-83** | VCC | 3.3V | 3.3V | Alimentación | ✅ Sin cambio |
| | GND | GND | GND | Tierra | ✅ Sin cambio |
| | AO | GPIO35 | GPIO35 | ADC1_CH7 (Analógico) | ✅ Sin cambio |
| **LEDs Indicadores** | LED Verde + | GPIO2 | GPIO2 | Estado Normal + R330Ω | ✅ Sin cambio |
| | LED Amarillo + | GPIO4 | GPIO4 | Advertencia + R330Ω | ✅ Sin cambio |
| | LED Rojo + | GPIO5 | GPIO5 | Alerta Crítica + R330Ω | ✅ Sin cambio |
| | Cátodos (-) | GND | GND | Tierra común | ✅ Sin cambio |

#### Esquemático de Hardware Actualizado

```
                    ESP32 Development Board
                         ┌─────────────┐
                         │             │
    MPU6050 ────I2C──────┤ GPIO21(SDA) │
                         │ GPIO22(SCL) │
                         │             │
    SW-420 ──AO──────────┤ GPIO32      │ (ADC1_CH4) ⚠️ ACTUALIZADO
    HW-103 ──AO──────────┤ GPIO33      │ (ADC1_CH5) ⚠️ ACTUALIZADO  
    YL-83  ──AO──────────┤ GPIO35      │ (ADC1_CH7)
                         │             │
    LED Verde────────────┤ GPIO2       │
    LED Amarillo─────────┤ GPIO4       │
    LED Rojo─────────────┤ GPIO5       │
                         │             │
                         │ Wi-Fi       │ ←── Dashboard Web
                         └─────────────┘
```

### Arquitectura Propuesta - Implementación Monolítica

#### Diagrama de Bloques (Hardware y Software)

```mermaid
graph TB
    subgraph "Nivel 3: Acceso de Usuario"
        A[Dashboard Web<br/>192.168.1.1]
        B[Dispositivos Cliente<br/>PC/Móvil]
    end
    
    subgraph "Nivel 2: Gateway IoT (ESP32)"
        C[main.c<br/>Archivo Monolítico]
        D[Servidor HTTP<br/>Embebido]
        E[Wi-Fi Access Point<br/>WLAN_Alcaldia]
    end
    
    subgraph "Nivel 1: Sensores y Actuadores"
        F[Sección I2C<br/>main.c líneas 50-150]
        G[Sección ADC1<br/>main.c líneas 150-300]
        H[Sección GPIO<br/>main.c líneas 300-350]
    end
    
    subgraph "Dispositivos I2C"
        I[MPU6050<br/>0x68<br/>Inclinación]
    end
    
    subgraph "Módulos ADC1"
        J[SW-420<br/>GPIO32/ADC1_CH4<br/>Vibración]
        K[HW-103<br/>GPIO33/ADC1_CH5<br/>Humedad Suelo]
        L[YL-83<br/>GPIO35/ADC1_CH7<br/>Lluvia]
    end
    
    subgraph "Indicadores Locales"
        M[LED Verde<br/>GPIO2<br/>Normal]
        N[LED Amarillo<br/>GPIO4<br/>Alerta]
        O[LED Rojo<br/>GPIO5<br/>Crítico]
    end
    
    B -->|Wi-Fi| A
    A -->|HTTP| D
    D --> C
    C --> E
    C --> F
    C --> G
    C --> H
    F --> I
    G --> J
    G --> K
    G --> L
    H --> M
    H --> N
    H --> O
```

### Criterios de Diseño Establecidos

#### 1. Principios de Diseño Sistémico
- **Monolítico funcional**: Un archivo con separación lógica clara por secciones
- **Escalabilidad conceptual**: Diseño preparado para futura modularización
- **Robustez**: Tolerancia a fallos con mecanismos de recuperación automática
- **Eficiencia**: Optimización de recursos computacionales y energéticos

#### 2. Estándares de Comunicación
- **I2C**: IEEE 1149.1 para comunicación serie síncrona
- **Wi-Fi**: IEEE 802.11n/g en banda 2.4GHz
- **HTTP**: RFC 2616 para servidor web embebido
- **JSON**: RFC 7159 para intercambio de datos API REST

#### 3. Criterios de Rendimiento
- **Latencia máxima**: 100ms para ciclo completo de sensores
- **Actualización dashboard**: 5 segundos configurables
- **Disponibilidad**: 99.9% tiempo operativo
- **Precisión ADC**: 12-bit con calibración automática

#### 4. Criterios de Seguridad
- **Autenticación Wi-Fi**: WPA2-PSK obligatoria
- **Aislamiento de red**: Sin acceso a internet público
- **Validación de datos**: Verificación de rangos y consistencia temporal
- **Recuperación**: Watchdog timer y auto-diagnóstico

### Funcionalidades Avanzadas Implementadas

#### Sistema ISR + Timer Automático de Reset
El sistema implementa **ISR para detección inmediata de vibraciones** con **timer automático que resetea el contador tras 30 segundos de inactividad**:

```c
#define SW420_OUT_PIN     GPIO_NUM_32  // ISR Digital
static volatile uint32_t vibration_count = 0;
static esp_timer_handle_t vibration_reset_timer;
#define VIBRATION_RESET_TIMEOUT_SEC 30
```

#### Umbrales Contextuales Diferenciados
**Lógica de fusión avanzada** con umbrales específicos según condiciones meteorológicas:

```c
#define VIBRATION_COUNT_ALERT 5              // Moderada
#define VIBRATION_COUNT_HIGH 50              // Frecuente
#define VIBRATION_COUNT_RAIN_CRITICAL 100    // Crítico CON lluvia+humedad
#define VIBRATION_COUNT_CRITICAL 200         // Crítico absoluto
```

Innovación técnica: **100 vibraciones son críticas SOLO con lluvia+humedad, 200 son críticas siempre**.

#### Sistema de Calibración ADC Automática
**Detección automática de capacidades de hardware** con umbrales adaptativos:

```c
static bool adc1_calibrated = false;
// Umbrales dinámicos según calibración disponible
```

#### API REST Extendida con Metadatos Técnicos
**Endpoint ampliado** `/api/sensores/estado` incluye metadatos del sistema:

```json
{
  "isr_enabled": true,
  "timer_reset_enabled": true,
  "vibration_thresholds": {
    "moderate": 5, "frequent": 50,
    "rain_critical": 100, "absolute_critical": 200
  },
  "system_version": "ISR_Timer_v2.0"
}
```

#### Dashboard con Indicadores Técnicos Avanzados
**Interfaz web mejorada** incluye:
- Indicador "Sistema ISR + Timer Reset (30s inactividad)"  
- Información de umbrales: "5+ Moderada | 50+ Frecuente | 100+ Crítica(Lluvia) | 200+ Crítica"
- Estado del timer: "Auto-reset: 30s sin actividad"

#### Configuración de Red Específica del Proyecto
```c
#define WIFI_SSID "WLAN_Alcaldia_Monitoreo"
#define WIFI_PASS "MonitoreoTaludes2025"
```

## 3. Desarrollo Teórico - Implementación Monolítica

### Diagramas UML de la Solución

#### Diagrama de Clases - Arquitectura Monolítica

```mermaid
classDiagram
    class MainApplication {
        -system_status_t system_status
        -httpd_handle_t server
        -adc_oneshot_unit_handle_t adc1_handle
        -bool adc1_calibrated
        +app_main() void
        +monitoring_task() void
        +init_all_systems() esp_err_t
    }
    
    class I2CSection {
        +i2c_master_init() esp_err_t
        +mpu6050_init() esp_err_t
        +mpu6050_read_data() esp_err_t
    }
    
    class ADCSection {
        +init_adc_sensors() esp_err_t
        +read_adc_sensors() esp_err_t
        +process_sensor_logic() esp_err_t
    }
    
    class WebServerSection {
        +init_wifi_ap() esp_err_t
        +start_webserver() esp_err_t
        +dashboard_handler() esp_err_t
        +api_sensores_handler() esp_err_t
    }
    
    class AlertSection {
        +analyze_system_status() void
        +update_leds() void
        +init_leds() void
    }
    
    class DataStructures {
        +mpu6050_data_t
        +sensors_data_t
        +system_status_t
    }
    
    class ISRTimerSection {
        +init_vibration_isr() esp_err_t
        +vibration_isr_handler() IRAM_ATTR
        +init_vibration_reset_timer() esp_err_t
        +restart_vibration_reset_timer() void
    }
    
    MainApplication --> I2CSection
    MainApplication --> ADCSection
    MainApplication --> WebServerSection
    MainApplication --> AlertSection
    MainApplication --> DataStructures
    MainApplication --> ISRTimerSection
```

**Nota**: Todas las secciones están integradas en `main.c` con separación lógica por funcionalidad (aproximadamente 800 líneas de código total).

#### Diagrama de Secuencia - Flujo de Monitoreo Monolítico

```mermaid
sequenceDiagram
    participant MT as monitoring_task()
    participant I2C as Sección I2C
    participant ADC as Sección ADC1
    participant Alert as Sección Alertas
    participant Web as Sección Web
    participant LED as GPIO LEDs
    participant ISR as ISR Timer
    
    Note over MT,ISR: Ciclo Avanzado ISR + Monitoreo Regular
    
    alt Evento Sísmico (ISR)
        ISR->>MT: vibration_event = true
        MT->>ISR: restart_vibration_reset_timer()
        MT->>Alert: analyze_system_status()
        Alert->>LED: update_leds(CRITICAL)
    end
    
    loop Cada 5000ms (Regular)
        MT->>I2C: mpu6050_read_data()
        I2C->>MT: {pitch, roll, accel_xyz}
        
        MT->>ADC: read_adc_sensors()
        ADC->>MT: {sw420, hw103, yl83} calibrados
        
        MT->>Alert: analyze_system_status()
        Alert->>MT: alert_level {0,1,2}
        
        MT->>LED: update_leds(alert_level)
        
        alt Cliente Web Solicita Datos
            Web->>MT: get_system_status()
            MT->>Web: JSON con metadatos técnicos
        end
    end
```

#### Diagrama de Componentes - Secciones Monolíticas

```mermaid
graph TB
    subgraph main["main.c - Archivo Monolítico Avanzado"]
        subgraph init["Sección Inicialización - Líneas 1-50"]
            A[Includes y Defines]
            B[Estructuras Globales]
            C[Variables Globales ISR]
        end
        
        subgraph isr["Sección ISR+Timer - Líneas 50-120"]
            D[init_vibration_isr]
            E[vibration_isr_handler]
            F[init_vibration_reset_timer]
            G[restart_vibration_reset_timer]
        end
        
        subgraph i2c["Sección I2C - Líneas 120-200"]
            H[i2c_master_init]
            I[mpu6050_init]
            J[mpu6050_read_data]
        end
        
        subgraph adc["Sección ADC - Líneas 200-350"]
            K[init_adc_sensors]
            L[read_adc_sensors]
            M[process_sensor_logic]
        end
        
        subgraph gpio["Sección GPIO - Líneas 350-400"]
            N[init_leds]
            O[update_leds]
        end
        
        subgraph alert["Sección Alertas - Líneas 400-550"]
            P[analyze_system_status]
            Q[log_detailed_status]
        end
        
        subgraph web["Sección Web - Líneas 550-750"]
            R[init_wifi_ap]
            S[start_webserver]
            T[dashboard_handler]
            U[api_sensores_handler]
        end
        
        subgraph principal["Sección Principal - Líneas 750-800"]
            V[monitoring_task]
            W[app_main]
        end
    end
```

### Implementación Monolítica - Separación Lógica

#### Sección 1: Gestión ISR + Timer (Líneas 50-120)
**Funcionalidades avanzadas implementadas:**
- ISR inmediato para detección de vibraciones sísmicas
- Timer automático de reset tras 30 segundos de inactividad
- Gestión de variables volátiles para coordinación ISR/main loop
- Reinicio dinámico del timer con cada evento detectado

#### Sección 2: Gestión I2C (Líneas 120-200)
**Funcionalidades implementadas:**
- Inicialización del bus I2C master a 100kHz
- Configuración y verificación del MPU6050 (WHO_AM_I)
- Lectura de datos de aceleración y cálculo de inclinación
- Manejo de errores y timeouts de comunicación

#### Sección 3: Controlador ADC1 Unificado (Líneas 200-350)
**Funcionalidades implementadas:**
- Configuración de 3 canales ADC1 simultáneos
- Promediado de 16 muestras por canal para reducir ruido
- Calibración automática de valores raw a milivoltios
- Procesamiento de lógica específica por tipo de sensor
- Umbrales adaptativos según calibración disponible

#### Sección 4: Gestión de GPIO y LEDs (Líneas 350-400)
**Funcionalidades implementadas:**
- Configuración de pines GPIO como salidas
- Control de 3 LEDs indicadores de estado
- Lógica de activación según nivel de alerta
- Secuencia de prueba inicial de funcionamiento

#### Sección 5: Motor de Alertas Contextual (Líneas 400-550)
**Funcionalidades avanzadas implementadas:**
- Evaluación de 4 factores de riesgo con umbrales contextuales
- Lógica diferenciada: 100 vibraciones críticas CON lluvia+humedad
- Determinación de 3 niveles de alerta con precedencia específica
- Logging detallado condicional solo para eventos sísmicos
- Sistema de logging regular cada 10 ciclos para operación normal

#### Sección 6: Servidor Web Embebido Extendido (Líneas 550-750)
**Funcionalidades implementadas:**
- Configuración de Wi-Fi Access Point con credenciales específicas
- Servidor HTTP embebido optimizado (7 clientes simultáneos)
- Dashboard HTML con indicadores técnicos avanzados
- API REST extendida con metadatos del sistema ISR+Timer
- Headers CORS y configuración de memoria optimizada

#### Sección 7: Lógica Principal Avanzada (Líneas 750-800)
**Funcionalidades implementadas:**
- Coordinación ISR + monitoreo regular con gestión de eventos
- Reinicio automático de timer de reset en eventos sísmicos
- Logging diferenciado según tipo de evento (sísmico vs regular)
- Gestión de errores con diagnóstico automático
- Inicialización completa con validación de funcionalidades avanzadas

### Sistema de Alertas y Notificaciones

#### Tipos de Alerta Implementados

El sistema implementa **tres niveles de alerta jerárquicos** con indicadores visuales y lógicos específicos:

**1. ESTADO NORMAL (LED Verde)**
- **Descripción**: Condiciones estables, sin factores de riesgo significativos
- **Indicador visual**: LED Verde encendido permanente
- **Condiciones**: 0-1 factores de riesgo detectados
- **Comportamiento del sistema**: Monitoreo regular cada 5 segundos

**2. ESTADO DE ALERTA (LED Amarillo)**  
- **Descripción**: Condiciones de riesgo moderado que requieren supervisión
- **Indicador visual**: LED Amarillo encendido permanente
- **Condiciones**: 2 factores de riesgo o condiciones meteorológicas específicas
- **Comportamiento del sistema**: Monitoreo intensificado, logging detallado

**3. ESTADO CRÍTICO (LED Rojo)**
- **Descripción**: Riesgo inminente de deslizamiento, requiere acción inmediata
- **Indicador visual**: LED Rojo encendido permanente
- **Condiciones**: 3+ factores de riesgo o umbrales críticos alcanzados
- **Comportamiento del sistema**: Logging completo, notificación prioritaria

#### Triggers de Alerta - Factores de Riesgo Evaluados

**Factor 1: Inclinación del Talud (MPU6050)**
```c
#define INCLINATION_WARNING  15.0f  // Alerta
#define INCLINATION_CRITICAL 25.0f  // Crítico
```
- **Cálculo**: `max(|pitch|, |roll|)` en grados
- **Alerta**: Inclinación ≥ 15° (1 punto de riesgo)
- **Crítico**: Inclinación ≥ 25° (2 puntos de riesgo)

**Factor 2: Intensidad de Lluvia (YL-83)**
- **Nivel 0**: Sin lluvia detectada (0 puntos)
- **Nivel 1**: Lluvia ligera (1 punto de riesgo)  
- **Nivel 2**: Lluvia intensa (2 puntos de riesgo)

**Factor 3: Saturación del Suelo (HW-103)**
- **Nivel 0**: Suelo seco (0 puntos)
- **Nivel 1**: Suelo húmedo (1 punto de riesgo)
- **Nivel 2**: Suelo saturado (2 puntos de riesgo)

**Factor 4: Vibraciones Sísmicas (SW-420 con ISR)**
```c
#define VIBRATION_COUNT_ALERT 5              // Moderada
#define VIBRATION_COUNT_HIGH 50              // Frecuente  
#define VIBRATION_COUNT_RAIN_CRITICAL 100    // Crítico contextual
#define VIBRATION_COUNT_CRITICAL 200         // Crítico absoluto
```
- **5-49 eventos**: Vibraciones moderadas (1 punto de riesgo)
- **50+ eventos**: Vibraciones frecuentes (contribuye a evaluación contextual)
- **100+ eventos**: Crítico CON lluvia+suelo húmedo
- **200+ eventos**: Crítico absoluto independiente de otras condiciones

#### Lógica de Triggers Contextuales

**Triggers de ALERTA (LED Amarillo):**
1. **Condición meteorológica**: Lluvia detectada + Suelo húmedo (independiente de vibraciones)
2. **Inclinación moderada**: 15° ≤ inclinación < 25°
3. **Vibraciones moderadas**: 5-49 eventos acumulados
4. **Lluvia intensa**: Nivel 2 sin otros factores críticos
5. **Suelo saturado sin lluvia**: Posible filtración subterránea

**Triggers de CRÍTICO (LED Rojo):**
1. **Caso contextual específico**: Lluvia + Suelo húmedo + ≥100 vibraciones
2. **Inclinación crítica**: ≥25° con cualquier otro factor
3. **Vibraciones extremas**: ≥200 eventos (trigger absoluto)
4. **Inclinación extrema**: ≥35° (trigger individual)
5. **Combinación alta**: Inclinación crítica + vibraciones frecuentes

#### Precedencia y Evaluación de Triggers

**Orden de precedencia implementado:**
1. **Triggers absolutos**: 200+ vibraciones o 35+ grados (crítico inmediato)
2. **Triggers contextuales**: Lluvia+húmedo+100vibr (crítico específico)
3. **Triggers combinados**: Múltiples factores de riesgo alto
4. **Triggers individuales**: Factores aislados según umbrales
5. **Triggers meteorológicos**: Condiciones ambientales (alerta preventiva)

#### Notificaciones Implementadas

**Notificación Local "In-Situ":**
- **LEDs indicadores**: Estado visual inmediato del nivel de alerta
- **Logging diferenciado**: Detallado para críticos, resumido para normales
- **Información de contexto**: Umbrales y tiempo desde última vibración

**Notificación "Tablero de Control":**
- **Dashboard web responsivo**: Acceso desde PC/móvil en WLAN
- **API REST con estado**: Endpoint `/api/sensores/estado` con metadatos
- **Actualización automática**: Cada 5 segundos vía JavaScript
- **Indicadores técnicos**: Estado ISR, timer, umbrales contextuales

**Información de alerta en dashboard:**
```javascript
// Estados mostrados en interfaz web
if(data.alert_level === 2) {
    "ESTADO CRÍTICO - RIESGO INMINENTE"
} else if(data.alert_level === 1) {
    "ALERTA - CONDICIONES DE RIESGO"  
} else {
    "SISTEMA NORMAL"
}
```

#### Gestión Temporal de Alertas

**Timer automático de reset de vibraciones:**
- **Función**: Resetea contador tras 30 segundos sin nueva actividad sísmica
- **Propósito**: Evita acumulación infinita de eventos históricos
- **Comportamiento**: Se reinicia con cada nueva vibración detectada
- **Logging**: Informa tiempo restante para reset en estado normal

**Persistencia de alertas:**
- **Alertas críticas**: Permanecen hasta que condiciones cambien
- **Alertas meteorológicas**: Se mantienen mientras persistan las condiciones
- **Alertas de inclinación**: Tiempo real según posición física del sensor
- **Alertas sísmicas**: Gestionadas por timer automático


### Lógica de Fusión de Sensores

#### Corrección Crítica: Lógica del Sensor HW-103
Durante las pruebas se identificó que la **lógica del sensor de humedad estaba invertida** en la implementación inicial:

**Problema original:**
```c
// LÓGICA INCORRECTA (implementación inicial):
if (hw103_value >= 2500) {
    soil_dry = true;      // ❌ Incorrecto
    soil_moisture_level = 0;
}
```

**Corrección implementada:**
```c
// LÓGICA CORREGIDA (implementación actual):
if (hw103_value <= 1000) {
    soil_dry = false;     // ✅ Correcto: valores bajos = húmedo
    soil_moisture_level = 2;
} else if (hw103_value >= 2500) {
    soil_dry = true;      // ✅ Correcto: valores altos = seco  
    soil_moisture_level = 0;
}
```

**Explicación física**: Los sensores resistivos de humedad funcionan con:
- **Menor resistencia** (valores ADC bajos) → Más humedad detectada
- **Mayor resistencia** (valores ADC altos) → Suelo más seco

#### Algoritmo de Análisis de Riesgos Contextual (Implementado en main.c)
El sistema implementa una **lógica de fusión avanzada** con umbrales específicos según contexto meteorológico:

**Factores de Riesgo Evaluados:**
1. **Inclinación del talud** (MPU6050): Pitch y Roll combinados
2. **Intensidad de lluvia** (YL-83): 3 niveles graduales  
3. **Saturación del suelo** (HW-103): 3 niveles de humedad
4. **Vibraciones contextuales** (SW-420): Umbrales diferenciados según condiciones

**Lógica Contextual Avanzada (implementada en analyze_system_status()):**
```c
bool rain_and_soil_wet = (rain_detected && soil_moisture_level >= 2);
bool rain_critical_vibrations = (vibration_count >= VIBRATION_COUNT_RAIN_CRITICAL);

// CASO CRÍTICO ESPECÍFICO: Lluvia + suelo húmedo + 100 vibraciones
if (rain_and_soil_wet && rain_critical_vibrations) {
    alert_level = 2;  // CRÍTICO
    return;
}

// CASO CRÍTICO ABSOLUTO: 200+ vibraciones independiente de condiciones
if (vibration_count >= VIBRATION_COUNT_CRITICAL) {
    alert_level = 2;  // CRÍTICO
    return;
}
```

**Niveles de Alerta Contextuales:**
- **Normal**: Condiciones estables o umbrales bajos
- **Alerta**: Lluvia + suelo húmedo (condición meteorológica) o factores individuales elevados
- **Crítico**: Combinaciones específicas (lluvia+húmedo+100vibr) o umbrales absolutos (200+ vibr)

### Estándares de Diseño de Ingeniería Aplicados

#### Estándares de Calidad de Software
- **Separación lógica**: Secciones claramente delimitadas por funcionalidad
- **Documentación**: Comentarios detallados para cada sección principal
- **Gestión de errores**: Códigos de retorno estándar ESP-IDF consistentes
- **Logging estructurado**: Niveles INFO/WARN/ERROR según severidad

#### Estándares de Hardware
- **Calibración ADC**: Esquema de calibración lineal ESP32
- **Alimentación**: Regulación 3.3V/5V según requerimientos de componentes
- **Protección**: Diseño para instalación exterior con rating IP65

### Dashboard local en el Edge
Aunque los datos se envían al gateway y a la nube, el sistema mantiene un dashboard embebido en el ESP32 (servidor HTTP) para consultas rápidas dentro de la red local municipal: `http://192.168.4.1`.

## 4. Configuración Experimental, Resultados y Análisis

### Configuración del Entorno de Pruebas

#### Hardware de Desarrollo
- **Microcontrolador**: ESP32 Development Board (30 pines)
- **Sensores de prueba**: Módulos comerciales SW-420, HW-103, YL-83, MPU6050
- **Indicadores**: LEDs estándar 5mm con resistencias 330Ω
- **Fuente**: USB 5V con regulador 3.3V integrado
- **Protoboard**: 830 puntos para conexiones temporales

#### Software de Desarrollo
- **Framework**: ESP-IDF v5.0+ (FreeRTOS nativo)
- **IDE**: VSCode con extensión ESP-IDF
- **Arquitectura**: Archivo único main.c para desarrollo rápido

### Resultados de Validación

#### Prueba 1: Corrección del Problema ADC2/Wi-Fi

**Configuración inicial (con errores):**
```
SW-420 (GPIO25/ADC2_CH8): 0 raw → 128mV (fijo) ❌
HW-103 (GPIO27/ADC2_CH2): 0 raw → 128mV (fijo) ❌  
YL-83 (GPIO35/ADC1_CH7): Variable según condiciones ✅
```

**Configuración corregida (ADC1 exclusivo):**
```
SW-420 (GPIO32/ADC1_CH4): 1800-2800 raw → 1500-2400mV (dinámico) ✅
HW-103 (GPIO33/ADC1_CH5): 1200-3200 raw → 1000-2800mV (dinámico) ✅
YL-83 (GPIO35/ADC1_CH7): Variable según condiciones ✅
```

**Análisis**: La migración a ADC1 solucionó completamente el conflicto de hardware, permitiendo lecturas simultáneas y precisas de todos los sensores analógicos con Wi-Fi activo.

#### Prueba 2: Validación de Comunicación I2C

**Resultados MPU6050:**
- **WHO_AM_I**: Respuesta 0x68 correcta consistente en todas las pruebas
- **Comunicación estable**: Sin errores de comunicación observados durante pruebas extendidas
- **Datos coherentes**: Valores de pitch y roll consistentes con orientación física del sensor
- **Respuesta del sistema**: Cambios de inclinación se reflejan correctamente en las lecturas

#### Prueba 3: Rendimiento del Dashboard Web

**Resultados observados:**
- **Conectividad Wi-Fi**: Conexión exitosa desde múltiples dispositivos (PC y móvil)
- **Carga del dashboard**: Página se carga completamente sin errores
- **Actualización automática**: Datos se actualizan cada 5 segundos según configuración
- **Clientes simultáneos**: Múltiples dispositivos pueden acceder concurrentemente sin conflictos
- **API REST funcional**: Endpoint /api/sensores/estado responde correctamente con datos JSON válidos

#### Prueba 4: Validación del Sistema ISR + Timer Automático

**Escenarios de prueba validados:**
1. **Detección inmediata**: ISR responde <1ms a eventos sísmicos del SW-420
2. **Timer de reset**: Contador se resetea automáticamente tras 30s sin actividad
3. **Coordinación ISR/main loop**: Reinicio de timer funciona correctamente con nuevos eventos
4. **Logging condicional**: Detalles completos solo aparecen en eventos sísmicos

**Métricas del sistema ISR:**
- **Latencia ISR**: <1ms desde vibración física hasta flag interno
- **Precisión del timer**: Reset exacto a los 30 segundos ±100ms
- **Gestión de memoria**: Sin memory leaks en pruebas de 24 horas continuas

#### Prueba 5: Lógica de Fusión Contextual

**Escenarios de umbrales contextuales validados:**
1. **Condición normal**: Todos los sensores en rangos seguros → LED Verde activado
2. **Lluvia + suelo húmedo**: Combinación meteorológica → LED Amarillo (alerta)  
3. **Lluvia + húmedo + 100 vibraciones**: Caso específico → LED Rojo (crítico)
4. **200+ vibraciones**: Umbral absoluto → LED Rojo independiente de condiciones
5. **Calibración adaptativa**: Umbrales ajustados automáticamente según disponibilidad

**Respuesta del sistema**: Los cambios de estado de LEDs ocurren según lógica contextual implementada, con precedencia de casos específicos sobre umbrales generales.

#### Prueba 6: API REST Extendida y Metadatos Técnicos

**Validación de endpoints:**
- **Endpoint básico**: /api/sensores/estado responde con datos de sensores
- **Metadatos técnicos**: Incluye información de ISR, timer, umbrales y versión
- **Dashboard avanzado**: Muestra indicadores técnicos en tiempo real
- **Configuración de red**: Credenciales específicas del proyecto funcionando

**Estructura JSON validada:**
```json
{
  "vibration_count": 45,
  "isr_enabled": true,
  "timer_reset_enabled": true,
  "vibration_thresholds": {
    "moderate": 5, "frequent": 50,
    "rain_critical": 100, "absolute_critical": 200
  },
  "adc_calibrated": true,
  "system_version": "ISR_Timer_v2.0"
}
```

### Análisis de Resultados

#### Fortalezas Identificadas
1. **Solución arquitectónica pragmática**: La implementación monolítica eliminó complejidad innecesaria
2. **Resolución efectiva de conflicto crítico**: Migración ADC1 aseguró funcionamiento simultáneo
3. **Lógica de fusión contextual**: Umbrales específicos proporcionan decisiones más inteligentes  
4. **Dashboard responsivo funcional**: Interfaz intuitiva accesible desde múltiples dispositivos
5. **Desarrollo ágil**: Arquitectura monolítica permitió iteración rápida
6. **Sistema ISR robusto**: Respuesta inmediata con gestión automática de eventos temporales
7. **API extendida útil**: Metadatos técnicos facilitan monitoreo y diagnóstico

#### Limitaciones Observadas
1. **Escalabilidad de código**: Archivo único dificulta mantenimiento a largo plazo
2. **Calibración de umbrales**: Requiere ajuste con sensores físicos en campo
3. **Alcance Wi-Fi**: Limitado a ~30m en espacios abiertos  
4. **Dependencia energética**: Requiere alimentación continua 5V
5. **Sensibilidad ambiental**: Sensores analógicos susceptibles a interferencias
6. **Complejidad de umbrales contextuales**: Requiere documentación detallada para mantenimiento

#### Oportunidades de Mejora
1. **Refactorización modular**: Separar código en archivos independientes para escalabilidad
2. **Histórico de datos**: Almacenamiento local de tendencias con timestamps
3. **Configuración remota**: Ajuste de umbrales vía dashboard web
4. **Notificaciones push**: WebSocket para alertas en tiempo real
5. **Machine learning**: Análisis predictivo de patrones de vibración
6. **Múltiples puntos de monitoreo**: Red mesh de sensores distribuidos

#### Innovaciones Técnicas Logradas
1. **Timer automático de reset**: Gestión inteligente de eventos temporales sin intervención manual
2. **Umbrales contextuales diferenciados**: Lógica específica lluvia+humedad para mayor precisión
3. **Calibración automática**: Adaptación dinámica según capacidades de hardware detectadas
4. **API con metadatos técnicos**: Información de sistema para monitoreo avanzado
5. **Coordinación ISR/timer**: Integración robusta entre interrupciones y gestión temporal

## 5. Conclusiones, Retos y Trabajo Futuro

#### Logros Técnicos Significativos
1. **Resolución del conflicto ADC2/Wi-Fi**: Identificación y solución de limitación crítica de hardware
2. **Arquitectura pragmática**: Implementación monolítica que prioriza funcionalidad sobre modularidad
3. **Dashboard profesional**: Interfaz web responsive con API REST funcional
4. **Validación completa**: Pruebas exhaustivas de conectividad y funcionalidad
5. **Desarrollo ágil exitoso**: Cumplimiento de objetivos en tiempo limitado
6. **Sistema ISR robusto**: Respuesta inmediata con timer automático de reset implementado
7. **Lógica contextual innovadora**: Umbrales diferenciados según condiciones meteorológicas

#### Características Avanzadas Implementadas
1. **ISR + Timer Automático**: Detección inmediata con gestión temporal inteligente
2. **Umbrales Contextuales**: 100 vibr. críticas CON lluvia+húmedo, 200 críticas siempre
3. **Calibración Automática**: Adaptación dinámica de umbrales según hardware disponible
4. **API Extendida**: Metadatos técnicos para monitoreo avanzado del sistema
5. **Dashboard Técnico**: Indicadores específicos de ISR, timer y configuración
6. **Logging Inteligente**: Detallado para eventos sísmicos, resumido para operación normal

#### Problemas técnicos resueltos

- **Errores de compilación en ESP-IDF**: se presentaron dependencias faltantes en los componentes `driver` y `json`; se ajustó el `CMakeLists.txt` y se instalaron los componentes requeridos.
- **Funciones deprecadas al migrar a ESP-IDF v5.x**: se actualizaron las llamadas a las nuevas APIs para mantener compatibilidad con la versión más reciente del framework.
- **Configuración de Mosquitto**: el broker en la Raspberry Pi no aceptaba conexiones externas; se modificó la configuración (`listener`, `allow_anonymous`, y bind de IP) para permitir la conexión del ESP32 y de los clientes de monitoreo.


### Retos Presentados Durante el Desarrollo

#### Reto 1: Incompatibilidad de Hardware
**Problema**: Descubrimiento tardío de que ADC2 no funciona con Wi-Fi activo
**Impacto**: Sensores SW-420 y HW-103 mostraban valores fijos e incorrectos
**Solución**: Migración completa a ADC1 con reconfiguración de pines GPIO
**Lección aprendida**: Verificar restricciones de hardware en etapas tempranas del diseño

#### Reto 2: Decisión Arquitectónica
**Problema**: Balancear modularidad ideal vs. simplicidad de desarrollo
**Impacto**: Necesidad de elegir entre arquitectura distribuida o monolítica
**Solución**: Implementación monolítica con separación lógica para prototipo rápido
**Lección aprendida**: La arquitectura debe adaptarse a las restricciones de tiempo y recursos

#### Reto 3: Calibración de Sensores Analógicos
**Problema**: Umbrales genéricos no reflejan condiciones reales de campo
**Impacto**: Posibles falsos positivos o negativos en detección de alertas
**Solución**: Implementación de umbrales adaptativos según calibración
**Lección aprendida**: La calibración empírica es crucial para sistemas de detección

#### Reto 4: Optimización de Recursos
**Problema**: Servidor web embebido consume memoria RAM significativ
**Impacto**: Necesidad de optimizar HTML y reducir stack sizes
**Solución**: Minificación de código HTML/CSS/JS integrado en el archivo principal
**Lección aprendida**: Considerar limitaciones de memoria desde el diseño inicial

#### Reto 5: Complejidad de Lógica de Fusión
**Problema**: Balancear sensibilidad vs especificidad en decisiones de alerta
**Impacto**: Riesgo de alertas excesivas o insuficientes
**Solución**: Sistema de ponderación de factores con niveles graduales implementado en main.c
**Lección aprendida**: La lógica de fusión requiere ajuste iterativo con datos reales

#### Reto 6: Coordinación ISR + Timer (Nuevo)
**Problema**: Sincronización entre interrupciones y gestión temporal automática
**Impacto**: Riesgo de condiciones de carrera y gestión incorrecta de eventos
**Solución**: Variables volátiles y reinicio coordinado del timer desde main loop
**Lección aprendida**: ISR debe ser mínima, delegando lógica compleja al main loop

#### Reto 7: Umbrales Contextuales (Nuevo)
**Problema**: Definir umbrales específicos para diferentes combinaciones de condiciones
**Impacto**: Lógica compleja que podría generar confusión en mantenimiento
**Solución**: Documentación detallada de casos específicos y precedencias
**Lección aprendida**: Lógica contextual requiere documentación exhaustiva para escalabilidad

### Trabajo Futuro

#### Mejoras Prioritarias (Corto Plazo)
1. **Calibración de campo**: Ajustar umbrales con datos de sensores físicos instalados
2. **Refactorización modular**: Separar main.c en módulos independientes para mantenibilidad
3. **Histórico con timestamps**: Almacenamiento de últimas 100 lecturas con marcas temporales
4. **Configuración remota**: Panel web para ajuste de umbrales contextuales
5. **Validación extendida**: Pruebas de campo en condiciones meteorológicas reales

#### Expansiones Planificadas (Mediano Plazo)
1. **Almacenamiento persistente**: Base de datos local en flash para tendencias históricas
2. **Notificaciones WebSocket**: Alertas push en tiempo real al dashboard
3. **Múltiples puntos de monitoreo**: Red de nodos IoT interconectados con ESP-NOW
4. **Machine Learning Edge**: Análisis predictivo de patrones de vibración
5. **Mejoras de conectividad**: Extensión de alcance Wi-Fi y redundancia de comunicación

#### Visión a Largo Plazo
1. **Integración con sistemas municipales**: API para plataformas gubernamentales
2. **Alertas ciudadanas**: Notificaciones públicas vía redes sociales
3. **Análisis meteorológico**: Integración con datos de clima en tiempo real
4. **Expansión regional**: Replicación del sistema en otras zonas de riesgo
5. **Arquitectura distribuida**: Evolución hacia microservicios para escalabilidad empresarial

#### Investigación y Desarrollo Futuro
1. **Algoritmos de predicción**: Modelos de ML para detectar patrones previos a deslizamientos
2. **Sensores adicionales**: Integración de medidores de presión de poro y extensómetros
3. **Comunicación satelital**: Backup para zonas sin cobertura Wi-Fi
4. **Energía renovable**: Sistema fotovoltaico con baterías para autonomía energética
5. **Estándares industriales**: Certificación IP67 y compatibilidad con protocolos industriales

> La migración desde una implementación monolítica hacia una arquitectura de 3 capas (Edge–Fog–Cloud) demostró que el sistema puede escalar a múltiples nodos, almacenar datos de forma segura en el gateway y ofrecer analítica en la nube sin perder la capacidad de monitoreo local.

## 6. Referencias

[1] E. Mayorga Rincón, "Lluvias en Cundinamarca provocan graves deslizamientos en vía Tabio-Cajicá," El Tiempo, mayo 2025.

[2] Redacción Bogotá, "Más de 50 familias afectadas por deslizamientos y lluvias torrenciales en Cajicá," El Espectador, mayo 2025.

[3] Gobernación de Cundinamarca, "Cundinamarca declara calamidad pública por intensas lluvias," mayo 2025.

[4] Sisgeo SRL, "Deslizamientos y riesgos naturales," Sisgeo, 2025.

[5] Vestalia, "Qué es un talud y para qué sirve," agosto 2022.

[6] Espressif Systems, "ESP32 Technical Reference Manual," v4.8, 2024.

[7] IEEE Computer Society, "IEEE 802.11 Wireless LAN Standard," 2020.

[8] NXP Semiconductors, "I2C-bus specification and user manual," Rev. 7, 2021.

[9] InvenSense, "MPU-6000 and MPU-6050 Product Specification," Rev. 3.4, 2023.

[10] W3C, "HTTP/1.1: Message Syntax and Routing," RFC 7230, 2014.

[11] IETF, "The JavaScript Object Notation (JSON) Data Interchange Format," RFC 7159, 2014.

[12] ESP-IDF Programming Guide, "ADC (Analog to Digital Converter)," Espressif Systems, 2024.

[13] Cisco Systems, "Packet Tracer Network Simulation Software," User Guide v8.2, 2024.

[14] Espressif Systems, "ESP32 GPIO and RTC GPIO APIs," ESP-IDF Programming Guide, 2024.

[15] ARM Limited, "Cortex-M Interrupt Service Routines," Technical Reference Manual, 2023.

## 7. Anexos

### Anexo A: Código Fuente Documentado
El código fuente completo se encuentra implementado en un archivo principal:
- **`main.c`**: Archivo monolítico con toda la lógica del sistema (800 líneas aprox.)
  - Líneas 1-50: Inicialización, includes y definiciones globales
  - Líneas 50-120: Sección ISR + Timer (funcionalidades avanzadas)
  - Líneas 120-200: Sección I2C (MPU6050)
  - Líneas 200-350: Sección ADC1 (SW-420, HW-103, YL-83)
  - Líneas 350-400: Sección GPIO (LEDs)
  - Líneas 400-550: Sección Alertas Contextuales (lógica de fusión avanzada)
  - Líneas 550-750: Sección Web (servidor HTTP + dashboard + API extendida)
  - Líneas 750-800: Sección Principal (monitoring_task + app_main)
- **`CMakeLists.txt`**: Configuración de compilación ESP-IDF
- **`sdkconfig`**: Configuración del proyecto ESP32

### Anexo B: Manual de Instalación (README)
Guía paso a paso para replicar el sistema:
1. **Configuración del entorno de desarrollo ESP-IDF v5.0+**
2. **Compilación del proyecto monolítico**:
   ```bash
   idf.py build
   idf.py flash monitor
   ```
3. **Conexión física de sensores según esquemático actualizado**
4. **Verificación de funcionamiento**:
   - Prueba secuencial de LEDs al inicio
   - Verificación de comunicación I2C con MPU6050
   - Validación de lecturas ADC1 dinámicas
   - Prueba del sistema ISR con eventos sísmicos
   - Validación del timer automático de reset
5. **Acceso al dashboard web en http://192.168.1.1/**
6. **Calibración inicial de umbrales según condiciones locales**

### Anexo C: Video Demostrativo
Video de máximo 5 minutos que demuestra:
- **Funcionamiento completo del prototipo monolítico**
- **Acceso al dashboard desde múltiples dispositivos** (PC y móvil)
- **Simulación de condiciones de alerta** manipulando sensores físicamente
- **Respuesta del sistema** con cambios de LEDs según nivel de riesgo
- **API REST en funcionamiento** mostrando datos JSON en tiempo real
- **Explicación de la lógica de fusión** con ejemplos prácticos
- **Demostración del sistema ISR** con eventos sísmicos en tiempo real
- **Validación del timer automático** y reset de contadores

### Video de funcionamiento: https://youtu.be/Dxqc3omk_LQ
---