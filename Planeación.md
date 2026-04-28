# KanbanAi
# KanbanAI — Plataforma Académica de Gestión de Proyectos con IA Asistiva

## 1. Entendimiento del Proyecto

**Problema a resolver:** Los estudiantes y profesores en entornos académicos carecen de una herramienta de gestión de proyectos adaptada a sus roles y necesidades, con visibilidad del progreso, historial de cambios y apoyo inteligente no invasivo.

**Propuesta de valor:**
- Tableros Kanban colaborativos por proyecto
- Roles diferenciados (Estudiante, Profesor, Invitado) con permisos claros
- Historial de cambios auditables por tarea
- IA asistiva que ayuda a priorizar, resumir y detectar riesgos — sin tomar decisiones automáticas
- Notificaciones internas para mantenerse al día

**Principio rector:** *Legibilidad y mantenibilidad primero. La IA ayuda, el humano decide.*

---

## 2. Alcance del MVP

### ✅ Incluido en el MVP

| Área | Funcionalidades |
|------|-----------------|
| Auth | Registro, login, logout con JWT |
| Roles | Estudiante, Profesor, Invitado con permisos diferenciados |
| Proyectos | CRUD completo, asociar miembros al proyecto |
| Kanban | 4 columnas fijas: Pendiente → En Progreso → En Revisión → Finalizada |
| Tareas | CRUD, asignación, prioridad (Alta/Media/Baja), fecha límite |
| Historial | Registro automático de cada cambio relevante en una tarea |
| Notificaciones | Internas (sin email), marcables como leídas |
| IA Asistiva | Resumen de avance, alertas de riesgo, sugerencias de prioridad |
| Docs | README, manual de usuario, manual técnico |

### ❌ Fuera del MVP (mejoras futuras)

- Email / push notifications
- Attachments (archivos adjuntos)
- Subcolunas o tableros personalizables
- Integración con calendarios externos
- IA con memoria a largo plazo / agentes autónomos

---

## 3. Arquitectura Propuesta

```
┌─────────────────────────────────────────────────────────────┐
│                        CLIENTE                              │
│                  React + Vite (SPA)                         │
│           React Context / Axios / React DnD                 │
└──────────────────────┬──────────────────────────────────────┘
                       │ HTTP/REST (JSON)
┌──────────────────────▼──────────────────────────────────────┐
│                    BACKEND API                              │
│                FastAPI (Python 3.11+)                       │
│         Routers / Services / Schemas / Models               │
│              Autenticación JWT (python-jose)                │
└──────────┬─────────────────────────┬───────────────────────┘
           │ SQLAlchemy ORM          │ HTTP interno
┌──────────▼──────────┐   ┌──────────▼──────────────────────┐
│    PostgreSQL DB     │   │     Servicio de IA Asistiva     │
│  (tablas, índices,   │   │  (FastAPI separado o módulo     │
│   migraciones con    │   │   integrado — llama OpenAI      │
│     Alembic)         │   │   API o modelo local ligero)    │
└──────────────────────┘   └──────────────────────────────────┘
```

### Decisiones de Arquitectura

| Decisión | Elección | Razón |
|----------|----------|-------|
| API Style | REST | Más simple y familiar para académicos |
| Auth | JWT stateless | Sin sesiones del servidor; escalable |
| ORM | SQLAlchemy + Alembic | Estándar Python, migraciones controladas |
| IA | Módulo interno con llamadas a OpenAI API | Sin complejidad adicional de microservicio |
| Estilos | CSS Modules + variables CSS | Simple, sin dependencias extra |
| Estado | React Context + hooks | Suficiente para este scope; sin Redux |

---

## 4. Modelo de Datos

### Entidades y Relaciones

```
users ──< project_members >── projects
                                  │
                              boards (1:1 con project)
                                  │
                              columns (1:N — las 4 columnas fijas)
                                  │
                              tasks ──< task_assignments >── users
                                  │
                              task_history (audit log)
                                  │
                              notifications ──> users
```

### Esquema de Tablas

#### `users`
| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID PK | Identificador único |
| name | VARCHAR(100) | Nombre completo |
| email | VARCHAR(150) UNIQUE | Email de login |
| hashed_password | TEXT | Contraseña hasheada con bcrypt |
| role | ENUM | `student` / `professor` / `guest` |
| is_active | BOOLEAN | Soft delete / desactivación |
| created_at | TIMESTAMP | Fecha de creación |

#### `projects`
| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID PK | Identificador único |
| name | VARCHAR(200) | Nombre del proyecto |
| description | TEXT | Descripción opcional |
| owner_id | UUID FK → users | Creador del proyecto |
| created_at | TIMESTAMP | Fecha de creación |
| updated_at | TIMESTAMP | Última modificación |

#### `project_members`
| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID PK | — |
| project_id | UUID FK → projects | — |
| user_id | UUID FK → users | — |
| role_in_project | ENUM | `owner` / `member` / `viewer` |
| joined_at | TIMESTAMP | — |

#### `columns`
| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID PK | — |
| project_id | UUID FK → projects | — |
| name | VARCHAR(100) | "Pendiente", "En progreso", etc. |
| order | INTEGER | Orden de visualización |

#### `tasks`
| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID PK | — |
| project_id | UUID FK → projects | — |
| column_id | UUID FK → columns | Columna actual |
| title | VARCHAR(300) | Título de la tarea |
| description | TEXT | Descripción detallada |
| priority | ENUM | `low` / `medium` / `high` |
| due_date | DATE | Fecha límite |
| created_by | UUID FK → users | Creador |
| created_at | TIMESTAMP | — |
| updated_at | TIMESTAMP | — |

#### `task_assignments`
| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID PK | — |
| task_id | UUID FK → tasks | — |
| user_id | UUID FK → users | Usuario asignado |
| assigned_at | TIMESTAMP | — |
| assigned_by | UUID FK → users | Quién asignó |

#### `task_history`
| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID PK | — |
| task_id | UUID FK → tasks | Tarea afectada |
| changed_by | UUID FK → users | Usuario que hizo el cambio |
| field_name | VARCHAR(100) | Campo que cambió (ej: "column_id") |
| old_value | TEXT | Valor anterior (serializado) |
| new_value | TEXT | Valor nuevo (serializado) |
| changed_at | TIMESTAMP | Cuándo ocurrió |

#### `notifications`
| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID PK | — |
| user_id | UUID FK → users | Destinatario |
| type | VARCHAR(50) | "task_assigned", "due_soon", "ai_alert", etc. |
| title | VARCHAR(200) | Título breve |
| message | TEXT | Contenido de la notificación |
| is_read | BOOLEAN | False por defecto |
| related_task_id | UUID FK → tasks (nullable) | Referencia opcional |
| created_at | TIMESTAMP | — |

---

## 5. Estructura de Carpetas

```
kanbanai/
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py                  # Entrada de FastAPI, registro de routers
│   │   ├── config.py                # Settings desde .env (pydantic-settings)
│   │   ├── database.py              # Engine y SessionLocal de SQLAlchemy
│   │   ├── models/                  # Modelos SQLAlchemy (tablas)
│   │   │   ├── __init__.py
│   │   │   ├── user.py
│   │   │   ├── project.py
│   │   │   ├── column.py
│   │   │   ├── task.py
│   │   │   ├── task_history.py
│   │   │   └── notification.py
│   │   ├── schemas/                 # Pydantic schemas (request/response)
│   │   │   ├── __init__.py
│   │   │   ├── user.py
│   │   │   ├── project.py
│   │   │   ├── task.py
│   │   │   ├── column.py
│   │   │   └── notification.py
│   │   ├── routers/                 # Rutas de la API
│   │   │   ├── __init__.py
│   │   │   ├── auth.py              # POST /auth/login, /auth/register
│   │   │   ├── users.py             # GET/PATCH /users/me, /users/{id}
│   │   │   ├── projects.py          # CRUD /projects
│   │   │   ├── tasks.py             # CRUD /projects/{id}/tasks
│   │   │   ├── columns.py           # GET /projects/{id}/columns
│   │   │   ├── history.py           # GET /tasks/{id}/history
│   │   │   ├── notifications.py     # GET/PATCH /notifications
│   │   │   └── ai.py                # POST /ai/analyze, /ai/summarize
│   │   ├── services/                # Lógica de negocio
│   │   │   ├── __init__.py
│   │   │   ├── auth_service.py
│   │   │   ├── project_service.py
│   │   │   ├── task_service.py
│   │   │   ├── history_service.py
│   │   │   ├── notification_service.py
│   │   │   └── ai_service.py
│   │   ├── core/
│   │   │   ├── __init__.py
│   │   │   ├── security.py          # Hashing y JWT
│   │   │   ├── dependencies.py      # get_current_user, get_db, permisos
│   │   │   └── exceptions.py        # Errores personalizados HTTP
│   │   └── utils/
│   │       ├── __init__.py
│   │       └── pagination.py        # Helpers reutilizables
│   ├── alembic/                     # Migraciones de base de datos
│   │   ├── env.py
│   │   ├── script.py.mako
│   │   └── versions/
│   ├── tests/
│   │   ├── __init__.py
│   │   ├── conftest.py              # Fixtures compartidos
│   │   ├── test_auth.py
│   │   ├── test_projects.py
│   │   ├── test_tasks.py
│   │   └── test_ai.py
│   ├── alembic.ini
│   ├── requirements.txt
│   └── .env.example
│
├── frontend/
│   ├── public/
│   │   └── favicon.ico
│   ├── src/
│   │   ├── main.jsx                 # Entry point React
│   │   ├── App.jsx                  # Router principal
│   │   ├── index.css                # Variables CSS globales + reset
│   │   ├── api/                     # Llamadas HTTP (axios)
│   │   │   ├── client.js            # Axios instance con interceptors
│   │   │   ├── auth.js
│   │   │   ├── projects.js
│   │   │   ├── tasks.js
│   │   │   ├── notifications.js
│   │   │   └── ai.js
│   │   ├── context/                 # Estado global con React Context
│   │   │   ├── AuthContext.jsx
│   │   │   └── NotificationContext.jsx
│   │   ├── hooks/                   # Hooks reutilizables
│   │   │   ├── useAuth.js
│   │   │   ├── useProjects.js
│   │   │   └── useTasks.js
│   │   ├── pages/                   # Páginas/rutas principales
│   │   │   ├── LoginPage.jsx
│   │   │   ├── RegisterPage.jsx
│   │   │   ├── DashboardPage.jsx
│   │   │   ├── ProjectPage.jsx      # El tablero Kanban
│   │   │   └── NotFoundPage.jsx
│   │   ├── components/              # Componentes reutilizables
│   │   │   ├── layout/
│   │   │   │   ├── Navbar.jsx
│   │   │   │   └── Sidebar.jsx
│   │   │   ├── kanban/
│   │   │   │   ├── KanbanBoard.jsx
│   │   │   │   ├── KanbanColumn.jsx
│   │   │   │   └── TaskCard.jsx
│   │   │   ├── tasks/
│   │   │   │   ├── TaskModal.jsx    # Crear/editar tarea
│   │   │   │   └── TaskHistory.jsx
│   │   │   ├── ai/
│   │   │   │   └── AiPanel.jsx     # Panel lateral de IA
│   │   │   ├── notifications/
│   │   │   │   └── NotificationBell.jsx
│   │   │   └── ui/                 # Componentes base (Button, Badge, etc.)
│   │   │       ├── Button.jsx
│   │   │       ├── Badge.jsx
│   │   │       ├── Modal.jsx
│   │   │       └── Spinner.jsx
│   │   └── styles/                 # CSS por módulo/componente
│   │       ├── kanban.css
│   │       ├── tasks.css
│   │       └── auth.css
│   ├── index.html
│   ├── vite.config.js
│   └── package.json
│
├── docs/
│   ├── README.md                   # Instalación y uso rápido
│   ├── user_manual.md              # Manual para el usuario final
│   └── technical_manual.md        # Manual técnico
│
├── docker-compose.yml              # PostgreSQL + backend + frontend
└── .gitignore
```

---

## 6. Plan de Implementación por Fases

| Fase | Nombre | Contenido principal | Dependencias |
|------|--------|---------------------|--------------|
| **1** | Infraestructura base | Setup PostgreSQL, FastAPI, Alembic, variables de entorno | — |
| **2** | Modelos y migraciones | Todos los modelos SQLAlchemy + migración inicial | Fase 1 |
| **3** | Autenticación y roles | Registro, login, JWT, middleware de permisos | Fase 2 |
| **4** | Proyectos y columnas | CRUD proyectos, columnas fijas por proyecto | Fase 3 |
| **5** | Tareas (CRUD + asignación) | CRUD tareas, prioridad, fecha límite, asignar miembros | Fase 4 |
| **6** | Historial de cambios | Registro automático en task_history ante cada cambio | Fase 5 |
| **7** | Notificaciones internas | Crear, listar y marcar notificaciones | Fase 6 |
| **8** | Frontend base | Setup Vite + React, rutas, contextos, estilos globales | — |
| **9** | Auth frontend | Pantallas de login/registro, guards de ruta | Fase 8 |
| **10** | Dashboard y Kanban | Lista de proyectos, tablero con drag & drop | Fases 8, 4, 5 |
| **11** | Módulo de IA | ai_service, panel AiPanel, endpoints /ai/* | Fases 5, 6 |
| **12** | Pruebas | Tests unitarios e integración (pytest + HTTPX) | Fases 3-7 |
| **13** | Documentación | README, manual usuario, manual técnico | Todo |



