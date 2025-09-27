# **Restricciones de diseño**

**Técnicas:**
- Microcontrolador permitido: ESP32, Intel Galileo, Arduino UNO (se descarta Raspberry Pi por restricción del reto).
- Mínimo 3 señales independientes: inclinación, humedad del suelo y vibración.
- Notificación **in situ**: alarma física (buzzer + luz LED) y pantalla LCD/OLED para visualización en tiempo real.
- Sin uso de comunicación por red (Internet, WiFi, LoRa, etc.).

**Económicas:**
- Bajo costo y fácil adquisición de componentes en el mercado local.
- Prioridad por sensores y actuadores de bajo consumo y alta disponibilidad.

**Regulatorias:**
- Cumplir normativas de seguridad eléctrica y manipulación de dispositivos electrónicos.
- Uso de voltajes seguros (máximo 12V DC).

**De espacio:**
- Montaje compacto para poder instalar el prototipo en un área reducida (caja plástica estanca).

**Escalabilidad:**
- Posibilidad de añadir más sensores (ej. presión de poros, temperatura) sin rediseñar toda la arquitectura.
- Compatibilidad con almacenamiento local de datos para futuras integraciones.

**Temporales:**
- Diseño, armado y pruebas en un plazo de 2 semanas antes de la entrega (25/08/2025).

---

# Arquitectura propuesta

**Diagrama de bloques de hardware y software:**

<img width="716" height="453" alt="image" src="https://github.com/user-attachments/assets/33a0e9aa-cad3-4bbd-9bcb-7a195a641a45" />

**Descripción:**
- **Sensores:** miden inclinación (MPU6050), humedad del suelo (sensor capacitivo), vibración (SW-420) y opcional lluvia (YL-83).
- **Microcontrolador:** procesa las señales y aplica la lógica de fusión.
- **Actuadores:** buzzer y luz LED para alerta sonora y visual; LCD/OLED para mostrar valores.
- **Alimentación:** batería recargable o adaptador de corriente.

---

# Desarrollo teórico modular

El sistema se divide en 4 módulos principales:

1. **Módulo de adquisición de datos:**  
   - Lee datos en tiempo real de cada sensor.  
   - Aplica filtrado básico para reducir ruido.

2. **Módulo de procesamiento y lógica de fusión:**  
   - Evalúa si cada variable excede su umbral predefinido.  
   - Si **al menos 2 de 3 señales** cumplen condición → se activa alerta.

3. **Módulo de notificación local:**  
   - Activa buzzer y LED de alerta.  
   - Muestra en pantalla mensaje de riesgo y valores de sensores.

4. **Módulo de alimentación y gestión de energía:**  
   - Distribuye voltaje seguro a todos los componentes.  
   - Garantiza operación continua.

---

# Criterios de diseño

- **Robustez:** minimizar falsas alarmas mediante lógica de fusión.
- **Visibilidad:** alertas visuales y sonoras claramente perceptibles.
- **Bajo consumo:** optimizar lectura de sensores y uso de actuadores.
- **Facilidad de montaje:** uso de componentes modulares y cableado claro.
- **Seguridad eléctrica:** voltajes bajos y aislamiento adecuado.

---

# Diagramas UML

## Diagrama de Caso de Uso

<img width="521" height="338" alt="image_2025-08-11_152735311" src="https://github.com/user-attachments/assets/b866e8d0-8dd9-4793-a1d1-b2ebbb1068b1" />

## Diagrama de Actividades

<img width="391" height="587" alt="Diagrama de Actividades Challenge IoT" src="https://github.com/user-attachments/assets/d24c5717-ef45-4067-86cf-5ed3a34e5138" />

## Diagrama de Secuencia

<img width="889" height="443" alt="image" src="https://github.com/user-attachments/assets/b200ea68-0988-4ac1-9c9c-092f1d5adb66" />

## Diagrama de Componentes

<img width="966" height="355" alt="image" src="https://github.com/user-attachments/assets/05fb33ce-1d8f-444c-ba39-f05dc64efe0f" />

---

# Estándares de diseño

El diseño del prototipo se desarrolló siguiendo estándares reconocidos en ingeniería de hardware y software, con el fin de garantizar **seguridad, mantenibilidad, eficiencia y confiabilidad** en su implementación.

---

## Estándares de diseño – Hardware

- **Normas de cableado:**  
  Uso de colores estándar para las conexiones:  
  - Rojo = VCC  
  - Negro = GND  
  - Amarillo/Verde = señal  
  > Referencia: [Normas y estándares de cableado estructurado](https://dspace.uazuay.edu.ec/bitstream/datos/2166/1/05286.pdf)

---

- **Protección eléctrica:**  
  Implementación de reguladores de voltaje (ej. AMS1117 5V/3.3V) y fusibles para proteger los componentes.  
  > Referencia: [IEEE Std 1100 – Recommended Practice for Powering and Grounding Electronic Equipment](http://www2.elo.utfsm.cl/~ipd411/archivos/apuntes/Std%201100-2005_01638205.pdf)

---

- **Montaje físico y selección de materiales:**  
  Para asegurar que el prototipo sea robusto, funcional y adecuado para entornos reales, se adoptaron buenas prácticas de diseño físico basadas en literatura académica especializada en construcción de prototipos didácticos embebidos.

  - **Compactibilidad y confiabilidad:** materiales ligeros y resistentes (ej. acrílico o aluminio) que permitan una estructura estable y duradera.  
  - **Selección adecuada de materiales:** criterios técnicos, estéticos y de uso prolongado, evitando equipos frágiles o desechables.  
  - **Distribución eficiente del espacio:** disposición ordenada de módulos (sensores, actuadores, MCU) para facilitar montaje y mantenimiento.  
  - **Documentación y manual de operación:** guías claras para montaje, operación y mantenimiento.  

  Estas buenas prácticas están respaldadas por Bohórquez et al. (2012), quienes destacan la importancia del montaje físico en prototipos autónomos utilizados en laboratorios de física.

  > Referencia:  
  > Bohórquez, L., Martínez, S., & Gallego, H. A. (2012). *Diseño y construcción de un prototipo autónomo para la práctica experimental de laboratorios de física*. Scientia et Technica, 17(52), 155–164. Universidad Tecnológica de Pereira. [Disponible en Redalyc](https://www.redalyc.org/pdf/849/84925149022.pdf)

## Esquema de Montaje físico

<img width="800" height="500" alt="image" style="align:center" src="https://github.com/user-attachments/assets/d9bf1870-929d-4ed3-9ed6-b2ad4bd7d99f" />

---

- **Buenas prácticas de PCB/Protoboard:**  
  - Minimizar cruces de cables.  
  - Mantener distancias cortas entre sensores y MCU.  
  - Separar líneas de señal de las de potencia.  
  > Referencia: [IPC-2221 – Generic Standard on Printed Board Design](https://www-eng.lbl.gov/~shuman/NEXT/CURRENT_DESIGN/TP/MATERIALS/IPC-2221A(L).pdf)

---

## Estándares de diseño – Software

El software fue diseñado siguiendo normas reconocidas en la industria de sistemas embebidos, garantizando seguridad, portabilidad y legibilidad.  
La referencia principal fue **MISRA-C (MISC)**, adaptada al entorno de desarrollo en C++ sobre Arduino para ESP32.

---

### MISRA-C / MISC (para código embebido en C/C++)

- **Uso de tipos explícitos:**  
  Se emplean `uint8_t`, `int16_t`, `float` en lugar de tipos genéricos como `int` o `long`.  
  Esto evita errores de portabilidad y asegura el mismo comportamiento en diferentes microcontroladores.

- **Inicialización obligatoria de variables:**  
  Todas las variables se inicializan antes de ser usadas (`ultimoX=0`, `acumulador=0`).  
  Esto previene errores indeterminados por basura de memoria.

- **Evitar dependencias ocultas:**  
  Cada función recibe y devuelve información de forma explícita.  
  Ejemplo: `calibrarSensores()` encapsula todo el proceso de calibración sin depender de variables externas no declaradas.

- **Modularidad y responsabilidad única:**  
  Cada bloque de lógica se separa en funciones independientes:  
  - `calibrarSensores()`  
  - `leerMPU()`  
  - `actualizarLCD()`  
  - `verificarUmbrales()`  
  Esto facilita pruebas unitarias y depuración.

- **Control de flujo claro:**  
  No se emplean `goto`, bucles infinitos no controlados, ni anidaciones excesivas.  
  El flujo principal en `loop()` es sencillo y cíclico.

---

### Buenas prácticas Arduino / ESP32

- **No uso de `delay()`:**  
  Se utiliza `millis()` para temporización no bloqueante, permitiendo que el sistema siga leyendo sensores y actualizando el LCD sin interrupciones.

- **Lecturas promediadas (filtro de ruido):**  
  Se mantiene un buffer circular de 10 lecturas para cada sensor, promediando los valores antes de procesarlos.  
  Esto elimina picos espurios y lecturas falsas.

- **Filtro complementario:**  
  - Acelerómetro: estabilidad en bajas frecuencias.  
  - Giroscopio: respuesta en altas frecuencias.  
  - Fórmula usada:  
    ```
    angulo = ALPHA * (angulo + gyro * dt) + (1 - ALPHA) * acc
    ```
  - Mejora la precisión de inclinación frente a ruido y drift.

- **Consistencia de estilo:**  
  - Constantes en mayúsculas: `UMBRAL_INCLINACION_EMERGENCIA`.  
  - Pines con prefijo `PIN_`: `PIN_LED_VERDE`, `PIN_BUZZER`.  
  - Variables en camelCase: `hayMovimiento`, `ultimoX`.  
  - Funciones con verbos en infinitivo: `leerMPU()`, `calibrarSensores()`.

---

# Implementación del Código Fuente

El firmware fue implementado en C++ sobre el framework Arduino, con un enfoque modular, seguro y concurrente usando FreeRTOS.
Se integran los siguientes componentes:

* Sensores: MPU6050 (acelerómetro + giroscopio), sensor de humedad, sensor de lluvia.
* Actuadores: LEDs (verde/rojo), buzzer piezoeléctrico, pantalla LCD 16x2.
* Plataforma: ESP32, con soporte I2C (MPU6050 y LCD) y ADC (humedad/lluvia).

Arquitectura multitarea: 3 tareas FreeRTOS (sensores, procesamiento, servidor web) para garantizar lecturas precisas y actualización de la UI sin bloqueos.

<p><strong>Arquitectura multitarea:</strong> 3 tareas FreeRTOS (sensores, procesamiento, servidor web) para garantizar lecturas precisas y actualización de la UI sin bloqueos.</p>
</li></li>
</ul></ul>
<hr><hr>
<h2>Estructura del Código</h2>
<pre><code class="language-cpp">/* Proyecto: Monitor IoT de Taludes
   Microcontrolador: ESP32
   Funcionalidad:
     - Sensado: inclinación, vibración, humedad, lluvia
     - Lógica de fusión ponderada
     - Alarmas locales: LEDs + buzzer + LCD
     - Dashboard web con histórico y export CSV
     - Arquitectura con FreeRTOS: 3 tareas
*/
</code></pre>
<ul>
<li>
<p><code inline="">sensorTask</code>: lectura periódica de sensores (MPU6050, humedad, lluvia) → <strong>alta prioridad</strong>.</p>
</li>
<li>
<p><code inline="">processingTask</code>: cálculo de fusión de métricas y activación de alertas → <strong>prioridad media</strong>.</p>
</li>
<li>
<p><code inline="">webTask</code>: servidor HTTP y dashboard web → <strong>prioridad baja</strong>, ejecutándose en core separado.</p>
</li>
</ul>
<hr>
<h2>FreeRTOS y Diseño Concurrente</h2>
<h3>Creación de tareas:</h3>
<pre><code class="language-cpp">// xTaskCreatePinnedToCore(función, "Nombre", stackBytes, parámetros, prioridad, handle, core)
xTaskCreatePinnedToCore(sensorTask, "SensorTask", 4096, NULL, 3, NULL, 1);       // Core 1, prioridad alta
xTaskCreatePinnedToCore(processingTask, "ProcessingTask", 8192, NULL, 2, NULL, 1); // Core 1, prioridad media
xTaskCreatePinnedToCore(webTask, "WebTask", 12288, NULL, 1, NULL, 0);            // Core 0, prioridad baja
</code></pre>
<p><strong>Justificación de los bytes de stack:</strong></p>
<ul>
<li>
<p><code inline="">4096B</code> para sensores: lectura periódica de I2C y ADC, buffers pequeños.</p>
</li>
<li>
<p><code inline="">8192B</code> para procesamiento: cálculos de fusión y alertas, buffers de histórico, lógica condicional.</p>
</li>
<li>
<p><code inline="">12288B</code> para web: JSON grande, manejo de Chart.js y rutas HTTP → requiere stack amplio.</p>
</li>
</ul>
<blockquote>
<p>Los valores fueron <strong>estimados</strong> considerando consumo de memoria de bibliotecas y margen de seguridad ante overflows.</p>
</blockquote>
<h3>Mutex para protección de variables compartidas:</h3>
<pre><code class="language-cpp">portMUX_TYPE mux = portMUX_INITIALIZER_UNLOCKED;
</code></pre>
<ul>
<li>
<p>Protege <code inline="">humedadPct</code>, <code inline="">lluviaPct</code>, <code inline="">fusedScore</code>, <code inline="">ultimoX/Y</code> y <code inline="">history</code> durante lecturas concurrentes.</p>
</li>
</ul>
<hr>
<h2>Lógica de Fusión</h2>
<ul>
<li>
<p>Cada métrica se normaliza frente a su umbral de emergencia.</p>
</li>
<li>
<p>Se pondera según importancia:</p>
</li>
</ul>

Sensor | Peso
-- | --
Movimiento | 0.40
Inclinación | 0.25
Humedad | 0.20
Lluvia | 0.15


<ul>
<li>
<p>Score final (<code inline="">fusedScore</code>) se compara con:</p>
</li>
</ul>
<pre><code class="language-cpp">FUSION_UMBRAL_PREVENTIVO = 0.35
FUSION_UMBRAL_EMERGENCIA = 0.75
</code></pre>
<ul>
<li>
<p><strong>Override</strong>: si ≥2 sensores exceden el umbral de emergencia, se activa alerta inmediata.</p>
</li>
</ul>
<hr>
<h2>Tareas FreeRTOS</h2>
<h3><code inline="">sensorTask</code></h3>
<ul>
<li>
<p>Frecuencia: 10 Hz (lectura MPU) y 1 Hz (humedad/lluvia).</p>
</li>
<li>
<p>Guarda lecturas en buffers circulares para suavizado.</p>
</li>
<li>
<p>Protege acceso a variables compartidas con <code inline="">portENTER_CRITICAL(&amp;mux)</code> / <code inline="">portEXIT_CRITICAL(&amp;mux)</code>.</p>
</li>
</ul>
<h3><code inline="">processingTask</code></h3>
<ul>
<li>
<p>Frecuencia: 1 Hz.</p>
</li>
<li>
<p>Calcula métricas normalizadas y puntaje fusionado.</p>
</li>
<li>
<p>Activa/desactiva LEDs y buzzer según nivel de alerta.</p>
</li>
<li>
<p>Actualiza LCD y almacena histórico en buffer circular protegido por mutex.</p>
</li>
</ul>
<h3><code inline="">webTask</code></h3>
<ul>
<li>
<p>Core 0, prioridad baja para no afectar lectura/calculo.</p>
</li>
<li>
<p>Maneja servidor HTTP con autenticación y rutas:</p>
<ul>
<li>
<p><code inline="">/status</code>: JSON de sensores y alertas.</p>
</li>
<li>
<p><code inline="">/silence</code>: silenciar buzzer.</p>
</li>
<li>
<p><code inline="">/download</code>: export CSV histórico.</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>Dashboard Web</h2>
<ul>
<li>
<p>Página HTML/JS/CSS incluida como literal en C++.</p>
</li>
<li>
<p><strong>Cards</strong> dinámicas muestran valores de humedad, lluvia, ángulo θ, vibración y puntaje de fusión.</p>
</li>
<li>
<p>Gráficos generados con <strong>Chart.js</strong>, con zoom/pan.</p>
</li>
<li>
<p>Auto refresco cada segundo usando <code inline="">/status</code>.</p>
</li>
<li>
<p>Botones: silenciar alarma, reset view, export CSV.</p>
</li>
</ul>
<hr>
<h2>Calibración de Sensores</h2>
<ul>
<li>
<p><code inline="">calibrarSensores()</code>: obtiene 500 muestras de acelerómetro y giroscopio para calcular offsets.</p>
</li>
<li>
<p>Evita bias inicial del MPU6050.</p>
</li>
<li>
<p>Delay de 2 ms entre muestras para no saturar el bus I2C (~500 Hz).</p>
</li>
</ul>
<hr>
<h2>Resumen FreeRTOS y Concurrencia</h2>
<ul>
<li>
<p>FreeRTOS permite <strong>ejecución concurrente</strong> en ESP32 dual-core.</p>
</li>
<li>
<p>Tareas críticas (sensor + procesamiento) protegidas con mutex.</p>
</li>
<li>
<p>WebTask de baja prioridad evita bloqueos.</p>
</li>
<li>
<p>Buffers circulares y temporizadores garantizan <strong>lectura estable y continua</strong>.</p>
</li>

```
/* ============================================================== 
   Proyecto: Monitor IoT de Taludes (Challenge IoT 2025-2)
   Autor(es): Nicolas Muñoz, Martin Pereira, Nicolás Cáceres
   Microcontrolador: ESP32
   Funcionalidad:
     - Sensado: inclinación, vibración (MPU6050), humedad, lluvia
     - Lógica de fusión con pesos y umbrales
     - Alarmas locales: LEDs + buzzer + LCD
     - Dashboard web local con autenticación, histórico y export CSV
     - Arquitectura con FreeRTOS: 3 tareas (sensor, procesamiento, web)
   ============================================================== */

#include <Arduino.h>
#include <Wire.h>
#include <MPU6050.h>
#include <LiquidCrystal.h>
#include <WiFi.h>
#include <WebServer.h>
#include <ArduinoJson.h>

// -------------------- CONFIG WIFI --------------------
// SSID y contraseña de la red WiFi a la que se conectará el ESP32
const char* WIFI_SSID = "SSID";
const char* WIFI_PASS = "PASSWORD";

// -------------------- Credenciales dashboard --------------------
// Usuario y contraseña para autenticación del servidor web
const char* HTTP_USER = "admin";
const char* HTTP_PASS = "1234";

// -------------------- Pines de hardware --------------------
// Definición de pines para LCD, LEDs, buzzer y sensores analógicos
const uint8_t PIN_RS = 14U;
const uint8_t PIN_EN = 27U;
const uint8_t PIN_D4 = 26U;
const uint8_t PIN_D5 = 25U;
const uint8_t PIN_D6 = 33U;
const uint8_t PIN_D7 = 32U;
const uint8_t PIN_LED_ROJO = 15U;
const uint8_t PIN_LED_VERDE = 2U;
const uint8_t PIN_BUZZER = 4U;
const uint8_t PIN_HUMEDAD = 34U;
const uint8_t PIN_LLUVIA = 35U;

// -------------------- MPU6050 --------------------
// Objeto MPU6050 y variables de lectura cruda
MPU6050 mpu;
int16_t ax_raw=0, ay_raw=0, az_raw=0;
int16_t gx_raw=0, gy_raw=0, gz_raw=0;

// -------------------- LCD --------------------
LiquidCrystal lcd(PIN_RS,PIN_EN,PIN_D4,PIN_D5,PIN_D6,PIN_D7);
const int LCD_WIDTH = 16;

// -------------------- Buffers --------------------
// Buffers circulares para suavizar las lecturas de ángulo
const uint8_t LECTURAS_POR_SEG = 10U; 
float bufferX[LECTURAS_POR_SEG] = {0.0f};
float bufferY[LECTURAS_POR_SEG] = {0.0f};
uint8_t indice = 0U;

// -------------------- Timers --------------------
unsigned long lastHumedadRefresh=0UL;
unsigned long lastLluviaRefresh=0UL;
const unsigned long INTERVALO_HUMEDAD=1000UL; // 1 segundo entre lecturas de humedad
const unsigned long INTERVALO_LLUVIA=1000UL;  // 1 segundo entre lecturas de lluvia

// -------------------- Variables de orientación --------------------
float gx_offset=0.0f, gy_offset=0.0f, gz_offset=0.0f;
float ax_offset=0.0f, ay_offset=0.0f, az_offset=0.0f;
float angleX=0.0f, angleY=0.0f, angleZ=0.0f;
float a_total=0.0f, angleTheta=0.0f;
const float ALPHA = 0.98f; // Filtro complementario
unsigned long lastTime=0UL; // tiempo de la última lectura MPU

// -------------------- Umbrales --------------------
const float UMBRAL_MOVIMIENTO_PREVENTIVO=0.03f;
const float UMBRAL_MOVIMIENTO_EMERGENCIA=0.06f;
const int16_t UMBRAL_INCLINACION_PREVENTIVO=3;
const int16_t UMBRAL_INCLINACION_EMERGENCIA=6;
const uint8_t UMBRAL_HUMEDAD_PREVENTIVO=35U;
const uint8_t UMBRAL_HUMEDAD_EMERGENCIA=40U;
const uint8_t UMBRAL_LLUVIA_PREVENTIVO=20U;
const uint8_t UMBRAL_LLUVIA_EMERGENCIA=30U;

// -------------------- Lógica de fusión --------------------
const float WEIGHT_MOV=0.40f;
const float WEIGHT_INCL=0.25f;
const float WEIGHT_HUM=0.20f;
const float WEIGHT_LLU=0.15f;
const float FUSION_UMBRAL_PREVENTIVO=0.35f;
const float FUSION_UMBRAL_EMERGENCIA=0.75f;
const bool OVERRIDE_SINGLE_SENSOR_EMERGENCY=true;

// -------------------- Estado global --------------------
int humedadPct=0, lluviaPct=0;
int16_t ultimoX=0, ultimoY=0;
float fusedScore=0.0f;
bool alertaPreventiva=false, alertaEmergencia=false;

// -------------------- Alarmas --------------------
unsigned long lastPitidoPreventivo=0UL, lastParpadeo=0UL;
const unsigned long INTERVALO_PITIDO=2000UL;
const unsigned long DURACION_PITIDO=200UL;
bool ledState=false;
volatile bool alarmaSilenciada=false; // puede cambiar desde interrupciones o web
unsigned long tiempoSilencio=0UL;

// -------------------- Histórico --------------------
const int HISTORY_SIZE=120;
struct Sample {
    unsigned long ts; int hum,rain;
    float a_total,mov_metric; int x,y; float theta,fused;
    bool emerg,prevent;
};
Sample history[HISTORY_SIZE];
int hist_idx=0;

// -------------------- Mutex --------------------
// Mutex (portMUX) de FreeRTOS para proteger variables compartidas
// Usamos portMUX_TYPE porque ESP32 es dual-core y las tareas podrían ejecutarse simultáneamente
portMUX_TYPE mux = portMUX_INITIALIZER_UNLOCKED;

// -------------------- Web server --------------------
WebServer server(80);

// -------------------- Prototipos --------------------
void sensorTask(void* pvParameters);       // Tarea que lee sensores periódicamente
void processingTask(void* pvParameters);   // Tarea que calcula fusión y alertas
void webTask(void* pvParameters);          // Tarea que sirve el dashboard web
void calibrarSensores(void);               // Calibración inicial MPU6050
void leerMPU(void);                        // Lectura y filtrado de MPU6050
void actualizarLCD(bool alertaPreventiva_local,bool alertaEmergencia_local,float fusedScore_local);
void addHistorySample(const Sample &s);    // Guardar histórico con mutex
void setupWebServer();                      // Inicializar rutas web
void handleRoot();                          // Handler raíz web
void handleStatus();                        // Handler de estado
void handleSilence();                       // Handler para silenciar alarma
void handleDownload();                       // Handler para descarga CSV
String htmlPage();                          // Página web principal
bool checkAuth();                            // Autenticación básica

// -------------------- SETUP --------------------
void setup(){
    Serial.begin(115200);
    Wire.begin();
    mpu.initialize();
    if(!mpu.testConnection()){ Serial.println("MPU6050 no detectado"); while(true); }

    lcd.begin(LCD_WIDTH,2); lcd.print("Calibrando...");
    calibrarSensores();

    // Inicialización de pines de salida
    pinMode(PIN_LED_ROJO,OUTPUT); pinMode(PIN_LED_VERDE,OUTPUT); pinMode(PIN_BUZZER,OUTPUT);
    digitalWrite(PIN_LED_ROJO,LOW); digitalWrite(PIN_LED_VERDE,HIGH); digitalWrite(PIN_BUZZER,LOW);

    // Conexión WiFi
    WiFi.mode(WIFI_STA); WiFi.begin(WIFI_SSID,WIFI_PASS);
    unsigned long start=millis();
    const char spinnerChars[4]={'|','/','-','\\'};
    int spin=0;
    lcd.clear(); lcd.setCursor(0,0); lcd.print("Conectando:");
    String dispSSID=WIFI_SSID; if(dispSSID.length()>LCD_WIDTH-1) dispSSID=dispSSID.substring(0,LCD_WIDTH-1);
    lcd.setCursor(0,1); lcd.print(dispSSID);
    while(WiFi.status()!=WL_CONNECTED && millis()-start<15000){
        delay(300); Serial.print("."); lcd.setCursor(LCD_WIDTH-1,1); lcd.print(spinnerChars[spin%4]); spin++;
    }
    lcd.setCursor(LCD_WIDTH-1,1); lcd.print(' ');
    if(WiFi.status()==WL_CONNECTED){
        IPAddress ip=WiFi.localIP();
        lcd.clear(); lcd.setCursor(0,0); lcd.print("Conectado:");
        lcd.setCursor(0,1); lcd.print(ip.toString());
        delay(3000);
    }else{
        lcd.clear(); lcd.setCursor(0,0); lcd.print("WiFi no conect."); lcd.setCursor(0,1); lcd.print("Revisar red."); delay(2000);
    }

    // -------------------- Crear tareas FreeRTOS --------------------
    // xTaskCreatePinnedToCore(funcion, "Nombre", stackBytes, parametros, prioridad, handle, core)
    // - stackBytes: memoria en bytes asignada a la tarea (evita overflow)
    // - parametros: puntero a cualquier dato que quieras pasar a la tarea
    // - prioridad: determina orden de ejecución relativa (mayor = más urgente)
    // - handle: puntero para controlar la tarea desde código (NULL si no se usa)
    // - core: core en ESP32 donde se ejecutará la tarea (0 o 1)
    
    // sensorTask: prioridad 3 (alta), Core 1, stack 4096B
    // Alta prioridad porque es crítico leer sensores periódicamente
    xTaskCreatePinnedToCore(sensorTask,"SensorTask",4096,NULL,3,NULL,1);

    // processingTask: prioridad 2 (media), Core 1, stack 8192B
    // Calcula fusión y alertas. Se ejecuta después de sensorTask pero antes de webTask
    xTaskCreatePinnedToCore(processingTask,"ProcessingTask",8192,NULL,2,NULL,1);

    // webTask: prioridad 1 (baja), Core 0, stack 12288B
    // Maneja HTTP y JSON sin afectar lectura/calculo. Stack grande porque JSON y servidor web consumen más memoria
    xTaskCreatePinnedToCore(webTask,"WebTask",12288,NULL,1,NULL,0);

    lastTime=millis(); // marcar inicio del tiempo de lectura
}

// -------------------- LOOP vacío --------------------
// Con FreeRTOS, loop() puede quedar vacío porque todo corre en tareas independientes
void loop(){}

// -------------------- calibrarSensores --------------------
// Esta función obtiene 500 muestras de acelerómetro y giroscopio para calcular offsets.
// Se resta el valor 16384 de az_raw porque en reposo, Z=1g ≈ 16384 LSB en MPU6050
// Delay de 2ms para no saturar el bus I2C y simular muestreo de ~500Hz
void calibrarSensores(void) {
    const int N = 500; // número de muestras para promediar
    long ax_sum=0, ay_sum=0, az_sum=0;
    long gx_sum=0, gy_sum=0, gz_sum=0;
    for(int i=0;i<N;i++){
        mpu.getMotion6(&ax_raw,&ay_raw,&az_raw,&gx_raw,&gy_raw,&gz_raw);
        ax_sum+=ax_raw; ay_sum+=ay_raw; az_sum+=az_raw-16384;
        gx_sum+=gx_raw; gy_sum+=gy_raw; gz_sum+=gz_raw;
        delay(2); // evita saturar bus I2C
    }
    // Calcula el offset promedio para eliminar bias de sensores
    ax_offset=ax_sum/(float)N; ay_offset=ay_sum/(float)N; az_offset=az_sum/(float)N;
    gx_offset=gx_sum/(float)N; gy_offset=gy_sum/(float)N; gz_offset=gz_sum/(float)N;
    Serial.println("Calibracion MPU completa.");
}

// -------------------- leerMPU --------------------
// Esta función lee el MPU6050, aplica offsets, normaliza y calcula ángulos
// Combina integración giroscopio + filtro complementario con acelerómetro
void leerMPU(void){
    mpu.getMotion6(&ax_raw,&ay_raw,&az_raw,&gx_raw,&gy_raw,&gz_raw);

    float ax=(ax_raw-ax_offset)/16384.0f; // normalización a g
    float ay=(ay_raw-ay_offset)/16384.0f;
    float az=(az_raw-az_offset)/16384.0f;

    float gx=(gx_raw-gx_offset)/131.0f;   // normalización a °/s
    float gy=(gy_raw-gy_offset)/131.0f;
    float gz=(gz_raw-gz_offset)/131.0f;

    unsigned long now=millis();
    float dt=(now-lastTime)/1000.0f; // tiempo delta en segundos
    if(dt<=0.0f || dt>1.0f) dt=(1000.0f/LECTURAS_POR_SEG)/1000.0f; // evita valores extraños
    lastTime=now;

    // Ángulos calculados por acelerómetro (filtro complementario)
    float accAngleX=atan2(ay,az)*180.0f/PI;
    float accAngleY=atan2(-ax,sqrt(ay*ay+az*az))*180.0f/PI;

    // Integración giroscopio
    angleX+=gx*dt; angleY+=gy*dt; angleZ+=gz*dt;

    // Filtro complementario
    angleX=ALPHA*angleX+(1-ALPHA)*accAngleX;
    angleY=ALPHA*angleY+(1-ALPHA)*accAngleY;

    // Guardar en buffer circular para suavizado
    bufferX[indice]=angleX;
    bufferY[indice]=angleY;
    indice=(indice+1)%LECTURAS_POR_SEG;

    // Magnitud total del acelerómetro
    a_total=sqrt(ax*ax+ay*ay+az*az);
}

// -------------------- addHistorySample --------------------
// Guarda una muestra en el buffer histórico usando mutex
// portENTER_CRITICAL / portEXIT_CRITICAL protegen contra acceso simultáneo
void addHistorySample(const Sample &s){
    portENTER_CRITICAL(&mux); // Bloqueo crítico
    history[hist_idx]=s;
    hist_idx=(hist_idx+1)%HISTORY_SIZE; // buffer circular
    portEXIT_CRITICAL(&mux); // desbloquea
}

// -------------------- sensorTask --------------------
// Tarea FreeRTOS de lectura de sensores
// Se ejecuta cada 100ms (LECTURAS_POR_SEG=10 => 10Hz)
void sensorTask(void* pvParameters){
    const TickType_t xFreq=pdMS_TO_TICKS(1000U/LECTURAS_POR_SEG); // periodo en ticks
    TickType_t xLastWakeTime=xTaskGetTickCount(); // marca de tiempo inicial
    for(;;){
        vTaskDelayUntil(&xLastWakeTime,xFreq); // espera periódica precisa (mejor que delay)
        leerMPU(); // lectura MPU6050

        // Lectura humedad con mutex
        unsigned long now=millis();
        if(now-lastHumedadRefresh>=INTERVALO_HUMEDAD){
            int lectura=analogRead(PIN_HUMEDAD);
            int hum=map(lectura,4095,0,0,100); // mapea 0-4095 a 0-100%
            portENTER_CRITICAL(&mux);
            humedadPct=constrain(hum,0,100); // protege contra overflow
            portEXIT_CRITICAL(&mux);
            lastHumedadRefresh=now;
        }

        // Lectura lluvia con mutex
        if(now-lastLluviaRefresh>=INTERVALO_LLUVIA){
            int lect=analogRead(PIN_LLUVIA);
            int rain=map(lect,4095,0,0,100);
            portENTER_CRITICAL(&mux);
            lluviaPct=constrain(rain,0,100);
            portEXIT_CRITICAL(&mux);
            lastLluviaRefresh=now;
        }
    }
}

// -------------------- processingTask --------------------
// Tarea FreeRTOS de procesamiento de datos y cálculo de alertas
// Se ejecuta cada 1s
void processingTask(void* pvParameters){
    const TickType_t xFreq=pdMS_TO_TICKS(1000UL);
    TickType_t xLastWake=xTaskGetTickCount();
    for(;;){
        vTaskDelayUntil(&xLastWake,xFreq); // sincronización periódica precisa

        // Promedio de buffer
        float sumX=0,sumY=0;
        for(int i=0;i<LECTURAS_POR_SEG;i++){ sumX+=bufferX[i]; sumY+=bufferY[i]; }
        int16_t avgX=(int16_t)(sumX/LECTURAS_POR_SEG);
        int16_t avgY=(int16_t)(sumY/LECTURAS_POR_SEG);

        portENTER_CRITICAL(&mux); // sección crítica
        ultimoX=avgX; ultimoY=avgY;

        // Cálculo de métricas normalizadas
        float mov_metric=fabs(a_total-1.0f); // vibración
        float norm_mov=constrain(mov_metric/UMBRAL_MOVIMIENTO_EMERGENCIA,0.0f,1.0f);
        angleTheta=sqrt((float)(ultimoX*ultimoX)+(float)(ultimoY*ultimoY)); // inclinación
        float norm_incl=constrain(angleTheta/(float)UMBRAL_INCLINACION_EMERGENCIA,0.0f,1.0f);
        float norm_hum=constrain((float)humedadPct/(float)UMBRAL_HUMEDAD_EMERGENCIA,0.0f,1.0f);
        float norm_llu=constrain((float)lluviaPct/(float)UMBRAL_LLUVIA_EMERGENCIA,0.0f,1.0f);

        // Score combinado ponderado
        float localFusedScore=WEIGHT_MOV*norm_mov+WEIGHT_INCL*norm_incl+WEIGHT_HUM*norm_hum+WEIGHT_LLU*norm_llu;

        bool localAlertPrevent=false;
        bool localAlertEmerg=false;

        // Override: alerta si ≥2 sensores exceden límite de emergencia
        if(OVERRIDE_SINGLE_SENSOR_EMERGENCY){
            int sensoresFueraDeRango=0;
            if(mov_metric>=UMBRAL_MOVIMIENTO_EMERGENCIA) sensoresFueraDeRango++;
            if(angleTheta>UMBRAL_INCLINACION_EMERGENCIA) sensoresFueraDeRango++;
            if(humedadPct>UMBRAL_HUMEDAD_EMERGENCIA) sensoresFueraDeRango++;
            if(lluviaPct>UMBRAL_LLUVIA_EMERGENCIA) sensoresFueraDeRango++;
            if(sensoresFueraDeRango>=2) localAlertEmerg=true;
        }

        // Evaluación final del fusedScore
        if(!localAlertEmerg){
            if(localFusedScore>=FUSION_UMBRAL_EMERGENCIA) localAlertEmerg=true;
            else if(localFusedScore>=FUSION_UMBRAL_PREVENTIVO) localAlertPrevent=true;
        }

        // Guardar estado global
        fusedScore=localFusedScore;
        alertaPreventiva=localAlertPrevent;
        alertaEmergencia=localAlertEmerg;
        portEXIT_CRITICAL(&mux);

        // Control de alarmas físicas
        if(localAlertEmerg && !alarmaSilenciada){
            digitalWrite(PIN_LED_ROJO,HIGH); digitalWrite(PIN_LED_VERDE,LOW); digitalWrite(PIN_BUZZER,HIGH);
        } else if(localAlertPrevent && !alarmaSilenciada){
            if(millis()-lastParpadeo>=500UL){ ledState=!ledState; lastParpadeo=millis();}
            digitalWrite(PIN_LED_ROJO,ledState?HIGH:LOW); digitalWrite(PIN_LED_VERDE,LOW);
            if(millis()-lastPitidoPreventivo>=INTERVALO_PITIDO){ 
                digitalWrite(PIN_BUZZER,HIGH); vTaskDelay(pdMS_TO_TICKS(DURACION_PITIDO)); digitalWrite(PIN_BUZZER,LOW);
                lastPitidoPreventivo=millis();
            }
        } else { digitalWrite(PIN_LED_ROJO,LOW); digitalWrite(PIN_LED_VERDE,HIGH); digitalWrite(PIN_BUZZER,LOW);}

        // Actualización LCD
        actualizarLCD(localAlertPrevent,localAlertEmerg,localFusedScore);

        // Guardar histórico
        Sample s; s.ts=millis(); s.hum=humedadPct; s.rain=lluviaPct; s.a_total=a_total;
        s.mov_metric=mov_metric; s.x=ultimoX; s.y=ultimoY; s.theta=angleTheta;
        s.fused=localFusedScore; s.emerg=localAlertEmerg; s.prevent=localAlertPrevent;
        addHistorySample(s);
    }
}

// -------------------- webTask --------------------
// Tarea FreeRTOS que maneja el servidor web
// Prioridad baja, se ejecuta en Core 0 para no interferir con sensores
void webTask(void* pvParameters){
    setupWebServer();
    for(;;){
        server.handleClient(); // maneja solicitudes HTTP
        vTaskDelay(pdMS_TO_TICKS(10)); // cede CPU para otras tareas
    }
}

// -------------------- Handler de credenciales --------------------
bool checkAuth(){ 
    if(!server.authenticate(HTTP_USER,HTTP_PASS)){ 
        server.requestAuthentication(); 
        return false; 
    } 
    return true; 
}

// -------------------- Validacion de ingreso exitoso -------------------
void handleRoot(){ 
    if(!checkAuth()) return; 
    server.send(200,"text/html",htmlPage()); 
}

// -------------------- handleStatus --------------------
// Envía JSON con estado actual de sensores, alertas y histórico
void handleStatus(){
    if(!checkAuth()) return;
    StaticJsonDocument<16384> doc; // tamaño grande para historial
    portENTER_CRITICAL(&mux);
    doc["hum"]=humedadPct; doc["rain"]=lluviaPct; doc["a_total"]=a_total; doc["mov_metric"]=fabs(a_total-1.0f);
    doc["ultimoX"]=ultimoX; doc["ultimoY"]=ultimoY; doc["theta"]=angleTheta; doc["fused"]=fusedScore;
    doc["prevent"]=alertaPreventiva; doc["emerg"]=alertaEmergencia; doc["silenced"]=alarmaSilenciada;

    JsonArray arr=doc.createNestedArray("history");
    for(int i=0;i<HISTORY_SIZE;i++){
        if(history[i].ts==0) continue;
        JsonObject o=arr.createNestedObject();
        o["ts"]=history[i].ts; o["hum"]=history[i].hum; o["rain"]=history[i].rain;
        o["a"]=history[i].a_total; o["mov"]=history[i].mov_metric;
        o["x"]=history[i].x; o["y"]=history[i].y; o["theta"]=history[i].theta;
        o["fused"]=history[i].fused; o["emerg"]=history[i].emerg; o["prevent"]=history[i].prevent;
    }
    portEXIT_CRITICAL(&mux);

    String out; serializeJson(doc,out);
    server.sendHeader("Cache-Control","no-store,no-cache,must-revalidate,max-age=0");
    server.sendHeader("Access-Control-Allow-Origin","*");
    server.send(200,"application/json",out);
}

// -------------------- Manejo de las rutas del servidor --------------------
void setupWebServer() {
  server.on("/", HTTP_GET, handleRoot);
  server.on("/status", HTTP_GET, handleStatus);
  server.on("/silence", HTTP_GET, handleSilence);
  server.on("/download", HTTP_GET, handleDownload);
  server.begin();
  Serial.println("HTTP server started");
}

// ------------------- Manejar el estado funcional de la alarma -----------------------------
void handleSilence(){
    alarmaSilenciada = !alarmaSilenciada;
    digitalWrite(PIN_BUZZER, LOW);
    String msg = alarmaSilenciada ? "silenciada" : "activada";
    server.sendHeader("Cache-Control", "no-store");
    server.send(200, "application/json", "{\"msg\":\"" + msg + "\"}");
}

// -------------------- Manejar la descarga de archivo CSV ------------------------------
void handleDownload(){
    if(!checkAuth()) return;
    String csv="ts,hum,rain,x,y,theta,fused,mov\n";
    portENTER_CRITICAL(&mux);
    for(int k=0;k<HISTORY_SIZE;k++){
        if(history[k].ts==0) continue;
        csv+=String(history[k].ts)+","+String(history[k].hum)+","+String(history[k].rain)+","+ 
             String(history[k].x)+","+String(history[k].y)+","+String(history[k].theta,3)+","+ 
             String(history[k].fused,3)+","+String(history[k].mov_metric,3)+"\n";
    }
    portEXIT_CRITICAL(&mux);
    server.sendHeader("Content-Type","text/csv");
    server.sendHeader("Content-Disposition","attachment; filename=history.csv");
    server.sendHeader("Cache-Control","no-store");
    server.send(200,"text/csv",csv);
}

// -------------------- actualizarLCD --------------------
// Actualiza LCD cada 800ms aprox
// Muestra alerta, preventivo o datos normales (humedad, lluvia, theta, vibración)
void actualizarLCD(bool alertaPreventiva_local, bool alertaEmergencia_local, float fusedScore_local) {
    static unsigned long lastUpdate = 0;
    unsigned long now = millis();
    if (now - lastUpdate < 800) return; // evita refresco excesivo
    lastUpdate = now;

    lcd.clear();

    if (alertaEmergencia_local) {
        lcd.setCursor(0,0); lcd.print("EMERGENCIA");
        lcd.setCursor(0,1); lcd.print("Evacuar zona");
        return;
    }

    if (alertaPreventiva_local) {
        lcd.setCursor(0,0); lcd.print("Preventiva");
        lcd.setCursor(0,1); lcd.print("Punt:"); lcd.print(String(fusedScore_local,2));
        return;
    }

    // Línea 1: Humedad y Lluvia
    lcd.setCursor(0,0);
    lcd.print("Hum:"); lcd.print(humedadPct); lcd.print("%");
    lcd.print(" Llu:"); lcd.print(lluviaPct); lcd.print("%");

    // Línea 2: Theta y Vibración
    lcd.setCursor(0,1);
    lcd.print("Ang:"); lcd.print((int)angleTheta); lcd.write(0xDF);
    lcd.print(" Vib:"); lcd.print(fabs(a_total - 1.0),1); lcd.print("g");
}


// -------------------- htmlPage --------------------
// Función que retorna el contenido HTML completo de la página web servida
// por el ESP32. La página funciona como un tablero (dashboard) para monitorear
// los taludes, mostrando sensores de humedad, lluvia, inclinación, vibración y
// un puntaje de fusión que combina todos estos valores.
//
// La página incluye:
//  - Estilos CSS para diseño responsivo y tarjetas de estado.
//  - Botones de control: silenciar alarma, ajustar vista de gráficos y exportar CSV.
//  - Paneles con gráficos generados con Chart.js para cada sensor.
//  - Scripts JavaScript para actualizar los datos, interactuar con los gráficos,
//    manejar la visualización del estado de alarma, exportar CSV y silenciar alarma.
//
// Esta página utiliza R"rawliteral(...)" para incluir todo el HTML/JS/CSS como
// un literal de cadena multilínea dentro del código C++.

// =================== HEAD ===================
// Configuración de la cabecera:
//  - Charset UTF-8 y viewport para soporte móvil.
//  - Título de la página.
//  - Inclusión de Chart.js y el plugin de zoom.
//  - CSS interno para estilo de la página y tarjetas de estado (normal, preventiva, emergencia).
//  - Estilos responsivos para dispositivos móviles y gradientes de colores para estados.
  
// =================== BODY ===================
// Estructura principal del dashboard:
//  - Encabezado <h1> con título "Monitor Taludes".
//  - Contenedor "top" que incluye:
//      - Cards mostrando valor y hora de cada sensor y puntaje de fusión.
//      - Card dinámica para el estado del sistema (normal, preventiva, emergencia).
//      - Controles: botones para silenciar alarma, resetear vista de gráficos, exportar CSV, y mostrar IP.
//  - Grid de paneles con <canvas> para los gráficos de cada sensor (Chart.js).

// =================== SCRIPT ===================
// ---------- Configuración general ----------
// Variables de ventana temporal para gráficos (últimos 60s) y número de ticks.
// Formato de hora de Bogotá para mostrar en la UI.
// Función setIP() para mostrar la IP del ESP32 en la página.
// Variable userInteracted indica si el usuario hizo zoom/pan en los gráficos.
// window.lastHistory mantiene el histórico de lecturas.

// ---------- Configuración común de charts ----------
// Función cfgLine(label,color) que devuelve la configuración base para un gráfico de línea:
//  - Tipo lineal, color, tensión de línea, radio de puntos, sin área rellenada.
//  - Opciones de Chart.js: responsive, sin animación, leyenda oculta, título, tooltips, zoom/pan habilitado.
//  - Escalas: eje X lineal con ticks formateados en hora, eje Y con beginAtZero=false.

// ---------- Crear charts ----------
// Se crean gráficos individuales para Humedad, Lluvia, θ, Fusión y Vibración,
// y se guardan en un array charts para manejo conjunto.

// ---------- Auto window ----------
// Ajusta automáticamente el rango de tiempo en los ejes X según WINDOW_MS,
// mostrando siempre la ventana más reciente de datos si el usuario no interactuó.

// ---------- Reset view ----------
// Resetea zoom/pan de los gráficos y reaplica la ventana automática de tiempo.

// ---------- Fetch status ----------
// Función asíncrona para solicitar el estado actual al ESP32 vía /status:
//  - Actualiza los valores y las horas en las cards.
//  - Cambia la clase y el color de la card de estado según preventiva/emergencia/normal.
//  - Procesa el histórico de lecturas para actualizar los gráficos.
//  - Aplica auto window si el usuario no ha interactuado.
//  - Maneja errores de fetch con console.error.

// ---------- Exportar CSV ----------
// Convierte el histórico completo de window.lastHistory a un archivo CSV
// y descarga automáticamente al PC con nombre "history_full.csv".

// ---------- Silenciar alarma ----------
// Función para silenciar o activar la alarma:
//  - Realiza fetch a /silence.
//  - Cambia el texto y deshabilita temporalmente el botón por 10s como indicador visual.
//  - Controla el contador visual de la UI sin afectar la lógica en el ESP32.

// ---------- Inicio ----------
// - Se ejecuta fetchStatus cada 1s para mantener la UI actualizada.
// - Se hace una llamada inicial a fetchStatus() para poblar datos al cargar.
// - Se llama setIP() para mostrar la IP del ESP32.


String htmlPage() {
  return R"rawliteral(
<!doctype html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Tablero Taludes</title>
<script src="https://cdn.jsdelivr.net/npm/chart.js@3.9.1"></script>
<script src="https://cdn.jsdelivr.net/npm/chartjs-plugin-zoom@1.2.1"></script>
<style>
:root{--bg:#f6f8fb;--card:#fff;--accent:#0b6cff;--danger:#d9534f;--ok:#2ecc71;}
body{font-family:Arial,Helvetica,sans-serif;margin:12px;background:var(--bg);color:#222;}
h1{margin:6px 0;color:var(--accent);font-size:20px;}
.top {display:flex;gap:12px;align-items:center;flex-wrap:wrap;}
.cards {display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:10px;width:100%;margin-top:8px;}
.card {background:var(--card);padding:10px;border-radius:12px;box-shadow:0 1px 4px rgba(0,0,0,0.08);transition:background 0.6s ease,color 0.6s ease;}
.label{font-size:0.85rem;color:#666;}
.value{font-size:1.3rem;font-weight:700;margin-top:6px;}
.time{font-size:0.85rem;color:#555;margin-top:4px;}
.controls{margin-left:auto;display:flex;gap:8px;align-items:center;}
.silenceBtn{background:var(--accent);color:#fff;border:none;padding:8px 12px;border-radius:8px;font-size:0.95rem;cursor:pointer;box-shadow:0 2px 6px rgba(0,0,0,0.12);}
.resetBtn{background:#666;color:#fff;border:none;padding:8px 12px;border-radius:8px;font-size:0.95rem;cursor:pointer;}
.csvBtn{background:#444;color:#fff;border:none;padding:8px 12px;border-radius:8px;font-size:0.95rem;cursor:pointer;}
.grid {display:grid;grid-template-columns:repeat(2,1fr);gap:12px;margin-top:12px;}
.panel {background:var(--card);padding:8px;border-radius:8px;box-shadow:0 1px 3px rgba(0,0,0,0.06);}
canvas {width:100% !important;height:220px !important;}
@media(max-width:700px){ .grid{grid-template-columns:1fr;} canvas{height:180px !important;} }

/* ---- Estados dinámicos con gradiente estilo iOS (pálido/pastel) ---- */
.card.estado.normal {
  background: linear-gradient(135deg, #a8e6cf 0%, #dcedc1 100%);
  color: #2e7d32;
}
.card.estado.preventiva {
  background: linear-gradient(135deg, #ffe0ac 0%, #ffe9b3 100%);
  color: #b76e00;
}
.card.estado.emergencia {
  background: linear-gradient(135deg, #ffaaa5 0%, #ffd3b6 100%);
  color: #b71c1c;
}
</style>
</head>
<body>
<h1>Monitor Taludes</h1>

<div class="top">
  <div class="cards">
    <div class="card"><div class="label">Humedad</div><div class="value" id="valHum">-- %</div><div class="time" id="timeHum">--</div></div>
    <div class="card"><div class="label">Precipitación</div><div class="value" id="valRain">-- %</div><div class="time" id="timeRain">--</div></div>
    <div class="card"><div class="label">Ángulo θ</div><div class="value" id="valTheta">--</div><div class="time" id="timeTheta">--</div></div>
    <div class="card"><div class="label">Vibración</div><div class="value" id="valMov">-- g</div><div class="time" id="timeMov">--</div></div>
    <div class="card"><div class="label">Puntaje Fusión</div><div class="value" id="valFusion">--</div><div class="time" id="timeFusion">--</div></div>
    <div class="card estado" id="cardEstado"><div class="label">Estado</div><div class="value" id="valEstado">--</div><div class="time" id="timeEstado">--</div></div>
  </div>

  <div class="controls">
    <button class="silenceBtn" id="silenceBtn" onclick="silenciar()">🔔 Silenciar</button>
    <button class="resetBtn" id="resetViewBtn" onclick="resetView()">♻ Ajustar Vista</button>
    <button class="csvBtn" onclick="exportCSV()">📥 CSV</button>
    <div style="font-size:12px;margin-top:6px;">IP: <span id="ipSpan">-</span></div>
  </div>
</div>

<div class="grid" id="chartsGrid">
  <div class="panel"><canvas id="chartHum"></canvas></div>
  <div class="panel"><canvas id="chartRain"></canvas></div>
  <div class="panel"><canvas id="chartIncl"></canvas></div>
  <div class="panel"><canvas id="chartFusion"></canvas></div>
  <div class="panel"><canvas id="chartMov"></canvas></div>
</div>

<script>
/* ---------- Configuración general ---------- */
const WINDOW_MS = 60000;
const TICKS = 12;

const fmtBogota = new Intl.DateTimeFormat('es-CO',{hour:'2-digit',minute:'2-digit',second:'2-digit',hour12:false,timeZone:'America/Bogota'});
function timeStr(ts){ return fmtBogota.format(new Date(ts)); }
function setIP(){ document.getElementById('ipSpan').textContent = location.hostname; }

let userInteracted = false;
window.lastHistory = [];

/* ---------- Configuración común de charts ---------- */
const cfgLine = (label,color) => ({
  type:'line',
  data:{datasets:[{label:label,data:[],borderColor:color,tension:0.25,pointRadius:2,borderWidth:2,fill:false}]},
  options:{responsive:true,maintainAspectRatio:false,animation:false,
    plugins:{
      legend:{display:false},
      title:{display:true,text:label,font:{size:14,weight:'bold'},color:'#333',padding:{top:4,bottom:4}},
      tooltip:{callbacks:{title:function(items){return timeStr(items[0].parsed.x);}}},
      zoom:{pan:{enabled:true,mode:'x',onPan:()=>{userInteracted=true;}},zoom:{wheel:{enabled:true},pinch:{enabled:true},mode:'x',onZoom:()=>{userInteracted=true;}}}
    },
    scales:{x:{type:'linear',ticks:{maxTicksLimit:TICKS,callback:(v)=>timeStr(v)},grid:{drawTicks:true,color:'#e0e0e0'}},y:{beginAtZero:false}}
  }
});

/* ---------- Crear charts ---------- */
const chartHum = new Chart(document.getElementById('chartHum'), cfgLine('Humedad','#1f77b4'));
const chartRain = new Chart(document.getElementById('chartRain'), cfgLine('Lluvia','#17a589'));
const chartIncl = new Chart(document.getElementById('chartIncl'), cfgLine('Inclinación (θ°)','#d62728'));
const chartFusion = new Chart(document.getElementById('chartFusion'), cfgLine('Fusión','#9467bd'));
const chartMov = new Chart(document.getElementById('chartMov'), cfgLine('Vibración','#e377c2'));
const charts = [chartHum, chartRain, chartIncl, chartFusion, chartMov];

/* ---------- Auto window ---------- */
function applyAutoWindow(){
  if(!window.lastHistory.length) return;
  const maxRel = window.lastHistory[window.lastHistory.length-1].tsReal;
  const minRel = maxRel - WINDOW_MS;
  const step = Math.floor(WINDOW_MS / TICKS);
  charts.forEach(c=>{c.options.scales.x.min=minRel;c.options.scales.x.max=maxRel;c.options.scales.x.ticks.stepSize=step;});
}

/* ---------- Reset view ---------- */
function resetView(){
  userInteracted = false;
  applyAutoWindow();
  charts.forEach(c => { if (c.resetZoom) c.resetZoom(); c.update(); });
}

/* ---------- Fetch status ---------- */
async function fetchStatus(){
  try{
    const res = await fetch('/status');
    const j = await res.json();
    const now = Date.now();

    document.getElementById('valHum').textContent = j.hum + ' %';
    document.getElementById('timeHum').textContent = timeStr(now);
    document.getElementById('valRain').textContent = j.rain + ' %';
    document.getElementById('timeRain').textContent = timeStr(now);
    document.getElementById('valTheta').textContent = j.theta.toFixed(1);
    document.getElementById('timeTheta').textContent = timeStr(now);
    document.getElementById('valMov').textContent = Math.abs(j.a_total - 1.0).toFixed(3) + ' g';
    document.getElementById('timeMov').textContent = timeStr(now);
    document.getElementById('valFusion').textContent = j.fused.toFixed(3);
    document.getElementById('timeFusion').textContent = timeStr(now);

    const cardEstado = document.getElementById('cardEstado');
    cardEstado.classList.remove('normal','preventiva','emergencia');
    if(j.emerg){document.getElementById('valEstado').textContent='⚠️ Emergencia';cardEstado.classList.add('emergencia');}
    else if(j.prevent){document.getElementById('valEstado').textContent='Preventiva';cardEstado.classList.add('preventiva');}
    else{document.getElementById('valEstado').textContent='Normal';cardEstado.classList.add('normal');}
    document.getElementById('timeEstado').textContent = timeStr(now);

    const raw = j.history || [];
    if (!raw.length) {window.lastHistory=[];}
    else {
      const maxTs = raw.reduce((acc,it)=>Math.max(acc,(it.ts||0)),0);
      const hasTsBase=(typeof j.tsBase==='number'&&j.tsBase>0);
      const tsBase=hasTsBase?j.tsBase:(Date.now()-maxTs);
      window.lastHistory = raw.map(h=>Object.assign({},h,{tsReal:(h.ts||0)+tsBase}));
      window.lastHistory.sort((a,b)=>(a.tsReal-b.tsReal));
    }

    if(!window.lastHistory.length){charts.forEach(c=>{c.data.datasets[0].data=[];c.update();});return;}

    const maxRel=window.lastHistory[window.lastHistory.length-1].tsReal;
    const minRel=maxRel-WINDOW_MS;

    chartHum.data.datasets[0].data=window.lastHistory.filter(h=>h.tsReal>=minRel&&h.tsReal<=maxRel).map(h=>({x:h.tsReal,y:h.hum}));
    chartRain.data.datasets[0].data=window.lastHistory.filter(h=>h.tsReal>=minRel&&h.tsReal<=maxRel).map(h=>({x:h.tsReal,y:h.rain}));
    chartIncl.data.datasets[0].data=window.lastHistory.filter(h=>h.tsReal>=minRel&&h.tsReal<=maxRel).map(h=>({x:h.tsReal,y:h.theta}));
    chartFusion.data.datasets[0].data=window.lastHistory.filter(h=>h.tsReal>=minRel&&h.tsReal<=maxRel).map(h=>({x:h.tsReal,y:h.fused}));
    chartMov.data.datasets[0].data=window.lastHistory.filter(h=>h.tsReal>=minRel&&h.tsReal<=maxRel).map(h=>({x:h.tsReal,y:h.mov}));

    if(!userInteracted) applyAutoWindow();
    charts.forEach(c=>c.update());
  }catch(e){console.error('fetchStatus error',e);}
}

/* ---------- CSV ---------- */
function exportCSV() {
  if (!window.lastHistory.length) { alert("No hay datos"); return; }
  let csv = "hora,hum,rain,x,y,theta,fused,mov,a_total,prevent,emerg\n";
  window.lastHistory.forEach(h=>{
    const hora = timeStr(h.tsReal);
    csv += `${hora},${h.hum},${h.rain},${h.x??""},${h.y??""},${h.theta},${h.fused},${h.mov},${h.a??""},${h.prevent??""},${h.emerg??""}\n`;
  });
  const blob=new Blob([csv],{type:'text/csv'});
  const a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download="history_full.csv";a.click();
}

/* ---------- Silenciar ---------- */
async function silenciar(){
    const btn = document.getElementById('silenceBtn');
    try {
        const res = await fetch('/silence');
        const j = await res.json();
        const silenced = j.msg.includes('silenciada');

        // Contador visual de 10s (solo UI)
        btn.disabled = true;
        let remaining = 10;
        btn.textContent = silenced ? `🔕 Silenciado (${remaining}s)` : `🔔 Activada (${remaining}s)`;

        const timer = setInterval(() => {
            remaining--;
            if(remaining > 0){
                btn.textContent = silenced ? `🔕 Silenciado (${remaining}s)` : `🔔 Activada (${remaining}s)`;
            } else {
                clearInterval(timer);
                btn.disabled = false;
                btn.textContent = silenced ? '🔔 Activar' : '🔕 Silenciar';
            }
        }, 1000);
    } catch(e) {
        alert('Error silenciar');
    }
}

/* ---------- Inicio ---------- */
setInterval(fetchStatus,1000);
fetchStatus();
setIP();
</script>
</body>
</html>
)rawliteral";
}


```

---

# Flujo de funcionamiento

1. **Inicio y calibración**  
   - Durante 5 segundos se calibran el acelerómetro y el giroscopio.  
   - Se almacenan valores de referencia (offsets).  
   - Esta tarea se realiza dentro de `sensorTask` al inicio del sistema.

2. **Adquisición de datos**  
   - `sensorTask` lee continuamente registros del MPU6050 y sensores de humedad/lluvia.  
   - Datos de inclinación y humedad se guardan en buffers circulares protegidos por mutex.  

3. **Procesamiento de datos**  
   - `processingTask` calcula los ángulos X e Y del acelerómetro.  
   - Se integra la velocidad angular del giroscopio para estimar inclinación.  
   - Filtro complementario fusiona acelerómetro y giroscopio para obtener valores estables.  
   - Se promedian 10 lecturas antes de generar resultados finales.  

4. **Evaluación de condiciones**  
   - `processingTask` compara valores con los umbrales predefinidos:
     - **Normal:** <3° inclinación, humedad <35%.  
     - **Preventivo:** 3°–6° inclinación o humedad 35%–40%.  
     - **Emergencia:** >6° inclinación o humedad >40%.  

5. **Generación de alertas**  
   - Completamente local, sin conexión a la nube:
     - **Normal:** LED verde fijo, LCD “Estado: Normal”.  
     - **Preventivo:** LED verde parpadeando, buzzer intermitente, LCD “Riesgo: Moderado”.  
     - **Emergencia:** LED rojo rápido, buzzer constante, LCD scroll “!!! EMERGENCIA !!!”.  

6. **Interfaz de usuario**  
   - Primera fila LCD: estado del sistema.  
   - Segunda fila LCD: datos dinámicos → `X: Y: H:`  

---

## Ecosistema IoT de la Solución Propuesta

La solución se sustenta sobre un ecosistema IoT **modular, robusto y autónomo**, sin dependencia de redes externas o servicios en la nube. Incluye adquisición, procesamiento, fusión de sensores y generación de alertas locales.

### 1. Adquisición de datos y calibración automática
- `sensorTask` inicia con calibración de acelerómetro y giroscopio (~5 segundos).  
- Calcula offsets críticos para lecturas precisas.  
- Posteriormente, realiza lecturas continuas de inclinación y humedad del suelo.  
- El filtro complementario fusiona acelerómetro y giroscopio para obtener inclinación estable.  

### 2. Procesamiento local y fusión de sensores
- `processingTask` promedia grupos de 10 lecturas antes de evaluar condiciones.  
- Estado del sistema clasificado en **Normal**, **Preventivo** o **Emergencia** según umbrales de inclinación y humedad.  
- Esto asegura resistencia al ruido y lecturas erráticas.  

### 3. Generación de alertas completamente local
- Activación inmediata de alertas sin conectividad externa:  
  - **Normal:** LED verde encendido; LCD “Estado: Normal”.  
  - **Preventivo:** LED verde parpadeando, buzzer intermitente; LCD “Riesgo: Moderado”.  
  - **Emergencia:** LED rojo parpadeando rápidamente, buzzer continuo; LCD scroll “!!! EMERGENCIA !!!”.  

### 4. Diseño modular y escalabilidad
El sistema IoT se organiza en tres módulos principales:  
1. **Adquisición de datos:** filtrado inicial de señales (`sensorTask`).  
2. **Procesamiento y lógica de fusión:** evaluación de estados y alertas (`processingTask`).  
3. **Notificación local:** actuadores visibles y auditivos, actualización LCD y buzzer.  

### 5. Conclusión del ecosistema IoT
- Solución autónoma con monitoreo en tiempo real y alerta inmediata.  
- Modularidad que permite futuras mejoras y ampliaciones.  
- Respuesta confiable ante condiciones críticas, priorizando seguridad, eficiencia y escalabilidad en un entorno embebido.  
