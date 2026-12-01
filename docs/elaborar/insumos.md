# Insumos

La pestaña **Insumos** muestra **todos los recursos del proyecto consolidados**: cada material, mano de obra, equipo y subcontrato con su precio y su incidencia total en la obra.

![Lista consolidada de insumos del proyecto](../img/insumos.jpeg)

## Para qué sirve

- Ver de un vistazo **cuánto pesa cada insumo** en el costo total.
- **Revisar y corregir precios** en un solo lugar (cambiar el precio aquí lo actualiza en todas las partidas que lo usan).
- Detectar y resolver **inconsistencias** de precios.

## Un insumo, un precio

Dentro de un proyecto, cada insumo debería tener **un único precio**. Si el mismo recurso aparece con precios distintos en diferentes partidas (algo común al importar), IngePresupuestos lo **detecta** y te ofrece **unificarlo** al precio que elijas.

## Reemplazar un insumo

Desde la lista de insumos puedes **reemplazar** un recurso por otro en todo el proyecto — útil cuando dos insumos eran en realidad el mismo o quieres sustituir un material.

Para cambiarlo en **todos tus proyectos y en la biblioteca**, hazlo desde el catálogo de insumos. Ver **[Catálogos y base limpia](../catalogos.md#reemplazar-un-insumo-por-otro)**.

!!! note "Incluye los porcentajes"
    Los insumos de tipo porcentaje (como *Herramientas manuales %MO*) también aparecen aquí y se reparten proporcionalmente, para que el listado cuadre con el costo directo.

## Filtrar por tipo

**Ctrl+1** muestra solo la mano de obra, **Ctrl+2** los materiales, **Ctrl+3** los equipos y **Ctrl+5** los subcontratos. **Ctrl+4** vuelve a mostrar todos.

## Proveedor de cada insumo

Cada insumo puede llevar su **Proveedor**: a quién se le compra. Sirve para separar las compras por proveedor.

- En el proyecto: en la pestaña **Insumos**, haz doble clic en un insumo (en cualquier columna menos **Precio U.**) y escribe el **Proveedor** en la ventana **Editar insumo**. Como el resto de esa ventana, el proveedor se guarda en el catálogo global de insumos.
- En el catálogo: **Catálogos → Catálogo de Insumos**, en **Nuevo insumo** o **Editar insumo**.

El campo te sugiere los proveedores que ya escribiste.

En cuanto algún insumo tiene proveedor, aparecen:

- la columna **Proveedor** en la pestaña **Insumos** y en el catálogo;
- el filtro **Todos los proveedores**, para ver solo los de uno, o **Sin proveedor**;
- la sección **Insumos por Proveedor** al final del reporte **Insumos**, con el subtotal y el porcentaje de cada proveedor. Los insumos sin proveedor van al final, en «Sin proveedor».

Si no usas el campo, las pantallas y los reportes quedan como siempre.

## Unir unidades repetidas

En **Catálogos → Catálogo de Insumos → Unidades…** pulsa **Unir repetidas (M2, m2, m²)…**. Ves las distintas formas de escribir una misma unidad y cómo quedarían. Marca las que quieras y pulsa **Unir las marcadas**.

Solo cambia el texto: ningún precio ni cantidad se recalcula. Los presupuestos en revisión, aprobados o ejecutados no se tocan.

La misma ventana **Unidades…** dice dónde se usa cada unidad y permite reemplazarla por otra o quitarla de la lista. Ver **[El gestor de unidades](../catalogos.md#el-gestor-de-unidades)**.
