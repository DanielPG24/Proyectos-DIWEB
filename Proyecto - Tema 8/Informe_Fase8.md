# Informe Fase 8 — Aplicación avanzada de estilos y posicionamiento CSS (Proyecto NEXO)

## 1. Principales mejoras realizadas
- **Sistema visual y tipografía:** Se consolidó la identidad visual de NEXO definiendo variables CSS (`--fuente-principal`, variables de color y variables de espaciado `--espacio-xs` a `--espacio-lg`) sincronizadas entre `claro.css` y `oscuro.css`.
- **Fondos y modelo de cajas:** Se unificó `box-sizing: border-box` en todos los elementos y pseudoelementos, ajustando rellenos, bordes, radios de esquina y contrastes de superficie para garantizar la legibilidad en ambos temas.
- **Distribución y posicionamiento:** Se sustituyó Flexbox en la barra de navegación por `display: inline-block` y alineación centrada, cumpliendo la restricción de la UD8. Se aplicó `position: relative` en enlaces activos y tarjetas, y `position: absolute` en el indicador inferior del enlace activo.
- **Componentes interactivos:** Se personalizaron los enlaces de navegación (`:visited`, `:hover`, `:active`, `:focus-visible`), los campos y botón del formulario (`:focus`, `:checked`, `:disabled`) y se incorporaron pseudoelementos (`::before` y `::after`) para etiquetas destacadas, indicadores de navegación y campos obligatorios.

## 2. Propiedades CSS más relevantes utilizadas
- **Variables y tipografía:** `--fuente-principal`, `--espacio-*`, `font: inherit`, `line-height`, `letter-spacing`.
- **Modelo de cajas y bordes:** `box-sizing: border-box`, `border-radius`, `border-collapse`, `max-width`, `padding`, `margin`.
- **Posicionamiento y visualización:** `display: inline-block`, `position: relative`, `position: absolute`, `vertical-align`.
- **Interactividad y pseudoelementos:** `:hover`, `:visited`, `:active`, `:focus`, `:focus-visible`, `:checked`, `:disabled`, `::before`, `::after`, `accent-color`.

## 3. Problemas detectados y soluciones aplicadas
- **Uso de Flexbox en la navegación:** La versión anterior utilizaba `display: flex` en `.nav__lista`. Se reemplazó por `display: inline-block` en los ítems y enlaces para ajustarse a los contenidos de la UD8 manteniendo la disposición horizontal.
- **Duplicidades y valores fijos en temas:** Existían reglas repetidas entre `base.css`, `claro.css` y `oscuro.css`, así como colores fijos (`#ffffff`, `#555555`) en tarjetas y campos. Se centralizaron todas las reglas estructurales en `base.css` y se dejaron exclusivamente las variables de color en los archivos de tema.
- **Inconsistencia de rutas en `index.html`:** Las rutas absolutas de la fase anterior (`/Proyecto - Tema 7/...`) se corrigieron a rutas relativas (`../...`) para asegurar la carga correcta en local.

## 4. Resultado de la validación CSS (W3C)
Se validaron las tres hojas de estilos (`base.css`, `claro.css` y `oscuro.css`) mediante el Servicio de Validación CSS del W3C (perfil CSS Nivel 3 + SVG). Tras depurar duplicidades y ordenar los bloques comentados, las tres hojas superaron la validación con **0 errores**.

---

## Checklist de comprobación final
- [x] He mantenido y evolucionado mi proyecto anterior.
- [x] He definido una identidad visual coherente (tema claro y oscuro).
- [x] He utilizado propiedades personalizadas de CSS (colores y espaciados).
- [x] He revisado el modelo de cajas de mis componentes (`border-box`, sin desbordamientos).
- [x] He aplicado correctamente las propiedades de posicionamiento sin Flexbox ni Grid.
- [x] He personalizado el menú y los controles del formulario con pseudoclases y pseudoelementos.
- [x] He inspeccionado los elementos con DevTools (paneles *Styles* y *Computed*).
- [x] He validado las hojas de estilos en el validador del W3C.
- [x] He incluido las capturas y el informe solicitados.