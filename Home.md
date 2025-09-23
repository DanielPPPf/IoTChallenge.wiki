# Sistema IoT de Detección de Deslizamientos - Implementación Monolítica con Dashboard Web

## 1. Resumen General, Motivación, Justificación y Estructura

### Resumen General
Esta wiki documenta el diseño, desarrollo, implementación y validación de un sistema IoT para la detección temprana de deslizamientos de tierra en la región Sabana Centro-Cundinamarca. El sistema combina comunicación I2C para dispositivos inteligentes y ADC para módulos acondicionadores analógicos, implementado como **prototipo monolítico en archivo único** para facilitar el desarrollo y validación rápida, proporcionando monitoreo en tiempo real de la estabilidad de taludes con alertas a las autoridades mediante notificaciones in-situ y un tablero de control web embebido.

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
- **Medición**: Desde rutina de servicio de interrupción (ISR) o hilo diferente al principal
- **Red**: Acceso al tablero restringido exclusivamente a WLAN de la Alcaldía
- **Sensores**: Validar disponibilidad con docente o adquirir según necesidades identificadas
- **Arquitectura**: Implementación monolítica por simplicidad de prototipo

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
    
    MainApplication --> I2CSection
    MainApplication --> ADCSection
    MainApplication --> WebServerSection
    MainApplication --> AlertSection
    MainApplication --> DataStructures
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
    
    Note over MT,LED: Ciclo Monolítico de Monitoreo (1000ms)
    
    loop Cada 1000ms
        MT->>I2C: mpu6050_read_data()
        Note over I2C: Líneas 80-120 main.c
        I2C->>MT: {pitch, roll, accel_xyz}
        
        MT->>ADC: read_adc_sensors()
        Note over ADC: Líneas 200-280 main.c
        ADC->>MT: {sw420, hw103, yl83} calibrados
        
        MT->>Alert: analyze_system_status()
        Note over Alert: Líneas 450-500 main.c
        Alert->>MT: alert_level {0,1,2}
        
        MT->>LED: update_leds(alert_level)
        Note over LED: Líneas 350-380 main.c
        
        alt Cliente Web Solicita Datos
            Web->>MT: get_system_status()
            Note over Web: Líneas 600-750 main.c
            MT->>Web: JSON sensor data
        end
    end
```

#### Diagrama de Componentes - Secciones Monolíticas

```mermaid
graph TB
    subgraph main["main.c - Archivo Monolítico"]
        subgraph init["Sección Inicialización - Líneas 1-50"]
            A[Includes y Defines]
            B[Estructuras Globales]
            C[Variables Globales]
        end
        
        subgraph i2c["Sección I2C - Líneas 50-150"]
            D[i2c_master_init]
            E[mpu6050_init]
            F[mpu6050_read_data]
        end
        
        subgraph adc["Sección ADC - Líneas 150-300"]
            G[init_adc_sensors]
            H[read_adc_sensors]
            I[process_sensor_logic]
        end
        
        subgraph gpio["Sección GPIO - Líneas 300-350"]
            J[init_leds]
            K[update_leds]
        end
        
        subgraph alert["Sección Alertas - Líneas 350-450"]
            L[analyze_system_status]
        end
        
        subgraph web["Sección Web - Líneas 450-650"]
            M[init_wifi_ap]
            N[start_webserver]
            O[dashboard_handler]
            P[api_sensores_handler]
        end
        
        subgraph principal["Sección Principal - Líneas 650-800"]
            Q[monitoring_task]
            R[app_main]
        end
    end
    
    subgraph hardware["Hardware Externo"]
        S[MPU6050]
        T[Sensores ADC]
        U[LEDs]
        V[Clientes Web]
    end
    
    D --> S
    E --> S
    F --> S
    G --> T
    H --> T
    I --> T
    J --> U
    K --> U
    M --> V
    N --> V
    O --> V
    P --> V
```

### Implementación Monolítica - Separación Lógica

#### Sección 1: Gestión I2C (Líneas 50-150)
**Funcionalidades implementadas:**
- Inicialización del bus I2C master a 100kHz
- Configuración y verificación del MPU6050 (WHO_AM_I)
- Lectura de datos de aceleración y cálculo de inclinación
- Manejo de errores y timeouts de comunicación

#### Sección 2: Controlador ADC1 Unificado (Líneas 150-300)
**Funcionalidades implementadas:**
- Configuración de 3 canales ADC1 simultáneos
- Promediado de 16 muestras por canal para reducir ruido
- Calibración automática de valores raw a milivoltios
- Procesamiento de lógica específica por tipo de sensor
- Umbrales adaptativos según calibración disponible

#### Sección 3: Gestión de GPIO y LEDs (Líneas 300-350)
**Funcionalidades implementadas:**
- Configuración de pines GPIO como salidas
- Control de 3 LEDs indicadores de estado
- Lógica de activación según nivel de alerta
- Secuencia de prueba inicial de funcionamiento

#### Sección 4: Motor de Alertas (Líneas 350-450)
**Funcionalidades implementadas:**
- Evaluación de 4 factores de riesgo independientes
- Ponderación diferencial según criticidad del factor
- Lógica de fusión basada en acumulación de puntos de riesgo
- Determinación de 3 niveles de alerta (Normal/Alerta/Crítico)
- Logging diferenciado según nivel de severidad

#### Sección 5: Servidor Web Embebido (Líneas 450-650)
**Funcionalidades implementadas:**
- Configuración de Wi-Fi Access Point
- Servidor HTTP embebido en puerto 80
- Endpoint dashboard responsivo (GET /)
- API REST para datos JSON (GET /api/sensores/estado)
- Soporte para hasta 7 clientes simultáneos
- Headers CORS y cache-control optimizados

#### Sección 6: Lógica Principal (Líneas 650-800)
**Funcionalidades implementadas:**
- Tarea de monitoreo continuo (monitoring_task)
- Inicialización completa del sistema (app_main)
- Coordinación entre todas las secciones
- Manejo de errores globales y recuperación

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

#### Algoritmo de Análisis de Riesgos (Implementado en main.c)
El sistema implementa una **lógica de fusión de múltiples señales** que evalúa al menos 3 señales independientes para generar alertas válidas:

**Factores de Riesgo Evaluados:**
1. **Inclinación del talud** (MPU6050): Pitch y Roll combinados
2. **Intensidad de lluvia** (YL-83): 3 niveles graduales  
3. **Saturación del suelo** (HW-103): 3 niveles de humedad
4. **Vibraciones acumuladas** (SW-420): Contador de eventos

**Ponderación de Riesgos (implementada en analyze_system_status()):**
```c
int risk_factors = 0;

// Factor 1: Inclinación crítica
if (max_inclination >= INCLINATION_CRITICAL) risk_factors += 2;
else if (max_inclination >= INCLINATION_WARNING) risk_factors += 1;

// Factor 2: Intensidad de lluvia  
if (rain_level >= 2) risk_factors += 2;      // Lluvia intensa
else if (rain_level >= 1) risk_factors += 1; // Lluvia ligera

// Factor 3: Saturación del suelo
if (soil_moisture_level >= 2) risk_factors += 2; // Suelo saturado

// Factor 4: Vibraciones acumuladas
if (vibration_count >= VIBRATION_COUNT_ALERT) risk_factors += 1;

// Decisión final con lógica de fusión
if (risk_factors >= 3) alert_level = 2;      // CRÍTICO
else if (risk_factors >= 2) alert_level = 1; // ALERTA
else alert_level = 0;                        // NORMAL
```

**Niveles de Alerta:**
- **Normal** (0-1 puntos): LED Verde - Sistema estable
- **Alerta** (2 puntos): LED Amarillo - Condiciones de riesgo
- **Crítico** (3+ puntos): LED Rojo - Riesgo inmediato

### Estándares de Diseño de Ingeniería Aplicados

#### Estándares de Comunicación
- **IEEE 1149.1**: Protocolo I2C para dispositivos inteligentes
- **IEEE 802.11**: Wi-Fi 2.4GHz para acceso al dashboard
- **RFC 2616**: HTTP/1.1 para servidor web embebido
- **RFC 7159**: JSON para intercambio de datos estructurados

#### Estándares de Calidad de Software
- **Separación lógica**: Secciones claramente delimitadas por funcionalidad
- **Documentación**: Comentarios detallados para cada sección principal
- **Gestión de errores**: Códigos de retorno estándar ESP-IDF consistentes
- **Logging estructurado**: Niveles INFO/WARN/ERROR según severidad

#### Estándares de Hardware
- **Resistencias pull-up**: 4.7kΩ para bus I2C según especificación
- **Calibración ADC**: Esquema de calibración lineal ESP32
- **Alimentación**: Regulación 3.3V/5V según requerimientos de componentes
- **Protección**: Diseño para instalación exterior con rating IP65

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
- **Compilador**: Xtensa GCC para ESP32
- **IDE**: VSCode con extensión ESP-IDF
- **Arquitectura**: Archivo único main.c para desarrollo rápido
- **Depuración**: Monitor serie a 115200 baudios

**La versión v7 empieza aquí**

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

#### Prueba 4: Lógica de Fusión de Sensores

**Escenarios de prueba validados:**
1. **Condición normal**: Todos los sensores en rangos seguros → LED Verde activado
2. **Condición de alerta**: Combinación de factores de riesgo → LED Amarillo activado  
3. **Condición crítica**: Múltiples factores de alto riesgo → LED Rojo activado
4. **Vibraciones detectadas**: Contador de vibraciones funcional y contribuye a la decisión final

**Respuesta del sistema**: Los cambios de estado de LEDs ocurren de manera inmediata tras la detección de las condiciones correspondientes

### Análisis de Resultados

#### Fortalezas Identificadas
1. **Solución arquitectónica pragmática**: La implementación monolítica eliminó complejidad innecesaria
2. **Resolución efectiva de conflicto crítico**: Migración ADC1 aseguró funcionamiento simultáneo
3. **Lógica de fusión efectiva**: 4 señales independientes proporcionan decisiones confiables  
4. **Dashboard responsivo funcional**: Interfaz intuitiva accesible desde múltiples dispositivos
5. **Desarrollo ágil**: Arquitectura monolítica permitió iteración rápida

#### Limitaciones Observadas
1. **Escalabilidad de código**: Archivo único dificulta mantenimiento a largo plazo
2. **Calibración de umbrales**: Requiere ajuste con sensores físicos en campo
3. **Alcance Wi-Fi**: Limitado a ~30m en espacios abiertos  
4. **Dependencia energética**: Requiere alimentación continua 5V
5. **Sensibilidad ambiental**: Sensores analógicos susceptibles a interferencias

#### Oportunidades de Mejora
1. **Implementación de ISR**: Migrar lecturas a interrupciones para cumplir requerimiento específico
2. **Refactorización modular**: Separar código en archivos independientes para escalabilidad
3. **Histórico de datos**: Almacenamiento local de tendencias  
4. **Configuración remota**: Ajuste de umbrales vía dashboard
5. **Notificaciones push**: WebSocket para alertas en tiempo real

## 5. Conclusiones, Retos y Trabajo Futuro

### Conclusiones Principales

#### Cumplimiento de Requerimientos
✅ **Sistema IoT funcional** con detección de señales de inestabilidad en taludes  
✅ **Monitoreo en tiempo real** de 4 variables físicas críticas  
✅ **Lógica de fusión** de al menos 3 señales independientes implementada  
✅ **Alertas in-situ** mediante LEDs indicadores de 3 niveles  
✅ **Tablero de control local** accesible vía navegador web  
✅ **Acceso restringido** exclusivamente a WLAN de la Alcaldía  
✅ **Servidor web embebido** en ESP32 sin uso de MQTT  
✅ **Implementación monolítica** optimizada para desarrollo de prototipo

#### Logros Técnicos Significativos
1. **Resolución del conflicto ADC2/Wi-Fi**: Identificación y solución de limitación crítica de hardware
2. **Arquitectura pragmática**: Implementación monolítica que prioriza funcionalidad sobre modularidad
3. **Dashboard profesional**: Interfaz web responsive con API REST funcional
4. **Validación completa**: Pruebas exhaustivas de conectividad y funcionalidad
5. **Desarrollo ágil exitoso**: Cumplimiento de objetivos en tiempo limitado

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
**Problema**: Servidor web embebido consume memoria RAM significativa
**Impacto**: Necesidad de optimizar HTML y reducir stack sizes
**Solución**: Minificación de código HTML/CSS/JS integrado en el archivo principal
**Lección aprendida**: Considerar limitaciones de memoria desde el diseño inicial

#### Reto 5: Complejidad de Lógica de Fusión
**Problema**: Balancear sensibilidad vs especificidad en decisiones de alerta
**Impacto**: Riesgo de alertas excesivas o insuficientes
**Solución**: Sistema de ponderación de factores con niveles graduales implementado en main.c
**Lección aprendida**: La lógica de fusión requiere ajuste iterativo con datos reales

### Trabajo Futuro

#### Mejoras Prioritarias (Corto Plazo)
1. **Implementación de ISR**: Migrar lecturas de sensores a rutinas de interrupción
2. **Calibración de campo**: Ajustar umbrales con datos de sensores físicos instalados
3. **Refactorización modular**: Separar main.c en módulos independientes para mantenibilidad
4. **Notificaciones WebSocket**: Alertas push en tiempo real al dashboard
5. **Histórico básico**: Almacenamiento de últimas 100 lecturas en memoria

#### Expansiones Planificadas (Mediano Plazo)
1. **Almacenamiento persistente**: Base de datos local en flash para tendencias históricas
2. **Configuración remota**: Panel de administración para ajuste de parámetros
3. **Múltiples puntos de monitoreo**: Red de nodos IoT interconectados
4. **Algoritmos de predicción**: Machine learning para detección proactiva
5. **Mejoras de conectividad**: Extensión de alcance Wi-Fi y redundancia de comunicación

#### Visión a Largo Plazo
1. **Integración con sistemas municipales**: API para plataformas gubernamentales
2. **Alertas ciudadanas**: Notificaciones públicas vía redes sociales
3. **Análisis meteorológico**: Integración con datos de clima en tiempo real
4. **Expansión regional**: Replicación del sistema en otras zonas de riesgo
5. **Arquitectura distribuida**: Evolución hacia microservicios para escalabilidad empresarial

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

## 7. Anexos

### Anexo A: Código Fuente Documentado
El código fuente completo se encuentra implementado en un archivo principal:
- **`main.c`**: Archivo monolítico con toda la lógica del sistema (800 líneas aprox.)
  - Líneas 1-50: Inicialización, includes y definiciones globales
  - Líneas 50-150: Sección I2C (MPU6050)
  - Líneas 150-300: Sección ADC1 (SW-420, HW-103, YL-83)
  - Líneas 300-350: Sección GPIO (LEDs)
  - Líneas 350-450: Sección Alertas (lógica de fusión)
  - Líneas 450-650: Sección Web (servidor HTTP + dashboard)
  - Líneas 650-800: Sección Principal (monitoring_task + app_main)
- **`CMakeLists.txt`**: Configuración de compilación ESP-IDF
- **`sdkconfig`**: Configuración del proyecto ESP32

### Anexo B: Esquemáticos de Conexión
Diagramas detallados de conexiones eléctricas entre ESP32 y sensores:
- Esquemático de bus I2C con resistencias pull-up 4.7kΩ
- Configuración de pines ADC1 actualizada (GPIO32, GPIO33, GPIO35)
- Circuito de LEDs indicadores con resistencias limitadoras 330Ω
- Distribución de alimentación 3.3V/5V según requerimientos
- Diagrama de PCB propuesto para implementación final

### Anexo C: Manual de Instalación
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
5. **Acceso al dashboard web en http://192.168.1.1/**
6. **Calibración inicial de umbrales según condiciones locales**

### Anexo D: Simulación Cisco Packet Tracer
Archivos de simulación de red que incluyen:
- **Topología completa del sistema IoT** representando arquitectura híbrida
- **Configuración de dispositivos simulados** (PCs como sensores, router como ESP32)
- **Scripts de pruebas de conectividad** validando comunicación bidireccional
- **Validación de arquitectura de red** con métricas de latencia y disponibilidad
- **Documentación de pruebas** con capturas de ping y configuraciones

### Anexo E: Video Demostrativo
Video de máximo 5 minutos que demuestra:
- **Funcionamiento completo del prototipo monolítico**
- **Acceso al dashboard desde múltiples dispositivos** (PC y móvil)
- **Simulación de condiciones de alerta** manipulando sensores físicamente
- **Respuesta del sistema** con cambios de LEDs según nivel de riesgo
- **API REST en funcionamiento** mostrando datos JSON en tiempo real
- **Explicación de la lógica de fusión** con ejemplos prácticos

### Anexo F: Lecciones Aprendidas - Arquitectura Monolítica
Documentación específica sobre decisiones arquitectónicas:
- **Ventajas observadas** del desarrollo monolítico para prototipos
- **Limitaciones identificadas** para escalabilidad futura
- **Plan de migración** hacia arquitectura modular
- **Mejores prácticas** para separación lógica en archivos únicos
- **Recomendaciones** para proyectos similares con restricciones de tiempo

---
