---
Categoría: Edificación
Ubicación: "[[Lioncourt]]"
Afiliación:
  - "[[Orden del Lucero del Alba]]"
aliases:
  - Faro
tags:
  - Lugar
---
El [[Faros de la Luminaria|Faro]] de [[Lioncourt]] es una de las dos sedes actualmente operativas de la [[Orden del Lucero del Alba]]. Su establecimiento constituye una excepción a la distribución tradicional de los [[Faros de la Luminaria|Faros]] entre las siete ciudades principales de [[Svitanie]].

![[Lioncourt.png]]

## Origen y evolución

Tras la destrucción de [[Sinar]], los supervivientes de la catástrofe se refugiaron en [[Lioncourt]], donde se construyó un pequeño [[Faros de la Luminaria|Faro]] provisional para acogerlos y restablecer las actividades de la [[Orden del Lucero del Alba|orden]]. Con el paso de los años, sus instalaciones se ampliaron mediante anexos para atender las necesidades de la población y de los [[Noctívago|noctívagos]].

Aunque su origen fue provisional, desempeña las funciones propias de los demás [[Faros de la Luminaria|Faros]] y no constituye una categoría diferente de edificación.

## Situación actual

En 1501, la reactivación del [[Faros de la Luminaria|Faro]] de [[Sinar]] no ha supuesto el cierre de esta sede. Ambas instalaciones permanecen operativas durante el traslado gradual de miembros de la [[Orden del Lucero del Alba|orden]] a su localidad de origen. La existencia de esta sede adicional no implica la creación de una nueva [[Diócesis|diócesis]].

> [!narrativa]+ Dirección de la sede de [[Lioncourt]]
> [[Reginald del Alba|Reginald]] ejerce como [[Guardián del Faro|guardián]] y [[Wilbur del Alba|Wilbur]] como [[Prefecto del Faro|prefecto]]. La distribución de autoridad entre las dos sedes sigue pendiente de resolución, conforme a lo recogido en la ficha de la [[Orden del Lucero del Alba|orden]].

> [!todo]+ Denominación e individualización de los [[Faros de la Luminaria|Faros]]
> Valorar la adopción de una nomenclatura geográfica para las fichas de los [[Faros de la Luminaria|Faros]], en lugar de denominarlos según la orden que albergan.
>
> La coexistencia de dos [[Faros de la Luminaria|Faros]] pertenecientes a la [[Orden del Lucero del Alba]] hace necesario distinguir entre el [[Faros de la Luminaria|Faro]] de [[Lioncourt]], al que corresponde esta ficha, y el [[Faros de la Luminaria|Faro]] de [[Sinar]].
>
> Revisar los enlaces existentes y las propiedades de las fichas de personajes antes de realizar el cambio de denominación y crear la ficha individual de la sede de [[Sinar]].
> #TODO

## Personal destinado

```dataview
TABLE WITHOUT ID
    file.link AS Nombre,
    Profesión,
    Estado,
    embed(imagen) AS Retrato
FROM #Persona
WHERE row["L. Destino"] = this.file.link
SORT file.name ASC
```
