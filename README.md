# KanbanAI

KanbanAI es una plataforma académica de gestión de proyectos ágiles. Combina la visualización tradicional de tableros Kanban con un **motor heurístico avanzado de Scrum Master** y un **asistente de Inteligencia Artificial** para ayudar a equipos a identificar cuellos de botella, mitigar riesgos y automatizar la creación inicial de tareas de manera inteligente.

## Tecnologías Usadas

El sistema está construido bajo un enfoque de arquitectura Cliente-Servidor (REST API) de tres capas:

**Frontend:**
- React 18
- Vite
- React Router DOM
- Axios (con interceptores JWT)
- `@hello-pangea/dnd` (para funcionalidad Drag & Drop)
- CSS (diseño responsivo y dinámico)

**Backend:**
- Python 3.9+
- FastAPI (framework asíncrono y de alto rendimiento)
- SQLAlchemy (ORM)
- Alembic (Gestión de migraciones)
- Pydantic (Validación de datos y DTOs)
- Passlib & Python-jose (Autenticación y tokens JWT)

**IA e Integraciones:**
- Google Gemini API (`google-generativeai`)

## Instalación Paso a Paso

1. **Clonar el repositorio:**
   ```bash
   git clone <url-del-repositorio>
   cd KanbanAi-main
   ```

2. **Configuración del Backend:**
   ```bash
   cd backend
   python -m venv venv
   source venv/bin/activate  # En Windows: venv\Scripts\activate
   pip install -r requirements.txt
   alembic upgrade head      # Aplicar migraciones de la base de datos
   ```

3. **Configuración del Frontend:**
   ```bash
   cd ../frontend
   npm install
   ```

## Variables de Entorno

Debes crear dos archivos `.env` independientes:

**En `backend/.env`:**
```ini
GEMINI_API_KEY=tu_api_key_de_google_aqui
# Configuración adicional de base de datos o JWT Secret Key según config.py
```

**En `frontend/.env`:**
```ini
VITE_API_URL=http://localhost:8000/api/v1
```

## Ejecución del Sistema

Para levantar el entorno de desarrollo completo, necesitas ejecutar ambos servicios.

**Ejecutar Backend:**
```bash
cd backend
source venv/bin/activate # (o venv\Scripts\activate)
uvicorn app.main:app --reload
```
*La documentación automática (Swagger UI) estará disponible en `http://localhost:8000/docs`.*

**Ejecutar Frontend:**
```bash
cd frontend
npm run dev
```
*La interfaz estará disponible en `http://localhost:5173`.*

## Uso de la IA

KanbanAI incorpora Inteligencia Artificial (Google Gemini) para agilizar la fase de planificación. Al ingresar un requerimiento en lenguaje natural (ej. *"Necesito un módulo de login seguro"*), la IA actúa como un Scrum Master generando de 4 a 7 tareas estructuradas (análisis, diseño, desarrollo, pruebas), asegurando consistencia metodológica. Si la API falla, el sistema cuenta con un fallback interno de alta disponibilidad.

## Estructura del Proyecto

```text
KanbanAi-main/
├── backend/                  # Servidor de aplicaciones y API REST
│   ├── app/
│   │   ├── core/             # Configuraciones principales
│   │   ├── models/           # Entidades de Base de Datos (SQLAlchemy)
│   │   ├── routers/          # Controladores HTTP por dominio
│   │   ├── schemas/          # Validadores de datos (Pydantic)
│   │   ├── services/         # Lógica de negocio e integraciones de IA
│   │   ├── tests/            # Pruebas automatizadas
│   │   ├── utils/            # Funciones auxiliares
│   │   └── main.py           # Entrypoint de FastAPI
│   ├── alembic/              # Migraciones
│   └── requirements.txt      # Dependencias de Python
├── frontend/                 # Interfaz de usuario SPA
│   ├── src/
│   │   ├── api/              # Cliente HTTP (Axios)
│   │   ├── components/       # Componentes reutilizables de React
│   │   ├── context/          # Manejo de estado global
│   │   ├── hooks/            # Custom hooks
│   │   └── pages/            # Vistas principales
│   ├── package.json          # Dependencias de Node.js
│   └── vite.config.js        # Configuración del bundler
└── docs/                     # Documentación técnica y funcional
```
