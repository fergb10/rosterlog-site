# RosterLog Site — Instrucciones para agentes de IA

Sitio público rosterlog.app (HTML estático en GitHub Pages: se publica al hacer
push a `main`). Para **cualquier** agente y para personas. Las reglas generales
del proyecto están en `../rosterlog-ios/AGENTS.md`.

## 🚦 Flujo de trabajo (obligatorio, desde el 28-nov-2026)

Detalle en `../rosterlog-ios/docs/flujo-de-trabajo.md`. Lo mínimo:

1. **Al empezar:** corre `../rosterlog-ios/scripts/estado.sh` y lee
   `../rosterlog-ios/docs/EN-CURSO.md`.
2. **Directo en `main`; cada push publica el sitio.** Revisa la página en local
   antes de subirla.
3. **Terminado = en `origin/main` + sin ramas sobrantes + tablero al día.**
4. **Al final dile a Fernando en una línea** qué publicaste.

## Reglas del sitio
- **Textos legales:** `privacy.html` y `terms.html` son la versión vigente.
  - Al publicar una versión nueva, la anterior se congela como
    `privacy-AAAA-MM[x].html` / `terms-AAAA-MM[x].html`, con `noindex` (y
    `canonical` a la vigente).
  - **Nunca se borran:** la app guarda qué versión aceptó cada usuario
    (`config/gates.legalVersion`).
- Estilos comunes en `assets/shared.css`.
- Textos en español MX. Diseño con la super regla de RosterLog
  (`../rosterlog-ios/.claude/rules/diseno-super-regla.md`).
