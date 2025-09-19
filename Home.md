<html><head></head><body><h1>Diseño de Conectividad IoT para Sistema de Detección de Deslizamientos - Arquitectura I2C</h1>
<h2>Resumen General</h2>
<p>Esta wiki documenta el diseño alternativo del componente de conectividad para el sistema IoT de detección de deslizamientos de tierra en la región Sabana Centro-Cundinamarca. Esta solución implementa una <strong>arquitectura centralizada con comunicación I2C</strong> entre el ESP32 y todos los sensores, proporcionando monitoreo en tiempo real de la estabilidad de taludes y alertas a las autoridades mediante notificaciones in-situ y un tablero de control local.</p>
<h2>Arquitectura de Red Híbrida</h2>
<h3>Diseño de Topología</h3>
<p>El sistema implementa una <strong>arquitectura híbrida de dos niveles</strong>:</p>
<ul>
<li><strong>Nivel 1 (Sensores-Gateway)</strong>: Comunicación I2C cableada entre sensores y ESP32</li>
<li><strong>Nivel 2 (Gateway-Usuarios)</strong>: Comunicación Wi-Fi para acceso al tablero de control</li>
</ul>
<p>Esta arquitectura proporciona:</p>
<ul>
<li>Comunicación ultra-confiable para datos críticos de sensores</li>
<li>Reducción significativa del consumo energético</li>
<li>Eliminación de interferencias inalámbricas en mediciones</li>
<li>Acceso remoto flexible para autoridades municipales</li>
</ul>
<h3>Componentes del Sistema</h3>
<h4>1. Controlador Central (ESP32)</h4>
<ul>
<li><strong>Función</strong>: Master I2C, servidor web embebido y controlador de alertas</li>
<li><strong>Comunicación Sensores</strong>: Bus I2C (SDA: GPIO21, SCL: GPIO22)</li>
<li><strong>Comunicación Externa</strong>: Wi-Fi AP para tablero de control</li>
<li><strong>Dirección IP Wi-Fi</strong>: 192.168.1.1 (Gateway/Router)</li>
</ul>
<h4>2. Red de Sensores I2C</h4>
<p>Todos los sensores conectados al bus I2C compartido:</p>
<ul>
<li><strong>MPU6050 (Inclinación/Vibración)</strong>: Dirección I2C 0x68</li>
<li><strong>LCD I2C (Display Local)</strong>: Dirección I2C 0x27 (compartida con sensores)</li>
<li><strong>HW-080 (Humedad del Suelo)</strong>: Lectura analógica GPIO34</li>
<li><strong>YL-83 (Detección de Lluvia)</strong>: Lectura analógica GPIO35, digital GPIO32</li>
<li><strong>SW-420 (Vibración Digital)</strong>: Señal digital GPIO33</li>
<li><strong>LEDs de Estado</strong>: GPIO2 (Verde), GPIO4 (Amarillo), GPIO5 (Rojo)</li>
</ul>
<h2>Configuración de Hardware</h2>
<h3>Tabla de Conexiones Físicas</h3>

Componente | Pin Componente | Pin ESP32 | Protocolo/Función
-- | -- | -- | --
MPU6050 | VCC | 3.3V | Alimentación
  | GND | GND | Tierra
  | SDA | GPIO21 | I2C Data
  | SCL | GPIO22 | I2C Clock
LCD I2C | VCC | 5V | Alimentación
  | GND | GND | Tierra
  | SDA | GPIO21 | I2C Data (compartido)
  | SCL | GPIO22 | I2C Clock (compartido)
HW-080 (Humedad) | VCC | 3.3V | Alimentación
  | GND | GND | Tierra
  | AOUT | GPIO34 | Señal analógica
YL-83 (Lluvia) | VCC | 3.3V | Alimentación
  | GND | GND | Tierra
  | AO | GPIO35 | Señal analógica
  | DO | GPIO32 | Digital (opcional)
SW-420 (Vibración) | VCC | 3.3V | Alimentación
  | GND | GND | Tierra
  | DO | GPIO33 | Señal digital
LEDs Indicadores | LED Verde + | GPIO2 | Estado Normal + R220Ω
  | LED Amarillo + | GPIO4 | Advertencia + R220Ω
  | LED Rojo + | GPIO5 | Alerta Crítica + R220Ω
  | Cátodos (-) | GND | Tierra común


<h2>Diagramas de Flujo del Sistema</h2>
<h3>Flujo de Adquisición de Datos I2C</h3>
<pre><code class="language-mermaid">graph TD
    A[Timer ISR&lt;br/&gt;100ms] --&gt; B[Inicio Secuencia I2C]
    B --&gt; C[Leer MPU6050&lt;br/&gt;Acelerómetro/Giroscopio]
    C --&gt; D{¿I2C ACK?}
    D --&gt;|Sí| E[Procesar Datos&lt;br/&gt;Inclinación/Vibración]
    D --&gt;|No| F[Error I2C&lt;br/&gt;Reintentar]
    E --&gt; G[Leer ADC&lt;br/&gt;Humedad Suelo]
    G --&gt; H[Leer ADC&lt;br/&gt;Intensidad Lluvia]
    H --&gt; I[Leer GPIO&lt;br/&gt;Vibración Digital]
    I --&gt; J[Actualizar LCD&lt;br/&gt;via I2C]
    J --&gt; K[Algoritmo de Fusión&lt;br/&gt;3+ Sensores]
    K --&gt; L{¿Condición&lt;br/&gt;Alerta?}
    L --&gt;|Sí| M[Activar LEDs]
    L --&gt;|No| N[Estado Normal]
    M --&gt; O[Notificar WebSocket]
    N --&gt; P[Esperar Siguiente Ciclo]
    O --&gt; P
    F --&gt; P
</code></pre>
<h3>Flujo de Comunicación Híbrida</h3>
<pre><code class="language-mermaid">sequenceDiagram
    participant S as Sensores I2C
    participant E as ESP32 Master
    participant L as LCD Local
    participant W as Cliente Web
    
    Note over S,L: Nivel 1: Comunicación I2C Cableada
    loop Cada 100ms
        E-&gt;&gt;S: I2C Request (MPU6050)
        S-&gt;&gt;E: Datos Acelerómetro/Giroscopio
        E-&gt;&gt;E: Leer ADC (Humedad, Lluvia)
        E-&gt;&gt;E: Leer GPIO (Vibración Digital)
        E-&gt;&gt;L: Actualizar Display I2C
        E-&gt;&gt;E: Procesamiento y Fusión
    end
    
    Note over E,W: Nivel 2: Comunicación Wi-Fi
    W-&gt;&gt;E: HTTP GET /api/sensores/estado
    E-&gt;&gt;W: JSON con datos actuales
    E-&gt;&gt;W: WebSocket Push (si hay alerta)
    W-&gt;&gt;W: Actualizar Tablero
</code></pre>
<h3>Flujo de Manejo de Alertas Multi-Nivel</h3>
<pre><code class="language-mermaid">graph TD
    A[Datos de Sensores] --&gt; B[Fusión de Sensores]
    B --&gt; C{MPU6050&lt;br/&gt;Inclinación &gt; 15°?}
    B --&gt; D{Humedad Suelo&lt;br/&gt;&lt; 30%?}
    B --&gt; E{Lluvia Intensidad&lt;br/&gt;&gt; 70%?}
    B --&gt; F{Vibración Digital&lt;br/&gt;Activa?}
    
    C --&gt;|Sí| G[Factor Riesgo +3]
    D --&gt;|Sí| H[Factor Riesgo +2]
    E --&gt;|Sí| I[Factor Riesgo +2]
    F --&gt;|Sí| J[Factor Riesgo +1]
    
    G --&gt; K[Sumar Factores]
    H --&gt; K
    I --&gt; K
    J --&gt; K
    
    K --&gt; L{Factor Total ≥ 5?}
    L --&gt;|Sí| M[ALERTA CRÍTICA]
    L --&gt;|No| N{Factor Total ≥ 3?}
    N --&gt;|Sí| O[ADVERTENCIA]
    N --&gt;|No| P[ESTADO NORMAL]
    
    M --&gt; Q[LED Rojo + Buzzer]
    O --&gt; R[LED Amarillo]
    P --&gt; S[LED Verde]
    
    M --&gt; T[WebSocket: Alerta Crítica]
    O --&gt; U[WebSocket: Advertencia]
    P --&gt; V[WebSocket: Estado Normal]
</code></pre>
<h2>Configuración de Red y Direccionamiento</h2>
<h3>Red Wi-Fi para Tablero de Control</h3>
<ul>
<li><strong>SSID</strong>: MonitoreoTaludes_Municipal</li>
<li><strong>Seguridad</strong>: WPA2-PSK</li>
<li><strong>Canal</strong>: Auto (1-11, 2.4GHz)</li>
<li><strong>IP Gateway</strong>: 192.168.1.1</li>
<li><strong>Subnet</strong>: 192.168.1.0/24</li>
<li><strong>DHCP</strong>: 192.168.1.100-192.168.1.200</li>
</ul>
<h3>Direcciones I2C de Dispositivos</h3>
<ul>
<li><strong>MPU6050</strong>: 0x68 (Acelerómetro/Giroscopio para inclinación y vibración)</li>
<li><strong>LCD I2C</strong>: 0x27 (Display local de 16x2 o 20x4 caracteres)</li>
</ul>
<h3>Configuración GPIO</h3>
<ul>
<li><strong>Entradas Analógicas</strong>:
<ul>
<li>GPIO34: HW-080 (Humedad del suelo, 0-4095)</li>
<li>GPIO35: YL-83 (Intensidad lluvia analógica, 0-4095)</li>
</ul>
</li>
<li><strong>Entradas Digitales</strong>:
<ul>
<li>GPIO32: YL-83 (Detección lluvia digital, opcional)</li>
<li>GPIO33: SW-420 (Detección vibración digital)</li>
</ul>
</li>
<li><strong>Salidas LED</strong>:
<ul>
<li>GPIO2: LED Verde (Estado normal)</li>
<li>GPIO4: LED Amarillo (Advertencia)</li>
<li>GPIO5: LED Rojo (Alerta crítica)</li>
</ul>
</li>
</ul>
<h2>Gestión de Fallos y Redundancia</h2>
<h3>Fallos en Bus I2C</h3>
<h4>1. Detección de Dispositivos No Responsivos</h4>
<ul>
<li><strong>Timeout</strong>: 100ms por transacción I2C</li>
<li><strong>Reintentos</strong>: 3 intentos antes de marcar como fallido</li>
<li><strong>Bus Recovery</strong>: Secuencia de 9 pulsos de clock para liberar bus bloqueado</li>
<li><strong>Fallback</strong>: Continuar operación con sensores disponibles</li>
</ul>
<h4>2. Corrupción de Datos</h4>
<ul>
<li><strong>Checksum</strong>: Validación de integridad en datos críticos del MPU6050</li>
<li><strong>Rango Validation</strong>: Verificar valores dentro de rangos esperados</li>
<li><strong>Consistencia Temporal</strong>: Detectar cambios abruptos irreales</li>
<li><strong>Filtrado</strong>: Aplicar filtros digitales para eliminar ruido</li>
</ul>
<h3>Redundancia de Sensores</h3>
<h4>1. Múltiples Fuentes de Vibración</h4>
<ul>
<li><strong>MPU6050</strong>: Detección precisa de aceleración y movimiento</li>
<li><strong>SW-420</strong>: Detección digital binaria de vibración</li>
<li><strong>Fusión</strong>: Correlacionar ambas señales para mayor precisión</li>
</ul>
<h4>2. Validación Cruzada</h4>
<ul>
<li><strong>Correlación Lluvia-Humedad</strong>: Verificar consistencia entre sensores</li>
<li><strong>Historial Temporal</strong>: Mantener registro de 1 hora de lecturas</li>
<li><strong>Algoritmo de Consenso</strong>: Decisión de alerta basada en múltiples sensores</li>
</ul>
<h3>Recuperación del Sistema</h3>
<h4>1. Watchdog Timer</h4>
<ul>
<li><strong>Hardware Watchdog</strong>: Reset automático si el sistema se bloquea</li>
<li><strong>Software Watchdog</strong>: Reset de tareas específicas en caso de hang</li>
<li><strong>Estado Persistente</strong>: Guardar configuración crítica en NVRAM</li>
</ul>
<h4>2. Auto-Diagnóstico</h4>
<ul>
<li><strong>Power-On Self Test</strong>: Verificar todos los sensores al inicio</li>
<li><strong>Pruebas Periódicas</strong>: Test de conectividad I2C cada 10 minutos</li>
<li><strong>Reporte de Estado</strong>: Información de salud del sistema en tablero</li>
</ul>
<h2>Implementación de Seguridad</h2>
<h3>Seguridad Física (Bus I2C)</h3>
<ul>
<li><strong>Acceso Físico</strong>: Cables protegidos en conduit sellado</li>
<li><strong>Integridad</strong>: Detección de desconexión de sensores críticos</li>
<li><strong>Sabotaje</strong>: Monitoreo de valores anómalos que indiquen manipulación</li>
</ul>
<h3>Seguridad de Red Wi-Fi</h3>
<ul>
<li><strong>Autenticación</strong>: WPA2-PSK con clave compleja renovable</li>
<li><strong>Aislamiento</strong>: Red separada sin acceso a internet</li>
<li><strong>Monitoreo</strong>: Log de conexiones y accesos sospechosos</li>
<li><strong>Limitación</strong>: Máximo 5 dispositivos concurrentes</li>
</ul>
<h3>Protección de Datos</h3>
<ul>
<li><strong>Encriptación Local</strong>: Datos históricos encriptados en flash</li>
<li><strong>Integridad</strong>: Checksums para detectar corrupción</li>
<li><strong>Acceso</strong>: Interfaz web sin credenciales públicas en código</li>
</ul>
<h2>Ventajas de la Arquitectura Híbrida I2C-Wi-Fi</h2>
<h3>Para Mediciones Críticas (I2C)</h3>
<ol>
<li><strong>Ultra-confiable</strong>: Sin pérdidas de comunicación</li>
<li><strong>Baja latencia</strong>: Respuesta inmediata a cambios críticos</li>
<li><strong>Inmune a interferencias</strong>: Comunicación cableada</li>
<li><strong>Bajo consumo</strong>: Eficiente energéticamente</li>
<li><strong>Determinística</strong>: Timing predecible para alertas</li>
</ol>
<h3>Para Acceso de Usuarios (Wi-Fi)</h3>
<ol>
<li><strong>Flexibilidad</strong>: Acceso desde múltiples dispositivos</li>
<li><strong>Movilidad</strong>: Inspección remota dentro del área</li>
<li><strong>Escalabilidad</strong>: Múltiples usuarios simultáneos</li>
<li><strong>Estándar</strong>: Compatibilidad universal con navegadores</li>
<li><strong>Mantenimiento</strong>: Actualizaciones y configuración remota</li>
</ol>
<h2>Validación del Diseño</h2>
<h3>Verificación Teórica del Protocolo I2C</h3>
<ul>
<li><strong>Velocidad de Bus</strong>: 100 kHz (velocidad estándar para máxima compatibilidad)</li>
<li><strong>Capacidad de Direccionamiento</strong>: 127 dispositivos únicos posibles</li>
<li><strong>Distancia Máxima</strong>: 3 metros con resistencias pull-up de 4.7kΩ</li>
<li><strong>Topología</strong>: Bus multi-drop con un maestro (ESP32)</li>
</ul>
<h3>Consideraciones de Rendimiento Wi-Fi</h3>
<ul>
<li><strong>Estándar</strong>: IEEE 802.11n/g en banda de 2.4 GHz</li>
<li><strong>Modo de Operación</strong>: Access Point para red local</li>
<li><strong>Capacidad Teórica</strong>: Múltiples clientes simultáneos según especificación ESP32</li>
<li><strong>Alcance Esperado</strong>: Variable según condiciones ambientales y obstáculos</li>
</ul>
<h3>Factores de Diseño del Sistema</h3>
<ul>
<li><strong>Tiempo de Muestreo</strong>: Configurable mediante timer ISR</li>
<li><strong>Gestión de Errores</strong>: Implementación de timeouts y reintentos</li>
<li><strong>Recuperación</strong>: Mecanismos de watchdog y auto-diagnóstico</li>
<li><strong>Escalabilidad</strong>: Arquitectura preparada para expansión futura</li>
</ul>
<h2>Conclusión</h2>
<p>La arquitectura híbrida I2C-Wi-Fi proporciona la solución óptima para el sistema de detección de deslizamientos, combinando la ultra-confiabilidad de la comunicación cableada para sensores críticos con la flexibilidad del acceso inalámbrico para usuarios. Esta aproximación garantiza que las mediciones más importantes (inclinación, vibración, humedad, lluvia) sean capturadas y procesadas sin pérdidas, mientras mantiene la capacidad de acceso remoto y monitoreo en tiempo real requerida por las autoridades municipales.</p>
<p>El uso del protocolo I2C para la comunicación con sensores elimina los puntos de fallo asociados con múltiples conexiones inalámbricas, reduce significativamente el consumo energético y proporciona tiempos de respuesta determinísticos esenciales para la detección temprana de condiciones peligrosas en taludes.</p>
<h2>Referencias</h2>
<ol>
<li>Manual de Referencia Técnica ESP32, Espressif Systems</li>
<li>Especificación del Protocolo I2C, NXP Semiconductors</li>
<li>Datasheet MPU6050, InvenSense/TDK</li>
<li>Estándar IEEE 802.11 para LAN Inalámbrica</li>
<li>Documentación de Simulación de Red Cisco Packet Tracer</li>
<li>Guía de Diseño de Sistemas IoT Híbridos, IEEE IoT Journal</li>
</ol></body></html>