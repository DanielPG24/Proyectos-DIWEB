# Fase 8 – Apartados 1 y 2: Sistema visual y fondos (NEXO)

## Apartado 1. Sistema visual y tipografía

### Paleta de colores
- **Principal:** carbón del logotipo (`#1f1f1a`).
- **Secundario:** lima (`#d4f55a`), tomado del botón de la foto de portada.
- **Fondo, superficie, tarjeta, texto, texto suave y borde** definidos para tema claro y oscuro.

### Propiedades personalizadas (variables CSS)
- **Colores** (unas 15 en `claro.css` y `oscuro.css`, con los mismos nombres y distinto valor): `--color-principal`, `--color-secundario`, `--color-fondo`, `--color-superficie`, `--color-tarjeta`, `--color-texto`, `--color-borde`, etc.
- **Tipografía** (en `base.css`): `--fuente-base`, `--fuente-titulos`, `--fs-h1`, `--fs-h2`, `--fs-h3`, `--fs-texto`.
- **Espaciado y formas:** `--espacio-s`, `--espacio`, `--espacio-l`, `--radio`.

### Tipografía
- **Texto general:** pila de fuentes del sistema (`Segoe UI`, Roboto, Arial…).
- **Títulos:** Oswald (enlazada desde Google Fonts en el `<head>` de las 5 páginas), con alternativas Impact y Arial Narrow.
- **Tamaños diferenciados:** H1 (título), H2 (subtítulo), H3 (título de tarjeta) y párrafos.
- **Texto:** interlineado 1.6 en párrafos y 1.2 en títulos, alineación a la izquierda, ancho máximo de 70 caracteres, `letter-spacing` y `text-transform: uppercase` en títulos.

## Apartado 2. Fondos y presentación visual

- **Gradientes CSS:**
  - Cabecera: `linear-gradient` vertical con franja lima inferior.
  - Tarjeta destacada: degradado diagonal sutil.
  - Pie: velo degradado horizontal sobre la imagen de fondo.
- **Imagen de fondo:** el pie usa `foto_inicio.png` con `background-position: right 40%`, `background-repeat: no-repeat` y `background-size: cover`. El velo oscuro tapa el texto incluido en la foto y deja ver la figura de la derecha.
- **Colores de fondo coherentes:** cabecera de la tabla en color principal con texto blanco, filas pares en color de superficie, tarjetas y campos del formulario en color de tarjeta.
- **Legibilidad:** se ha comprobado el contraste del texto sobre cada fondo en ambos temas.

## Organización del CSS

- `base.css` ordenado en 7 bloques con comentarios: variables, reset y tipografía, cabecera y navegación, contenido y componentes, formulario y botón, pie con imagen de fondo, adaptación a móvil.
- `claro.css` y `oscuro.css` solo contienen variables de color (y el logo invertido en oscuro), por lo que no se sobrescriben reglas entre hojas.
- Se mantiene el funcionamiento de los temas claro y oscuro.

## Otros cambios realizados

- Renombrado de variables (`--acento` → `--color-secundario`, etc.) y actualización de todo el CSS.
- Eliminado el salto doble en las etiquetas del formulario de contacto (`.formulario__etiqueta + br { display: none; }`).
- Logo invertido (`filter: invert(1)`) en el tema oscuro para que sea visible.

## Pendiente

- El menú sigue usando Flexbox; la fase 8 lo prohíbe, y se resolverá en el apartado 5 (por ejemplo con `display: inline-block`).
- Pasar el validador CSS del W3C y añadir los resultados al informe.