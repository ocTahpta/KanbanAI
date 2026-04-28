# Documentación del Sistema de Notificaciones

KanbanAI incorpora un sistema robusto de notificaciones basado en base de datos. Su diseño asíncrono permite emitir avisos en tiempo real sobre la salud del proyecto o la comunicación entre usuarios, de manera segregada por roles.

## Tipos de Notificaciones

El sistema clasifica las notificaciones según su naturaleza en la enumeración o atributo `type` interno:

1.  **Notificaciones del Sistema (Automáticas):** Generadas por acciones estructurales del proyecto. Ej: "*Has sido asignado al proyecto X*", "*Se ha modificado la configuración del tablero*".
2.  **Notificaciones Heurísticas / Alertas:** Originadas por el "Scrum Master AI". Ej: "*Peligro: El límite WIP de la columna In Progress se ha superado*".
3.  **Notificaciones Directas / Comunicacionales:** Mensajes provenientes de otros usuarios de la plataforma interactuando sobre un elemento específico.

---

## Cuándo se generan

Las notificaciones son emitidas de forma reactiva ante la creación o modificación de recursos a través de los *routers* y *services* del Backend. Eventos típicos que disparan la creación de un objeto de la clase `Notification` incluyen:
*   Una tarea se asigna a un nuevo responsable.
*   Un usuario recibe una invitación al proyecto.
*   Un profesor emite una "observación" en una tarjeta de flujo.

Las notificaciones persisten en la tabla de la base de datos con un flag `is_read = False`, que se actualiza cuando el usuario hace clic en el panel de notificaciones (la campanita).

---

## Roles Afectados y Segregación de Información

El sistema respeta estrictamente los roles para evitar ruido informativo y garantizar un modelo de seguimiento adecuado en el contexto educativo.
Las notificaciones de sistema generalmente llegan a todos los miembros adscritos a un proyecto, pero existe una bifurcación crítica en los eventos académicos:

### Ejemplo: Observaciones del Profesor

Cuando un usuario con rol de **Profesor** o evaluador decide dejar una reseña (observación) sobre una tarjeta Kanban que denota un error estructural en la tarea:
1.  El Profesor ejecuta la acción en la tarjeta a través del backend.
2.  El backend intercepta el rol del emisor y busca todos los integrantes del proyecto asociados a la tarjeta cuyo rol sea **Estudiante** (o miembro base).
3.  El servicio genera un registro de notificación titulado "Nueva observación añadida".
4.  **Segregación:** La lógica de backend asegura que este aviso sea visible **exclusivamente para los Estudiantes**. Otros profesores, supervisores e invitados en el mismo tablero no verán interrumpida su interfaz con este aviso dirigido, garantizando una comunicación mentor-alumno focalizada y limpia, y manteniendo el tablero libre de *spam*.
