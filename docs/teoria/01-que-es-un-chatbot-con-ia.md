# ¿Qué es un Chatbot con IA?

> *Material teórico de referencia — explicado desde cero.*

## La idea general

Imaginate que entrás a la página de tu facultad y querés saber **cuándo arrancan las inscripciones a finales**. Hoy, si no hay nadie en la mesa de entradas, no tenés forma de saberlo hasta el otro día.

Un **chatbot con IA** es un programa que puede entender esa pregunta en lenguaje natural y responderla automáticamente, como si fuera una persona, pero funcionando las 24 horas.

## Diferencia entre un chatbot común y uno con IA

| Chatbot tradicional | Chatbot con IA |
|---------------------|----------------|
| Responde solo lo que programaron exactamente | Entiende distintas formas de preguntar lo mismo |
| Ej: "Decime horarios" → funciona | Ej: "¿A qué hora es tal materia?", "Cuándo dan X" → funciona igual |
| Si le preguntan algo distinto, no entiende | Puede interpretar intención aunque las palabras cambien |
| Reglas fijas (if/else) | Usa un modelo de lenguaje (LLM) |

## Componentes básicos

```
Usuario escribe: "¿Qué materias necesito para cursar Base de Datos?"
       ↓
  [1. Interfaz Web] → muestra el chat, recibe el mensaje
       ↓
  [2. Backend/API] → procesa la consulta, decide qué hacer
       ↓
  [3. Motor de IA] → interpreta el mensaje y genera una respuesta
       ↓
  [4. Backend/API] → guarda el historial, devuelve la respuesta
       ↓
  [5. Interfaz Web] → muestra la respuesta al usuario
```

## ¿Qué es un LLM (Large Language Model)?

Es un modelo de inteligencia artificial entrenado con **enormes cantidades de texto** (libros, artículos, conversaciones) para predecir y generar lenguaje humano. Piensen en él como un cerebro que "aprendió" a hablar leyendo millones de páginas.

Ejemplos: GPT-4 (OpenAI), Llama 3 (Meta), Mistral, DeepSeek.

## ¿Y LM Studio?

LM Studio es un programa que permite **descargar y ejecutar estos modelos LOCALMENTE** en tu propia computadora, sin necesidad de internet ni de pagar a nadie. Es como tener un ChatGPT funcionando en tu máquina, sin que los datos salgan de tu casa.

## Conceptos clave

- **Token**: La unidad mínima que procesa un LLM. Puede ser una palabra o parte de una palabra. "Chatbot" = 2 tokens ("Chat" + "bot").
- **Prompt**: La instrucción que le das al modelo para que responda. La calidad de la respuesta depende MUCHO de cómo escribas el prompt.
- **Contexto**: Todo lo que el modelo "recuerda" de la conversación. Los modelos tienen un límite (ventana de contexto).
- **Intención (intent)**: Lo que el usuario quiere lograr con su mensaje (ej: "consultar horario", "preguntar correlatividad").
