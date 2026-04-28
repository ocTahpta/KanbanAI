# Documentación de Casos de Prueba (QA)

Este documento contiene los casos de prueba formales diseñados para validar el funcionamiento correcto de las reglas de negocio críticas del sistema KanbanAI, en particular el Motor Heurístico y el Flujo Kanban.

---

### Caso 1: Detección de Tareas Vencidas
*   **Descripción:** Validar que el motor heurístico detecte tareas cuya fecha límite es anterior a la fecha actual y emita una alerta de peligro.
*   **Entrada:** Tablero Kanban con 1 tarea en columna "In Progress" con `due_date` configurado a 2 días en el pasado.
*   **Resultado Esperado:** 
    *   El JSON devuelto contiene en la lista `alerts` un elemento con `type: "danger"`.
    *   El mensaje menciona la cantidad de tareas vencidas.
    *   La tarea se incluye en la lista de prioridades urgentes.

### Caso 2: Prevención de Cuellos de Botella Absolutos
*   **Descripción:** Validar que si una columna acumula demasiadas tareas, el sistema alerte al equipo.
*   **Entrada:** Columna "Testing" (sin límite WIP configurado) que contiene 11 tareas activas.
*   **Resultado Esperado:**
    *   El arreglo `bottlenecks` contiene un string indicando que la columna está "saturada".
    *   Se genera una alerta de tipo `danger` solicitando detener el trabajo nuevo.

### Caso 3: Violación de WIP Limit Estricto
*   **Descripción:** Comprobar que el límite WIP configurado explícitamente se respeta.
*   **Entrada:** Columna "In Progress" con `wip_limit` de 3. Se insertan 4 tareas.
*   **Resultado Esperado:**
    *   El sistema agrega un mensaje a `wip_violations`.
    *   La alerta especifica "supera su límite WIP: 4/3 tareas".

### Caso 4: Detección de Tareas Estancadas
*   **Descripción:** Comprobar el filtro de inactividad de tareas.
*   **Entrada:** Tarea en columna activa, cuyo campo `updated_at` data de 6 días atrás.
*   **Resultado Esperado:**
    *   La tarea se agrega a la lista `stagnant_tasks`.
    *   Se genera una alerta tipo `warning` recomendando revisar la tarea en la próxima Daily.

### Caso 5: Validación Estructural del Análisis JSON
*   **Descripción:** Garantizar que el contrato de la API no se rompa bajo ningún escenario.
*   **Entrada:** Llamada a `analyze_kanban_board` con tablero totalmente vacío (0 tareas, 3 columnas vacías).
*   **Resultado Esperado:**
    *   El objeto JSON devuelto contiene exactamente las llaves: `board_status`, `wip_violations`, `bottlenecks`, `stagnant_tasks`, `flow_issues`, `recommendations`, `priority_actions`, `alerts`.
    *   Ninguna llave falta, evitando caídas en el frontend.

### Caso 6: Creación de Proyecto (Flujo Básico)
*   **Descripción:** Asegurar que los endpoints principales de gestión responden correctamente a solicitudes bien formadas.
*   **Entrada:** Petición HTTP POST a `/api/v1/projects/` con el body `{"name": "Nuevo Proyecto", "description": "Desc"}` incluyendo token JWT válido.
*   **Resultado Esperado:**
    *   Código HTTP 201 (Created).
    *   El body de respuesta incluye el objeto creado con su respectivo `id` generado.

### Caso 7: Flujo Completo Kanban (Integración)
*   **Descripción:** Validar el end-to-end de un usuario usando el tablero.
*   **Entrada:** 
    1. Crear Tarea.
    2. Mover Tarea (PATCH) a nueva columna.
    3. Analizar tablero.
*   **Resultado Esperado:**
    *   Todos los endpoints retornan HTTP 200 o 201.
    *   La tarea se guarda persistida en la nueva columna.
    *   El análisis lee correctamente la nueva ubicación de la tarjeta.
