# MS Project

El Gantt de IngePresupuestos se exporta a un **XML estándar (MSPDI)**, el formato de Microsoft Project. Lo importante: es un **formato abierto** que abre no solo en Project, sino también en programas **gratuitos**.

## Programas que lo abren

- **Microsoft Project**
- **ProjectLibre** (gratuito)
- **OpenProj** (gratuito)
- **GanttProject** (gratuito)
- **Primavera P6** también lo lee.

Así no necesitas una licencia de Project para seguir trabajando tu cronograma.

## Cómo exportar

1. En la vista del Gantt, pulsa el botón **📊 MS Project**.
2. Guarda el archivo `.xml`.
3. Ábrelo desde Project, ProjectLibre, OpenProj o GanttProject.

!!! success "Se exporta fiel"
    El XML conserva las duraciones, las dependencias —también las que apuntan a una tarea de más abajo—, los hitos y el calendario. Las tareas mantienen sus relaciones para que el cronograma se vea igual en el otro programa.

!!! note "No es un `.mpp`"
    El formato es **XML MSPDI**, no el `.mpp` binario de Microsoft. La gran ventaja es que los programas libres sí pueden abrir el XML, mientras que el `.mpp` suele requerir Project.

## Traer los cambios de vuelta

1. En Microsoft Project, guarda el archivo como **XML**.
2. En el Gantt de IngePresupuestos, pulsa **🔄 Desde Project** y elige ese XML.
3. Revisa los cambios de **duraciones** y **predecesoras** y confirma.

Las tareas se reconocen por un identificador que escribió la exportación: parte siempre del XML exportado desde IngePresupuestos. Las predecesoras aplicadas se pueden deshacer con **Ctrl + Z**.
