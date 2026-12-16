# Informe Técnico — Parte B: Modelo de cajas, dimensiones y posicionamiento

## 1. Modelo de cajas y dimensiones (Apartado 3)
Se han revisado y ajustado los componentes principales de la interfaz aplicando `box-sizing: border-box` para garantizar que los rellenos y bordes no alteren las dimensiones totales ni provoquen desbordamientos horizontales:

* **Tarjetas de actividades (`.tarjeta` y `.tarjeta--destacada`):** Se han definido márgenes verticales (`20px 0`), rellenos internos (`22px 24px`, ampliado a `padding-top: 28px` en la tarjeta destacada para alojar la insignia), bordes diferenciados (`1px` frente a `2px`), `border-radius: 10px` y `overflow-wrap: break-word` para evitar cortes de texto.
* **Tabla de precios (`.tabla-tarifas`):** Se ha configurado `max-width: 100%` junto con `overflow-x: auto` para evitar desbordamientos en pantallas estrechas.
* **Formulario de contacto (`.formulario`):** Se ha delimitado su ancho (`width: 100%`, `max-width: 650px`) y añadido relleno interior (`padding: 20px`), borde y esquinas redondeadas (`border-radius: 8px`).
* **Adaptación en pantallas pequeñas (`@media (max-width: 700px)`):** La nota lateral pasa a ocupar el `100%` del ancho (`float: none`) para mantener la legibilidad sin solapamientos.

## 2. Distribución y posicionamiento (Apartado 4)
Se han aplicado técnicas de posicionamiento clásico y flotación (sin recurrir a Flexbox ni Grid) justificadas por necesidades reales de diseño:

* **Posicionamiento relativo y absoluto (`actividades.html`):** La tarjeta destacada (`.tarjeta--posicionada`) establece `position: relative` y `z-index: 1` como contexto de referencia para situar la insignia `.tarjeta__etiqueta` mediante `position: absolute` (`top: -12px`, `right: 18px`) en su esquina superior derecha.
* **Control de apilamiento (`z-index`) y cabecera fija (`position: sticky`):** El `.encabezado` incorpora `position: sticky` (`top: 0`) con `z-index: 10` para mantener accesible la navegación durante el desplazamiento y asegurarse de que quede siempre por encima de la etiqueta posicionada (`z-index: 2`).
* **Flotación y limpieza (`float` y `clear` en `conocenos.html`):** El bloque informativo `.nota-lateral` se ha distribuido a la derecha mediante `float: right` con márgenes de separación (`0 0 16px 20px`), empleando la clase auxiliar `.clearfix::after` (`clear: both`) en su contenedor `.bloque-flotante` para evitar el colapso de altura.

## 3. Propiedades CSS más relevantes utilizadas
* **Modelo de cajas:** `box-sizing: border-box`, `width`, `max-width`, `padding`, `margin`, `border`, `border-radius`, `overflow-x`, `overflow-wrap`.
* **Posicionamiento y flujo:** `position: relative`, `position: absolute`, `position: sticky`, `top`, `right`, `z-index`, `float`, `clear`.