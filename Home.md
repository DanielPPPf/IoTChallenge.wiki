# Diseño de Conectividad IoT para Sistema de Detección de Deslizamientos - Arquitectura I2C Pura

## Resumen General

Esta wiki documenta el diseño alternativo del componente de conectividad para el sistema IoT de detección de deslizamientos de tierra en la región Sabana Centro-Cundinamarca. Esta solución implementa una **arquitectura centralizada con comunicación I2C** entre el ESP32 y todos los sensores, proporcionando monitoreo en tiempo real de la estabilidad de taludes y alertas a las autoridades mediante notificaciones in-situ y un tablero de control local.

## Arquitectura de Red I2C Pura

### Diseño de Topología
El sistema implementa una **arquitectura I2C centralizada** con dos niveles de comunicación:
- **Nivel 1 (Sensores-Gateway)**: Comunicación I2C pura entre todos los sensores y ESP32
- **Nivel 2 (Gateway-Usuarios)**: Comunicación Wi-Fi para acceso al tablero de control

Esta arquitectura proporciona:
- Comunicación ultra-confiable para todos los datos de sensores
- Bus único simplificado con protocolo estándar
- Eliminación completa de conexiones analógicas/digitales directas
- Acceso remoto flexible para autoridades municipales

### Componentes del Sistema

#### 1. Controlador Central (ESP32)
- **Función**: Master I2C, servidor web embebido y controlador de alertas
- **Comunicación Sensores**: Bus I2C (SDA: GPIO21, SCL: GPIO22)
- **Comunicación Externa**: Wi-Fi AP para tablero de control
- **Dirección IP Wi-Fi**: 192.168.1.1 (Gateway/Router)

#### 2. Red de Sensores I2C
Todos los sensores conectados al bus I2C compartido a través de módulos I2C:
- **MPU6050 (Inclinación/Vibración)**: Dirección I2C 0x68
- **LCD I2C (Display Local)**: Dirección I2C 0x27
- **Módulo I2C para HW-080 (Humedad del Suelo)**: Dirección I2C 0x48
- **Módulo I2C para YL-83 (Detección de Lluvia)**: Dirección I2C 0x49
- **Módulo I2C para SW-420 (Vibración Digital)**: Dirección I2C 0x50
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
| **Módulo I2C HW-080** | VCC | 3.3V | Alimentación |
| | GND | GND | Tierra |
| | SDA | GPIO21 | I2C Data (compartido) |
| | SCL | GPIO22 | I2C Clock (compartido) |
| **Módulo I2C YL-83** | VCC | 3.3V | Alimentación |
| | GND | GND | Tierra |
| | SDA | GPIO21 | I2C Data (compartido) |
| | SCL | GPIO22 | I2C Clock (compartido) |
| **Módulo I2C SW-420** | VCC | 3.3V | Alimentación |
| | GND | GND | Tierra |
| | SDA | GPIO21 | I2C Data (compartido) |
| | SCL | GPIO22 | I2C Clock (compartido) |
| **LEDs Indicadores** | LED Verde + | GPIO2 | Estado Normal + R220Ω |
| | LED Amarillo + | GPIO4 | Advertencia + R220Ω |
| | LED Rojo + | GPIO5 | Alerta Crítica + R220Ω |
| | Cátodos (-) | GND | Tierra común |

### Esquema de Conexiones

```mermaid
graph TB
    A[ESP32] --> B[Bus I2C]
    A --> C[LEDs de Estado]
    A --> D[Wi-Fi]
    
    B --> E[MPU6050<br/>0x68]
    B --> F[LCD I2C<br/>0x27]
    B --> G[Módulo HW-080<br/>0x48]
    B --> H[Módulo YL-83<br/>0x49]
    B --> I[Módulo SW-420<br/>0x50]
    D --> J[Tablero Web]
```

## Pila de Protocolos Híbrida

### Comunicación Sensor-Gateway (Nivel 1)

#### I2C (Inter-Integrated Circuit) - Protocolo Único
- **Velocidad**: 100 kHz (estándar) para máxima confiabilidad
- **Direccionamiento**: 7-bit addressing para cada módulo sensor
- **Topología**: Bus único con ESP32 como maestro único
- **Distancia**: Hasta 3 metros con resistencias pull-up adecuadas

#### Módulos I2C para Sensores Analógicos
- **Conversión A/D**: Cada módulo maneja la conversión analógica-digital internamente
- **Protocolo Estándar**: Comunicación I2C uniforme para todos los sensores
- **Direcciones Únicas**: Cada módulo con dirección I2C diferenciada
- **Datos Digitales**: Eliminación completa de señales analógicas en el bus principal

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

### Comparación I2C vs. Comunicación Inalámbrica Individual

| Aspecto | I2C | Wi-Fi Individual |
|---------|-----|------------------|
| **Confiabilidad** | Alta (cableado directo) | Variable (dependiente de condiciones) |
| **Latencia** | Muy Baja | Media-Alta |
| **Consumo Energético** | Muy Bajo | Alto |
| **Interferencias** | Inmune | Susceptible |
| **Costo de Implementación** | Bajo | Alto |
| **Complejidad de Instalación** | Baja | Alta |
| **Facilidad de Mantenimiento** | Alta | Media |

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

### Direcciones I2C de Dispositivos
- **MPU6050**: 0x68 (Acelerómetro/Giroscopio para inclinación y vibración)
- **LCD I2C**: 0x27 (Display local de 16x2 o 20x4 caracteres)
- **Módulo HW-080**: 0x48 (Sensor de humedad del suelo con conversión A/D)
- **Módulo YL-83**: 0x49 (Sensor de lluvia con conversión A/D)
- **Módulo SW-420**: 0x50 (Sensor de vibración digital con interfaz I2C)

### Configuración GPIO (Solo para LEDs)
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

## Ventajas de la Arquitectura I2C Pura

### Para Todos los Sensores (I2C)
1. **Ultra-confiable**: Comunicación digital uniforme sin pérdidas
2. **Protocolo Estándar**: Mismo método de comunicación para todos los dispositivos
3. **Simplicidad de Cableado**: Solo 2 cables (SDA/SCL) para todos los sensores
4. **Detección de Errores**: Acknowledgment automático en cada transacción
5. **Direccionamiento Único**: Cada sensor identificado por dirección específica
6. **Bajo Consumo**: Comunicación eficiente energéticamente
7. **Inmunidad a Ruido**: Señales digitales resistentes a interferencias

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

![PING](https://github.com/user-attachments/assets/62b8ee02-72e2-452e-a9a4-b043db94044f)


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

La arquitectura híbrida I2C-Wi-Fi proporciona la solución óptima para el sistema de detección de deslizamientos, combinando la ultra-confiabilidad de la comunicación cableada para sensores críticos con la flexibilidad del acceso inalámbrico para usuarios. Esta aproximación garantiza que las mediciones más importantes (inclinación, vibración, humedad, lluvia) sean capturadas y procesadas sin pérdidas, mientras mantiene la capacidad de acceso remoto y monitoreo en tiempo real requerida por las autoridades municipales.

El uso del protocolo I2C para la comunicación con sensores elimina los puntos de fallo asociados con múltiples conexiones inalámbricas, reduce significativamente el consumo energético y proporciona tiempos de respuesta determinísticos esenciales para la detección temprana de condiciones peligrosas en taludes.

## Referencias

1. Manual de Referencia Técnica ESP32, Espressif Systems
2. Especificación del Protocolo I2C, NXP Semiconductors
3. Datasheet MPU6050, InvenSense/TDK
4. Estándar IEEE 802.11 para LAN Inalámbrica
5. Documentación de Simulación de Red Cisco Packet Tracer
6. Guía de Diseño de Sistemas IoT Híbridos, IEEE IoT Journal