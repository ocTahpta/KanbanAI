# Manual Técnico - KanbanAI

Este documento proporciona una visión general técnica de la arquitectura, configuración y personalización del proyecto KanbanAI. Está dirigido a desarrolladores y administradores del sistema.

## 1. Arquitectura del Sistema

KanbanAI utiliza una arquitectura moderna de tres capas, separando el backend, el frontend y la base de datos para garantizar escalabilidad y mantenimiento modular.

- **Frontend:** Single Page Application (SPA) desarrollada en **React**, construida con **Vite**. El estado local y las peticiones a la API se manejan con `axios` a través de custom hooks (`useTasks`, `useProjects`). Para el drag-and-drop del tablero se utiliza `@hello-pangea/dnd`.
- **Backend:** API RESTful construida con **FastAPI** (Python). Utiliza inyección de dependencias para el manejo de sesiones de base de datos y validación de autenticación JWT (OAuth2). 
- **Base de Datos:** **PostgreSQL**. Interactúa con el backend a través de **SQLAlchemy** (ORM). Las migraciones de esquemas son gestionadas por **Alembic**.

## 2. Esquema de la Base de Datos

La base de datos relacional se compone de las siguientes tablas principales:

- `users`: Gestiona autenticación y roles (`student`, `professor`, `guest`).
- `projects`: Entidad principal que agrupa columnas y tareas.
- `project_members`: Tabla intermedia para la relación muchos-a-muchos entre usuarios y proyectos.
- `columns`: Estados del flujo Kanban (Pendiente, En Progreso, En Revisión, Finalizada).
- `tasks`: Entidad central. Posee título, descripción, prioridad y llaves foráneas a la columna y proyecto.
- `task_history`: Registra cambios atómicos sobre las tareas (Auditoría / Tracking) almacenando `campo`, `valor_anterior`, y `valor_nuevo`.

## 3. Pruebas Automatizadas (Testing)

El backend de KanbanAI incluye pruebas automatizadas (E2E y de Integración) escritas en `pytest`.

### Ejecutar las Pruebas
1. Asegúrate de tener tu entorno virtual activo.
2. Posiciónate en el directorio `backend/`.
3. Ejecuta:
   ```bash
   pytest app/tests/ -v
   ```
*Nota: Los tests están configurados para usar una base de datos `SQLite` en memoria gracias a las fixtures de `conftest.py`, por lo cual no sobrescriben ni alteran tu base de datos PostgreSQL de desarrollo.*

## 4. Evolución del Módulo de Inteligencia Artificial

Actualmente, el módulo de Inteligencia Artificial (ubicado en `backend/app/services/ai_service.py`) funciona como un **Mock**. 
Simula la latencia de un LLM real y utiliza una lógica basada en palabras clave para retornar tareas predefinidas en formato JSON. 

El módulo fue diseñado bajo el principio de Inversión de Dependencias (la interfaz de entrada y salida ya está estructurada y validada por Pydantic). 

### ¿Cómo integrar una IA real (Ej: OpenAI u Ollama)?

Para pasar de la versión Mock a una versión en producción, debes modificar únicamente la función `analyze_text_for_tasks` en `ai_service.py`:

```python
# Ejemplo de reemplazo en ai_service.py usando OpenAI
import openai
from app.config import settings

openai.api_key = settings.OPENAI_API_KEY

def analyze_text_for_tasks(text: str) -> dict:
    prompt = f"""
    Analiza el siguiente requerimiento: "{text}".
    Genera un listado de tareas en formato JSON estricto con la siguiente estructura:
    [
        {{"title": "Título", "description": "Desc corta", "priority": "high/medium/low"}}
    ]
    """
    
    response = openai.ChatCompletion.create(
        model="gpt-3.5-turbo",
        messages=[{"role": "user", "content": prompt}]
    )
    
    import json
    return {"suggestions": json.loads(response.choices[0].message.content)}
```
*El frontend (`AiPanel.jsx`) no requerirá ningún cambio, ya que está preparado para consumir esta estructura estándar.*
