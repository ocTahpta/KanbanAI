# Documentación Técnica

Esta documentación detalla la estructura subyacente de KanbanAI, enfocándose en la arquitectura, componentes del backend, flujo de datos e integración de servicios externos.

## Arquitectura del Sistema

El sistema implementa una arquitectura **Cliente-Servidor (RESTful API)** de tres capas claramente separadas para garantizar escalabilidad, seguridad y mantenibilidad:

1.  **Capa de Presentación (SPA):** Desarrollada con React y Vite.
2.  **Capa de Negocio y API:** Desarrollada con FastAPI (Python), orquestando las peticiones, validaciones y lógica de negocio.
3.  **Capa de Persistencia:** Manejada mediante SQLAlchemy (ORM), independizando el código del motor de base de datos específico (SQLite/PostgreSQL).

### Diagrama Lógico

*   **Usuario** interactúa con el **Frontend (React)** mediante el navegador.
*   El **Frontend** dispara peticiones HTTP (JSON) protegidas con tokens **JWT (Bearer)** hacia el **Backend (FastAPI)**.
*   El **Backend** valida la petición a través de **Pydantic (Schemas)**.
*   El controlador HTTP (**Router**) transfiere la carga útil al **Servicio** correspondiente, donde reside la lógica de negocio pura.
*   El **Servicio** interactúa con los **Modelos (SQLAlchemy)** para consultar o modificar la base de datos relacional.
*   En flujos de Inteligencia Artificial, el **Servicio (`ai_service.py`)** actúa como cliente HTTP para solicitar contenido a la **API de Google Gemini**, interpretando la respuesta antes de almacenarla en la base de datos.
*   Finalmente, la **Base de datos** consolida el estado, y la respuesta JSON retorna ordenadamente a la interfaz de usuario.

---

## Explicación de Componentes Clave (Backend)

La modularidad en `/backend/app/` sigue el principio de separación de responsabilidades:

### 1. Models (`/models`)
Contiene las clases que representan entidades de la base de datos mapeadas por el ORM SQLAlchemy. Aquí se definen las tablas y sus relaciones (One-to-Many, Many-to-Many).
*   **Ejemplos:** `User`, `Project`, `Column`, `Task`, `TaskHistory`, `Notification`.
*   *Propósito:* Manejo exclusivo de la capa de persistencia y estructura de los datos.

### 2. Schemas (`/schemas`)
Clases basadas en Pydantic que actúan como Data Transfer Objects (DTOs). Se usan para validar estrictamente los datos de entrada en las peticiones HTTP y formatear las respuestas de salida (evitando exponer datos sensibles como contraseñas).
*   *Propósito:* Seguridad, validación de tipos e higiene de datos.

### 3. Routers (`/routers`)
Son los controladores de la aplicación. Exponen los *endpoints* HTTP (`GET`, `POST`, `PUT`, `DELETE`). Solo se encargan de enrutar peticiones, asegurar la autenticación y devolver respuestas HTTP.
*   **Archivos clave:** `projects.py`, `tasks.py`, `ai.py`, `auth.py`, `notifications.py`.
*   *Propósito:* Interfaz de comunicación con el frontend. Delegan la lógica compleja a los *Services*.

### 4. Services (`/services`)
Contienen toda la lógica de negocio profunda de la aplicación. Aislar esta lógica permite testearla unitariamente sin necesidad de hacer peticiones HTTP o depender de un controlador web.
*   **Ejemplos:** `ai_service.py` (Lógica heurística y de IA), `project_service.py`.

---

## Flujo de Datos (Data Flow)

**Ejemplo de Creación de una Tarea:**
1.  **React Component** envía POST `/api/v1/tasks/` con `{ "title": "Setup DB", "column_id": 1 }`.
2.  **FastAPI Router (`tasks.py`)** intercepta la petición. Verifica el JWT del usuario usando dependencias compartidas de autenticación.
3.  **Pydantic Schema (`TaskCreate`)** valida que `title` sea string y `column_id` sea entero.
4.  El Router invoca un método interno (ej. `create_task`) enviando los datos validados y la sesión de DB.
5.  **SQLAlchemy Model (`Task`)** crea la instancia en la memoria de la DB. Se valida la relación con la columna y proyecto existente.
6.  La base de datos realiza el `commit()`. Se genera el registro de historial en `TaskHistory`.
7.  El Router serializa el objeto de DB creado pasándolo por el schema `TaskRead` y devuelve un status `201 Created` al frontend.

---

## Integración de IA

La interacción con IA se maneja de forma asíncrona pero bloqueante en el nivel de solicitud, a través de la librería oficial `google.generativeai`.

*   El módulo principal es `generate_tasks_from_text` en `ai_service.py`.
*   El backend envía prompts pre-formateados estructurando el rol ("Eres un experto en Scrum") y solicitando una respuesta exclusivamente en JSON.
*   Una vez que Google Gemini responde, el backend parsea la respuesta, elimina marcadores de Markdown residuales, valida cada campo con una lista de prioridades permitidas y ensambla un objeto final de Tareas para la base de datos.
*   Si falla la API de Google, se ejecuta un *fallback* sin interrupción para el cliente web.
