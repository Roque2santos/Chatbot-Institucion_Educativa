# Decisión: Arquitectura del Frontend

**Fecha:** 06/06/2026
**Asistentes:** Dosantos, Roque Hernan — Hernández, Daniel Sebastián

## Decisión tomada

✅ **Elegido: Frontend separado** (HTML + CSS + JavaScript vanilla)

## Opciones consideradas

| Opción | Motivo del descarte |
|--------|---------------------|
| SSR con Jinja2 | Más simple, pero el equipo está cursando Programación Web 2 con Node.js. Separar frontend y backend permite complementar ambos conocimientos. |

## Fundamentos

- El equipo cursa Programación Web 2 con Node.js — tener frontend y backend separados refuerza los conceptos de API, CORS y peticiones HTTP.
- HTML + CSS + JS vanilla construye la base sólida antes de saltar a frameworks.
- Separación clara de responsabilidades: el frontend solo se preocupa por la interfaz, el backend solo por la lógica y los datos.
- El frontend se comunica con el backend mediante `fetch()` y JSON.

## Impacto en la arquitectura

### Estructura de directorios

```
/
├── frontend/              ← HTML + CSS + JS (proyecto separado)
│   ├── index.html
│   ├── css/
│   ├── js/
│   └── ...
├── backend/               ← FastAPI + Python
│   ├── main.py
│   ├── routers/
│   ├── models/
│   └── ...
├── database/              ← Scripts SQL
└── docs/                  ← Documentación
```

### Flujo de comunicación

```
[Navegador]
    │  (usuario escribe una pregunta)
    ↓
[frontend/index.html]
    │  fetch("http://localhost:8000/api/chat", {method: "POST", body: {...}})
    ↓
[FastAPI Backend] ──→ [LM Studio]
    │             └──→ [MySQL]
    ↓
  Respuesta JSON
    ↓
[frontend/index.html] ← renderiza la respuesta en el chat
```

### CORS

Como el frontend y backend corren en puertos diferentes (ej: frontend en puerto 5500 con Live Server, backend en puerto 8000), vamos a necesitar configurar CORS en FastAPI para permitir peticiones desde el frontend.
