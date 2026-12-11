# TO-DO

Registro único de pendientes. Una tarea completada se elimina, no se marca.

## Migración

- Migrar los cuatro retos que faltan a sus repositorios: `FCFS`, `HLP`, `PCC` y `SPGC`. `SPS` ya está en `fm-social-proof-section`.

## Galería

- Rediseñar la apariencia de `fm-gallery` con una interfaz elegante y profesional. Antes de elegir, preparar al menos tres propuestas con Claude Design.

## Plantilla y retos

- Mejorar `fm-template`. Los cambios concretos salen de un análisis a fondo de las pantallas actuales de los retos.
- Dar a cada variante de un reto el propósito de mostrar qué se aprendió y qué se hizo distinto respecto a las demás variantes.
- Actualizar los enlaces de todos los retos para que apunten a `fm-gallery`.
- Unificar los *breakpoints*: todos los retos usan los mismos anchos de pantalla.

## Mantenimiento

- Renovar el token `GALLERY_DISPATCH_TOKEN` antes de que caduque el 2027-11-04 y actualizar el secreto en cada reto.

## Sistema de diseño

- Registrar en `docs/DECISIONS.md` la excepción al sistema de sitio web (Tailwind con daisyUI): la galería usa CSS propio con tokens en Astro porque es un escaparate de retos sin producto detrás.
- Añadir a `AGENTS.md` la regla de diseño, con el texto canónico de la nota "Sistemas de Diseño" de `Proyectos-docs/Estandarización/` en el vault: todo cambio visual actualiza antes `docs/DESIGN_SYSTEM.md`, un cambio de sistema (paleta, familia tipográfica, familia de iconos o biblioteca de componentes) se registra antes en `docs/DECISIONS.md`, fuera del archivo de tema solo se usan tokens, y al cerrar un cambio con interfaz se comprueba que respeta `DESIGN_SYSTEM.md`.
- Añadir a la integración continua la comprobación de tokens, que bloquea la fusión: Stylelint con `color-no-hex: true` y `color-named: "never"`, excluyendo solo el archivo donde se definen los tokens.

## Ramas y versiones

- Crear `qa` a partir de `main` y publicarla.
- Añadir a `WORKFLOW.md` la sección "Ramas y versiones": `dev` recibe el trabajo nuevo; `qa` recibe `dev` solo al abrir un ciclo de pruebas y, mientras dura, solo ramas `fix/<caracteristica>`, que salen de `qa`, se fusionan con `--no-ff` en `qa` y en `dev` en cuanto la corrección pasa la prueba, y se borran; la versión se crea en `qa` con `pnpm run release`; `main` avanza con `git merge --ff-only qa` tras un *pull request* de `qa` a `main` con la integración continua en verde, sin el botón de fusionar de GitHub, y después `main` se fusiona en `dev`; `cloud`, si existe, avanza con `--ff-only` hasta `main`. Un error encontrado en `main` sigue el mismo camino, con una versión de parche.
- Añadir el script de versión canónico en `scripts/release.sh` y `"release": "bash scripts/release.sh"` en los *scripts* de `package.json`. Se corre con `pnpm run release --patch|--minor|--major`, solo en `qa` y con el árbol limpio: sube la versión en `package.json`, cierra `## [Unreleased]` de `CHANGELOG.md` si existe, hace el commit `chore(release): vX.Y.Z` y el tag anotado, y no hace *push*.
- Disparar `static.yml` y `tests.yml` en *push* a `dev` y a `qa`, y en *pull request* hacia `main` y hacia `dev`.
- Crear o sustituir el *ruleset* de `main`: `static` y `tests` exigidos, sin *force push* ni borrado, y **sin** exigir *pull request*, porque `main` avanza con un *push* en *fast-forward* desde `qa`. Crear el de `qa`: sin *force push* ni borrado.
- Decidir si GitHub Pages publica desde `cloud`: hoy `deploy.yml` se dispara con cada *push* a `main`. Si se adopta, crear `cloud` desde `main`, con su *ruleset* sin *force push* ni borrado, y cambiar el disparador de `deploy.yml`.
- Actualizar en `AGENTS.md` la línea "Ramas" de "Convenciones".
