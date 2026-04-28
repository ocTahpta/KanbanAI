# KanbanAI — Lista de Tareas por Fases

## Fase 1 — Infraestructura Base [x]
- [x] Crear estructura de carpetas del proyecto
- [x] Configurar `docker-compose.yml` (PostgreSQL)
- [x] Crear `requirements.txt` (corregido para Python 3.13)
- [x] Crear `.env.example` y `.env` de desarrollo
- [x] Crear `app/config.py` (Settings con pydantic-settings v2)
- [x] Crear `app/database.py` (SQLAlchemy engine + SessionLocal)
- [x] Crear `app/main.py` (FastAPI base + CORS + health endpoints)
- [x] Crear `app/core/security.py` (hash + JWT)
- [x] Crear `app/core/exceptions.py` (errores HTTP personalizados)
- [x] Crear `app/core/dependencies.py` (OAuth2 stub)
- [x] Crear `app/utils/pagination.py`
- [x] Configurar Alembic (`alembic.ini` + `alembic/env.py`)
- [x] Verificar que FastAPI levanta → GET / retorna 200 OK ✅

## Fase 2 — Modelos y Migraciones [x]
- [x] Modelo `User`
- [x] Modelo `Project` + `ProjectMember`
- [x] Modelo `Column`
- [x] Modelo `Task` + `TaskAssignment`
- [x] Modelo `TaskHistory`
- [x] Modelo `Notification`
- [x] Primera migración Alembic
- [x] Verificar tablas en PostgreSQL

## Fase 3 — Autenticación y Roles [x]
- [x] Schema Pydantic: `UserCreate`, `UserRead`, `Token`
- [x] `auth_service.py`: registro, login
- [x] Router `auth.py`: POST /auth/register, POST /auth/login
- [x] `dependencies.py`: `get_current_user()` completo
- [x] Middleware de permisos por rol
- [x] Prueba manual con /docs

## Fase 4 — Proyectos y Columnas [x]
- [x] Schemas: `ProjectCreate`, `ProjectRead`, `ColumnRead`
- [x] `project_service.py`: CRUD proyectos + gestión de miembros
- [x] Router `projects.py` + `columns.py`
- [x] Columnas fijas creadas automáticamente al crear proyecto
- [x] Prueba manual con /docs

## Fase 5 — Tareas (CRUD + Asignación) [x]
- [x] Schemas: `TaskCreate`, `TaskUpdate`, `TaskRead`
- [x] `task_service.py`: CRUD tareas + asignación + mover columna
- [x] Router `tasks.py`
- [x] Prueba manual con /docs

## Fase 6 — Historial de Cambios [x]
- [x] `history_service.py`: registro automático en task_history
- [x] Integrar historial en task_service (interceptar cambios)
- [x] Router `history.py`: GET /tasks/{id}/history
- [x] Prueba manual con /docs

## Fase 7 — Notificaciones Internas [x]
- [x] `notification_service.py`: crear y consultar notificaciones
- [x] Router `notifications.py`: GET + PATCH (marcar leída)
- [x] Conectar notificaciones a eventos: asignación, vencimiento
- [x] Prueba manual con /docs

## Fase 8 — Frontend Base [x]
- [x] Setup Vite + React
- [x] Variables CSS globales + reset
- [x] Configurar React Router
- [x] Configurar Axios client con interceptors JWT
- [x] AuthContext + NotificationContext
- [x] Hooks: useAuth, useProjects, useTasks

## Fase 9 — Auth Frontend [x]
- [x] LoginPage + RegisterPage
- [x] Guards de ruta (PrivateRoute)
- [x] Integrar con endpoints /auth/*

## Fase 10 — Dashboard y Kanban [x]
- [x] DashboardPage: lista de proyectos
- [x] ProjectPage: tablero Kanban
- [x] KanbanBoard + KanbanColumn + TaskCard
- [x] Drag & drop con @hello-pangea/dnd
- [x] TaskModal: crear/editar tarea
- [x] TaskHistory: historial por tarea

## Fase 11 — Módulo de IA [x]
- [x] `ai_service.py`: mock con lógica real de análisis
- [x] Router `ai.py`: POST /ai/analyze, /ai/summarize
- [x] AiPanel en frontend
- [x] Integrar con tablero Kanban

## Fase 12 — Pruebas [x]
- [x] `conftest.py` con fixtures de BD y cliente de prueba
- [x] `test_auth.py`
- [x] `test_projects.py`
- [x] `test_tasks.py`
- [x] `test_ai.py`

## Fase 13 — Documentación [x]
- [x] README.md (instalación y uso rápido)
- [x] `docs/user_manual.md`
- [x] `docs/technical_manual.md`
