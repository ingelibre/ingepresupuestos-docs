# Centro de Reportes

El **Centro de Reportes** es donde generas todos los documentos del expediente. Eliges el reporte a la izquierda, lo ves en **vista previa en vivo** al centro, y lo exportas al formato que necesites.

![Centro de Reportes con vista previa](../img/reportes.jpeg)

## Cómo generar un reporte

1. Abre el proyecto y entra al **Centro de Reportes**.
2. Selecciona el reporte en la lista lateral.
3. Revísalo en la **vista previa**.
4. Pulsa **Guardar PDF** o elige otro formato (Excel, Word, ODS, ODT).

## Encabezado y pie con tu marca

Todos los reportes llevan un encabezado con el **logo y los datos de tu empresa**, el nombre del proyecto y el costo, y un pie tripartito con numeración automática de páginas. Configura tu marca con **Configurar formato…**, en la barra del Centro de Reportes.

En el centro del encabezado del PDF van destacados, en negrita, el **nombre de la obra** y, debajo, el **subpresupuesto**. Si la obra tiene varios, cada hoja dice el suyo.

## Columnas y especificación en el presupuesto

En **Configurar formato… → Presupuesto** puedes añadir al reporte de presupuesto (PDF y Excel):

- **Columnas del precio unitario** — cuánto del precio es **mano de obra**, **materiales**, **equipos** y **subcontratos**, según el análisis. El «Presupuesto para Cliente» nunca las lleva.
- **Imprimir la especificación debajo de cada partida** — solo el texto, sin imágenes.

Ambas vienen apagadas. En **Página y texto**, la escala **Compacto máximo** (75 %) ayuda con montos muy grandes.

## Montos grandes: letra estrecha

En **Configurar formato… → Página y texto → Tipografía** elige **Estrecha (Roboto Condensed)**. Deja más sitio a las cifras, útil con montos muy grandes o columnas apretadas. Solo afecta al PDF.

## Hojas sin cortes a medias

En el PDF, **ningún ACU ni título queda partido entre dos hojas**: si no cabe al final de una hoja, pasa entero a la siguiente. Un título no queda solo al pie de una hoja, separado de sus partidas. Lo que es más largo que una hoja sí se parte, para no dejar hojas en blanco.

## Reportes de un solo subpresupuesto

Si la obra tiene más de un subpresupuesto, arriba de la vista previa aparece **Sub-presupuesto:**. Por defecto dice **Todos**; elige uno y el reporte sale **solo con sus partidas**, con su nombre en el encabezado y en la portada, y con su pie y su total.

Funciona con el **Presupuesto**, el **Presupuesto para Cliente**, los **ACU**, los **Insumos**, los **Metrados**, las **Especificaciones** y el **Resumen**:

- **PDF**: en todos ellos.
- **Excel y ODS**: presupuesto, ACU, insumos y metrados.
- **Word y ODT**: resumen y especificaciones.

Si un formato no puede salir por subpresupuesto, su botón se apaga y te dice por qué. Los reportes de toda la obra —memoria, desagregado del pie, fórmula polinómica y cronogramas— muestran **(todo el proyecto)** y no usan el selector.

<!-- captura pendiente: Centro de Reportes con el selector «Sub-presupuesto:» -->

## Separadores según la moneda

Los PDF, Word y Excel usan los separadores de miles y decimales de la **moneda del proyecto**: `1,234.56` en soles y `1.234,56` en pesos colombianos, por ejemplo. Las monedas y sus separadores se editan en **Configuración → País → Monedas…** En Excel las celdas siguen siendo números.

## El Reporte Completo

El **Reporte Completo** une todos los reportes en un solo PDF (memoria, presupuesto, ACU, metrados, insumos, especificaciones, cronogramas, fórmula…), con **numeración global** continua. Ideal para entregar el expediente técnico de una sola vez.

No esperas a que termine: la **portada y el presupuesto se ven al instante** y el resto va apareciendo mientras se genera, así que puedes ir leyendo. Si vuelves a un reporte que no cambió, sale de inmediato.

!!! note "El Completo es siempre de toda la obra"
    El Reporte Completo no se saca por subpresupuesto, porque mezclaría partes de uno solo con partes de toda la obra. Para un subpresupuesto, saca cada reporte por separado.

También existen los **packs** Office (Word/Excel) y LibreOffice (ODT/ODS) para entregar todo en formato editable.

[:octicons-arrow-right-24: Ver los tipos de reporte](tipos.md){ .md-button }
[:octicons-arrow-right-24: Exportar a Excel, Word y más](exportar.md){ .md-button }
