# Plan 1.13.1: fondo de las pantallas por color de la cuenta

Spec: [`../specs/2026-12-21-fondo-tema-design.md`](../specs/2026-12-21-fondo-tema-design.md). Web: worktree
`wt/web-fondo-tema` (`dev_fondo_tema`). Raíz: worktree `wt/docs-fondo-tema` (`docs_fondo_tema`).

## Tarea 1: test que falla (TDD)

En `src/shared/tema/colores.test.ts`, junto al test «cada color menos el azul tiene su bloque…», uno nuevo: para cada color
salvo el azul, su bloque `:root[data-tema='<id>'] { … }` contiene `--color-fondo-vista: <fondo>` y ese fondo no es
`#DDE1E7`. Los fondos esperados son los de la tabla de la spec. Ejecutar: falla (los bloques no lo tienen).

## Tarea 2: los 5 fondos

En `src/shared/styles/colores-cuenta.css`, una línea `--color-fondo-vista: …;` en cada bloque (verde `#D9EBE4`, petróleo
`#D9E9EB`, granate `#EBD9DE`, berenjena `#E4D9EB`, grafito `#DCDFE4`) y el comentario de cabecera al día. Ejecutar
`colores.test.ts`: pasa.

## Tarea 3: versión 1.13.1

Subir la versión como la 1.13.0 (`chore: version 1.13.1`): `package.json` y lo que muestre el número en la barra, más la
entrada del CHANGELOG.

## Tarea 4: comprobación

- `npx tsc -b`, `npx eslint` de los ficheros tocados y Vitest completo (con `VITEST_MAX_WORKERS=3`). El fallo conocido de
  `PedidosFiltros` no cuenta.
- Prueba visual con Playwright en local: los 6 colores, captura de cada uno; azul = 0 px de diferencia con la 1.13.0.

## Tarea 5: documentación (raíz)

Doc del módulo `usuarios-y-roles.md` (§ Color de la cuenta: el fondo también cambia, salvo en azul) y nota en
`decisiones/2026-12-18-color-de-la-cuenta.md`. Guion `Apuntes/prod-v1131.md` (solo nginx). Merge, push y tags, solo con el
visto bueno de Imad.
