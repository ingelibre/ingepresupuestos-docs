# Metrados

La **Hoja de Metrados** te permite sustentar el metrado de cada partida con una planilla detallada, en lugar de escribir un número suelto.

![Hoja de Metrados con la planilla de sustento](../img/metrados.jpeg)

## La planilla

Para una partida, agregas filas con la descripción del elemento y sus dimensiones:

| Columna | Significado |
|---------|-------------|
| **Descripción** | El elemento medido (ej. «Zapata Z-1»). |
| **N° de elementos** | Cuántos elementos iguales. |
| **Largo · Ancho · Alto** | Las dimensiones. |
| **Parcial** | Se calcula automáticamente. |

El **metrado total** de la partida es la suma de los parciales, y se traslada al presupuesto.

## Cuentas en las celdas

En las celdas de la planilla puedes escribir una **cuenta** en vez de un número, como en una hoja de cálculo. Al salir de la celda se guarda el resultado:

| Escribes | Se guarda |
|----------|-----------|
| `2+3` | 5 |
| `(3.20-0.25)*2` | 5.90 |
| `2x3` | 6 |
| `=4/2` | 2 |

Valen `+`, `-`, `*` (o `x`), `/` y paréntesis; el `=` del principio es opcional. Funciona igual en el panel de Metrados del presupuesto y en la Hoja de Metrados. Si la cuenta no se puede resolver (por ejemplo, `3/0`), la celda queda vacía en vez de guardar un número equivocado.

!!! tip "Metrado manual vs. planilla"
    Puedes escribir el metrado directamente en el árbol de partidas **o** sustentarlo con la planilla. Si usas la planilla, el total manda. El formato de la Hoja de Metrados es el mismo del Presupuesto (títulos en colores, valores a 2 decimales).

## Metrados desde un modelo

Las filas de la planilla también pueden salir de un modelo IFC o de IngeTrazo y actualizarse con él. Si editas a mano una de esas filas, pasa a ser tuya y el modelo ya no la cambia. Ver **[Modelo BIM](bim.md)**.

## Acero de refuerzo

Para partidas de acero hay una planilla especial donde defines el acero por **diámetro**:

- Indicas el diámetro (en pulgadas, ej. `1/2"`, `5/8"`, o métrico), la longitud y el número de elementos.
- IngePresupuestos calcula el **peso en kg** según la tabla de pesos por metro lineal (NTP).

![Planilla de acero por diámetro con peso calculado](../img/acero.jpeg)

Desde la pestaña **Acero**, **«Imprimir…»** y **«Exportar Excel»** sacan **solo la planilla de acero**, con el N° de estructuras y el parcial de cada fila, en vez de toda la Hoja de Metrados.

!!! note "Diámetros"
    Si escribes un diámetro sin comilla (ej. `1/2`), se interpreta como pulgadas (`1/2"`). Los diámetros métricos se dejan tal cual.
