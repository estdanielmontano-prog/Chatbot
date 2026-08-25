# Chatbot Domótico por Voz — DeepSeek + ESP32

Asistente domótico que **escucha comandos de voz**, los interpreta con la **API de DeepSeek** y **enciende o apaga un LED** conectado a una **ESP32**. El chatbot responde en voz alta y por consola.

```
"Prende la luz"        →  LED ENCENDIDO   →  "Listo, encendí la luz"
"Apaga el led"         →  LED APAGADO     →  "Ya la apagué"
"¿Está prendida?"      →  (solo consulta) →  "Sí, está encendida"
"¿Qué hora es?"        →  (sin acción)    →  "No puedo ver la hora, solo controlo la luz"
```

**Herramientas utilizadas:**

| Herramienta | Lenguaje | Dónde se ejecuta | Función |
|---|---|---|---|
| **Thonny** | MicroPython | ESP32 | Recibe la orden y controla el LED |
| **Visual Studio Code** | Python | PC | Voz + DeepSeek + envío a la ESP32 |

---

## 1. ¿Cómo funciona?

El sistema convierte **lenguaje natural** en una **acción física**. El truco está en que DeepSeek no responde texto libre: se le obliga a responder en **formato JSON**, para que el programa pueda leer la intención sin adivinar.

```
   🎤 VOZ            📝 TEXTO           🧠 DEEPSEEK            📡 HTTP           💡 LED
┌──────────┐     ┌───────────┐     ┌─────────────────┐     ┌──────────┐     ┌────────┐
│ Micrófono├────►│ Speech-to-├────►│ Interpreta la   ├────►│  ESP32   ├────►│ GPIO 2 │
│          │     │   Text    │     │ intención →JSON │     │ (Thonny) │     │        │
└──────────┘     └───────────┘     └────────┬────────┘     └──────────┘     └────────┘
                                            │
                                       🔊 Respuesta hablada al usuario
```

**Etapas:**

1. **Captura de voz.** `speech_recognition` graba desde el micrófono del PC.
2. **Reconocimiento (STT).** El audio se convierte a texto en español.
3. **Interpretación con IA.** El texto se manda a DeepSeek con un *system prompt* que le exige devolver:
   ```json
   {"accion": "encender", "respuesta": "Listo, encendí la luz"}
   ```
   Esto es lo que hace al chatbot **flexible**: entiende "prende", "ilumina", "hazme luz", "está muy oscuro" — no una lista fija de palabras.
4. **Ejecución.** Según el campo `accion`, el PC envía `on` u `off` a la ESP32 por HTTP.
5. **Actuación.** La ESP32 cambia el estado del GPIO y el LED se enciende o apaga.
6. **Respuesta.** El campo `respuesta` se imprime y se reproduce por voz con `pyttsx3`.

> Si la IA falla o no hay internet, el programa usa un **respaldo por palabras clave** para que el LED siga funcionando.

---

## 2. Materiales y conexiones

| Cantidad | Componente |
|---|---|
| 1 | Placa ESP32 (DevKit V1) con firmware **MicroPython** |
| 1 | LED de 5 mm |
| 1 | Resistencia de 220 Ω |
| 1 | Protoboard y cables jumper |
| 1 | Cable micro-USB |
| 1 | Micrófono (el del PC o audífonos) |
| 1 | API Key de DeepSeek (`https://platform.deepseek.com`) |

### Conexiones

| ESP32 | Componente |
|---|---|
| GPIO 2 | Ánodo (+) del LED → resistencia 220 Ω → GND |
| GND | Cátodo (−) del LED |

```
GPIO2 ──[220Ω]──►|── GND
```

> El GPIO 2 corresponde al **LED azul integrado** en la mayoría de placas ESP32, así que puedes probar el proyecto incluso sin LED externo.
> ⚠️ La ESP32 trabaja a **3.3 V**: nunca conectes 5 V directo a un GPIO.

---

## 3. CÓDIGO DE THONNY — ESP32 (MicroPython)

> **Archivo:** `main.py` → se guarda **dentro de la ESP32** (*Archivo → Guardar como… → MicroPython device → `main.py`*). Con ese nombre, el programa arranca solo al energizar la placa.

Levanta un servidor que responde a:
`http://<IP>/led?estado=on` · `http://<IP>/led?estado=off` · `http://<IP>/estado`

```python
"""
THONNY - MicroPython - ESP32
Servidor que enciende o apaga un LED según la orden del chatbot domótico.
  /led?estado=on   -> LED encendido
  /led?estado=off  -> LED apagado
  /estado          -> devuelve 'on' u 'off'
"""

import network
import socket
import time
from machine import Pin

# ==================== CONFIGURACIÓN ====================
SSID     = "NOMBRE_DE_TU_RED"
PASSWORD = "CONTRASENA_DE_TU_RED"

led = Pin(2, Pin.OUT)      # LED integrado / externo
led.value(0)

estado_led = "off"


# ==================== CONEXIÓN WIFI ====================
def conectar_wifi():
    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    if not wlan.isconnected():
        print("Conectando a", SSID, "...")
        wlan.connect(SSID, PASSWORD)
        while not wlan.isconnected():
            time.sleep(0.5)
            print(".", end="")
    ip = wlan.ifconfig()[0]
    print("\n¡WiFi conectado!")
    print(">>> IP DE LA ESP32:", ip)   # <-- copiar esta IP a Visual Studio Code
    return ip


def parpadeo_inicio():
    for _ in range(3):
        led.value(1); time.sleep(0.15)
        led.value(0); time.sleep(0.15)


# ==================== UTILIDADES ====================
def extraer_parametro(peticion, clave):
    """Obtiene el valor de ?clave=... dentro de la petición HTTP."""
    if clave + "=" in peticion:
        valor = peticion.split(clave + "=")[1]
        valor = valor.split(" ")[0].split("&")[0]
        return valor.strip().lower()
    return None


def responder(cliente, texto):
    cliente.send("HTTP/1.1 200 OK\r\n")
    cliente.send("Content-Type: text/plain\r\n")
    cliente.send("Connection: close\r\n\r\n")
    cliente.send(texto)


# ==================== PROGRAMA PRINCIPAL ====================
conectar_wifi()
parpadeo_inicio()

servidor = socket.socket()
servidor.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
servidor.bind(('', 80))
servidor.listen(1)
print("Servidor listo. Esperando ordenes del chatbot...")

while True:
    cliente, direccion = servidor.accept()
    try:
        peticion = cliente.recv(1024).decode()

        if "/estado" in peticion:
            responder(cliente, estado_led)

        elif "/led" in peticion:
            orden = extraer_parametro(peticion, "estado")

            if orden == "on":
                led.value(1)
                estado_led = "on"
                print("[ESP32] LED ENCENDIDO")
                responder(cliente, "OK:on")

            elif orden == "off":
                led.value(0)
                estado_led = "off"
                print("[ESP32] LED APAGADO")
                responder(cliente, "OK:off")

            else:
                responder(cliente, "ERROR: use estado=on u estado=off")

        else:
            responder(cliente, "Chatbot domotico ESP32 | LED: " + estado_led)

    except Exception as e:
        print("Error:", e)
    finally:
        cliente.close()
```

---

## 4. CÓDIGO DE VISUAL STUDIO CODE — PC (Python)

> **Archivo:** `chatbot_domotico.py` → se guarda **en el PC** y se ejecuta desde la terminal de VS Code.
> Instalación previa:
> ```bash
> pip install requests SpeechRecognition pyttsx3 pyaudio
> ```
> Si `pyaudio` falla en Windows: `pip install pipwin` y luego `pipwin install pyaudio`.

```python
"""
VISUAL STUDIO CODE - Python - PC
Chatbot domotico por voz: escucha, interpreta con DeepSeek y controla el LED de la ESP32.
"""

import json
import requests
import speech_recognition as sr
import pyttsx3

# ==================== CONFIGURACIÓN ====================
API_KEY  = ''                                       # <-- tu API Key de DeepSeek
API_URL  = 'https://api.deepseek.com/v1/chat/completions'
MODELO   = 'deepseek-chat'

ESP32_IP  = '192.168.1.50'                          # IP que imprime Thonny
URL_LED   = f'http://{ESP32_IP}/led'
URL_ESTADO = f'http://{ESP32_IP}/estado'

IDIOMA = 'es-CO'

# Instrucción que obliga a la IA a responder en JSON
SYSTEM_PROMPT = """Eres el cerebro de un sistema domotico que controla UN solo LED (una luz).
Responde SIEMPRE unicamente con un objeto JSON valido, sin texto extra y sin comillas de codigo.
Formato exacto:
{"accion": "encender" | "apagar" | "consultar" | "ninguna", "respuesta": "frase corta y natural"}

Reglas:
- "encender" si el usuario pide luz, claridad, prender, iluminar, o dice que esta oscuro.
- "apagar" si pide apagar, quitar la luz, o dice que le molesta la luz.
- "consultar" si pregunta por el estado actual de la luz.
- "ninguna" para cualquier otra cosa; en ese caso responde amablemente que solo controlas la luz.
- El campo "respuesta" debe ser breve (maximo 15 palabras) y en espanol."""

# Motor de voz
motor_voz = pyttsx3.init()
motor_voz.setProperty('rate', 175)

# Reconocedor de voz
reconocedor = sr.Recognizer()


# ==================== VOZ ====================
def hablar(texto):
    """Reproduce el texto por los parlantes."""
    print(f"Chatbot: {texto}")
    try:
        motor_voz.say(texto)
        motor_voz.runAndWait()
    except Exception:
        pass


def escuchar():
    """Captura audio del micrófono y lo convierte a texto."""
    with sr.Microphone() as fuente:
        reconocedor.adjust_for_ambient_noise(fuente, duration=0.5)
        print("\n🎤 Escuchando...")
        try:
            audio = reconocedor.listen(fuente, timeout=6, phrase_time_limit=5)
        except sr.WaitTimeoutError:
            return None

    try:
        texto = reconocedor.recognize_google(audio, language=IDIOMA)
        print(f"Tú: {texto}")
        return texto
    except sr.UnknownValueError:
        print("[!] No entendí el audio")
        return None
    except sr.RequestError:
        print("[!] Sin conexión con el servicio de reconocimiento")
        return None


# ==================== DEEPSEEK ====================
def enviar_mensaje(mensaje, modelo=MODELO):
    """Envía el comando a DeepSeek y devuelve su respuesta en texto."""
    headers = {
        'Authorization': f'Bearer {API_KEY}',
        'Content-Type': 'application/json'
    }
    data = {
        'model': modelo,
        'messages': [
            {'role': 'system', 'content': SYSTEM_PROMPT},
            {'role': 'user',   'content': mensaje}
        ],
        'temperature': 0.2          # baja temperatura = respuestas más consistentes
    }
    try:
        response = requests.post(API_URL, headers=headers, json=data, timeout=15)
        response.raise_for_status()   # verifica si existe un posible error HTTP
        return response.json()['choices'][0]['message']['content']
    except requests.exceptions.HTTPError as err:
        return f"Error de la API: {err}"
    except Exception as e:
        return f"Error Inesperado: {e}"


def interpretar(mensaje):
    """Convierte la respuesta de DeepSeek en un diccionario {accion, respuesta}."""
    bruto = enviar_mensaje(mensaje)

    # Limpia posibles bloques de código ```json ... ```
    limpio = bruto.replace('```json', '').replace('```', '').strip()

    try:
        datos = json.loads(limpio)
        return datos.get('accion', 'ninguna'), datos.get('respuesta', '')
    except Exception:
        # RESPALDO: si la IA falla, se decide por palabras clave
        print("[!] Usando respaldo por palabras clave")
        texto = mensaje.lower()
        if any(p in texto for p in ['prende', 'prender', 'encien', 'ilumina', 'luz por favor']):
            return 'encender', 'Listo, encendí la luz'
        if any(p in texto for p in ['apaga', 'apagar', 'quita la luz']):
            return 'apagar', 'Listo, apagué la luz'
        return 'ninguna', 'Solo puedo encender o apagar la luz'


# ==================== ESP32 ====================
def controlar_led(estado):
    """Envía on/off a la ESP32."""
    try:
        r = requests.get(URL_LED, params={'estado': estado}, timeout=3)
        return r.status_code == 200
    except requests.exceptions.RequestException:
        print("[!] No se pudo comunicar con la ESP32")
        return False


def consultar_led():
    """Pregunta a la ESP32 el estado actual del LED."""
    try:
        r = requests.get(URL_ESTADO, timeout=3)
        return r.text.strip()
    except requests.exceptions.RequestException:
        return "desconocido"


# ==================== PROGRAMA PRINCIPAL ====================
def ejecutar(accion, respuesta):
    if accion == 'encender':
        ok = controlar_led('on')
        hablar(respuesta if ok else "No pude conectarme con la ESP32")

    elif accion == 'apagar':
        ok = controlar_led('off')
        hablar(respuesta if ok else "No pude conectarme con la ESP32")

    elif accion == 'consultar':
        estado = consultar_led()
        texto = {"on": "La luz está encendida",
                 "off": "La luz está apagada"}.get(estado, "No sé el estado de la luz")
        hablar(texto)

    else:
        hablar(respuesta or "Solo puedo encender o apagar la luz")


def main():
    print("=" * 55)
    print(" CHATBOT DOMÓTICO POR VOZ - DeepSeek + ESP32")
    print(" Di 'salir' para terminar. Enter en blanco = hablar.")
    print("=" * 55)
    hablar("Chatbot domótico activo. Dime qué hacer con la luz.")

    while True:
        entrada = input("\n[Enter para hablar / escribe tu comando]: ").strip()

        if entrada == '':
            mensaje_usuario = escuchar()
            if mensaje_usuario is None:
                continue
        else:
            mensaje_usuario = entrada

        if mensaje_usuario.lower() in ('salir', 'adiós', 'adios'):
            hablar("Hasta luego")
            controlar_led('off')
            break

        accion, respuesta = interpretar(mensaje_usuario)
        print(f"[IA] acción detectada: {accion}")
        ejecutar(accion, respuesta)


if __name__ == "__main__":
    main()
```

---

## 5. Orden de ejecución

1. Cargar `main.py` en la ESP32 desde **Thonny** y anotar la IP que imprime la consola.
2. Pegar esa IP en `ESP32_IP` y la API Key en `API_KEY` dentro del código de **Visual Studio Code**.
3. Probar el hardware abriendo en el navegador `http://<IP>/led?estado=on`.
4. Ejecutar `python chatbot_domotico.py` y hablar: *"prende la luz"*, *"apágala"*, *"¿está encendida?"*.

> PC y ESP32 deben estar en la **misma red WiFi de 2.4 GHz**. La ESP32 no soporta 5 GHz.
