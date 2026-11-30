# Pie de presupuesto

El **pie de presupuesto** son los rubros que se suman al costo directo para llegar al presupuesto total: gastos generales, utilidad, IGV, supervisión, expediente técnico, liquidación, etc.

![Pie de presupuesto con sus rubros](../img/pie.jpeg)

## Cómo se calcula el total

```
Costo Directo  (suma de todas las partidas)
+ Gastos Generales
+ Utilidad
= Subtotal
+ IGV
= Presupuesto Total
```

Cada proyecto puede activar los rubros que necesite (supervisión, expediente, liquidación, controversias, etc.).

!!! note "Al importar entran desactivados"
    Cuando importas de otro programa, todos los rubros del pie se cargan **desactivados** para no asumir valores que no correspondan. Actívalos y ajústalos según tu obra.

## Rubros con detalle (modelo «Cantidad»)

Algunos rubros, como los **gastos generales**, se pueden detallar línea por línea. Cada línea se calcula:

$$
\text{Total} = \text{cantidad} \times \frac{\%\text{participación}}{100} \times \text{precio}
$$

Esto te permite sustentar, por ejemplo, el sueldo de un residente al 100% de participación durante todo el plazo, o un equipo al 50%.

**+ Ítem**, **+ Grupo** y **Pegar** insertan la fila nueva justo **debajo de la fila seleccionada**. Sin selección, va al final. **Ins** en la tabla también agrega un ítem.

Cada rubro puede llevarse de dos formas, con el selector **Con detalle / Monto manual**:

- **Con detalle** — la tabla línea por línea de arriba.
- **Monto manual** — un único importe que escribes directamente.

En ambos casos, el **total del rubro** se muestra arriba, junto al selector, para verlo sin bajar al pie.

## Monto fijo a la vista

En **Agregar línea**, el botón **Monto fijo** crea una línea con un importe que se escribe directamente en la lista del pie. Las líneas que llevas en modo **Monto manual** también se editan ahí.

## Nombre del total y subtotales destacados

- En **Nombre del total final** escribe cómo se llama el total en tu proyecto, por ejemplo «Costo de inversión». Vacío, se usa *PRESUPUESTO TOTAL*. El nombre sale en la vista y en los reportes.
- La estrella **☆ / ★** de un **Separador** lo destaca como total en la vista y en los reportes.

## El total arriba del proyecto

En la esquina superior del proyecto, **Total con pie** muestra el total con todo el pie. Pasa el puntero por encima para ver el costo directo, cada línea activa del pie y el total.

## Plantillas precargadas

Para no empezar de cero, IngePresupuestos trae **plantillas** de gastos generales, supervisión, expediente y liquidación. Úsalas con el botón **Cargar plantilla** y ajusta los montos a tu proyecto.

## Firmas

En el pie también defines los profesionales responsables (proyectista, jefe de proyecto, etc.) que aparecen en las firmas de los reportes.
