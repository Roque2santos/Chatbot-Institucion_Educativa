# Decisión: Backend Framework

**Fecha:** 06/06/2026
**Asistentes:** Dosantos, Roque Hernan — Hernández, Daniel Sebastián

## Decisión tomada

✅ **Elegido: FastAPI**

## Opciones consideradas

| Opción | Motivo del descarte |
|--------|---------------------|
| Flask | Más simple pero menos moderno. FastAPI es el estándar actual y ofrece documentación automática, validación con Pydantic y async nativo. |

## Fundamentos

- Documentación automática con Swagger (ideal para mostrar el proyecto).
- Validación de datos con Pydantic (menos errores).
- Async nativo (mejor para un chatbot que consulta IA + BD).
- Es el framework moderno más adoptado en Python para APIs.
- El estudiante prefiere aprender tecnología actual.

## Impacto en la arquitectura

- El backend usará FastAPI con Uvicorn como servidor ASGI.
- Los modelos de datos se definirán con Pydantic (schemas) + SQLAlchemy (BD).
- La documentación de la API estará disponible en `/docs` (Swagger UI).
