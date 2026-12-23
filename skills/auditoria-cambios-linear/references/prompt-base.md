# Prompt base

```text
Usá la skill "auditoria-cambios-linear" como método de trabajo.

Contexto:
- Proyecto/ruta local: {{RUTA_DEL_PROYECTO}}
- Repositorio remoto: {{REPO_O_REMOTO}}
- Línea base auditada: {{COMMIT_BASE}}
- Rama/commit objetivo: {{TARGET_REF — por defecto fetch y usar origin/dev u origin/staging; si no existe, HEAD}}
- Issues a evaluar: {{ARA-XX, ARA-YY O "las vinculadas a estos commits"}}
- Informe de auditoría anterior: {{PEGAR_INFORME / RUTA / "no hay"}}
- Contexto adicional: {{CRITERIOS_EXTRA / RIESGOS_A_MIRAR / RESTRICCIONES_DEL_ENTORNO}}

Tareas:
1. Ejecutá git fetch y fijá hashes de commit; indicá si lo descargado es realmente nuevo o si el árbol es idéntico al ya auditado.
2. Delimitá el diff nuevo y las ramas no fusionadas relevantes.
3. Leé las issues en Linear: estado, criterios de aceptación, asignado, padre/hijas y comentarios.
4. Revisá la implementación contra cada criterio y auditá corrección, seguridad, RBAC, datos, concurrencia, operabilidad, arquitectura y pruebas.
5. Verificá los hallazgos con ejecución controlada cuando corresponda; no cuentes pruebas omitidas o simuladas como pasadas.
6. Identificá quién hizo qué, cuándo, en qué commit/archivo y si fue implementación, prueba o solo merge.
7. Si hay auditoría anterior, indicá para cada hallazgo si está: abierto, parcialmente corregido, corregido o descartado.
8. Respondé las cuatro preguntas:
   - ¿Se cumplieron los objetivos?
   - ¿Qué encontraste en la revisión de código?
   - ¿La issue puede marcarse como aprobada: sí o no y por qué?
   - ¿Se usaron buenas prácticas?
9. Entregá el informe en Markdown, con tabla de autoría, cronología, criterios, hallazgos priorizados, pruebas y acciones concretas en Linear: qué issue, qué estado, a quién asignar, dónde comentar y por qué.

Reglas:
- No modifiques código, no hagas commits ni cambies Linear; solo auditá y recomendá.
- No des por buena una rama local o un commit sin fusionar como si estuviera en dev/staging.
- No repitas el veredicto anterior sin comprobar el árbol actual.
- Distinguí hechos comprobados de hipótesis.
- Si no hay cambios nuevos, decilo de entrada y no inventes una nueva evaluación.
```
