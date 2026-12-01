# Cuadrillas con FSR (México y Argentina)

La mano de obra se paga con el **salario real**: el salario nominal multiplicado por el **factor de salario real (FSR)**, que suma lo que la empresa paga encima del jornal. IngePresupuestos lo calcula por ti con uno de dos métodos y arma **cuadrillas** que entran al ACU:

- **México** — el FSR del Reglamento de la LOPSRM, con prestaciones, IMSS e INFONAVIT.
- **Cargas sociales en %** — una lista de porcentajes que se suman, como la planilla de la UOCRA en **Argentina**. Sirve para cualquier país que lo calcule así.

La cadena es esta:

```
Parámetros del proyecto → FSR y salario real de cada categoría → costo de cada cuadrilla → ACU que la usan
```

Si cambias un salario o un parámetro, se recalculan las cuadrillas y los ACU que las usan.

<!-- captura pendiente: pestaña «Cuadrillas (FSR)» de la ventana «Agregar recursos» -->

## Dónde está

En una partida, en el panel **ACU**, pulsa **+ Recurso** y abre la pestaña **Cuadrillas (FSR)**. Las categorías, las cuadrillas y los parámetros son **del proyecto**.

## 1. Revisa los parámetros

Pulsa **Parámetros del FSR…** y elige el **Método**:

- **México (LOPSRM, IMSS e INFONAVIT)**
- **Cargas sociales en % (Argentina y otros)** — ver [más abajo](#cargas-sociales-en-argentina).

Los proyectos nuevos empiezan con el método del país que elegiste en **Configuración → País**: en Argentina, cargas sociales en %; en los demás, el de México.

### Método de México

Los parámetros son los datos iguales para todas las categorías: días del año, aguinaldo, vacaciones y prima vacacional, descansos y festivos, UMA, salario mínimo, las cuotas del IMSS, el retiro, el INFONAVIT y la tabla del CEAV por tramos.

Vienen con los valores de 2026. La **prima de riesgo de trabajo** es solo un ejemplo: pon la de tu registro patronal. Pulsa **Guardar y recalcular**.

El cálculo sigue el Reglamento de la LOPSRM, artículos 190 y 191:

$$
\text{FSR} = (1 + P_s) \times \frac{T_p}{T_l}
$$

donde **Tp** son los días pagados en el año, **Tl** los días laborados y **Ps** las cuotas patronales del año sobre el salario pagado.

### Cargas sociales en % (Argentina) { #cargas-sociales-en-argentina }

Con este método, el FSR es la suma de las cargas sociales sobre el salario por tiempo efectivamente trabajado (el 100 %):

$$
\text{FSR} = \frac{100\,\% + \text{cargas sociales}}{100}
$$

La ventana trae la planilla del **CCT UOCRA 76/75**:

| Concepto | % |
|---|---:|
| Asistencia perfecta | 18,00 |
| Salarios pagados por tiempo no trabajado | 16,14 |
| Asignación por vestimenta | 3,63 |
| Sueldo anual complementario (SAC) | 11,41 |
| Fondo de cese laboral e indemnización por fallecimiento | 16,82 |
| Contribuciones patronales y seguro de vida colectivo obligatorio | 40,17 |
| A.R.T. Aseguradora de Riesgos del Trabajo | 9,47 |
| Viáticos | 20,00 |
| **Total con el 100 % de base** | **235,64** |

Con esos valores el FSR es **2,3564**. Cámbialos por los de tu propio estudio de incidencias:

- edita el concepto o el porcentaje de cualquier fila;
- **Agregar fila** y **Quitar fila** para sumar o quitar conceptos;
- **Valores UOCRA (Argentina)** vuelve a la planilla de fábrica.

Debajo ves el **Total** y el **FSR** mientras escribes. Pulsa **Guardar y recalcular**.

!!! tip "El salario nominal es el de la jornada"
    Con este método, el salario nominal de cada categoría es el de **un día**: el valor hora por las horas de la jornada.

!!! note "Las categorías que ya existen no cambian solas"
    Un proyecto que ya tenía categorías calculadas con el método de México lo conserva. Si quieres pasarlo a cargas sociales en %, cámbialo en **Método** y pulsa **Guardar y recalcular**.

## 2. Crea las categorías

Pulsa **Nueva categoría…** y escribe la descripción (por ejemplo, *Oficial albañil*) y el **salario nominal diario**. El programa calcula el FSR y el salario real por jornada.

Si ya tienes el FSR calculado en otra parte, marca **FSR manual** y escribe de dónde sale en **Procedencia**.

Con una categoría elegida, **Desglose…** muestra el cálculo paso a paso. Con el método de México: días pagados y laborados, salario base de cotización, cada cuota patronal, Ps, FSR y salario real. Con cargas sociales en %: cada carga con su importe, el total, el FSR y el salario real.

## 3. Arma las cuadrillas

Pulsa **Nueva cuadrilla…**, escribe la descripción (por ejemplo, *1 Oficial + 1 Peón*) y cuántos de cada categoría lleva. Ves el **costo de la cuadrilla por jornada** mientras escribes.

## 4. Úsala en el ACU

Elige una categoría o una cuadrilla en la lista, escribe la **Cuadrilla** (cuántas van a la partida) y agrégala, o haz doble clic.

Entra al ACU como **mano de obra por jornada**:

$$
\text{cantidad} = \frac{\text{cuadrilla}}{\text{rendimiento}}
$$

La columna **Usos** de la lista dice en cuántos análisis está cada una.

## Al copiar el proyecto

Las categorías y las cuadrillas se copian al **duplicar** el proyecto y al guardar o importar una copia **`.db`**.

!!! tip "Con el complemento de México"
    El complemento **apu-mexico** arma la matriz de precio unitario con indirectos, financiamiento, utilidad y cargos. Ver **[Complementos](../complementos.md)**.

---

**Siguiente:** [Insumos :octicons-arrow-right-24:](insumos.md){ .md-button .md-button--primary }
