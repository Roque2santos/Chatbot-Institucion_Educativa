# LM Studio y Modelos de Lenguaje Locales

> *Material teórico de referencia — explicado desde cero.*

## ¿Qué es LM Studio?

LM Studio es un programa que te permite **descargar y ejecutar modelos de lenguaje (LLMs) en tu propia computadora**, sin necesidad de internet ni de pagar suscripciones.

Es como tener tu propio ChatGPT funcionando 100% local.

## ¿Cómo funciona?

```
Tu código (Python)
       ↓  (petición HTTP)
LM Studio (servidor local)
  http://localhost:1234/v1/chat/completions
       ↓
  Modelo de lenguaje (ej: Llama 3, Mistral, DeepSeek)
       ↓
LM Studio devuelve la respuesta en JSON
       ↓
Tu código la procesa y la muestra al usuario
```

LM Studio levanta un **servidor web local** (en tu propia máquina) que expone una API compatible con la de OpenAI — o sea, podés conectarte usando el mismo código que usarías para OpenAI, solo cambiando la URL.

## ¿Qué modelo elegir?

No todos los modelos son iguales. Algunos conceptos:

| Concepto | Explicación |
|----------|-------------|
| **Parámetros** | "Tamaño" del modelo. Más parámetros = más inteligente, pero más lento y pesado. Ej: 7B (7 mil millones), 13B, 70B. |
| **Cuantización** | Compresión del modelo para que entre en menos memoria. Ej: Q4_K_M, Q8. Menos bits = menos calidad pero más velocidad. |
| **Contexto** | Ventana de memoria del modelo. 8K = puede "recordar" ~8 mil tokens de conversación. |

### Recomendación para este proyecto

Para consultas académicas, un modelo de **7B a 13B parámetros** con cuantización **Q4_K_M** es más que suficiente. Ejemplos:

- **Llama 3.1 8B**: Bueno en general, rápido, preciso.
- **Mistral 7B**: Liviano, muy bueno para su tamaño.
- **Qwen 2.5 7B**: Excelente para tareas en español.
- **DeepSeek Coder V2 Lite**: Si necesitamos generar consultas SQL o código.

Todos se descargan desde la interfaz de LM Studio.

## ¿Cómo se conecta el backend con LM Studio?

El backend (nuestro servidor Python) va a hacer peticiones HTTP a LM Studio usando la librería `requests` o `httpx`. Ejemplo conceptual:

```python
# Esto es ilustrativo — lo vamos a construir después
import requests

respuesta = requests.post(
    "http://localhost:1234/v1/chat/completions",
    json={
        "model": "modelo-que-elegimos",
        "messages": [
            {"role": "system", "content": "Sos un asistente académico..."},
            {"role": "user", "content": "¿Cuándo arrancan las inscripciones?"}
        ]
    }
)
```

## Ventajas de lo local

1. **Cero costos** — no hay API key, no hay factura.
2. **Sin internet** — funciona aunque se caiga la red.
3. **Privacidad** — los datos nunca salen de la computadora.
4. **Sin límites** — podés hacer todas las consultas que quieras.

## Desventajas

1. **Requiere hardware** — necesitás una PC con al menos 8 GB de RAM (ideal 16 GB) para modelos de 7B.
2. **Modelos más limitados** — no tenés la potencia de GPT-4, pero para el alcance del proyecto sobra.
3. **Respuestas más lentas** — un modelo local tarda segundos, no milisegundos.
