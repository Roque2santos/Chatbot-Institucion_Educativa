# 🎓 Asistente Inteligente para Gestión Académica Universitaria

**Chatbot conversacional con IA** para automatizar consultas académicas, guiar procesos de inscripción y brindar soporte administrativo en instituciones educativas.

## 📋 Datos del Proyecto

| Campo | Detalle |
|-------|---------|
| **Materia** | Inteligencia Artificial Aplicada al Desarrollo de Software |
| **Profesora** | Coronel, Miriam |
| **Alumnos** | Dosantos, Roque Hernan — Hernández, Daniel Sebastián |
| **Año** | 2026 |

## 🧠 Stack Tecnológico

| Capa | Tecnología | Estado |
|------|-----------|--------|
| **Frontend** | HTML + CSS + JavaScript vanilla (separado) | ✅ Decidido |
| **Backend** | Python — FastAPI | ✅ Decidido |
| **Motor de IA** | LM Studio (local) | ✅ Decidido |
| **Base de datos** | MySQL | ✅ Decidido |
| **Control de versiones** | Git + GitHub | Pendiente |

## 🏗️ Arquitectura General

```
[Navegador]                  [Servidor]                 [Servicios]
    │                            │
    │  fetch("/api/chat")        │
    ├───────────────────────────→│
    │                            ├─────→ LM Studio (IA local)
    │                            ├─────→ MySQL (BD)
    │                            │
    │  ←─── Respuesta JSON ─────┤
    │                            │
```

Frontend y backend son **proyectos independientes** que se comunican mediante JSON.

## 📂 Estructura del Proyecto

```
/
├── README.md                  ← Este archivo
├── docs/                      ← Documentación del proyecto
│   ├── lineamientos/          ← Decisiones de arquitectura y stack
│   ├── teoria/                ← Material teórico (numerado por orden)
│   └── reuniones/             ← Minutas de decisiones
├── backend/                   ← FastAPI + Python
│   ├── main.py
│   ├── routers/
│   ├── models/
│   └── ...
├── frontend/                  ← HTML + CSS + JS (proyecto separado)
│   ├── index.html
│   ├── css/
│   └── js/
└── database/                  ← Scripts SQL
```

## 🎯 Estado del Proyecto

- [x] Definir Motor de IA → LM Studio
- [x] Definir Backend → FastAPI
- [x] Definir Frontend → HTML+CSS+JS (separado)
- [ ] Definir estructura de proyecto y entorno
- [ ] Diseñar modelo de datos definitivo
- [ ] Elegir modelo de LM Studio
- [ ] Configurar entorno de desarrollo
- [ ] Implementar MVP funcional

---

*Proyecto Final Integrador 2026 — Instituto Universitario*
