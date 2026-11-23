# Modelo BIM

IngePresupuestos lee modelos **IFC** (de Revit, ArchiCAD, Tekla, IngeTrazo…) y vincula sus elementos con tus partidas. El metrado sale del modelo, y cuando el modelo cambia puedes **actualizarlo** viendo antes qué se moverá.

El programa **no modela**: solo lee, mide y muestra. También puede recibir el metrado de un modelo abierto en **IngeTrazo**.

## Importar un IFC

Desde el panel principal:

1. **Importar**, programa **BIM / IFC**, formato **IFC (.ifc)**.
2. Elige el archivo. Verás los elementos ordenados por **clase, tipo y piso**, con su metrado y sus avisos.
3. Desmarca lo que no quieras presupuestar. Cada partida reúne los elementos marcados de la misma **clase, tipo y unidad**.
4. En **Destino**, elige **Crear un proyecto nuevo** o **Añadir a:** uno que ya tienes.
5. Pulsa **Crear partidas**.

Las partidas se crean **sin precios**, con cada elemento vinculado a la suya.

!!! tip "Exporta el IFC con cantidades"
    Al exportar desde tu programa, incluye las **cantidades base** (*Base Quantities*). Sin ellas el elemento aparece como **sin cantidad** y no suma nada: IngePresupuestos no inventa metrados. Un archivo `.ifczip` hay que descomprimirlo antes.

### Qué significan los avisos

| Aviso | Qué hacer |
|-------|-----------|
| **sin cantidad** | El modelo no trae la medida. Expórtalo con cantidades o mide a mano. |
| **cantidad bruta (sin descontar vanos)** | Solo viene la medida bruta de un elemento con vanos. Revísala. |
| **parte de otro elemento** | Su conjunto ya trae la cantidad; no se mide aparte. |
| **elementos con GlobalId repetido** | Se lee solo el primero. |

## La ventana «Modelo BIM»

Dentro de un proyecto: **BIM → Modelo BIM y vínculos…**, o clic derecho sobre una partida → **Modelo BIM…**

A la izquierda están los elementos del modelo; a la derecha, las partidas y sus vínculos. Un proyecto puede tener varios modelos: **Agregar modelo…** acepta un `.ifc` o un metrado de IngeTrazo en `.json`.

### Vincular elementos a una partida

1. Marca los elementos (puedes **buscar** por nombre, clase, tipo, piso, capa o material, o ver **Solo sin vincular**).
2. Elige la partida a la derecha.
3. En **Medida** deja **Automática (según la unidad)** o elige otra cantidad del modelo.
4. En **Factor** puedes multiplicarla. Por ejemplo, **2** para tarrajear las dos caras.
5. Pulsa **Vincular lo marcado**.

Cada vínculo es **una fila de la [planilla de metrados](metrados.md)**. Si borras esa fila, se deshace el vínculo.

Otras opciones de la ventana:

- **Crear partidas con lo marcado** — crea partidas nuevas a partir de los elementos.
- **ACU de la biblioteca…** — propone análisis parecidos, con la misma unidad, para una partida que aún no tiene ACU.
- **Desvincular seleccionados** — quita los vínculos elegidos y sus filas.
- **Quitar** — quita el modelo y sus vínculos; los metrados que ya escribió **se quedan** en la planilla.

!!! note "Partidas que no se mezclan"
    Si la partida tiene un **metrado escrito a mano**, el programa pregunta antes de reemplazarlo. Si tiene **planilla de acero**, no se puede vincular.

## Actualizar el modelo

1. **BIM → Modelo BIM y vínculos… → Actualizar desde archivo…** y elige la versión nueva.
2. Revisa la comparación: **metrados que cambian** (antes y después), **elementos nuevos**, **cambiados** y **borrados**.
3. Marca lo que quieras y pulsa **Aplicar lo marcado**.

!!! success "Lo tuyo no se toca"
    Las filas escritas a mano, y las que editaste después de vincularlas, **no cambian**. Lo que no marques sigue como está y vuelve a salir la próxima vez.

Los elementos se reconocen por su **GlobalId**. Si ninguno coincide, el programa avisa de que parece otro modelo y pide confirmación.

## Vista 3D

En la ventana Modelo BIM, pulsa **Vista 3D**.

| Acción | Cómo |
|--------|------|
| Girar | Arrastra con el botón izquierdo |
| Desplazar | Arrastra con el botón derecho o central (o **Shift** + arrastrar) |
| Acercar o alejar | Rueda del ratón |
| Seleccionar | Clic; con **Ctrl** sumas más elementos |

- Al hacer clic en el modelo se marcan esos elementos y se va a su partida. Al elegir una partida, se resaltan sus elementos.
- **Encuadrar**, **Aislar**, **Ocultar**, **Mostrar todo** y **Resto transparente** ayudan a ver lo que interesa.
- **Color: por partida** distingue lo que ya tiene partida de lo que no. **Color: materiales** usa los colores del modelo.

La primera vez prepara la geometría y puede tardar; después abre desde una copia guardada en tu equipo. Los modelos muy grandes (más de 8 millones de triángulos) se muestran recortados, con aviso.

!!! info "Si la vista 3D no aparece"
    Necesita **aceleración gráfica** y un componente (IfcOpenShell) que algunas instalaciones pueden no traer. Sin ellos, los metrados desde IFC siguen funcionando: solo falta la vista.

## Con IngeTrazo

Con IngeTrazo abierto y su puente encendido (pestaña **IA** → **Iniciar** en *Puente de IA (MCP)*):

- **BIM → Traer de IngeTrazo abierto…** lee el metrado del modelo y abre la ventana Modelo BIM. Si ese modelo ya está en el proyecto, muestra la comparación.
- **Mostrar en IngeTrazo** (en la ventana Modelo BIM) señala allí los elementos elegidos o los de la partida.

No interviene ninguna IA. Necesita una versión de IngeTrazo que entregue el metrado por su puente. Para ver en 3D un modelo traído así, el programa pide su archivo IFC.

!!! tip "También con un asistente de IA"
    Un asistente conectado por [MCP](../mcp.md) puede comparar el modelo, aplicar cambios y vincular elementos.
