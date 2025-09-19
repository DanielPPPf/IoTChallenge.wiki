# Diseño de Conectividad IoT para Sistema de Detección de Deslizamientos - Arquitectura Híbrida

## Resumen General

Esta wiki documenta el diseño del componente de conectividad para el sistema IoT de detección de deslizamientos de tierra en la región Sabana Centro-Cundinamarca. El sistema implementa una **arquitectura híbrida** combinando comunicación I2C para dispositivos inteligentes y ADC para módulos acondicionadores analógicos, proporcionando monitoreo en tiempo real de la estabilidad de taludes y alertas a las autoridades mediante notificaciones in-situ y un tablero de control local.

## Arquitectura de Red Híbrida

### Diseño de Topología
El sistema implementa una **arquitectura híbrida de comunicaciones** con dos tipos de conectividad:
- **Nivel 1 (Dispositivos Inteligentes)**: Comunicación I2C para dispositivos con protocolos nativos
- **Nivel 2 (Sensores Analógicos)**: Comunicación ADC para módulos acondicionadores analógicos
- **Nivel 3 (Acceso de Usuario)**: Comunicación Wi-Fi para acceso al tablero de control

Esta arquitectura proporciona:
- Comunicación óptima según el tipo de dispositivo
- Máxima precisión en la lectura de sensores analógicos
- Flexibilidad para integrar diferentes tipos de hardware
- Acceso remoto para autoridades municipales

### Componentes del Sistema

#### 1. Controlador Central (ESP32)
- **Función**: Master I2C, servidor web embebido y controlador de alertas
- **Comunicación Sensores**: Bus I2C (SDA: GPIO21, SCL: GPIO22)
- **Comunicación Externa**: Wi-Fi AP para tablero de control
- **Dirección IP Wi-Fi**: 192.168.1.1 (Gateway/Router)

#### 2. Red de Sensores Híbrida
El sistema combina dos tipos de conectividad según el tipo de dispositivo:

**Dispositivos I2C Nativos:**
- **MPU6050 (Inclinación/Vibración)**: Dirección I2C 0x68
- **LCD I2C (Display Local)**: Dirección I2C 0x27

**Módulos Acondicionadores Analógicos:**
- **SW-420 (Vibración)**: GPIO23 (ADC2_CH2) - Pin AO del módulo
- **HW-103 (Humedad del Suelo)**: GPIO25 (ADC2_CH8) - Pin AO del módulo  
- **YL-83 (Detección de Lluvia)**: GPIO35 (ADC1_CH7) - Pin AO del módulo
- **LEDs de Estado**: GPIO2 (Verde), GPIO4 (Amarillo), GPIO5 (Rojo)

## Configuración de Hardware

### Tabla de Conexiones Físicas

| Componente | Pin Componente | Pin ESP32 | Protocolo/Función |
|------------|----------------|-----------|-------------------|
| **MPU6050** | VCC | 3.3V | Alimentación |
| | GND | GND | Tierra |
| | SDA | GPIO21 | I2C Data |
| | SCL | GPIO22 | I2C Clock |
| **LCD I2C** | VCC | 5V | Alimentación |
| | GND | GND | Tierra |
| | SDA | GPIO21 | I2C Data (compartido) |
| | SCL | GPIO22 | I2C Clock (compartido) |
| **Módulo SW-420** | VCC | 3.3V | Alimentación |
| | GND | GND | Tierra |
| | AO | GPIO23 | ADC2_CH2 (Analógico) |
| **Módulo HW-103** | VCC | 3.3V | Alimentación |
| | GND | GND | Tierra |
| | AO | GPIO25 | ADC2_CH8 (Analógico) |
| **Módulo YL-83** | VCC | 3.3V | Alimentación |
| | GND | GND | Tierra |
| | AO | GPIO35 | ADC1_CH7 (Analógico) |
| **LEDs Indicadores** | LED Verde + | GPIO2 | Estado Normal + R330Ω |
| | LED Amarillo + | GPIO4 | Advertencia + R330Ω |
| | LED Rojo + | GPIO5 | Alerta Crítica + R330Ω |
| | Cátodos (-) | GND | Tierra común |

### Esquema de Conexiones

```mermaid
graph TB
    A[ESP32] --> B[Bus I2C]
    A --> C[ADC Inputs]
    A --> D[LEDs de Estado]
    A --> E[Wi-Fi]
    
    B --> F[MPU6050<br/>0x68]
    B --> G[LCD I2C<br/>0x27]
    
    C --> H[SW-420<br/>GPIO23/ADC2_CH2]
    C --> I[HW-103<br/>GPIO25/ADC2_CH8]
    C --> J[YL-83<br/>GPIO35/ADC1_CH7]
    
    E --> K[Tablero Web]
```

## Pila de Protocolos Híbrida

### Comunicación Dispositivos-Gateway (Nivel 1 y 2)

#### I2C (Inter-Integrated Circuit) - Para Dispositivos Inteligentes
- **Velocidad**: 100 kHz (estándar) para máxima confiabilidad
- **Direccionamiento**: 7-bit addressing para dispositivos con protocolo I2C nativo
- **Topología**: Bus compartido con ESP32 como maestro único
- **Dispositivos**: MPU6050 y LCD I2C únicamente

#### ADC (Analog-to-Digital Converter) - Para Módulos Acondicionadores
- **Resolución**: 12-bit (0-4095) con calibración a mV
- **Atenuación**: ADC_ATTEN_DB_11 para rango completo 0-3.3V
- **Frecuencia de Muestreo**: 16 muestras promediadas por lectura
- **Canales Utilizados**: ADC1_CH7, ADC2_CH2, ADC2_CH8

#### Módulos Acondicionadores Analógicos
- **Función**: Convierten señales físicas de sensores a voltajes legibles (0-3.3V)
- **Pin AO**: Salida analógica variable conectada a ADC del ESP32
- **Pin DO**: Salida digital opcional (no utilizada en esta implementación)
- **Ventaja**: Proporcionan valores graduales en lugar de binarios

### Comunicación Gateway-Usuario (Nivel 2)

#### Wi-Fi (IEEE 802.11n/g)
- **Modo**: Access Point (AP) para red local
- **Banda**: 2.4 GHz
- **Seguridad**: WPA2-PSK
- **SSID**: "MonitoreoTaludes_Municipal"

#### Protocolos de Aplicación
- **HTTP/1.1**: Servidor web embebido para tablero de control
- **WebSocket**: Comunicación en tiempo real para alertas
- **TCP/IP**: Transporte confiable sobre Wi-Fi

## Justificación Técnica de la Arquitectura I2C

### Ventajas de I2C para Sensores Críticos

#### 1. Confiabilidad Superior
- **Comunicación Cableada**: Elimina interferencias electromagnéticas comunes en entornos exteriores
- **Protocolo con Acknowledgment**: Cada transacción confirma recepción exitosa
- **Recuperación de Bus**: Mecanismos integrados para resolver bloqueos de comunicación
- **Sincronización Adaptativa**: Clock stretching permite diferentes velocidades de sensores

#### 2. Eficiencia Energética
- **Consumo Mínimo**: Bus activo solo durante transmisión de datos
- **Gestión de Estados**: Posibilidad de implementar modos de bajo consumo
- **Control Centralizado**: Administración eficiente de energía desde el ESP32

#### 3. Simplicidad de Implementación
- **Cableado Mínimo**: Solo requiere dos líneas (SDA y SCL) para múltiples dispositivos
- **Direccionamiento Estándar**: Sistema de direcciones I2C bien establecido
- **Herramientas de Desarrollo**: Amplia disponibilidad de librerías y herramientas de debug

#### 4. Escalabilidad del Sistema
- **Capacidad de Expansión**: Soporte teórico para múltiples dispositivos I2C
- **Uso Eficiente de GPIO**: Minimiza el número de pines requeridos
- **Arquitectura Modular**: Fácil adición de nuevos sensores sin reconfiguración mayor

### Comparación I2C vs. ADC para Diferentes Tipos de Dispositivos

| Aspecto | I2C (Dispositivos Inteligentes) | ADC (Módulos Acondicionadores) |
|---------|----------------------------------|--------------------------------|
| **Tipo de Datos** | Digitales con protocolo | Analógicos graduales |
| **Precisión** | Dependiente del dispositivo | 12-bit (4096 niveles) |
| **Complejidad** | Alta (protocolos específicos) | Baja (lectura directa) |
| **Información** | Rica (múltiples parámetros) | Específica (un valor por canal) |
| **Cableado** | 2 cables para múltiples dispositivos | 1 cable por sensor |
| **Procesamiento** | En el dispositivo | En el ESP32 |
| **Velocidad** | Media (100 kHz) | Alta (MHz) |
| **Idoneidad** | Sensores complejos (MPU6050) | Sensores simples (humedad, lluvia) |

## Diagramas de Flujo del Sistema

### Flujo de Adquisición de Datos

```mermaid
graph TD
    A[Leer Sensores] --> B[Procesar Datos]
    B --> C{¿Alerta?}
    C -->|Sí| D[Activar Alarma]
    C -->|No| E[Estado Normal]
    D --> F[Actualizar Tablero]
    E --> F
    F --> A
```

### Comunicación del Sistema

```mermaid
graph LR
    A[Sensores] --> B[ESP32]
    B --> C[Tablero Web]
    B --> D[Alarma Local]
```

### Diagrama de Secuencia del Sistema Completo

```mermaid
sequenceDiagram
    participant S as Sensores I2C
    participant E as ESP32
    participant L as LCD Local
    participant Led as LEDs
    participant W as Cliente Web
    
    Note over S,W: Ciclo de Monitoreo Continuo
    
    loop Cada 500ms
        E->>S: Solicitar datos MPU6050 (0x68)
        S->>E: Aceleración + Giroscopio
        
        E->>S: Solicitar datos HW-080 (0x48)
        S->>E: Humedad del suelo
        
        E->>S: Solicitar datos YL-83 (0x49)
        S->>E: Intensidad de lluvia
        
        E->>S: Solicitar datos SW-420 (0x50)
        S->>E: Vibración detectada
        
        E->>E: Procesar y fusionar datos
        E->>E: Evaluar condición de alerta
        
        alt Condición Normal
            E->>Led: Activar LED Verde
            E->>L: Mostrar "Estado: Normal"
        else Condición de Advertencia
            E->>Led: Activar LED Amarillo
            E->>L: Mostrar "Advertencia"
            E->>W: Push WebSocket (Advertencia)
        else Condición Crítica
            E->>Led: Activar LED Rojo
            E->>L: Mostrar "¡ALERTA CRÍTICA!"
            E->>W: Push WebSocket (Alerta Crítica)
        end
    end
    
    Note over W: Acceso al Tablero de Control
    W->>E: HTTP GET /tablero
    E->>W: Página del tablero
    W->>E: Establecer WebSocket
    E->>W: Datos en tiempo real
```

### Sistema de Alertas

```mermaid
graph TD
    A[Múltiples Sensores] --> B[Análisis de Datos]
    B --> C{¿Condición Peligrosa?}
    C -->|Sí| D[ALERTA]
    C -->|No| E[Normal]
    D --> F[LED Rojo]
    D --> G[Notificar Tablero]
    E --> H[LED Verde]
```

## Configuración de Red y Direccionamiento

### Red Wi-Fi para Tablero de Control
- **SSID**: MonitoreoTaludes_Municipal
- **Seguridad**: WPA2-PSK
- **Canal**: Auto (1-11, 2.4GHz)
- **IP Gateway**: 192.168.1.1
- **Subnet**: 192.168.1.0/24
- **DHCP**: 192.168.1.100-192.168.1.200

### Configuración de Red y Direccionamiento

#### Dispositivos I2C
- **MPU6050**: 0x68 (Acelerómetro/Giroscopio para inclinación)
- **LCD I2C**: 0x27 (Display local de 16x2 o 20x4 caracteres)

#### Configuración ADC
- **Canal ADC1_CH7 (GPIO35)**: YL-83 - Sensor de lluvia
- **Canal ADC2_CH2 (GPIO23)**: SW-420 - Sensor de vibración  
- **Canal ADC2_CH8 (GPIO25)**: HW-103 - Sensor de humedad del suelo

#### Configuración GPIO (Solo para LEDs)
- **Salidas LED**:
  - GPIO2: LED Verde (Estado normal)
  - GPIO4: LED Amarillo (Advertencia)
  - GPIO5: LED Rojo (Alerta crítica)

## Gestión de Fallos y Redundancia

### Fallos en Bus I2C

#### 1. Detección de Dispositivos No Responsivos
- **Timeout**: 100ms por transacción I2C
- **Reintentos**: 3 intentos antes de marcar como fallido
- **Bus Recovery**: Secuencia de 9 pulsos de clock para liberar bus bloqueado
- **Fallback**: Continuar operación con sensores disponibles

#### 2. Corrupción de Datos
- **Checksum**: Validación de integridad en datos críticos del MPU6050
- **Rango Validation**: Verificar valores dentro de rangos esperados
- **Consistencia Temporal**: Detectar cambios abruptos irreales
- **Filtrado**: Aplicar filtros digitales para eliminar ruido

### Redundancia de Sensores

#### 1. Múltiples Fuentes de Vibración
- **MPU6050**: Detección precisa de aceleración y movimiento
- **SW-420**: Detección digital binaria de vibración
- **Fusión**: Correlacionar ambas señales para mayor precisión

#### 2. Validación Cruzada
- **Correlación Lluvia-Humedad**: Verificar consistencia entre sensores
- **Historial Temporal**: Mantener registro de 1 hora de lecturas
- **Algoritmo de Consenso**: Decisión de alerta basada en múltiples sensores

### Recuperación del Sistema

#### 1. Watchdog Timer
- **Hardware Watchdog**: Reset automático si el sistema se bloquea
- **Software Watchdog**: Reset de tareas específicas en caso de hang
- **Estado Persistente**: Guardar configuración crítica en NVRAM

#### 2. Auto-Diagnóstico
- **Power-On Self Test**: Verificar todos los sensores al inicio
- **Pruebas Periódicas**: Test de conectividad I2C cada 10 minutos
- **Reporte de Estado**: Información de salud del sistema en tablero

## Implementación de Seguridad

### Seguridad Física (Bus I2C)
- **Acceso Físico**: Cables protegidos en conduit sellado
- **Integridad**: Detección de desconexión de sensores críticos
- **Sabotaje**: Monitoreo de valores anómalos que indiquen manipulación

### Seguridad de Red Wi-Fi
- **Autenticación**: WPA2-PSK con clave compleja renovable
- **Aislamiento**: Red separada sin acceso a internet
- **Monitoreo**: Log de conexiones y accesos sospechosos
- **Limitación**: Máximo 5 dispositivos concurrentes

### Protección de Datos
- **Encriptación Local**: Datos históricos encriptados en flash
- **Integridad**: Checksums para detectar corrupción
- **Acceso**: Interfaz web sin credenciales públicas en código

## Ventajas de la Arquitectura Híbrida I2C-ADC

### Para Dispositivos I2C (MPU6050, LCD)
1. **Comunicación nativa**: Aprovecha protocolos diseñados específicamente para cada dispositivo
2. **Eficiencia de pines**: Un solo bus I2C para múltiples dispositivos inteligentes
3. **Funcionalidad completa**: Acceso a todas las características avanzadas del dispositivo
4. **Estabilidad probada**: Protocolos maduros y bien documentados

### Para Módulos ADC (SW-420, HW-103, YL-83)
1. **Precisión analógica**: 4096 niveles de resolución por sensor
2. **Detección gradual**: Permite identificar estados intermedios de humedad/lluvia
3. **Tiempo real**: Lectura directa sin overhead de protocolos complejos
4. **Simplicidad**: Los módulos solo acondicionan, el ESP32 interpreta
5. **Flexibilidad**: Fácil ajuste de umbrales por software
6. **Robustez**: Menos puntos de fallo que protocolos digitales complejos

### Para Acceso de Usuarios (Wi-Fi)
1. **Flexibilidad**: Acceso desde múltiples dispositivos
2. **Movilidad**: Inspección remota dentro del área
3. **Escalabilidad**: Múltiples usuarios simultáneos
4. **Estándar**: Compatibilidad universal con navegadores
5. **Mantenimiento**: Actualizaciones y configuración remota

### Para Acceso de Usuarios (Wi-Fi)
1. **Flexibilidad**: Acceso desde múltiples dispositivos
2. **Movilidad**: Inspección remota dentro del área
3. **Escalabilidad**: Múltiples usuarios simultáneos
4. **Estándar**: Compatibilidad universal con navegadores
5. **Mantenimiento**: Actualizaciones y configuración remota

## Simulación en Cisco Packet Tracer

### Topología de Red Implementada

La siguiente imagen muestra la topología de red simulada en Cisco Packet Tracer, donde se representa el sistema de monitoreo de deslizamientos:

![topologia-packet-tracer](https://github.com/user-attachments/assets/45cfadc7-1b08-4f0d-807e-0e76a6c2334a)

*Figura 1: Topología de red simulada mostrando la comunicación entre sensores (PC0-PC3), el gateway ESP32 (simulado por el router) y el servidor web embebido*

### Configuración de Dispositivos

En la simulación:
- **PC0-PC3**: Representan los diferentes sensores I2C del sistema
- **Router**: Simula el ESP32 actuando como gateway y punto de acceso Wi-Fi
- **Switch**: Representa los puertos físicos y el bus de comunicación interno del ESP32
- **Server**: Simula el servidor web embebido alojado en el ESP32

### Pruebas de Conectividad

Las siguientes capturas muestran las pruebas de conectividad realizadas entre los componentes del sistema:

![Pruebas de Ping](https://github.com/user-attachments/assets/62b8ee02-72e2-452e-a9a4-b043db94044f)

*Figura 2: Pruebas de ping exitosas entre sensores y gateway, demostrando la conectividad completa del sistema*

### Validación de la Arquitectura

La simulación en Packet Tracer valida:
- **Conectividad completa** entre todos los nodos del sistema
- **Comunicación bidireccional** entre sensores y gateway
- **Acceso exitoso** al servidor web desde dispositivos cliente
- **Estabilidad de la red** con 0% de pérdida de paquetes
- **Latencia mínima** en las comunicaciones

## Validación del Diseño

### Verificación Teórica del Protocolo I2C
- **Velocidad de Bus**: 100 kHz (velocidad estándar para máxima compatibilidad)
- **Capacidad de Direccionamiento**: 127 dispositivos únicos posibles
- **Distancia Máxima**: 3 metros con resistencias pull-up de 4.7kΩ
- **Topología**: Bus multi-drop con un maestro (ESP32)

### Consideraciones de Rendimiento Wi-Fi
- **Estándar**: IEEE 802.11n/g en banda de 2.4 GHz
- **Modo de Operación**: Access Point para red local
- **Capacidad Teórica**: Múltiples clientes simultáneos según especificación ESP32
- **Alcance Esperado**: Variable según condiciones ambientales y obstáculos

### Factores de Diseño del Sistema
- **Tiempo de Muestreo**: Configurable mediante timer ISR
- **Gestión de Errores**: Implementación de timeouts y reintentos
- **Recuperación**: Mecanismos de watchdog y auto-diagnóstico
- **Escalabilidad**: Arquitectura preparada para expansión futura

## Conclusión

La arquitectura híbrida I2C-ADC proporciona la solución óptima para el sistema de detección de deslizamientos, combinando la robustez de la comunicación I2C para dispositivos inteligentes con la precisión analógica para módulos acondicionadores. Esta aproximación garantiza que los dispositivos complejos (MPU6050, LCD) utilicen sus protocolos nativos optimizados, mientras que los sensores de condición física (humedad, lluvia, vibración) proporcionan mediciones graduales y precisas a través de ADC.

El uso del protocolo I2C para dispositivos inteligentes aprovecha su funcionalidad completa, mientras que la lectura ADC de módulos acondicionadores proporciona la resolución analógica necesaria para detectar estados intermedios críticos para la detección temprana de condiciones peligrosas en taludes. Esta combinación ofrece tanto la eficiencia de comunicación como la precisión de medición requeridas por las autoridades municipales.

La separación de responsabilidades entre I2C (para dispositivos inteligentes) y ADC (para acondicionamiento de señales) resulta en un sistema más robusto, mantenible y escalable que cualquier aproximación puramente digital o analógica.

## Referencias

1. Manual de Referencia Técnica ESP32, Espressif Systems
2. Especificación del Protocolo I2C, NXP Semiconductors
3. Datasheet MPU6050, InvenSense/TDK
4. Estándar IEEE 802.11 para LAN Inalámbrica
5. Documentación de Simulación de Red Cisco Packet Tracer
6. Guía de Diseño de Sistemas IoT Híbridos, IEEE IoT Journal
