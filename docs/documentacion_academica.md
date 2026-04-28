# Documentación del Proyecto KanbanAI

Esta documentación ha sido generada basándose exhaustivamente en el código fuente actual del proyecto KanbanAI, cumpliendo con la rúbrica académica de arquitectura, modularidad e integración de IA.

---

## 1. Documento de Arquitectura

### 1.1. Diagrama Lógico
La aplicación sigue un modelo de arquitectura **Cliente-Servidor (REST API)** de tres capas, que se puede describir lógicamente de la siguiente manera:

1.  **Capa de Presentación (Frontend):** Aplicación de Página Única (SPA) construida con React, que interactúa con el usuario y renderiza las interfaces de forma dinámica.
2.  **Capa de Negocio y Control (Backend):** Servidor API REST construido con FastAPI. Actúa como el orquestador principal, validando reglas de negocio, manejando la autenticación (JWT) y comunicándose de forma asíncrona con servicios externos (Google Gemini).
3.  **Capa de Persistencia (Base de Datos):** Gestionada a través de SQLAlchemy (ORM) para asegurar la independencia del motor de base de datos relacional (ej. SQLite o PostgreSQL).

### 1.2. Componentes Principales
*   **Frontend (Vite + React 18):**
    *   `react-router-dom`: Gestión de navegación interna y rutas protegidas.
    *   `axios`: Cliente HTTP configurado con interceptores para inyección automática de tokens JWT (`api/client.js`).
    *   `@hello-pangea/dnd`: Librería para habilitar la interacción *drag and drop* en el tablero Kanban.
*   **Backend (FastAPI):**
    *   `Routers`: Controladores HTTP expuestos (ej. `/projects`, `/tasks`, `/ai`, `/auth`, `/history`, `/notifications`, `/invitations`).
    *   `Services`: Capa de lógica de negocio pura (ej. `ai_service.py` y `project_service.py`) desacoplada de la interfaz HTTP.
    *   `Schemas`: Modelos Pydantic para la validación estricta de datos de entrada/salida (DTOs).
    *   `Models`: Modelos SQLAlchemy (`User`, `Project`, `Column`, `Task`, `TaskHistory`, `Notification`) que mapean las entidades a la base de datos.
*   **Integración Externa:** `google-generativeai` para interactuar con la API de Gemini de Google.

### 1.3. Flujo de Datos
1.  **Petición Frontend:** El usuario realiza una acción (ej. mover una tarjeta). El frontend dispara un evento Axios asíncrono con un token Bearer.
2.  **Validación Backend:** FastAPI recibe la petición, un middleware/dependencia verifica el token JWT y Pydantic valida que la estructura JSON de la petición sea correcta (tipos de datos, campos requeridos).
3.  **Lógica y Persistencia:** El `router` delega la acción a un `service`. El servicio procesa la acción y actualiza el estado a través de SQLAlchemy. Se generan eventos secundarios (ej. registro en historial de tareas, emisión de notificaciones).
4.  **Respuesta:** El backend retorna el estado actualizado en formato JSON, y el frontend reactualiza el estado global de la aplicación (Context/Hooks) para renderizar el nuevo tablero.

### 1.4. Decisiones de Diseño Críticas
*   **Inyección de Dependencias:** El backend usa el contenedor nativo de FastAPI para la inyección de la sesión de base de datos (`SessionLocal`), lo que facilita la escalabilidad y las pruebas unitarias.
*   **Desacoplamiento de Lógica Heurística e IA:** Toda la lógica inteligente está aislada en `ai_service.py`. Esto previene que los controladores se sobrecarguen y permite evolucionar el motor de recomendación sin modificar la API expuesta.

---

## 2. Manual Técnico

### 2.1. Estructura del Proyecto
El proyecto sigue una estructura mono-repositorio dividida lógicamente:
*   `/frontend`: Código de la interfaz de usuario.
*   `/backend/app`: Núcleo del servidor.
    *   `/routers`: Endpoints clasificados por dominio.
    *   `/services`: Casos de uso e integraciones.
    *   `/models`: Entidades ORM.
    *   `/schemas`: Validadores Pydantic.
    *   `/tests`: Batería de pruebas automatizadas con pytest.
    *   `/alembic`: Control de migraciones de la base de datos.

### 2.2. Configuración del Entorno
**Backend (`.env` requerido en la raíz de `/backend`):**
*   `GEMINI_API_KEY`: Clave de acceso a la API de Google.
*   Variables de base de datos (dependiendo de la configuración en `config.py`).
*   Claves de encriptación JWT y parámetros de expiración.

**Frontend (`.env` requerido en `/frontend`):**
*   `VITE_API_URL`: Apunta a la URL base del backend (por defecto: `http://localhost:8000/api/v1`).

### 2.3. Despliegue Local
1.  **Backend:**
    ```bash
    cd backend
    python -m venv venv
    source venv/bin/activate  # o venv\Scripts\activate en Windows
    pip install -r requirements.txt
    alembic upgrade head      # Aplicar migraciones
    uvicorn app.main:app --reload
    ```
2.  **Frontend:**
    ```bash
    cd frontend
    npm install
    npm run dev
    ```

---

## 3. Manual de Usuario

### 3.1. Objetivo del Sistema
KanbanAI es una plataforma académica de gestión de proyectos ágiles. Combina la visualización tradicional de tableros Kanban con un **motor heurístico de Scrum Master** y un **asistente de Inteligencia Artificial** para identificar cuellos de botella, riesgos y automatizar la creación de tareas.

### 3.2. Roles y Permisos
*   **Estudiante / Miembro:** Puede interactuar con las tareas, moverlas entre columnas y recibir notificaciones.
*   **Profesor:** Tiene la capacidad de agregar observaciones a las tareas, las cuales generan notificaciones exclusivas para el estudiante.
*   **Invitado:** Modo de solo lectura o acceso restringido.

### 3.3. Uso del Tablero Kanban
1.  **Crear Proyecto:** En el panel principal, define el nombre y descripción del proyecto.
2.  **Gestión de Columnas:** Configura el flujo de trabajo (Ej: *Backlog*, *In Progress*, *Done*). Puedes establecer un **Límite WIP (Work In Progress)** para restringir cuántas tareas simultáneas puede soportar una columna.
3.  **Movimiento de Tareas:** Simplemente arrastra y suelta (Drag & Drop) las tarjetas entre las columnas.

### 3.4. Motor de Alertas e Inteligencia (Scrum Master AI)
El sistema analizará el tablero en tiempo real y mostrará notificaciones estructuradas:
*   🔴 **Alertas de Peligro (Danger):** Tareas vencidas, violaciones al límite WIP o tareas críticas próximas a vencer. Requieren acción inmediata.
*   🟡 **Alertas de Advertencia (Warning):** Cuellos de botella inminentes, tareas estancadas por más de 5 días, backlog inflado o sobrecarga individual de un miembro del equipo.
*   ℹ️ **Recomendaciones (Info):** Sugerencias para optimizar el flujo, como asignar responsables a tareas huérfanas.

**Ejemplo de uso real:** Si un equipo mueve 6 tareas a "In Progress" y el límite WIP es de 4, el motor heurístico bloqueará conceptualmente el tablero mostrando una alerta roja: *"⛔ 'In Progress' supera su límite WIP: 6/4 tareas. URGENTE: terminar tareas antes de iniciar nuevas."*

---

## 4. Documento de Uso de IA

### 4.1. Justificación de la IA (Gemini)
La Inteligencia Artificial se utiliza específicamente para transformar requerimientos de usuario en lenguaje natural (ej. *"Necesito un módulo de login seguro"*) en un conjunto estructurado y lógico de tareas accionables para el tablero Kanban. Esto agiliza la fase de planificación del proyecto y promueve prácticas ágiles estandarizadas.

### 4.2. Algoritmo y Lógica de Implementación
El módulo de IA se encuentra en `backend/app/services/ai_service.py`. En lugar de hacer una simple llamada a una API genérica, el sistema incorpora un motor de tolerancia a fallos avanzado:
1.  **Prompt Engineering:** Se inyecta un *prompt* diseñado bajo el rol de "Scrum Master", exigiendo respuestas en un formato estricto JSON y limitando la creación a 4-7 tareas de tamaño adecuado (Análisis → Diseño → Desarrollo → Pruebas).
2.  **Iteración de Modelos:** El sistema intenta conectarse priorizando los modelos más eficientes (`gemini-3.1-flash-lite-preview`, `gemini-2.5-flash`, etc.).
3.  **Validación de Datos:** Antes de guardar en base de datos, el backend intercepta el texto plano de Gemini, elimina etiquetas Markdown indeseadas y procesa el string usando `json.loads`. Si una tarea carece de título o prioridad válida, es saneada en tiempo de ejecución.

### 4.3. Sistema de Fallback (Alta Disponibilidad)
Para garantizar que el sistema funcione en entornos académicos con internet intermitente, cuotas excedidas (*Rate Limits* 429) o fallos de API Key, se construyó un mecanismo de *fallback*. 
Si todos los modelos fallan o no hay configuración disponible, el sistema inyecta automáticamente un arreglo local de 5 tareas estándar de ingeniería de software (Planificación, Relevamiento, Diseño, Implementación, Pruebas), garantizando que el usuario final nunca reciba un error de bloqueo crítico.

### 4.4. Limitaciones y Riesgos
*   **Alucinación de IA:** El modelo podría generar tareas con descripciones genéricas que no se adapten perfectamente a un requerimiento hiper-específico.
*   **Dependencia a Terceros:** El rendimiento de la generación depende totalmente de la latencia y disponibilidad de los servidores de Google Generative AI.
*   **Manejo de Rate Limits:** Actualmente el sistema realiza una pausa de 15 segundos y reintenta cuando detecta una saturación de red, lo que podría aumentar el tiempo de espera del usuario en la interfaz.
