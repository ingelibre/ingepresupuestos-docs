# Tipos de reporte

IngePresupuestos genera **múltiples tipos de reporte**, todos consistentes entre PDF, Excel, Word, ODS y ODT.

| Reporte | Qué contiene |
|---------|--------------|
| **Memoria Descriptiva** | El documento descriptivo del proyecto. |
| **Resumen Ejecutivo** | Presupuesto total, estructura y principales cifras. |
| **Presupuesto** | El presupuesto detallado con partidas, metrados y precios. |
| **Presupuesto para Cliente** | El presupuesto con **precio unitario a todo costo**: los gastos generales y la utilidad quedan disueltos en cada precio unitario, sin mostrar el costo directo por separado. Ideal para presentar un precio cerrado al cliente. |
| **Desagregado del Pie** | El detalle de gastos generales y demás rubros. |
| **Análisis de Costos (ACU)** | El análisis de costos unitarios de cada partida. |
| **Hoja de Metrados** | La planilla de sustento de metrados. |
| **Insumos** | La relación de insumos consolidada. Si algún insumo tiene proveedor, termina con la sección **Insumos por Proveedor**. Ver [Insumos](../elaborar/insumos.md#proveedor-de-cada-insumo). |
| **Insumos por Sub-presupuesto** | Los mismos insumos separados por subpresupuesto, cada uno con su resumen por tipo. Solo aparece si la obra tiene más de un subpresupuesto. |
| **Especificaciones Técnicas** | Las especificaciones de cada partida. |
| **Cronograma — Gantt** | El diagrama de Gantt. |
| **Cronograma Valorizado** | La valorización por período. |
| **Cronograma de Adquisiciones** | Las compras por período. |
| **Curva S** | El avance acumulado. |
| **Presupuesto por Fórmula Polinómica** | Las partidas de cada fórmula polinómica con su subtotal de costo directo y, al final, la incidencia de cada fórmula en la obra. Ver más abajo. |
| **Reporte Completo** | Todo el expediente en un solo documento. |

A esto se suma la **Fórmula Polinómica**, que también se exporta.

!!! tip "Tamaño de papel"
    Los reportes normales salen en **A4**. Los cronogramas anchos (valorizado, adquisiciones) y la Curva S permiten elegir el papel. El **Gantt** ajusta el tamaño automáticamente (de A4 a A0) según la cantidad de tareas.

## Presupuesto por fórmula polinómica

Cuando la obra tiene **varias fórmulas polinómicas**, este reporte separa el presupuesto según la fórmula que reajusta cada parte:

- Cada fórmula sale con las partidas de los subpresupuestos que cubre, sus títulos y su **subtotal de costo directo**.
- Lo que ninguna fórmula cubre sale aparte, para que la suma cuadre.
- Al final, un cuadro con la **incidencia de cada fórmula** sobre el costo directo total.

Sin fórmulas, sale un solo bloque, «Toda la obra». Este reporte sale solo en **PDF**, como el Presupuesto para Cliente. Ver **[Fórmula polinómica](../formula-polinomica.md)**.

## Reportes de un solo subpresupuesto

Varios reportes se pueden sacar solo con las partidas de un subpresupuesto. Ver **[Centro de Reportes](index.md#reportes-de-un-solo-subpresupuesto)**.
