# ACU vinculado

Hay partidas que llevan **el mismo análisis** aunque estén en títulos distintos: el mismo tarrajeo en el primer y en el segundo piso, el mismo concreto en dos bloques. Si **vinculas** su ACU, lo editas en una y cambian todas.

## Vincular partidas

1. Selecciona en el árbol las partidas que deben compartir el análisis (al menos dos).
2. Clic derecho → **Vincular ACU…**.
3. Elige **qué ACU manda**: el de esa partida pasa a las demás.

Si alguna partida tiene otra unidad que la que manda, el programa te lo advierte antes de vincular: un mismo ACU con otra unidad suele ser un error.

**Ctrl+Z** deshace el vínculo.

## Qué se comparte y qué no

| Se comparte | Cada partida conserva |
|---|---|
| Los insumos del ACU, con todas sus columnas | Su descripción |
| El rendimiento | Su unidad |
| El precio unitario | Su ítem |
| | Su metrado |

Cambias un insumo, una cantidad o el rendimiento en cualquiera de ellas, y se aplica a todas las del grupo.

## Cómo saber si una partida está vinculada

Arriba del panel **ACU** aparece un aviso **«Vinculado con N partidas»**. Pasa el puntero por encima para ver cuáles son, o haz clic para:

- ir a cualquiera de ellas;
- **Desvincular esta partida**.

## Desvincular

- Una partida: haz clic en el aviso **«Vinculado con N partidas»** → **Desvincular esta partida**.
- Varias: selecciónalas y, con clic derecho, **Desvincular ACU**.

Las partidas desvinculadas **conservan el ACU que tienen**; desde ese momento se editan por separado.

## Duplicar con el vínculo

Con clic derecho sobre una partida, **Duplicar con ACU vinculado** crea una copia que **sigue al original**: si cambias el análisis de una, cambia el de la otra.

El **Duplicar** de siempre (**Ctrl+D**) crea una copia suelta, aunque la original esté vinculada. **Pegar** tampoco arrastra el vínculo.

---

**Siguiente:** [Ajustar a un importe :octicons-arrow-right-24:](ajustar-importe.md){ .md-button .md-button--primary }
