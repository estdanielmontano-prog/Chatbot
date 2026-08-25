# Control de LEDs por Voz con ESP32

Sistema que permite encender/apagar dos LEDs (azul y amarillo) conectados a un ESP32, mediante comandos de voz reconocidos en una PC y enviados por puerto serial (USB).

## Componentes

- 1 x ESP32 (con MicroPython instalado)
- 1 x LED azul
- 1 x LED amarillo
- 2 x resistencias de 220 Ω
- Cables de conexión
- PC con Python 3 y micrófono

## Conexión de hardware

| Elemento    | Pin ESP32 |
|-------------|-----------|
| LED azul    | GPIO 21   |
| LED amarillo| GPIO 22   |
| GND (ambos) | GND       |

Cada LED va en serie con una resistencia de 220 Ω hacia GND.

## Archivos

- `control_voz.py`: se ejecuta en la PC. Escucha comandos de voz en español y los envía al ESP32 por serial.
- `esp32_control.py`: se ejecuta en el ESP32 (MicroPython). Recibe los comandos por serial y controla los LEDs.

## Comandos de voz

| Comando dicho | Código enviado | Acción                          |
|----------------|----------------|----------------------------------|
| "azul"         | `A`            | Enciende LED azul, apaga amarillo|
| "amarillo"     | `Y`            | Enciende LED amarillo, apaga azul|
| "apagar"       | `N`            | Apaga ambos LEDs                 |

## Instalación (lado PC)

```bash
pip install SpeechRecognition pyserial pyaudio
```

Ajusta el puerto COM en `control_voz.py` (`COM5`) según el puerto donde esté conectado el ESP32 (revísalo en el Administrador de dispositivos de Windows o con `ls /dev/tty.*` en Mac/Linux).

## Instalación (lado ESP32)

1. Flashea MicroPython en el ESP32 si no lo tienes instalado.
2. Sube `esp32_control.py` al ESP32 (por ejemplo con Thonny o `ampy`).
3. Configúralo para que se ejecute automáticamente como `main.py`, o ejecútalo manualmente desde el REPL.

## Uso

1. Conecta el ESP32 a la PC por USB.
2. Ejecuta el script del ESP32 (o déjalo correr como `main.py`).
3. En la PC, ejecuta:

   ```bash
   python control_voz.py
   ```

4. Cuando aparezca "Escuchando...", di "azul", "amarillo" o "apagar".

## Notas

- El reconocimiento de voz usa el servicio en línea de Google (`recognize_google`), por lo que se requiere conexión a internet en la PC.
- El `baudrate` debe coincidir en ambos extremos (115200).
