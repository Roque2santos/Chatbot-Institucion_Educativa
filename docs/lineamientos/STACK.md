# Lineamientos del Stack Tecnológico

> Archivo vivo: se actualiza a medida que definimos cada decisión.

## Base de Datos: MySQL ✅ *(decidido)*

**¿Por qué MySQL?**
- Es un motor relacional maduro y ampliamente usado.
- Ideal para datos estructurados como usuarios, materias y consultas.
- Gran soporte en Python mediante `mysql-connector-python` y SQLAlchemy.
- El usuario lo prefirió explícitamente.

## Motor de IA: LM Studio ✅ *(decidido)*

**Decisión:** LM Studio con modelo local.
**Por qué:** Gratuito, offline, privacidad de datos, ya instalado.
**Detalle:** Ver reunión del 06/06/2026 en `docs/reuniones/`.

## Backend: FastAPI ✅ *(decidido)*

**Por qué:** Estándar moderno, async nativo, documentación automática con Swagger, validación con Pydantic.
**Detalle:** Ver reunión del 06/06/2026 en `docs/reuniones/`.

## Frontend: HTML + CSS + JavaScript vanilla (separado) ✅ *(decidido)*

**Arquitectura:** Frontend separado del backend (no SSR).
**Por qué:** Complementa Programación Web 2, refuerza conceptos de API fetch, JSON, CORS.
**Detalle:** Ver reunión del 06/06/2026 en `docs/reuniones/`.
