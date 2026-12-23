---
name: linear-audit-sync
description: Procesa informes de auditoría de código (propios o externos), inspecciona el estado real en Linear, propone un plan de acción sin eliminar nada y, tras aprobación explícita del usuario, actualiza estados, publica comentarios técnicos, crea issues/sub-issues de seguimiento o infraestructura y genera un resumen listo para WhatsApp.
---

# Linear Audit Sync

Usa esta skill cuando el usuario pegue una auditoría técnica o revisión de código y pida trasladar el feedback a Linear (issues, sub-issues, comentarios y cambios de estado) para el equipo de desarrollo.

> Nota: los nombres de operaciones de Linear que aparecen entre paréntesis son orientativos; usá las herramientas equivalentes que exponga el conector de Linear disponible en la sesión, respetando siempre estas reglas.

## Reglas estrictas (no negociables)

1. **PROHIBIDO eliminar o archivar/enviar a papelera** cualquier entidad en Linear (issues, sub-issues, comentarios, proyectos o etiquetas). Solo se permite:
   - Consultar/leer estado actual.
   - Cambiar estado (p. ej. `Done` → `In Progress`).
   - Publicar comentarios técnicos.
   - Crear issues o sub-issues nuevas de seguimiento, bug o infraestructura.
   - Vincular relaciones (`isRelatedTo`, `isBlockedBy`, etc.).
2. **Plan obligatorio antes de escribir en Linear:** Nunca ejecutes `UpdateIssue`, `PostComment` ni `CreateIssue` sin antes mostrarle al usuario el plan concreto y recibir su aprobación explícita.
3. **Respetar autoría y alcance:**
   - No reasignar issues de un desarrollador a otro si los hallazgos no corresponden a su entrega.
   - Separar las tareas de **código/pruebas** (desarrolladores) de las tareas de **provisión de credenciales, VPS o CI** (infraestructura / integrador).
   - Preguntar o confirmar con el usuario qué credenciales ya fueron entregadas y cuáles faltan antes de redactar issues de infraestructura.

## Flujo de trabajo

### Paso 1: Lectura e inspección (solo lectura)
1. Leer completamente la auditoría provista por el usuario e identificar:
   - Issues mencionadas, estado esperado, veredicto (aprobada, aprobada con observaciones para sprint/MVP, no aprobada) y responsables.
   - Hallazgos agrupados por severidad (`Alta/Bloqueante`, `Media`, `Baja`) y por issue.
   - Tareas que corresponden a infraestructura/entorno frente a tareas de código.
2. Consultar Linear en modo lectura (`RetrieveEntities`, `ListTeams`, `ListTeamMembers`, `ListIssueLabels`) para obtener:
   - UUIDs reales, estado actual, asignado y comentarios existentes de cada issue.
   - Estados válidos del workflow del equipo (`Backlog`, `Todo`, `In Progress`, `In Review`, `Done`, etc.).
   - Miembros del equipo y etiquetas disponibles (`Bug`, `Feature`, `Improvement`, etc.).

### Paso 2: Propuesta de plan (esperar visto bueno)
Presentar al usuario un plan claro y conciso con:
1. **Issues que NO se tocan** (y por qué).
2. **Cambios de estado propuestos** (ej. devolver de `Done` a `In Progress`, o mantener en `Done`/`In Review` si hay aprobación funcional de sprint).
3. **Comentarios técnicos por issue**, resumiendo:
   - Veredicto de la auditoría y corte/commit revisado.
   - Lo que sí cumple (reconocimiento breve).
   - Lista numerada de bloqueos y correcciones requeridas con su severidad.
4. **Nuevas issues o sub-issues a crear** (si aplica):
   - Issue de **Infraestructura / Provisión** para credenciales, variables de entorno en VPS/deploy o CI.
   - Issue/sub-issue de **Deuda técnica / Refactor** (`Improvement`) cuando una entrega se aprueba funcionalmente para sprint pero tiene hallazgos arquitectónicos pendientes.
5. Preguntar si aprueba el plan o prefiere ajustar algo (por ejemplo: comentarios vs. sub-issues individuales por cada hallazgo).

### Paso 3: Ejecución en Linear (solo tras aprobación)
1. Crear primero las issues nuevas (`CreateIssue`) para obtener sus identificadores reales (p. ej. `PROJ-70`) y poder citarlos en los comentarios.
2. Actualizar estados (`UpdateIssue`) conservando títulos, descripciones y asignados originales salvo indicación contraria.
3. Publicar los comentarios (`PostComment`) en cada issue afectada.
4. Reportar exactamente los identificadores y UUIDs modificados/creados.

### Paso 4: Mensaje para WhatsApp (si el usuario lo solicita)
Generar un mensaje en un bloque de texto copiable con:
- Contexto breve (proyecto, rama/commit auditado).
- Bloques separados por responsable/área con viñetas cortas y claras.
- Recordatorio de revisar los comentarios en Linear y cualquier dato pendiente (como variables de entorno requeridas para deploy).

## Plantilla de invocación

- [Prompt base](references/prompt-base.md): estructura sugerida para pasar una auditoría y las reglas del plan.
