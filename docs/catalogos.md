# Catálogos y base limpia

Los **catálogos** son las listas que comparten todos tus proyectos: el **catálogo de insumos**, la **biblioteca de costos unitarios**, las **unidades**, la **lista de títulos** y los **índices unificados INEI**.

Los encuentras juntos en **Configuración → Catálogos y datos**, o en el menú **Catálogos** de la barra lateral → **Catálogos y datos…**

<!-- captura pendiente: Configuración → Catálogos y datos, con los botones de cada lista y «Empezar con base limpia» -->

## ¿Dónde se usa?

Antes de cambiar o borrar algo, conviene saber dónde está. Haz **clic derecho** sobre un insumo (en el catálogo de insumos) o sobre un costo unitario (en la biblioteca) y elige **¿Dónde se usa?**

La ventana lista cada sitio: la partida y su proyecto, las sub-partidas, los gastos generales, los análisis de la biblioteca y los documentos de obra. Haz **doble clic** en una fila, o pulsa **Ir a la partida**, para abrirla en su proyecto.

!!! note "Costos unitarios de la biblioteca"
    Cuando agregas una partida desde la biblioteca, su análisis **se copia** al proyecto. Por eso «¿Dónde se usa?» muestra las partidas con la misma descripción y unidad, pero borrar el costo unitario de la biblioteca no cambia esas partidas.

!!! tip "La columna Usos"
    En el catálogo de insumos, la columna **Usos** cuenta las líneas de ACU de tus proyectos. La biblioteca no entra en ese número; «¿Dónde se usa?» sí la muestra.

## Reemplazar un insumo por otro

Clic derecho sobre el insumo → **Reemplazar por…** Busca el insumo que va en su lugar y pulsa **Reemplazar**.

El cambio se hace en todos los análisis de tus proyectos y de la biblioteca. Después, el insumo anterior se borra del catálogo.

- Si el insumo nuevo es de otro tipo, o su unidad se calcula distinto, el programa te avisa antes.
- Los presupuestos **en revisión, aprobados o ejecutados** no se tocan. Si alguno usa el insumo, este se conserva en el catálogo.
- Si tienes abiertos los proyectos afectados, ciérralos y vuelve a abrirlos para ver el cambio.

Para cambiar un insumo **solo dentro de un proyecto**, usa la pestaña **[Insumos](elaborar/insumos.md#reemplazar-un-insumo)** del proyecto.

## Borrar algo que está en uso

Si intentas borrar un insumo que usan algunos análisis, el programa no lo borra sin más. Te ofrece:

- **¿Dónde se usa?** — para revisar antes de decidir.
- **Reemplazar por…** — cambiarlo por otro insumo en todos los análisis y después borrarlo.
- **Eliminar los N sin uso** — si elegiste varios, borrar solo los que nadie usa.

## El gestor de unidades

En el catálogo de insumos, el botón **Unidades…** abre la lista de unidades con dónde se usa cada una: en insumos, en la biblioteca, en partidas y en gastos generales.

| Botón | Qué hace |
|---|---|
| **¿Dónde se usa?** | Lista los sitios que usan esa unidad. |
| **Reemplazar por…** | Cambia una unidad por otra en todos los insumos, costos unitarios, partidas y gastos generales. Por ejemplo, **gbl** por **P.A.** |
| **Quitar de la lista** | Saca de la lista desplegable una unidad que nada usa. **Volver a la lista** la devuelve. |
| **Unir repetidas (M2, m2, m²)…** | Junta las distintas formas de escribir la misma unidad. Ver [Insumos](elaborar/insumos.md#unir-unidades-repetidas). |

!!! warning "Unidades que se calculan distinto"
    Algunas unidades cambian el cálculo: las de cuadrilla, las partidas globales o los redondeos. Si reemplazas una por otra de distinto cálculo, cambiarán cantidades o precios unitarios. El programa te lo avisa y te pide marcar **Entiendo, cambiarla igual**.

Los presupuestos en revisión, aprobados o ejecutados no se tocan.

## Empezar con base limpia

IngePresupuestos trae insumos y costos unitarios **de ejemplo**. Si llegas de otro programa con tus propios precios y análisis, quizá prefieras no verlos.

1. Abre **Configuración → Catálogos y datos** y pulsa **Empezar con base limpia…**
2. Elige qué borrar:
    - **Borrar los costos unitarios de la biblioteca**.
    - **Incluir también lo que no vino de ejemplo** — lo que importaste o creaste tú y no se usa.
    - **Quitar de la lista desplegable las unidades que ya no use nada**.
3. Revisa el resumen: cuántos costos unitarios e insumos se borran, cuántos de ejemplo se quedan porque están en uso y cuántos quedarán.
4. Pulsa **Hacer copia y borrar**.

Tus proyectos **no cambian**: un insumo que usa alguna partida se queda. Antes de borrar, el programa hace una **copia de seguridad** de toda la base y te dice dónde la guardó. Ver **[Respaldos y tus datos](respaldos.md)**.

!!! tip "Si vienes de otro programa"
    Primero **[importa](importar/index.md)** tus presupuestos y después usa la base limpia. Lo que importaste y usas se queda.
