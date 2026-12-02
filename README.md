# Asistente virtual KAI

Asistente de **voz** en Python: escucha por el micrófono, entiende comandos en español y responde hablando. Fue uno de mis primeros proyectos para practicar el uso de librerías externas y el manejo de errores.

## Qué sabe hacer

Hay que llamarlo por su nombre («Kai…») antes de cada orden:

| Comando de voz | Acción |
|---|---|
| «Kai, qué hora es» | Dice la hora actual |
| «Kai, busca en Wikipedia Gabriel García Márquez» | Lee un resumen de dos frases |
| «Kai, abre Google» | Abre el navegador |
| «Kai, reproduce *canción* en YouTube» | Reproduce el video |
| «Kai, cambia a voz en inglés / español» | Cambia la voz del sintetizador |
| «Kai, adiós» | Termina el programa |

## Cómo funciona

```
micrófono → SpeechRecognition (Google, es-ES) → texto → procesar_comando() → acción → pyttsx3 (voz)
```

- **SpeechRecognition** convierte la voz en texto.
- **pyttsx3** sintetiza las respuestas sin conexión.
- **wikipedia** y **pywhatkit** se encargan de las búsquedas y de YouTube.
- Si el reconocimiento falla, Wikipedia no encuentra la página o el término es ambiguo, el asistente avisa por voz y sigue funcionando.

## Ejecutarlo

Requisitos: Python 3.10+ y un micrófono.

```bash
python -m venv env
env\Scripts\activate        # Windows
pip install -r requirements.txt
python Kai.py
```

> En Windows, la voz en español usa la voz instalada en el sistema (índice 2 de `pyttsx3`); si no la tienes, cambia el índice en `cambiar_voz()`.
