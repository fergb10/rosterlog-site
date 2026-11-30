# RosterLog Site — Reglas para agentes de IA

Sitio público rosterlog.app (HTML estático en GitHub Pages; se publica al hacer
push a `main`), para cualquier agente y para personas. Las reglas generales
están en `../rosterlog-ios/AGENTS.md`.

## 👤 Con quién trabajas

El dueño del proyecto es piloto, no programador. Explícale en español MX
sencillo, corto pero concreto, sin jerga; más detalle solo si lo pide. Con
varias opciones, marca la mejor con «(Recomendada)» y di por qué. Cierra cada
respuesta con el estado: terminado, sigue en segundo plano o pendiente (qué
falta y si le toca a él).
Al reportar un error: qué está mal y por qué, el fix que propones, cómo está
hoy y cómo quedaría (con vista previa si se ve), y por qué ese fix lo resuelve.
Términos de aviación: inicio y fin de jornada (en pantalla, siempre «jornada»);
nunca «liberación» ni «rotación». Lista:
`../rosterlog-ios/docs/conocimiento/terminologia-aviacion.md`.

## 🚦 Flujo de trabajo

Detalle en `../rosterlog-ios/docs/flujo-de-trabajo.md`.

1. **Al empezar:** `../rosterlog-ios/scripts/estado.sh` y
   `../rosterlog-ios/docs/EN-CURSO.md` (un tablero para los 4 repos).
2. **Directo en `main`; cada push publica el sitio.** Revisa la página en
   local antes de subirla. Si usas un worktree, se integra con `git merge` y se
   borra en la misma sesión.
3. **Commit, push y deploy no piden permiso**; un «deploy» o «adelante» del
   dueño basta.
4. **Vista previa antes de implementar** lo que se ve, con el diseño real de la
   app (del código y las capturas de referencia), nunca inventado, a tamaño real
   y dentro del marco oficial del aparato (`../rosterlog-ios/tools/marcos-dispositivos/`).
   Si pide un cambio a algo que ya vio, vuélveselo a mostrar antes de aplicarlo.
5. **Terminado = en `origin/main` + sin ramas ni worktrees + tablero al día.**
6. **El conocimiento va a `../rosterlog-ios/docs/conocimiento/`**, nunca solo a
   la memoria de un agente.
7. **Al final, dile al dueño** qué subiste, si ya está en producción, qué tiene
   que probar él y qué quedó abierto.

## Reglas del sitio

- **Textos legales:** `privacy.html` y `terms.html` son la versión vigente.
  - Al publicar una versión nueva, la anterior se congela como
    `privacy-AAAA-MM[x].html` / `terms-AAAA-MM[x].html`, con `noindex` y
    `canonical` a la vigente.
  - **Nunca se borran:** la app guarda qué versión aceptó cada usuario
    (`config/gates.legalVersion`).
- Estilos comunes en `assets/shared.css`.
- Textos en español MX. Diseño con la super regla de RosterLog
  (`../rosterlog-ios/.claude/rules/diseno-super-regla.md`).
