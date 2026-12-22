# Identidad visual 2027 · Alberto Basalo

Decisiones cerradas. Este repo es la fuente única: el resto de sitios copia o importa desde aquí.

## Tipografía

| Uso | Fuente |
|---|---|
| Marca, anagrama y H1 cortos | **Audiowide** (solo 400) |
| Cuerpo y UI | **Inter** (400–700) |
| Código, editores, screencasts | **Fira Code** (400–700, ligaduras activas) |

- Carga local (`.woff2` autoalojadas) e igual en todos los sitios. Las caras viven en `fonts/` y se declaran en `fonts/fonts.css`.
- Eliminar `Roboto` y `Anonymous Pro`. Audiowide nunca en párrafos ni subtítulos largos.

## Paleta · Atlántico Eléctrico

Azul = acción (botones, enlaces). Verde = resalte. Ámbar = avisos y anuncios, con moderación. Rojo = solo errores.

Contraste WCAG calculado: sobre fondo / sobre superficie.

| Rol | Token | Oscuro | Contraste | Claro | Contraste |
|---|---|---|---|---|---|
| Fondo | `--ab-bg` | `#070D19` | — | `#F8FAFC` | — |
| Superficie | `--ab-surface` | `#0F172A` | — | `#EDF2F7` | — |
| Texto | `--ab-text` | `#E2E8F0` | 15.76:1 / 14.48:1 | `#0F172A` | 17.06:1 / 15.85:1 |
| Texto apagado | `--ab-muted` | `#94A3B8` | 7.58:1 / 6.96:1 | `#475569` | 7.24:1 / 6.73:1 |
| Borde | `--ab-border` | `#1E293B` | — | `#CBD5E1` | — |
| Primario (actuadores, enlaces) | `--ab-primary` | `#60A5FA` | 7.64:1 / 7.02:1 | `#2563EB` | 4.94:1 / 4.59:1 |
| Resalte | `--ab-accent` | `#34D399` | 10.11:1 / 9.29:1 | `#047E58` | 4.86:1 / 4.51:1 |
| Aviso / anuncio | `--ab-warning` | `#FBBF24` | 11.64:1 / 10.69:1 | `#B05109` | 4.98:1 / 4.63:1 |
| Error | `--ab-error` | `#F87171` | 7.03:1 / 6.45:1 | `#DC2626` | 4.62:1 / 4.29:1 |

Texto de botón primario: oscuro `#070D19` sobre `#60A5FA` = 7.64:1 · claro `#FFFFFF` sobre `#2563EB` = 5.17:1.
Todo supera WCAG AA (≥ 4.5:1) sobre el fondo. Única excepción sobre superficie: error claro #DC2626 sobre #EDF2F7 (≥ 3:1, válido para iconos y bordes; en texto de error usar el fondo).

## Símbolo único: `A_`

- `A` de Audiowide + cursor de terminal verde con esquinas redondeadas (y de paso, casi una L de ALberto).
- `A` en tinta neutra por defecto. `A` azul solo en avatares sociales.
- Un solo símbolo para albertobasalo.dev, aicode.academy, aiddbot.com, GitHub, Marp, X y LinkedIn; cambia solo el texto de al lado.
- Archivos: `a-mark-dark.svg`, `a-mark-light.svg`, `a-mark-avatar-dark.svg`, `favicon.svg` (cambia solo con `prefers-color-scheme`). Vectores puros, sin dependencia de fuentes.
- Iconos de UI, slides y gráficos: **Lucide** (lucide.dev), trazo 2 px, `currentColor`.

## CSS: de Pico a Blades

- Migrar a **Blades CSS** (`@sveti/blades` 3.1.4), fork modular de Pico que conserva `--pico-*`.
- Importar `tokens.css` justo después de Blades: define `--ab-*` y los mapea sobre `--pico-*`.
- Borrar `#0172ad` (azul de Pico) y los acentos violeta `#8b5cf6`.

## Estructura en `AlbertoBasalo/albertobasalo`

```
llms.txt        mapa de entrada para agentes
DESIGN.md       guía estándar para agentes
brand/
  BRAND_2027.md
  tokens.css
  fonts/        fonts.css + audiowide, inter, fira-code (.woff2)
  assets/       a-mark-*.svg, favicon.svg
  marp/ab.css   tema Marp "ab" con estos tokens
README.md       perfil de GitHub
```

Cada sitio copia o importa `brand/`; los cambios se hacen solo aquí.

## Siguientes pasos en Grok Build

1. `brand/` con tokens, SVG, Marp y fuentes `.woff2` autoalojadas.
2. Tema Marp `ab`: `@brand/marp/ab.css`.
3. Migrar cada sitio a Blades + `tokens.css` + `favicon.svg`.
4. Exportar PNG 400×400 del avatar para X, LinkedIn y GitHub.
