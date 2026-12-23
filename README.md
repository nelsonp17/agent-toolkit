# agent-toolkit

Toolkit personal de Nelson para agentes de IA. Incluye **skills en formato Agent Skills** para auditar cambios de código y sincronizar los hallazgos con Linear, pensadas para DeepSeek Harness (DSH) y para cualquier agente compatible (Claude Code, Codex, Cursor, Gemini CLI, Antigravity, OpenCode, etc.). La idea es que el repo crezca con **MCP propios**, plantillas y utilidades a medida que se necesiten.

## Contenido actual

| Skill | Para qué sirve | Escribe fuera del chat |
|---|---|---|
| [`auditoria-cambios-linear`](skills/auditoria-cambios-linear/SKILL.md) | Audita un diff o un rango de commits vinculado a issues de Linear: fija `BASE`/`TARGET`, revisa criterios de aceptación, seguridad, datos, pruebas y autoría, y entrega un informe Markdown con veredicto. | **No.** Es de solo lectura: no modifica código ni Linear. |
| [`linear-audit-sync`](skills/linear-audit-sync/SKILL.md) | Lleva una auditoría (propia o externa) a Linear: inspecciona el estado real, propone un plan concreto y, solo tras aprobación explícita, actualiza estados, comenta, crea issues/sub-issues y arma un resumen para WhatsApp. | **Solo con aprobación explícita del plan.** Prohibido eliminar o archivar entidades. |

Se pueden usar por separado o en cadena: primero `auditoria-cambios-linear` produce el informe y después `linear-audit-sync` lo convierte en acciones para Linear.

## Estructura

```text
agent-toolkit/
├── README.md
├── .gitignore
├── skills/
│   ├── auditoria-cambios-linear/
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── prompt-base.md
│   │       └── prompt-corto.md
│   └── linear-audit-sync/
│       ├── SKILL.md
│       └── references/
│           └── prompt-base.md
└── mcp/                       # reservado para futuros MCP propios
```

- `skills/` es la raíz de skills: un directorio por skill, con su `SKILL.md` adentro. Los archivos de `references/` son plantillas de invocación que se consultan desde `SKILL.md`.
- `README.md` queda fuera de `skills/` para que el descubrimiento de skills no lo tome como una skill.
- `mcp/` todavía no existe; su lugar está reservado en la estructura prevista.

## Uso rápido

Las skills se invocan por su nombre. En DSH podés escribir `/` en el compositor y elegirla, usar `/nombre`, o pedirle al agente que la aplique («Aplicá la skill …»). En el resto de los agentes compatibles, invocá la skill como corresponda (`/nombre` o pidiéndola por nombre). El catálogo muestra solo el `name` y el `description`; el cuerpo de `SKILL.md` se carga cuando se usa la skill.

### 1. Auditar cambios

```text
Aplicá la skill auditoria-cambios-linear. Audita origin/dev desde <COMMIT_BASE> para ARA-123. Si no hay cambios nuevos, dilo. No modifiques código ni Linear. Entregá el informe Markdown completo con autoría, criterios, hallazgos, pruebas y acciones concretas.
```

Datos que conviene darle (los que falten, que los pida o los infiera según las reglas de la skill):

- proyecto/ruta local y repositorio remoto;
- línea base auditada (commit o referencia) y rama/commit objetivo;
- issues de Linear a evaluar;
- informe de auditoría anterior, si existe;
- criterios extra, riesgos a mirar y restricciones del entorno (Windows/Linux, Docker, base de datos, servicios externos).

La skill es **read-only por defecto**: ejecuta `git fetch`, fija hashes, revisa el diff, las issues y las pruebas; no hace commits, pushes ni cambios en Linear. Deja explícito qué se ejecutó de verdad, qué se omitió y qué es hipótesis.

Plantillas: [prompt base](skills/auditoria-cambios-linear/references/prompt-base.md) · [versión corta](skills/auditoria-cambios-linear/references/prompt-corto.md)

### 2. Trasladar una auditoría a Linear

```text
Usá la skill linear-audit-sync. Te paso la auditoría del proyecto [PROYECTO / EQUIPO].

Reglas:
- PROHIBIDO eliminar o archivar cualquier issue o comentario en Linear.
- Antes de modificar nada, inspeccioná el estado actual de las issues y presentame el plan.
- Credenciales/infra: [ya pasé X; falta pasar Y para VPS/deploy].

Auditoría:
[pegar acá el informe]
```

El flujo es siempre el mismo:

1. **Lectura:** lee la auditoría y consulta Linear (issues, estados, asignados, etiquetas, miembros).
2. **Plan:** muestra qué issues no se tocan, qué estados cambiarían, qué comentarios publicaría, qué issues/sub-issues nuevas crearía y con qué relaciones. **Recién ahí** espera tu aprobación explícita.
3. **Ejecución:** solo si aprobás el plan. Crea primero las issues nuevas para citar sus identificadores reales, conserva títulos/descripciones/asignados salvo indicación contraria y reporta los identificadores y UUIDs tocados.
4. **WhatsApp:** si lo pedís, arma un mensaje copiable agrupado por responsable/área.

La skill **prohíbe eliminar, archivar o enviar a papelera** cualquier entidad de Linear. Separa lo que es código/pruebas (desarrolladores) de lo que es credenciales, VPS o CI (infraestructura/integrador) y pide confirmar qué credenciales faltan antes de redactar issues de infraestructura.

> Los nombres de operaciones de Linear que menciona la skill (`RetrieveEntities`, `UpdateIssue`, `PostComment`, etc.) son orientativos: se usan las herramientas equivalentes que exponga el conector de Linear conectado en la sesión.

Plantilla: [prompt base](skills/linear-audit-sync/references/prompt-base.md)

## Instalación de las skills

Las skills siguen el formato **Agent Skills** (un directorio por skill con `SKILL.md` adentro). Se pueden instalar globalmente —para todos los proyectos y todos los agentes compatibles de la máquina— o solo en un proyecto.

### Global con la CLI de skills (recomendado)

Requiere Node.js 22.20 o superior:

```bash
npx skills add nelsonp17/agent-toolkit -g -y
```

- `-g` instala a nivel usuario (todos los proyectos) y `-y` evita las preguntas interactivas.
- Instala las skills en `~/.agents/skills/`, la ubicación universal que leen DSH (raíz de usuario), Codex, Cursor, Gemini CLI, OpenCode, Amp, GitHub Copilot y otros agentes compatibles.
- Para los agentes que usan su propio directorio crea enlaces: Claude Code (`~/.claude/skills/`) y Antigravity (`~/.gemini/config/skills/`).
- Registra las skills en `~/.agents/.skill-lock.json` para poder actualizarlas con la CLI.

Para actualizar después de un `git push`:

```bash
npx skills update -g -y
```

### Dónde busca skills DSH

DSH descubre skills locales en estos directorios:

| Ámbito | Rutas |
|---|---|
| Proyecto (ganan ante duplicados de usuario) | `<raízDelProyecto>/.dsh/skills` y `<raízDelProyecto>/.agents/skills` |
| Usuario (todos los proyectos) | `%USERPROFILE%\.dsh\skills` y `%USERPROFILE%\.agents\skills` |

La raíz del proyecto es el ancestro más cercano con `.git`; si no hay `.git`, es el directorio de trabajo. El formato es un directorio por skill con `SKILL.md` adentro (también se acepta `<nombre>.md` suelto, pero acá usamos carpetas). El descubrimiento es de un solo nivel: no busca `SKILL.md` anidados.

### Copiar al perfil de usuario (alternativa manual)

Sin la CLI, para DSH podés copiar las skills a mano:

```powershell
$repo = "C:\ruta\a\agent-toolkit"      # ajustá esta ruta
$destino = "$env:USERPROFILE\.dsh\skills"
New-Item -ItemType Directory -Force $destino | Out-Null
Copy-Item -Recurse -Force "$repo\skills\*" $destino
Get-ChildItem $destino
```

También sirve `%USERPROFILE%\.agents\skills`, la ruta universal que usa la CLI y que comparten otros agentes. Si ya tenés una skill con el mismo nombre, revisá antes de sobrescribir. Si después de copiar el catálogo no se actualiza solo, abrí una sesión nueva de DSH. Para actualizar, volvé a copiar (o usá los enlaces de la opción siguiente).

### Enlazar en vez de copiar (se actualiza con `git pull`)

En Windows podés crear un junction por cada skill apuntando a la carpeta del repo:

```powershell
$repo = "C:\ruta\a\agent-toolkit"      # ajustá esta ruta
$destino = "$env:USERPROFILE\.dsh\skills"
New-Item -ItemType Directory -Force $destino | Out-Null
Get-ChildItem -LiteralPath "$repo\skills" -Directory | ForEach-Object {
    $enlace = Join-Path $destino $_.Name
    if (-not (Test-Path -LiteralPath $enlace)) {
        New-Item -ItemType Junction -Path $enlace -Target $_.FullName | Out-Null
    }
}
```

En Linux/macOS se puede hacer lo equivalente con enlaces simbólicos:

```bash
ln -s "$REPO/skills/"* ~/.dsh/skills/
```

Si el repo se mueve o renombra, los enlaces quedan rotos: hay que recrearlos.

### Solo para un proyecto

DSH también lee las skills del proyecto actual. Por ejemplo, en la raíz de un proyecto:

```powershell
$repo = "C:\ruta\a\agent-toolkit"
New-Item -ItemType Directory -Force .agents | Out-Null
New-Item -ItemType Junction -Path .agents\skills -Target "$repo\skills"
```

Recordá que el junction es local: no conviene versionarlo en el proyecto que lo usa. En este mismo repo puede convenir un `.agents/skills` apuntando a `skills/` mientras se desarrollan las skills; en ese caso, agregalo al `.gitignore`.

## Cómo agregar una skill

1. Creá `skills/<nombre-kebab>/SKILL.md`. El nombre debe ser kebab-case (`^[a-z0-9]+(?:-[a-z0-9]+)*$`), idealmente igual al de la carpeta.
2. Empezá el archivo con el frontmatter YAML; `name` y `description` son obligatorios:

   ```markdown
   ---
   name: mi-skill
   description: Qué hace y cuándo usarla, en una frase. Es lo que muestra el catálogo (DSH lo acota a unos 500 caracteres).
   ---

   # Mi skill

   Instrucciones, reglas no negociables, flujo de trabajo, formato de salida y checklist.
   ```

3. Opcional: poné material de apoyo (plantillas, referencias) en `references/` y enlazalo desde `SKILL.md` con ruta relativa, por ejemplo `[Prompt base](references/prompt-base.md)`. No hace falta listar el directorio: se lee solo si se necesita.
4. Si querés controlar la invocación, el frontmatter admite `disable-model-invocation: true` (solo se invoca escribiendo `/nombre`) y `user-invocable: false`. Si se omiten, ambos ámbitos quedan habilitados.
5. Agregá una fila a la tabla de este README y probá que aparezca en el catálogo de tu agente invocándola con `/nombre` o pidiéndola por su nombre.

## MCP propios (previsto)

Cuando se sumen MCP, la idea es que vivan bajo `mcp/`, uno por carpeta, con su propio `README.md`:

```text
mcp/
└── mi-mcp/
    ├── README.md
    ├── .env.example
    └── (código / configuración del servidor)
```

Cada MCP debería documentar: qué problema resuelve, requisitos, variables de entorno, cómo instalarlo/ejecutarlo, qué tools expone y un ejemplo de configuración para DSH u otros clientes. Los secretos reales van en variables de entorno o en un `.env` local (ignorado por Git); en el repo solo van placeholders. Cuando existan, se agregan también a la tabla principal de este README.

## Criterios de las skills

- **`auditoria-cambios-linear`**: evidencia antes que intuición. No confía en la rama local (hace `fetch` y fija hashes/trees), distingue código fusionado de ramas locales, no da por aprobada una issue con bloqueantes ni pruebas críticas omitidas, separa lo verificado de lo hipotético y actualiza el estado de hallazgos anteriores (corregido/parcial/abierto/descartado).
- **`linear-audit-sync`**: nunca escribe sin plan aprobado. No elimina ni archiva nada. Respeta autoría y alcance, y separa tareas de desarrollo de las de infraestructura. Al ejecutar, informa exactamente qué IDs y UUIDs creó o modificó.

## Privacidad y secretos

- No guardes tokens, cookies, contraseñas ni credenciales dentro del repo.
- En los informes y comentarios de Linear no se copian secretos ni cuerpos sensibles de logs.
- Para MCP y scripts, usá variables de entorno y archivos `.env.example` con placeholders; `.env` y variantes locales están en `.gitignore`.
- Las plantillas usan marcadores (`{{…}}`, `[PEGAR AQUÍ …]`): reemplazalos antes de enviar.

## Solución rápida de problemas

- **No aparece una skill:** verificá que el archivo esté exactamente en `skills/<nombre>/SKILL.md`, que el frontmatter YAML abra y cierre con `---`, que `name` sea kebab-case y que `description` no esté vacía. Para la instalación global, comprobá que exista `~/.agents/skills/<nombre>/SKILL.md` (o volvé a correr `npx skills add nelsonp17/agent-toolkit -g -y`); para DSH, que el destino sea una de las raíces de la tabla de instalación. Como último recurso, abrí una sesión nueva del agente.
- **Aparece con una descripción vieja:** el catálogo se actualiza por watcher; si no ocurre, abrí una sesión nueva.
- **Mi conector de Linear usa otros nombres de herramientas:** usá las operaciones equivalentes disponibles; las reglas de la skill no cambian.
- **Cambié de máquina o sistema:** los junctions de Windows no se trasladan; volvé a instalar globalmente con `npx skills add nelsonp17/agent-toolkit -g -y` o copiá las carpetas de `skills/` a la raíz de skills correspondiente.
