# Pruebas de Sistema (System Testing) - KanbanAI

Este documento detalla los casos de prueba a nivel de sistema (End-to-End), enfocados en validar el comportamiento global de la plataforma KanbanAI, simulando interacciones reales de usuario a través de todas las capas de la aplicación (Frontend, Backend, Motor IA y Base de Datos).

---

## 🛑 ST-01: Creación de Tareas y Población Inicial del Tablero

**Objetivo:** Verificar que un usuario puede ingresar tareas manuales en la columna inicial y que el sistema refleja el cambio correctamente.

*   **Escenario:** El Scrum Master inicia el Sprint y necesita poblar el Backlog del proyecto vacío.
*   **Entrada (Acción del Usuario):** 
    1. Ingresar al panel del "Proyecto Alpha".
    2. Hacer clic en "Crear Tarea" en la columna "Backlog".
    3. Llenar el formulario con:
        *   **Título:** "Configurar Base de Datos"
        *   **Descripción:** "Levantar esquema inicial con SQLAlchemy"
        *   **Prioridad:** "Alta"
        *   **Fecha Límite:** Fecha actual + 3 días.
    4. Hacer clic en "Guardar".
*   **Resultado Esperado:** 
    1. La interfaz (Frontend) actualiza el tablero inmediatamente sin recargar la página, mostrando la nueva tarjeta en la columna "Backlog".
    2. La base de datos (Backend) responde con un código HTTP 201 (Created).
    3. La tarjeta muestra el indicador visual de prioridad "Alta" (rojo/naranja).

---

## 🛑 ST-02: Movimiento de Tareas entre Columnas (Drag & Drop)

**Objetivo:** Comprobar la fluidez y persistencia del flujo de trabajo al transicionar una tarea de estado.

*   **Escenario:** Un desarrollador (Estudiante) toma una tarea del Backlog para comenzar a trabajar en ella.
*   **Entrada (Acción del Usuario):**
    1. Arrastrar la tarjeta "Configurar Base de Datos" desde la columna "Backlog".
    2. Soltar la tarjeta en la columna "In Progress" (Haciendo).
*   **Resultado Esperado:**
    1. Visualmente, la tarjeta permanece fija en "In Progress".
    2. El Frontend envía silenciosamente una petición `PATCH` al Backend actualizando el `column_id`.
    3. El sistema registra el evento en el historial de la tarea (`TaskHistory`).
    4. Si se recarga la página (F5), la tarjeta debe permanecer en "In Progress", confirmando la persistencia de datos.

---

## 🛑 ST-03: Análisis del Tablero y Respuesta del Sistema Heurístico

**Objetivo:** Validar que el botón de diagnóstico invoca al motor "Scrum Master" y renderiza las advertencias correspondientes según el estado actual del flujo.

*   **Escenario:** El tablero tiene un WIP Limit de 2 en la columna "In Progress". El equipo ha movido 3 tareas a esta columna de forma paralela.
*   **Entrada (Acción del Usuario):**
    1. El usuario hace clic en el botón "Analizar Tablero" (Scrum Master AI).
*   **Resultado Esperado:**
    1. El Backend procesa el estado de las columnas y detecta la violación del límite WIP.
    2. El Frontend recibe el JSON estructurado de respuesta.
    3. Se despliega una Alerta de Peligro (Roja) en la interfaz con el mensaje: *"⛔ 'In Progress' supera su límite WIP: 3/2 tareas"*.
    4. La lista de "Priority Actions" recomienda explícitamente enfocar al equipo en terminar tareas antes de iniciar nuevas.

---

## 🛑 ST-04: Flujo Completo de IA (Generación de Requerimientos)

**Objetivo:** Verificar que el asistente de Inteligencia Artificial (Gemini) es capaz de interpretar texto libre, generar tareas y poblar el tablero directamente.

*   **Escenario:** Un equipo quiere delegar la planificación de un nuevo feature ("Sistema de Login seguro").
*   **Entrada (Acción del Usuario):**
    1. Seleccionar la herramienta "Generar Tareas con IA".
    2. Introducir el texto: *"Crear un módulo de autenticación de usuarios con JWT, que incluya registro y recuperación de contraseña."*
    3. Ejecutar la acción.
*   **Resultado Esperado:**
    1. El sistema muestra un indicador de carga mientras el backend consulta a la API de Gemini.
    2. El Backend retorna un listado JSON validado de 4 a 7 tareas coherentes (ej: "Diseñar flujo de registro", "Implementar enrutamiento JWT", "Crear pruebas de Auth").
    3. Estas tareas se insertan automáticamente de forma masiva en la columna inicial ("Backlog") del tablero del usuario.

---

## 🛑 ST-05: Sistema de Tolerancia a Fallos de IA (Fallback)

**Objetivo:** Asegurar que si los servicios externos de Google colapsan, la plataforma académica siga funcionando y respondiendo al usuario.

*   **Escenario:** El usuario ejecuta la "Generación de Tareas con IA" descrita en el ST-04, pero el administrador del sistema simuló una falla (desactivó la variable `GEMINI_API_KEY` o no hay internet).
*   **Entrada (Acción del Usuario):**
    1. Introducir el texto: *"Desarrollar landing page del producto"*.
    2. Ejecutar la generación por IA.
*   **Resultado Esperado:**
    1. El backend captura el fallo o la ausencia de credenciales de Google silenciosamente (sin crashear).
    2. El servicio inyecta de inmediato su plantilla estática (Fallback) de 5 tareas estándar de ciclo de vida de software.
    3. El Frontend recibe un status HTTP 200 (OK) y muestra las tareas de reemplazo al usuario sin presentar pantallas de error o "pantallas en blanco", manteniendo intacta la experiencia de usuario.
