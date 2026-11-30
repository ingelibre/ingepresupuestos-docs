# Sub-partidas

Una **sub-partida** es un análisis propio del proyecto —un mortero, un concreto, una cuadrilla tipo— que entra como **una línea dentro del ACU** de otras partidas. Su precio sale de su propio análisis: si cambias el mortero, cambian todas las partidas que lo usan.

No es una fila del presupuesto: no tiene metrado propio ni aparece en el árbol de partidas.

## Crear una sub-partida

1. Selecciona una partida y, en el panel **ACU**, pulsa **+ Recurso**.
2. Abre la pestaña **Sub-partidas**.
3. Elige cómo crearla:
    - **Nueva…** — escribes la descripción y la unidad; el análisis empieza vacío.
    - **Copiar de…** — copia el análisis de una **partida de este proyecto** o de la **biblioteca**. Desde la biblioteca puedes marcar **Sin precios (solo rendimientos y cantidades)**.

En la misma pestaña puedes **Editar…** (descripción y unidad) o **Eliminar**. Si la sub-partida está en uso, el programa te dice en qué análisis antes de borrarla.

### Borrar las que nadie usa

**Editar ▾ → Purgar sub-partidas no usadas…** lista las sub-partidas que no entran en ningún análisis del proyecto y, si confirmas, las borra. Las que están en uso no se tocan. **Ctrl+Z** lo deshace.

!!! note "Los cambios se guardan al momento"
    Crear, editar o eliminar una sub-partida se graba en el acto, aunque después canceles la ventana.

## Usarla en un ACU

En la pestaña **Sub-partidas**, elige una de la lista, escribe la **Cantidad** y agrégala (o haz doble clic sobre ella). Entra en el análisis como **subcontrato (SC)**.

| Quiero… | Cómo |
|---------|------|
| Ver su desglose sin salir | Clic sobre la línea (▸ / ▾). Las cantidades que se despliegan son **por unidad de la sub-partida**. |
| Abrir su análisis para editarlo | Doble clic, o clic derecho → **Abrir sub-partida**. |
| Volver a la partida | Botón **‹** en la cabecera del panel. |
| Cambiar su nombre o unidad | Clic derecho → **Editar sub-partida…** |
| Cambiar la cantidad | Edita la celda **Cantidad** de la línea. |

El **precio** de la línea no se escribe: se calcula del análisis de la sub-partida.

## Cómo se calcula

- El costo de la sub-partida entra **como un bloque**. Los porcentajes del ACU que la usa (`%MO`, `%MAT`) **no** incluyen la mano de obra ni los materiales que hay dentro de ella.
- Hay **un solo nivel**: una sub-partida no puede contener otra.
- Su unidad no puede ser un porcentaje.

## En los listados y reportes

- **Insumos**, **adquisiciones**, **requerimientos** y **fórmula polinómica** bajan hasta los insumos reales: ves el cemento y la arena, no «mortero».
- El reporte de **ACU** muestra la sub-partida como una línea y añade al final el **análisis de las sub-partidas** usadas.
- Se conservan al duplicar el proyecto, al copiar y pegar partidas y al exportar a `.db`.

!!! note "Al guardar en la biblioteca"
    La biblioteca no tiene sub-partidas: si guardas en ella una partida que usa una, esa línea entra como un insumo con su precio actual.

---

**Siguiente:** [Insumos :octicons-arrow-right-24:](insumos.md){ .md-button .md-button--primary }
