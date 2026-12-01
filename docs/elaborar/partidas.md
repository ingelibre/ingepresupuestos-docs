# Partidas y subpresupuestos

La pestaña **Partidas** es el corazón del presupuesto: aquí armas su estructura jerárquica.

![Árbol de partidas del presupuesto](../img/partidas.jpeg)

## La jerarquía

El presupuesto se organiza como un árbol de varios niveles:

- **Títulos** (y subtítulos): agrupan partidas. No tienen metrado ni precio; su monto es la suma de lo que contienen. Se muestran en colores por nivel (rojo, arándano, morado…).
- **Partidas**: las hojas del árbol. Tienen unidad, metrado y un precio unitario que sale de su análisis de costos.

## Numeración automática

No tienes que escribir los códigos. IngePresupuestos numera las filas automáticamente según su posición y nivel:

```
01            TRABAJOS PRELIMINARES        (título)
01.01           Cartel de obra             (partida)
01.02           Movilización               (partida)
02            MOVIMIENTO DE TIERRAS        (título)
02.01           Excavación                 (partida)
```

Si **reordenas** partidas (arrastrándolas) o cambias su nivel, la numeración se recalcula sola.

!!! note "Más de 99 partidas en un mismo título"
    Los códigos de ese grupo pasan a tres dígitos (`01.001`, `01.002`…) para que ordenen bien en los reportes.

## Partidas por revisar

Si el **precio unitario** de una partida sale en **rojo**, pasa el puntero por encima para ver el motivo:

| Motivo | Qué significa |
|--------|---------------|
| Precio de relleno 1.00 | El precio unitario quedó en 1.00, un valor de relleno. |
| Sin precio | El precio unitario es cero. |
| Sin análisis de costos (ACU) | El precio no sale de sus insumos. |

Antes de **imprimir o exportar** un reporte con precios, el programa avisa si hay partidas con precio 1.00 o sin precio, y puedes continuar o volver a revisar. Las que tienen precio pero no ACU solo se marcan.

El aviso se apaga con **No volver a avisar** o en **Configuración → Decimales**.

## Acciones comunes

Las teclas son las del perfil de IngePresupuestos. Si elegiste otro perfil, mira **[Atajos de teclado](atajos.md)** o pulsa **F1**.

| Quiero… | Cómo |
|---------|------|
| Agregar una partida | **Ins**, o el botón **Partida**. |
| Agregar un título | **Ctrl+Ins** (al mismo nivel) o **Shift+Ins** (subtítulo dentro del título), o el botón **Título**. |
| Subir / bajar de nivel | **Shift+Tab** / **Tab**, o **Alt+←** / **Alt+→**. |
| Mover arriba / abajo | **Alt+↑** / **Alt+↓**. |
| Llevar al principio o al final de su nivel | **Alt+Inicio** / **Alt+Fin**. |
| Reordenar | Arrastra la fila. Si la sueltas sobre otra partida, queda a su lado, no dentro. |
| Copiar partidas entre proyectos | **Ctrl+C** en un proyecto y **Ctrl+V** en otro (conserva ACU, metrados, acero y especificaciones). |
| Mover un título con todo lo suyo | **Ctrl+X** sobre el título y **Ctrl+V** donde va. Se lleva todas sus partidas y, al pegar, los ítems se renumeran. |

## El menú del árbol

Con **clic derecho** sobre el árbol tienes, además de agregar, editar y copiar:

- **Renumerar ítems** — vuelve a numerar el subpresupuesto que tienes a la vista, en el orden del árbol, y cierra los huecos.
- **Esquema** — **Contraer hasta el nivel N** muestra solo las filas hasta ese nivel. También **Expandir todo** y **Expandir solo el título seleccionado**.
- **Ordenar vista** — ordena lo que ves dentro de cada título **por parcial**, **alfabético** o **por metrado**. Solo cambia la vista: la numeración y el orden guardado no se tocan. Una franja arriba del árbol te lo recuerda; haz clic en ella para volver al **orden original**.
- **Separador debajo** — una **línea simple**, **gruesa** o **doble** debajo de la fila (o de las filas seleccionadas). Se ve en pantalla y en el PDF del presupuesto.
- **Multiplicar metrado por un factor…** — ver más abajo.
- **Ajustar a un importe…** — lleva el presupuesto a un total. Ver [Ajustar a un importe](ajustar-importe.md).
- **Asignar ACU de la biblioteca…** — ver [Asignar un ACU de la biblioteca](asignar-acu.md).
- **Vincular ACU…**, **Desvincular ACU** y **Duplicar con ACU vinculado** — ver [ACU vinculado](acu-vinculado.md).

## Multiplicar el metrado por un factor

Sirve, por ejemplo, para pasar de un módulo a cuatro iguales, o para sumar un 10 % a un grupo de partidas.

1. Selecciona las partidas, o un título (entran todas sus partidas).
2. Clic derecho → **Multiplicar metrado por un factor…** (también en el botón **Editar ▾**).
3. Escribe el factor y acepta.

Las partidas con planilla de metrados reciben al final una fila **«Factor ×…»**, para que el sustento cuadre. Las que tienen planilla de acero no cambian. **Ctrl+Z** lo deshace de una vez.

## El total de arriba

El monto de la esquina superior se llama **Total con pie**: es el total del proyecto con todo el pie de presupuesto. Pasa el puntero por encima para ver qué incluye: el costo directo, cada línea activa del pie y el total.

## Subpresupuestos

Cuando una obra tiene varios frentes o especialidades, puedes dividirla en **subpresupuestos** (por ejemplo: Estructuras, Arquitectura, Instalaciones). Cada subpresupuesto agrupa su propio conjunto de partidas, y el Resumen los totaliza por separado y en conjunto.

---

**Siguiente:** [Análisis de Costos Unitarios :octicons-arrow-right-24:](acu.md){ .md-button .md-button--primary }
