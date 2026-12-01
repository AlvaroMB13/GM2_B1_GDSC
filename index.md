Genómica de la sensibilidad a los fármacos en el cáncer
================
Ángela Junco Díaz, Álvaro Molina Bravo, Mario Otero García
2026-11-26

- [1 **Introducción**](#1-introducción)
- [2 **Materiales y Métodos**](#2-materiales-y-métodos)
  - [2.1 Hipotesis](#21-hipotesis)
- [3 **Resultados**](#3-resultados)
- [4 **Conclusión**](#4-conclusión)
- [5 **Referencias bibliograficas e Informacion de la
  Sesión**](#5-referencias-bibliograficas-e-informacion-de-la-sesión)

<style type="text/css">
  body, h1, h2, h3, h4, h5, h6, p, li, table, .tocify {
    font-family: "Times New Roman", Times, serif !important;
  }
</style>

# 1 **Introducción**

La heterogeneidad molecular entre distintos tipos de cáncer provoca que
dos tumores puedan responder de forma diferente a un mismo fármaco. Para
entender estas posibles diferencias, el proyecto **Genomics of Drug
Sensitivity in Cancer (GDSC)**, desarrollado por el *Wellcome Sanger
Institute* y el *Massachusetts General Hospital*, reúne una de las
mayores bases de datos de farmacogenómica tumoral, disponible en
[Kaggle](https://www.kaggle.com/datasets/samiraalipour/genomics-of-drug-sensitivity-in-cancer-gdsc/data).

A diferencia de otros estudios centrados en un único compuesto, este
dataset cruza más de 240.000 ensayos dosis-respuesta realizados a 1000
líneas celulares humanas (**TCGA_DESC**) frente a 300 fármacos
antitumorales. A través de métricas cuantitativas como el logaritmo
natural de la concentración inhibitoria semimáxima (**LN_IC50**) o el
área bajo la curva (**AUC**), se puede determinar qué tejidos o
alteraciones genómicas hacen que un tumor resulte
<span style="color:red">sensible</span> o
<span style="color:green">resistente</span> frente a una terapia
dirigida.

# 2 **Materiales y Métodos**

## 2.1 Hipotesis

**Hipotesis 1: TCGA_DESC vs LN_IC50**

- Hipótesis nula ($H_0$): la distribución (mediana) de la sensibilidad
  farmacológica (LN_IC50) frente a los inhibidores de la ruta
  seleccionada e sigual en todos los tipos tumorales evaluados. Es
  decir, el tipo de tejido tumoral no influye en la eficacia del
  tratamiento.
- Hipótesis alternativa ($H_1$):Al menos uno de los tipos tumorale
  presnta una mediana de LC_IC50 significativamente diferente al resto,
  lo que indica una sensibilidad o resistencia diferencial según el
  origen del tumor

**Hipotesis 2: Perfil de respuesta farmacológica según el estado MSI y
el tejido tumoral**

- Hipótesis nula ($H_0$): La proporción de ensayos con perfil sensible,
  intermedio y resistente (definidos a partir del `Z_SCORE`) es
  independiente del estado de inestabilidad de microsatelites y del tipo
  de tejido evaluado.
- - Hipótesis alternativa ($H_1$): el perfil de respuesta farmacológica
    depende del estado `MSI` y del tejido de origen del tumor,
    existiendo diferencias estadísticamente significativas en la
    proporción de respuestas sensibles y resistentes entre los grupos
    analizados.

# 3 **Resultados**

# 4 **Conclusión**

# 5 **Referencias bibliograficas e Informacion de la Sesión**
