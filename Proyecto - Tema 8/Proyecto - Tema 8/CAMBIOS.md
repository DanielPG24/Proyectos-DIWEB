# Cambios en la unificación del Proyecto NEXO (Tema 8)

## Sin cambios (iguales en las versiones)
- `assets/` (logo, foto y vídeo): idénticos en las tres.
- `Memoria.md`: mismo contenido en la de ale y la de JuanMi (solo cambiaban los saltos de línea). pino no la incluye en el Tema 8.

## Archivos unificados
| Archivo | De pino | De ale | De JuanMi |
|---|---|---|---|
| `css/base.css` | Variables, tipografía, degradados, pie con imagen | Cabecera fija, etiqueta posicionada, float y clearfix, scroll de tabla | Menú sin Flexbox y sus estados, estados del formulario |
| `css/claro.css`, `oscuro.css` | Paleta completa y logo invertido | — | — |
| `index.html` | Versión entera (rutas relativas y fuente Oswald) | — | Icono W3C |
| `actividades.html` | Base | Etiqueta "Recomendada" | Icono W3C |
| `conocenos.html` | Base | Contenido con nota lateral | Icono W3C |
| `contacto.html` | Base | — | Formulario completo e icono W3C |
| `tarifas.html` | Base | Scroll horizontal (ahora en un `div`) | Icono W3C |

## Conflictos y cómo se resolvieron
- **Nombres de variables:** se usan los de pino (`--color-...`). Se añade `--color-acento` porque la lima no se ve bien sobre fondo claro.
- **Menú:** pino y ale usaban Flexbox; se usa el `inline-block` de JuanMi.
- **Etiqueta destacada:** había dos (un `span` de ale y un `::before` de JuanMi). Queda el `span` con la estrella puesta por `::before`.
- **Cabecera fija:** el logo baja a 200px (140px en móvil) y el menú no se apila, para que no tape la pantalla.
- **Tabla:** el `display: block` de ale se cambia por un contenedor `.tabla-contenedor`, así la tabla ocupa todo el ancho.
- **Formulario:** se quitan los `<br>`, así que sobra el truco CSS que los ocultaba.
- **Icono W3C:** el `style="..."` en línea pasa a la clase `.pie__validador`.
- **Vídeo:** `min()` se cambia por `width` + `max-width`.

## Errores encontrados en los originales
- `index.html` de ale apuntaba a `/Proyecto - Tema 7/...`.
- `index.html` de JuanMi seguía con rutas absolutas, aunque su informe dice que las corrigió.

## Pendiente antes de entregar
- [ ] Probar las 5 páginas en el navegador, en tema claro, oscuro y móvil.
- [ ] Volver a pasar el validador CSS del W3C (la validación de JuanMi era de su CSS, no de este).
- [ ] Rehacer las capturas (las antiguas están en `capturas_anteriores/`).
- [ ] Unir los tres informes de `informes/` (están sin modificar y tienen frases ya superadas).
- [ ] Actualizar `Memoria.md` si la vais a entregar: cita variables antiguas (`--fondo`, `--acento`).
- [ ] El enlace del icono W3C (`check/referer`) solo funciona con la web publicada en internet.
