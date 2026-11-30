# Complementos

Un **complemento** añade a IngePresupuestos lo que tu trabajo necesita: un **país** con su moneda, sus impuestos y sus análisis, **reportes** propios, **temas** para los reportes, **calculadoras** de metrados o **acciones** sobre el presupuesto.

Todo complemento se instala **apagado**. Nada se activa solo.

<!-- captura pendiente: ventana de complementos, pestaña «Explorar», con las insignias REVISADO y COMUNIDAD -->

## Dónde están

- Dentro de un proyecto: **Complementos ▾ → Administrar complementos…**
- O en **Configuración → Complementos → Gestionar complementos…**

Solo un **administrador** puede instalarlos y activarlos.

La ventana tiene dos pestañas:

- **Explorar** — los complementos disponibles. Puedes buscarlos, filtrarlos por categoría y ordenarlos.
- **Instalados** — los que ya tienes.

## Instalar y activar

1. En **Explorar**, elige el complemento y pulsa **Instalar**. Queda instalado y apagado.
2. Pulsa **Activar…**. Ves el autor, la licencia, los archivos y qué datos cambia.
3. Si el complemento trae código, tienes que aceptar que confías en su autor.

Una vez activo, sus reportes, acciones e importadores aparecen en el menú **Complementos ▾** del proyecto. Los temas aparecen en **Reportes → Tema**.

**Desactivar** y **Desinstalar** no tocan tus proyectos.

!!! warning "Un complemento con código puede hacer lo mismo que el programa"
    Por eso se pide tu aceptación, con el autor y los archivos a la vista. Si cambia un solo archivo, deja de cargarse hasta que lo vuelvas a activar. Los que **solo traen datos** no ejecutan nada.

## Sincronizar: complementos nuevos sin esperar a otra versión

El botón **Sincronizar** trae a **Explorar** la lista de complementos que publican los usuarios. Así llegan los nuevos y sus actualizaciones sin esperar a otra versión de IngePresupuestos. Al abrir la ventana se revisa como mucho una vez al día.

- El archivo de cada complemento se descarga de la **página de su autor** solo cuando pulsas **Instalar**, **Actualizar** o **Detalles**.
- Se comprueba con su **huella SHA-256**: si no coincide, no se instala.
- **No se envía ningún dato tuyo.**

Cuando hay una versión más nueva de un complemento que tienes, aparece **Actualizar**. Como cambia su contenido, hay que volver a activarlo.

!!! note "Versión de Microsoft Store"
    En la versión de Microsoft Store no está **Sincronizar**. Ahí los complementos nuevos llegan con el programa, o los instalas con **Instalar .zip…**

## Las insignias

| Insignia | Qué significa |
|---|---|
| **REVISADO** | Alguien de IngePresupuestos leyó ese archivo exacto. |
| **COMUNIDAD** | Pasó la revisión automática, pero nadie lo leyó a fondo. |
| **INCLUIDO** | Viene con el programa. |
| **SOLO DATOS** | No ejecuta nada. |
| **CÓDIGO** | Trae código: al activarlo se pide tu confianza. |

## Algunos complementos

| Complemento | Qué trae |
|---|---|
| **Venezuela** | Análisis de precios con rendimiento diario, prestaciones sociales y bono de alimentación a la vista, y administración y utilidad en cascada. Importa partidas con código COVENIN desde tu Excel o CSV. No trae partidas ni precios, y todos los porcentajes empiezan en 0. |
| **Argentina** | Pesos, CUIT, IVA y «rubro» en lugar de «título». Reporte de materiales y mano de obra por partida. Cada subcontrato puede llevar su porcentaje o **dos importes** (materiales y mano de obra). Análisis de precios con el **subtotal debajo de cada grupo**. El índice CAC viene vacío: lo importas con **Importar índice…** |
| **Matriz de precio unitario (México)** | Indirectos, financiamiento, utilidad y cargos en cascada, con los porcentajes por proyecto. Combínalo con las **[cuadrillas con FSR](elaborar/cuadrillas.md)**. |
| **Brasil, España, Italia, Honduras, República Dominicana, Chile** | Vocabulario, impuestos y reportes de cada país. |
| **Calculadoras** | Acero de columnas y vigas, movimiento de tierras, ladrillos y mortero, dosificación de concreto, zapatas. |
| **Ajustar total** | Escala los precios del proyecto para llegar a un total, con vista previa. |
| **Temas** | Otros estilos para los reportes. |

La lista completa está en **Explorar**.

## Publicar el tuyo

Si creas un complemento, puedes compartirlo desde **tu propio repositorio público de GitHub**, con licencia libre. En el catálogo solo queda una ficha con su dirección y su huella.

1. En **Instalados**, abre el menú **⋯** de tu complemento y elige **Publicar…**
2. Escribe la dirección de tu repositorio.
3. Guarda el `.zip`.
4. Súbelo a una versión (*release*) de tu repositorio y propón la ficha.

El programa te guía en esos cuatro pasos, prepara el archivo y abre las páginas, pero **no sube nada por su cuenta**. Una revisión automática lee la ficha sin ejecutar el código, y la primera vez la aprueba una persona.

Para crear uno desde cero, en la ventana de complementos pulsa **Crear complemento…** La guía para programadores está en el [repositorio del programa](https://github.com/ingelibre/ingepresupuestos/blob/main/docs/complementos.md).

## Si algo va mal

Si un complemento falla al cargar, queda apagado y el programa arranca igual. Si aun así el programa no abre, arráncalo con la opción `--sin-complementos`: no se carga ninguno.
