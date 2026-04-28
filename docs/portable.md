# KanbanAI — Guía de Portabilidad y Configuración

Esta guía explica cómo trasladar este proyecto a un nuevo dispositivo y ponerlo en marcha rápidamente.

## 📋 Requisitos Previos

Asegúrate de tener instalado lo siguiente:
1. **Python 3.11+** (recomendado 3.13)
2. **Docker Desktop** (para la base de datos y opcionalmente el frontend)
3. **Node.js 20+** (opcional, si prefieres correr el frontend nativamente)

---

## 🚀 Pasos para el Montaje

### 1. Clonar y Configurar Entorno
Copia la carpeta del proyecto en el nuevo dispositivo.
Crea los archivos `.env` (basados en `.env.example`) tanto en la raíz como en `/backend`.

### 2. Levantar la Base de Datos y Frontend (Docker)
Desde la raíz del proyecto, ejecuta:
```bash
docker compose up -d
```
Esto levantará:
- **PostgreSQL**: Puerto 5432.
- **Frontend (React)**: Puerto 5173.

### 3. Configurar el Backend (Nativo)
Si prefieres correr el backend nativamente para desarrollo rápido:
```bash
cd backend
python -m venv .venv
.\.venv\Scripts\activate  # Windows
pip install -r requirements.txt
```

Ejecuta las migraciones de la base de datos:
```bash
alembic upgrade head
```

Inicia el servidor:
```bash
uvicorn app.main:app --reload --port 8001
```

---

## 🛠️ Cómo Probar el Proyecto

1. **Backend API Docs**: Visita `http://localhost:8001/docs` para ver Swagger.
2. **Frontend App**: Visita `http://localhost:5173`.
   - Regístrate como un nuevo usuario.
   - Inicia sesión.
   - Crea un proyecto.
   - Entra al proyecto y prueba el tablero Kanban (arrastrar y soltar tareas).

---

## ⏩ Siguientes Pasos (Fase 11+)

1. **Módulo de IA**:
   - Implementar `ai_service.py` para analizar el tablero.
   - Integrar un panel lateral en el frontend que muestre sugerencias inteligentes.
2. **Perfeccionamiento UI**:
   - Agregar modales para edición detallada de tareas.
   - Implementar el historial de cambios visual en cada tarjeta.
3. **Notificaciones**:
   - Implementar el "campanita" de notificaciones en el frontend.
