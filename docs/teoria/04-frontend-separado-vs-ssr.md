# Frontend Separado vs SSR: Dos formas de construir una web

> *Material teórico de referencia — explicado desde cero.*

## La idea central

Cuando abrís una página web, pasan dos cosas:

1. **El navegador pide los archivos** (HTML, CSS, JS)
2. **La página se conecta con datos** (usuarios, materias, respuestas del chat)

La pregunta es: **¿quién arma el HTML final?**

## SSR (Server-Side Rendering) — Opción A

El servidor (FastAPI) **arma el HTML completo** y lo manda al navegador.

```
Navegador pide /chat
       ↓
FastAPI consulta la BD + LM Studio
       ↓
FastAPI arma el HTML con los datos ya incluidos
       ↓
Navegador recibe el HTML listo, solo lo muestra
```

✅ Simple, todo en un proyecto.
❌ Cada vez que hacés clic, recargás la página o pedís un HTML nuevo.
❌ El frontend y backend están acoplados.

## Frontend Separado (SPA) — Opción B (la que elegimos)

El servidor **solo envía datos (JSON)** y el frontend decide cómo mostrarlos.

```
1. Navegador pide index.html
       ↓
2. FastAPI devuelve index.html (una sola vez, al entrar)
       ↓
3. JavaScript en el navegador hace fetch("http://localhost:8000/api/chat", {...})
       ↓
4. FastAPI devuelve {"respuesta": "Las inscripciones son en marzo..."}
       ↓
5. JavaScript recibe el JSON y actualiza el chat en la página
```

✅ **Cero recargas de página** — todo es fluido
✅ **Frontend y backend independientes** — podés cambiar uno sin tocar el otro
✅ **Aprendés cómo funcionan las APIs** — concepto fundamental
❌ Un poco más de configuración (CORS, dos servidores)

## ¿Qué es JSON?

JSON es el **formato en el que el backend le habla al frontend**. Es texto estructurado que tanto Python como JavaScript entienden naturalmente.

```json
{
  "pregunta": "¿Cuándo arrancan las inscripciones?",
  "respuesta": "Las inscripciones son del 1 al 15 de marzo.",
  "fecha_consulta": "2026-06-06"
}
```

Python lo genera, JavaScript lo recibe. Simple.

## ¿Qué es CORS?

CORS (Cross-Origin Resource Sharing) es una **medida de seguridad de los navegadores**.

El problema:
- Tu frontend corre en `http://localhost:5500` (Live Server)
- Tu backend corre en `http://localhost:8000`
- Son "orígenes" distintos → el navegador bloquea la conexión

La solución:
- FastAPI tiene un middleware (`CORSMiddleware`) que le dice al navegador: "está todo bien, dejalo pasar".
- Se configura en 3 líneas de código.

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5500"],  # ← el origen del frontend
    allow_methods=["*"],
    allow_headers=["*"],
)
```

## Conclusión

Elegimos frontend separado porque:
1. **Complementa Programación Web 2** — usás los mismos conceptos de APIs, fetch, JSON.
2. **Es cómo funciona el mundo real** — las apps modernas separan frontend y backend.
3. **Construís base sólida** — JS vanilla primero, frameworks después.
