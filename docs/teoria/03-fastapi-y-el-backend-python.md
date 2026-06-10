# FastAPI y el Backend en Python

> *Material teórico de referencia — explicado desde cero.*

## ¿Qué es un backend?

Cuando hablamos de "backend" nos referimos a la parte del sistema que **no ve el usuario** pero que hace todo el trabajo pesado:

```
🌐 Frontend (lo que ves)             🧠 Backend (el cerebro)
────────────────────────            ────────────────────────
La página web, los botones,    →    Procesa datos, habla con la
el cuadro de chat, los         →    BD, se conecta a LM Studio,
mensajes.                           aplica lógica, devuelve
                                    respuestas estructuradas.
```

## ¿Qué es FastAPI?

FastAPI es un framework de Python para construir **APIs web**. Un framework es básicamente una "base sobre la que construís" — te da las herramientas listas para usar así no tenés que escribirlas desde cero.

### ¿Qué significa API?

**API** (Application Programming Interface) es un intermediario que permite que dos programas se comuniquen. En nuestro caso:

```
Frontend (web)  ──pregunta──→  API (FastAPI)  ──consulta──→  LM Studio
                       ←──respuesta──               ←──respuesta──
                                            ──consulta──→  MySQL
```

La API expone **endpoints** (direcciones URL) que el frontend puede llamar. Por ejemplo:

- `POST /chat` — enviar un mensaje al chatbot y recibir respuesta.
- `GET /materias` — obtener la lista de materias.
- `GET /materias/{id}/correlatividades` — obtener correlatividades de una materia.

## ¿Por qué FastAPI en vez de Flask?

| Aspecto | Flask | FastAPI |
|---------|-------|---------|
| **Año** | 2010 | 2018 |
| **Velocidad** | Buena | Excelente (async) |
| **Documentación** | La escribís vos | Se genera sola (Swagger + ReDoc) |
| **Validación** | A mano | Automática con Pydantic |
| **Async** | Requiere configuración extra | Nativo (async/await) |
| **Tipado** | No obligatorio | Obligatorio y lo aprovecha |

### Documentación automática (esto es muy bueno para el proyecto)

Cuando definís un endpoint en FastAPI, **automáticamente** te genera una página de documentación interactiva:

```
http://localhost:8000/docs  ← Swagger UI (probá los endpoints desde el navegador)
http://localhost:8000/redoc ← ReDoc (vista más documental)
```

Sin escribir ni una línea extra de documentación. Para un proyecto académico, esto es ORO.

## ¿Qué más necesitamos?

FastAPI solo es el framework. Para que funcione el sistema completo vamos a necesitar:

| Herramienta | Rol |
|-------------|-----|
| **Uvicorn** | Servidor ASGI — el programa que "corre" FastAPI y atiende peticiones |
| **SQLAlchemy** | ORM — traduce código Python a consultas SQL para la BD |
| **Pydantic** | Validación — define la estructura de los datos que entran y salen |
| **mysql-connector-python** o **aiomysql** | Controlador para conectar Python con MySQL |

## Async / await (concepto importante)

FastAPI es **asíncrono** — podés manejar varias cosas al mismo tiempo.

Imaginate un kiosco:
- **Síncrono** (Flask por defecto): un solo empleado atiende un cliente a la vez. Si un cliente tarda mucho, todos esperan.
- **Asíncrono** (FastAPI): el empleado puede dejar a un cliente pensando mientras atiende a otro.

Para un chatbot, esto es útil porque mientras esperás la respuesta de LM Studio (que puede tardar unos segundos), el sistema puede seguir atendiendo a otros usuarios o haciendo otras tareas.

```python
# Ejemplo de código asíncrono en FastAPI
from fastapi import FastAPI
import httpx

app = FastAPI()

@app.post("/chat")
async def chat(mensaje: str):
    # Mientras esperamos la respuesta de LM Studio,
    # FastAPI puede atender otras peticiones
    async with httpx.AsyncClient() as client:
        respuesta = await client.post(
            "http://localhost:1234/v1/chat/completions",
            json={"messages": [{"role": "user", "content": mensaje}]}
        )
    return {"respuesta": respuesta.json()}
```
