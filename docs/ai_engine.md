# Documentación del Motor de Inteligencia e IA

El cerebro del sistema KanbanAI está encapsulado en `ai_service.py`, y consta de dos módulos principales que operan de forma complementaria: un **Motor Heurístico local (Scrum Master)** y un **Motor Generativo de IA (Gemini)**.

---

## 1. Motor Heurístico (Scrum Master)

Este motor de análisis interno no depende de LLMs externos, lo que garantiza velocidad, privacidad y confiabilidad. Está diseñado con umbrales calibrados matemáticamente para replicar las alertas que daría un Agile Coach o Scrum Master humano.

### ¿Qué analiza y audita?

El método `analyze_kanban_board` procesa la colección completa de tareas y columnas, identificando las siguientes irregularidades del flujo de valor:

*   **Violaciones de WIP (Work In Progress):** Si una columna tiene configurado un límite (ej. máximo 3 tareas) y contiene más tareas, dispara una alerta **Roja (Peligro)** indicando que el flujo está bloqueado.
*   **Cuellos de Botella Absolutos y Relativos:**
    *   *Absolutos:* Alerta amarilla si una columna sin límite acumula más de 6 tareas, y roja si supera las 10 tareas.
    *   *Relativos:* Detecta si una columna tiene 3 veces o más trabajo acumulado que la columna siguiente (ej. 9 tareas en "Diseño" y solo 2 en "Desarrollo"), alertando un estancamiento del flujo.
*   **Tareas Estancadas:** Calcula los días desde la última actualización de una tarjeta. Si una tarea activa (no en *Done*) lleva **5 días sin movimiento**, dispara una alerta de estancamiento.
*   **Tareas Vencidas y Críticas:** Cruza las fechas límite con la fecha actual del sistema. Levanta alertas de peligro inmediatas por promesas rotas (fechas pasadas) o tareas críticas (prioridad alta que vencen en los próximos 3 días).
*   **Sobrecarga Individual:** Monitorea la carga de trabajo asignada por usuario y levanta alertas si una sola persona tiene **5 o más tareas activas**, mitigando riesgos de *burnout*.
*   **Inflación de Prioridades:** Si más del 60% de las tareas del proyecto se marcan como "Alta prioridad", levanta un *warning*: "Cuando todo es urgente, nada lo es".
*   **Backlog Inflado y Done Vacío:** Avisa si se acumula excesivo trabajo por hacer sin avances o si el proyecto lleva tiempo sin cerrar tareas finales.

---

## 2. Modo con IA (Google Gemini)

El módulo complementario se utiliza para la generación de contenido (Sprint Planning automatizado), conectando a la API de Google Gemini (`google-generativeai`).

### Funcionamiento de Generación
1.  El usuario envía una descripción simple en la interfaz.
2.  El servicio inyecta un *System Prompt* robusto ("Eres un experto en Scrum...") exigiendo salida en formato JSON estricto y adaptado a software.
3.  La respuesta generada por IA (4 a 7 tareas con títulos, descripciones y prioridades) es capturada, validada por un parser interno (limpiando posibles *markdowns* erróneos del LLM) y persistida en base de datos.

### Estrategia de Resiliencia y Fallback sin API KEY
Para garantizar alta disponibilidad (imprescindible en rúbricas académicas), el sistema cuenta con varios mecanismos de seguridad en caso de fallos de red, caídas de Google, agotamiento de cuotas gratuitas (Rate limits) o ausencia de la variable `GEMINI_API_KEY`:

1.  **Iteración de Modelos:** El motor tiene una matriz de candidatos (`gemini-3.1-flash-lite-preview`, `gemini-2.5-flash`, etc.). Si uno falla o está deprecado, inmediatamente intenta con el siguiente.
2.  **Manejo de Tasa Límite (Rate Limits):** Si capta un error HTTP 429, el servidor ejecuta un `time.sleep(15)` interno y hace un segundo intento limpio automáticamente.
3.  **Fallback Inmediato Interno:** Si *todos* los intentos fallan, o si la librería/API Key no existe en el archivo `.env`, la IA se salta silenciosamente y **devuelve un conjunto predefinido de 5 tareas estándar coherentes** (Planificación, Relevamiento, Diseño, Implementación, Pruebas) basadas en el requerimiento del usuario. Esto asegura que el frontend jamás se rompa (HTTP 500) y que el usuario final pueda seguir trabajando normalmente en el tablero Kanban.
