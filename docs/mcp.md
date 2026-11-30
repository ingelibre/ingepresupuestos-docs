# Conexión con IA (MCP)

Un asistente de IA —Claude, Codex, Gemini, Cursor, VS Code…— puede **consultar y editar tus presupuestos con IngePresupuestos abierto**. Lo que hace se ve en la ventana y se puede deshacer. Usa un estándar llamado **MCP**.

Es distinto de **[Tuxia](tuxia.md)**: Tuxia vive dentro del programa; aquí trabajas desde tu propio asistente. Está **apagada** hasta que la enciendas.

## Encenderla y conectar

1. Inicia sesión y abre **Configuración → Conexión con IA (MCP)**, o **IA → Conexión con IA (MCP)…** dentro de un proyecto.
2. Marca **Conexión encendida**.
3. En **Conectar con**, elige tu programa: Claude Code, Claude Desktop, Codex, Gemini CLI, Cursor, VS Code u **Otro cliente**.
4. Pulsa **Copiar** y pega el texto donde se indica. Ya viene preparado para tu instalación.

| Instalación | Comando |
|---|---|
| Flatpak | `flatpak run com.ingepresupuestos.IngePresupuestos --mcp` |
| Snap | `snap run ingepresupuestos --mcp` |
| AppImage | `/ruta/IngePresupuestos.AppImage --mcp` |
| Windows | `…\ingepresupuestos-mcp.exe` (junto al programa) |

La opción se recuerda: se enciende al volver a iniciar sesión y se apaga al cerrarla.

## Qué puede hacer

El asistente tiene **57 herramientas**. En resumen:

**Consultar:** proyectos, partidas, ACU, sub-partidas, metrados, totales y pie, biblioteca e insumos; revisar partidas sin metrado, sin ACU o sin precio; ver una imagen de la vista del proyecto; comparar modelos BIM. También:

- Las **especificaciones** (cuáles faltan) y la **memoria descriptiva**, con todo lo necesario para redactarlas en una sola consulta: el ACU de cada partida, los montos y el pie.
- Los **gastos generales** detallados y la **fórmula polinómica**, con su K y la incidencia de cada índice.
- El **cronograma** con su ruta crítica y la **curva S** programada y real.
- Las **valorizaciones** y los **requerimientos** de obra.
- **Dónde se usa** un insumo, un costo unitario o una unidad.
- Las **cuadrillas con FSR** y sus categorías (solo lectura).

**Editar:**

- Crear un proyecto y agregar títulos y partidas (también desde la biblioteca, con su ACU).
- Poner metrados. Si la partida ya tiene planilla, tiene que pedir reemplazarla.
- **Multiplicar el metrado** por un factor y poner **separadores** debajo de una fila.
- Cambiar el ACU, el precio de un insumo **en ese proyecto** y el cronograma.
- **Reemplazar un insumo** por otro en los ACU de **un** proyecto.
- Crear **sub-partidas**, usarlas en un ACU y borrar las que nadie usa.
- Redactar **especificaciones** y la **memoria descriptiva**. No reemplaza un texto ni pierde imágenes sin que se lo pidas.
- Detallar los **gastos generales** del pie.
- Proponer y guardar la **fórmula polinómica**. Los coeficientes los calcula el programa con los índices de la obra.
- Crear **valorizaciones** y registrar el metrado ejecutado, con el proyecto **En ejecución**.
- Crear **requerimientos** de obra y redactar su TDR, también con el proyecto **En ejecución**.
- Aplicar cambios de un [modelo BIM](elaborar/bim.md) y vincular elementos.

**Exportar:** reportes en PDF; en Excel el presupuesto, insumos, ACU, metrados, gastos generales y el completo; en Word el resumen, las especificaciones y la memoria; y la fórmula polinómica en PDF y Excel. También el reporte de un solo subpresupuesto y el presupuesto por fórmula polinómica. No reemplaza un archivo existente si no se le pide.

**No puede** cambiar el catálogo de insumos ni la biblioteca, editar las cuadrillas ni el FSR, ver usuarios ni claves, ni ejecutar código. «Reemplazar por…» en todo el catálogo, el gestor de unidades y «Empezar con base limpia» se hacen en el programa (ver [Catálogos y base limpia](catalogos.md)).

## Avisos al redactar

El asistente usa el mismo formato que la IA del programa. Las especificaciones salen con **siete secciones**: descripción, materiales, equipos y herramientas, método de ejecución, control de calidad, método de medición y forma de pago.

Al guardar, el programa le avisa si algo no cuadra, para que lo corrija:

- Una especificación nombra materiales o equipos que el ACU de la partida no tiene.
- La memoria cita un monto total que no es el del presupuesto.
- El cronograma termina después del plazo, o quedan partidas sin duración.

## Pedidos listos

Tu programa de IA los ofrece en su menú: presupuestar el modelo BIM, revisar el presupuesto, qué cambió en el modelo, presupuesto desde una descripción, redactar especificaciones, redactar la memoria descriptiva, armar el cronograma de obra, armar un requerimiento con su TDR y armar la fórmula polinómica.

!!! example "Cosas que puedes pedirle"
    - «Revisa mi proyecto y dime qué partidas no tienen análisis.»
    - «Agrega un título de Arquitectura con estas partidas de la biblioteca.»
    - «¿Qué cambió en el modelo y cuánto mueve el presupuesto?»
    - «Redacta las especificaciones que faltan en el título de Estructuras.»
    - «Arma la fórmula polinómica y explícame cada monomio.»

## Deshacer

**IA → Deshacer lo último de la IA** (o el botón de la ventana de conexión) devuelve el proyecto a como estaba antes del último cambio del asistente. Se guardan hasta **20 cambios**.

!!! warning "Si editaste después"
    Deshacer también perdería lo que hiciste tú desde entonces. El programa avisa y solo continúa si lo confirmas.

Mientras escribes en una celda, tienes un diálogo abierto o especificaciones, memoria o fórmula sin guardar, los cambios del asistente se rechazan con «ocupado». Puede volver a intentarlo después.

## Seguridad y privacidad

- Solo funciona **en tu computadora**, y cada vez que se enciende usa una clave nueva al azar.
- Respeta tu sesión: no ve proyectos ajenos, los invitados solo leen y un proyecto en un [estado](elaborar/estados.md) bloqueado no se edita.
- **Lo que el asistente lee viaja al proveedor de IA que uses.** Si no quieres enviar un presupuesto, no enciendas la conexión.

## Si no conecta

- **«No hay ningún IngePresupuestos…»** — abre el programa, inicia sesión y enciende la conexión.
- **Flatpak de la web** — no necesita nada más.
- **Flatpak de Flathub** — ese paquete no comparte carpetas personales y la conexión puede no encontrarse. En una terminal:

    ```bash
    flatpak override --user --filesystem=~/.local/state/ingepresupuestos:create --filesystem=~/.local/state/ingetrazo:ro com.ingepresupuestos.IngePresupuestos
    ```

    Cierra y vuelve a abrir el programa. Esta solución todavía no está verificada en todos los equipos. La alternativa es el Flatpak de la web o el AppImage.
- **Microsoft Store** — es posible que otros programas no puedan ejecutar el comando. Si pasa, usa el instalador normal.
