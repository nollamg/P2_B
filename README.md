# Temporizador por Interrupción en ESP32

![ESP32](https://img.shields.io/badge/ESP32-Timer_Interrupt-blue)
![PlatformIO](https://img.shields.io/badge/PlatformIO-Compatible-orange)
![Arduino](https://img.shields.io/badge/Arduino-Compatible-green)

Este proyecto demuestra cómo utilizar los temporizadores por hardware del ESP32 para generar interrupciones periódicas. El código configura un temporizador que genera una interrupción cada segundo, incrementando un contador y mostrando el total por el puerto serial.

## 📋 Descripción

El programa configura un temporizador hardware en el ESP32 que se dispara cada segundo (1,000,000 microsegundos). Cada vez que el temporizador llega a cero, se ejecuta una interrupción que incrementa un contador. En el loop principal, se verifica este contador y se muestra por el puerto serial el número total de interrupciones que han ocurrido.

## 🚀 Características

- Configuración de temporizador hardware en ESP32
- Manejo seguro de variables compartidas con `portMUX_TYPE`
- Interrupciones cada 1 segundo
- Contador de interrupciones
- Comunicación serial para monitoreo en tiempo real

## 📁 Estructura del Código

### Variables Globales
- `interruptCounter`: Contador volátil para la ISR (Interrupt Service Routine)
- `totalInterruptCounter`: Contador total de interrupciones
- `timer`: Puntero al temporizador hardware
- `timerMux`: Mutex para proteger variables compartidas

### Componentes Principales

1. **Función ISR `onTimer()`**:
   - Se ejecuta cada vez que el temporizador se dispara
   - Incrementa `interruptCounter` de forma segura usando el mutex
   - Declarada con `IRAM_ATTR` para ejecutarse desde RAM

2. **Setup**:
   - Inicializa comunicación serial
   - Configura el temporizador:
     - Timer 0
     - Prescaler 80 (para contar microsegundos)
     - Modo count-up
   - Adjunta la interrupción al temporizador
   - Configura alarma para 1,000,000 µs (1 segundo)
   - Habilita la alarma

3. **Loop**:
   - Verifica si hay interrupciones pendientes
   - Decrementa el contador de forma segura
   - Incrementa el contador total
   - Muestra mensaje por serial

## 🔧 Requisitos

- PlatformIO o Arduino IDE
- ESP32 (cualquier modelo)
- Cable USB para programación

## 💻 Instalación

1. Clona este repositorio:
   ```bash
   git clone https://github.com/tu-usuario/esp32-timer-interrupt.git
Abre el proyecto en PlatformIO o Arduino IDE

Conecta tu ESP32

Compila y sube el código

📊 Uso
Ejecución:

Abre el monitor serial a 115200 baudios

Observa cómo cada segundo aparece un mensaje

El contador se incrementa automáticamente

Comportamiento esperado:

Cada segundo se dispara una interrupción

El monitor serial muestra el número total de interrupciones

El programa sigue ejecutándose indefinidamente

📝 Ejemplo de Salida Serial
text
An interrupt as occurred. Total number: 1
An interrupt as occurred. Total number: 2
An interrupt as occurred. Total number: 3
An interrupt as occurred. Total number: 4
An interrupt as occurred. Total number: 5
An interrupt as occurred. Total number: 6
An interrupt as occurred. Total number: 7
An interrupt as occurred. Total number: 8
An interrupt as occurred. Total number: 9
An interrupt as occurred. Total number: 10
En este ejemplo, el programa lleva 10 segundos ejecutándose y ha recibido 10 interrupciones del temporizador.
