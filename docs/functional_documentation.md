# Documentación Funcional

Este documento describe el comportamiento y casos de uso del sistema KanbanAI desde la perspectiva del usuario final y sus roles dentro de la plataforma.

## Qué hace el sistema

KanbanAI es una plataforma interactiva de organización y seguimiento de proyectos basada en la metodología ágil Kanban. Ayuda a individuos y equipos académicos a:
*   Visualizar el trabajo pendiente, en curso y terminado en columnas personalizadas.
*   Gestionar y limitar la carga de trabajo (Work In Progress - WIP).
*   Obtener diagnósticos automatizados y alertas inteligentes sobre el estado y salud del proyecto a través de un motor de "Scrum Master" virtual.
*   Generar tareas estandarizadas iniciales a partir de un simple texto descriptivo, usando Inteligencia Artificial.

---

## Roles de Usuario

El sistema incorpora control de acceso basado en roles para adaptar la experiencia a entornos académicos:

1.  **Estudiante / Miembro del Equipo:**
    *   **Permisos:** Crear, editar y mover tareas, solicitar diagnósticos de IA.
    *   **Vista:** Acceso completo al tablero Kanban, responsable de empujar el trabajo hasta "Done". Recibe notificaciones directas sobre observaciones a su trabajo.
2.  **Profesor:**
    *   **Permisos:** Crear observaciones o retroalimentación en tareas específicas.
    *   **Vista:** Puede monitorear el tablero de proyectos para evaluar desempeño sin interferir en el movimiento natural de las tarjetas.
3.  **Invitado:**
    *   **Permisos:** Solo lectura.
    *   **Vista:** Permite a evaluadores externos ver el progreso del proyecto, las alertas actuales del motor heurístico y la organización, sin permisos de edición.

---

## Flujo de Uso (Workflow General)

1.  **Autenticación:** El usuario se registra e inicia sesión (Login). Recibe acceso a su panel principal (Dashboard).
2.  **Creación de Proyecto:** Inicia un nuevo proyecto y configura el número de columnas (Ej: *Por hacer*, *Haciendo*, *Validación*, *Terminado*).
3.  **Definición de Límites WIP:** Se asignan límites estrictos a columnas críticas (como *Haciendo*) para evitar la sobrecarga.
4.  **Población del Tablero:**
    *   *Opción A (Manual):* El usuario crea tarjetas una por una asignando prioridad, fecha límite y responsable.
    *   *Opción B (IA):* El usuario escribe un texto general ("Quiero hacer una app de entregas"). La IA genera el set de tarjetas base automáticamente.
5.  **Ejecución (Sprint):** Las tarjetas se arrastran entre columnas de izquierda a derecha.
6.  **Auditoría y Supervisión:**
    *   En tiempo real, el sistema marca tareas vencidas.
    *   El usuario o profesor solicita un diagnóstico y el motor arroja alertas si detecta bloqueos.
    *   El profesor agrega una observación a una tarjeta, detonando una notificación visible solo para los estudiantes asignados a ese proyecto.

---

## Casos de Uso Principales

### 1. Gestión de Tarjetas Kanban
*   **Descripción:** Permite a un miembro de equipo priorizar y actualizar estado.
*   **Acciones:** Modificar título, descripción, asignar a una persona, establecer fecha límite (*Due date*) y arrastrar (*Drag and Drop*) la tarjeta a la siguiente columna de flujo.

### 2. Generación Inteligente de Tareas
*   **Descripción:** Aceleración en el inicio de un proyecto (Sprint Planning).
*   **Acciones:** En el módulo de creación por IA, el usuario provee un solo párrafo describiendo la funcionalidad deseada. El sistema retorna 5-7 tareas subdivididas y con prioridad ("Alta", "Media", "Baja").

### 3. Diagnóstico Heurístico de Salud
*   **Descripción:** Prevención de fracaso en el proyecto.
*   **Acciones:** El sistema verifica el estado del tablero (ver `docs/ai_engine.md`). Al solicitar el análisis, el usuario observa alertas rojas (Peligro crítico, ej. WIP excedido), alertas amarillas (Precauciones, ej. tareas estancadas), o recomendaciones constructivas (Asignar dueños a tareas).

### 4. Comunicación Académica (Observaciones)
*   **Descripción:** Permitir *feedback* asíncrono y dirigido.
*   **Acciones:** Un usuario con rol de *Profesor* hace clic en una tarea y añade una "Observación". Esto registra el comentario y crea una notificación de sistema en la campanita de la interfaz que solo verán los *Estudiantes*.
