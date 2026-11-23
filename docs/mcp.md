# Conexión con IA (MCP)

Un asistente de IA —Claude, Codex, Gemini, Cursor, VS Code…— puede **consultar y editar tus presupuestos con IngePresupuestos abierto**. Lo que hace se ve en la ventana y se puede deshacer. Usa un estándar llamado **MCP**.

Es distinto de **[Tuxia](tuxia.md)**: Tuxia vive dentro del programa; aquí trabajas desde tu propio asistente. Está **apagada** hasta que la enciendas.

## Encenderla y conectar

1. Inicia sesión y abre **Configuración → Conexión con IA (MCP)**, o **Archivo → Conexión con IA (MCP)…** dentro de un proyecto.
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

**Consultar:** proyectos, partidas, ACU, metrados, totales y pie, biblioteca e insumos; revisar partidas sin metrado, sin ACU o sin precio; ver una imagen de la vista del proyecto; comparar modelos BIM.

**Editar:**

- Crear un proyecto y agregar títulos y partidas (también desde la biblioteca, con su ACU).
- Poner metrados. Si la partida ya tiene planilla, tiene que pedir reemplazarla.
- Cambiar el ACU, el precio de un insumo **en ese proyecto** y el cronograma.
- Aplicar cambios de un [modelo BIM](elaborar/bim.md) y vincular elementos.

**Exportar:** reportes en PDF, y en Excel el presupuesto, insumos, ACU, metrados, gastos generales y el completo. No reemplaza un archivo existente si no se le pide.

**No puede** cambiar el catálogo de insumos ni la biblioteca, ver usuarios ni claves, ni ejecutar código.

!!! example "Cosas que puedes pedirle"
    - «Revisa mi proyecto y dime qué partidas no tienen análisis.»
    - «Agrega un título de Arquitectura con estas partidas de la biblioteca.»
    - «¿Qué cambió en el modelo y cuánto mueve el presupuesto?»

## Deshacer

**Archivo → Deshacer lo último de la IA** (o el botón de la ventana de conexión) devuelve el proyecto a como estaba antes del último cambio del asistente. Se guardan hasta **20 cambios**.

!!! warning "Si editaste después"
    Deshacer también perdería lo que hiciste tú desde entonces. El programa avisa y solo continúa si lo confirmas.

Mientras escribes en una celda, tienes un diálogo abierto o especificaciones sin guardar, los cambios del asistente se rechazan con «ocupado». Puede volver a intentarlo después.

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
