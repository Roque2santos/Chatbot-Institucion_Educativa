# Decisión: Motor de IA

**Fecha:** 06/06/2026
**Asistentes:** Dosantos, Roque Hernan — Hernández, Daniel Sebastián

## Decisión tomada

✅ **Elegido: LM Studio** (modelo local)

## Opciones consideradas

| Opción | Motivo del descarte |
|--------|---------------------|
| OpenAI API | Costo recurrente, requiere internet, datos viajan a terceros. Para un proyecto académico es innecesario. |

## Fundamentos

- LM Studio es gratuito y ya está instalado.
- No requiere conexión a internet para funcionar.
- Los datos de consultas académicas se quedan en la máquina local.
- Para el alcance del proyecto (consultas académicas, horarios, correlatividades) un modelo local rinde perfectamente.

## Impacto en la arquitectura

- El módulo de IA se conectará a la API local de LM Studio (`localhost:1234` por defecto).
- El backend hará peticiones HTTP al servidor de LM Studio.
- Las respuestas del modelo se procesarán y cachearán cuando sea posible.
