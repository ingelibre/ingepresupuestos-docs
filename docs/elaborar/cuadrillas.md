# Cuadrillas con FSR (México)

En México la mano de obra se paga con el **salario real**: el salario nominal multiplicado por el **factor de salario real (FSR)**, que suma las prestaciones, el IMSS y el INFONAVIT. IngePresupuestos lo calcula por ti y arma **cuadrillas** que entran al ACU.

La cadena es esta:

```
Parámetros del proyecto → FSR y salario real de cada categoría → costo de cada cuadrilla → ACU que la usan
```

Si cambias un salario o un parámetro, se recalculan las cuadrillas y los ACU que las usan.

<!-- captura pendiente: pestaña «Cuadrillas (FSR)» de la ventana «Agregar recursos» -->

## Dónde está

En una partida, en el panel **ACU**, pulsa **+ Recurso** y abre la pestaña **Cuadrillas (FSR)**. Las categorías, las cuadrillas y los parámetros son **del proyecto**.

## 1. Revisa los parámetros

Pulsa **Parámetros del FSR…**. Son los datos iguales para todas las categorías: días del año, aguinaldo, vacaciones y prima vacacional, descansos y festivos, UMA, salario mínimo, las cuotas del IMSS, el retiro, el INFONAVIT y la tabla del CEAV por tramos.

Vienen con los valores de 2026. La **prima de riesgo de trabajo** es solo un ejemplo: pon la de tu registro patronal. Pulsa **Guardar y recalcular**.

El cálculo sigue el Reglamento de la LOPSRM, artículos 190 y 191:

$$
\text{FSR} = (1 + P_s) \times \frac{T_p}{T_l}
$$

donde **Tp** son los días pagados en el año, **Tl** los días laborados y **Ps** las cuotas patronales del año sobre el salario pagado.

## 2. Crea las categorías

Pulsa **Nueva categoría…** y escribe la descripción (por ejemplo, *Oficial albañil*) y el **salario nominal diario**. El programa calcula el FSR y el salario real por jornada.

Si ya tienes el FSR calculado en otra parte, marca **FSR manual** y escribe de dónde sale en **Procedencia**.

Con una categoría elegida, **Desglose…** muestra el cálculo paso a paso: días pagados y laborados, salario base de cotización, cada cuota patronal, Ps, FSR y salario real.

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
