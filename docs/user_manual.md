# Manual de Usuario - KanbanAI

¡Bienvenido a KanbanAI! Esta plataforma está diseñada para facilitar la gestión de proyectos académicos utilizando tableros Kanban interactivos y la ayuda de un asistente de Inteligencia Artificial.

## 1. Primeros Pasos

### Registro e Inicio de Sesión
1. Al ingresar a la plataforma, verás la pantalla de Inicio de Sesión.
2. Si eres un usuario nuevo, haz clic en **"Regístrate aquí"**.
3. Completa tus datos:
   - Nombre completo.
   - Correo electrónico (ej: estudiante@universidad.edu).
   - Contraseña segura.
   - Selecciona tu Rol: **Estudiante**, **Profesor** o **Invitado**.
4. Tras registrarte, inicia sesión con tu correo y contraseña.

---

## 2. Gestión de Proyectos

### Crear un Nuevo Proyecto
1. En la vista principal (Dashboard), haz clic en el botón **"+ Nuevo Proyecto"**.
2. Ingresa un **Título** (Ej: "Proyecto de Grado") y una **Descripción**.
3. Al crearlo, la plataforma generará automáticamente un tablero con 4 columnas:
   - Pendiente
   - En Progreso
   - En Revisión
   - Finalizada

### Acceder al Tablero
Haz clic en la tarjeta de cualquier proyecto en tu Dashboard para entrar a la vista detallada de su tablero Kanban.

---

## 3. Tablero Kanban y Tareas

### Crear una Tarea Manualmente
1. Dentro del tablero de un proyecto, haz clic en **"Nueva Tarea"** (esquina superior derecha).
2. Se abrirá una ventana emergente (Modal). Llena la información:
   - Título y Descripción.
   - Nivel de Prioridad (Alta, Media, Baja).
   - Columna inicial (por defecto "Pendiente").
   - Fecha de vencimiento (Opcional).
3. Haz clic en **Guardar**.

### Mover Tareas (Arrastrar y Soltar)
Puedes cambiar el estado de cualquier tarea simplemente **haciendo clic y arrastrándola** (Drag & Drop) hacia otra columna. El progreso se guarda automáticamente en la base de datos.

### Editar y Ver el Historial de una Tarea
1. Haz clic directamente sobre una tarjeta de tarea existente en el tablero.
2. Se abrirá el Modal de edición. Aquí puedes cambiar el título, descripción o prioridad.
3. En la parte derecha del modal, encontrarás la pestaña **"Historial de Cambios"**. Allí podrás ver un registro automático (auditoría) de quién movió, editó o creó la tarea, junto con la fecha y hora.

---

## 4. Asistente de Inteligencia Artificial (IA)

KanbanAI cuenta con un módulo de IA integrado para agilizar la planificación.

1. Dentro del tablero de un proyecto, haz clic en el botón **"IA"** ubicado en la barra superior de acciones.
2. Se desplegará el panel lateral **Asistente KanbanAI**.
3. En el cuadro de texto, escribe en lenguaje natural lo que necesitas. Por ejemplo:
   > *"Necesito implementar el sistema de login y la base de datos de usuarios."*
4. Haz clic en **Analizar**. La IA procesará tu texto y te sugerirá tareas estructuradas (título, descripción, prioridad).
5. Si una sugerencia te parece útil, haz clic en el botón **"+" (Añadir)** que aparece al lado de ella. Esa tarea se creará inmediatamente y se insertará en la columna "Pendiente" de tu tablero.

---

## 5. Roles y Permisos
- **Estudiantes**: Pueden gestionar el trabajo activo, crear tareas e interactuar con la IA.
- **Profesores**: Tienen visibilidad general y pueden monitorear el trabajo de los estudiantes a través del *Historial de Cambios* de cada tarea para evaluar la participación.
- **Invitados**: Tienen permisos de visualización o edición limitada para ayudar en la supervisión del proyecto.
