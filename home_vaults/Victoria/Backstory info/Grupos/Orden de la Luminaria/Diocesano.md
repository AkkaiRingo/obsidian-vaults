---
Líder: "[[La Cúpula]]"
Agrupación: Profesión
Afiliación:
  - "[[Orden de la Luminaria]]"
Ubicación: "[[Edén]]"
Ministerio: []
Autoridad técnica: []
Régimen: Público
aliases:
  - Diocesanos
  - diocesana
  - diocesanas
tags:
  - "#Grupo"
  - "#Profesión"
---
Un diocesano es un [[Cirio|cirio]] elegido por un obispo de [[La Cúpula]] para representar a su [[Ministerios|ministerio]] en una [[Diócesis|diócesis]] de [[Svitanie]]. Ejerce la autoridad ministerial que le delega su obispo, circunscrita al ámbito de competencias de su [[Ministerios|ministerio]] y a la demarcación que tiene asignada.

Generalmente reside en [[Edén]], cerca de su obispo, y realiza visitas periódicas a la [[Diócesis|diócesis]] de la que es responsable, manteniendo una comunicación regular con sus autoridades locales.

## Competencias

- Representar a su obispo ante las autoridades de la [[Diócesis|diócesis]].
- Supervisar el cumplimiento de las directrices de su [[Ministerios|ministerio]] en el territorio asignado.
- Trasladar a su obispo las necesidades, incidencias y propuestas de las poblaciones de la [[Diócesis|diócesis]] relativas a su ámbito ministerial.
- Coordinar con el [[Sacerdote|sacerdote]] la aplicación de las disposiciones ministeriales.
- Supervisar y orientar la gestión de los [[Delegado Ministerial|delegados ministeriales]] de su ámbito de actuación.

## Relación con el [[Sacerdote|sacerdote]]

El diocesano representa la autoridad sectorial de su [[Ministerios|ministerio]], mientras que el [[Sacerdote|sacerdote]] ejerce la autoridad gubernamental general de la [[Diócesis|diócesis]]. Ambos deben coordinarse, sin que el diocesano esté subordinado jerárquicamente al [[Sacerdote|sacerdote]]. Los límites de la capacidad de decisión territorial se recogen en la ficha de [[Sacerdote]].

## Relación con los [[Delegado Ministerial|delegados ministeriales]]

Los [[Delegado Ministerial|delegados ministeriales]] son [[Lazarillo|lazarillos]] que se ocupan de la gestión cotidiana de los servicios ministeriales en cada población. A diferencia del diocesano, no ostentan autoridad ministerial autónoma y actúan bajo la supervisión del diocesano correspondiente o del [[Sacerdote|sacerdote]], habitualmente este último.

## Acceso al cargo

La actividad diocesana constituye uno de los itinerarios profesionales de los [[Cirio|cirios]] tras completar su formación, como alternativa al servicio en la [[Damas de la Llama Sempiterna|Llama Sempiterna]]. La mayoría de los obispos de [[La Cúpula]] proceden de esta trayectoria.

> [!narrativa]+ [[Nicodemus del Alba|Nicodemus]] y la reconstrucción de [[Sinar]]
> [[Nicodemus del Alba|Nicodemus]] optó por la actividad diocesana tras completar su formación como [[Cirio|cirio]]. Su posición como diocesano de [[Política Territorial]] le permitió participar en los procesos de reconstrucción de [[Sinar]] y contribuyó a la recuperación de la regencia familiar. Su caso ilustra cómo la representación ministerial puede coexistir con el ejercicio del cargo de [[Regente|regente]]. Las implicaciones de esta situación se desarrollan en las fichas de [[Regente]] y [[Sacerdote]].

> [!todo]+ Distribución de los diocesanos
> Concretar el número de diocesanos y la distribución de las responsabilidades territoriales entre los representantes de cada [[Ministerios|ministerio]].
> #TODO

## Profesionales

```dataview
TABLE WITHOUT ID
    file.link AS Nombre,
    row["L. Residencia"] AS Residencia,
    row["L. Destino"] AS Destino,
    Estado,
    embed(imagen) AS Retrato
FROM #Persona
WHERE contains(Profesión, this.file.link)
SORT file.name ASC
```
