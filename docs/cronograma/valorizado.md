# Cronograma valorizado

El **cronograma valorizado** muestra cuánto se ejecuta —en metrado y en soles— **período por período** (normalmente por mes), repartiendo cada partida a lo largo de su duración programada en el Gantt.

![Cronograma valorizado por período](../img/valorizado.jpeg)

## Cómo se arma

A partir de la programación del Gantt, cada partida se distribuye en los períodos que dura. Para cada mes verás dos columnas por partida:

- **Metrado** ejecutado en el período.
- **Valorización** (el monto en S/) de ese período.

Al pie, los totales por período y el acumulado.

!!! tip "Corte a fin de mes"
    En el selector de período, **Mensual** cuenta 30 días desde el inicio y **Mensual (fin de mes)** corta el último día de cada mes, como las valorizaciones. La elección vale para el valorizado, las adquisiciones, la Curva S y sus reportes en ese proyecto.

!!! tip "Por días laborables"
    Con la casilla **«Por días laborables»** el monto de cada partida se reparte solo entre sus días laborables (sin domingos ni feriados), igual que el cronograma cuenta la duración. Apagada, se reparte entre los días calendario de su barra. El **total no cambia**, solo cuánto cae en cada período. Vale para todos los cronogramas del proyecto y sus reportes.

!!! tip "Tamaño de papel"
    Como esta tabla puede ser muy ancha (muchos meses), al exportarla puedes elegir el tamaño de papel para que entre cómoda.

Este cronograma es la base de la **[Curva S](curva-s.md)** y se complementa con la **[adquisición de insumos](adquisiciones.md)**.
