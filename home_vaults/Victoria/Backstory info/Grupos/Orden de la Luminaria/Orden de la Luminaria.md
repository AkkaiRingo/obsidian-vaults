---
Líder: "[[La Cúpula]]"
Agrupación: Orden
Afiliación:
  - "[[Amaunator]]"
Ubicación: "[[Svitanie]]"
Miembros:
aliases:
  - La Luminaria
  - La Lumbre
tags:
  - "#Grupo"
---

![[Orden de la Luminaria.png]]

Orden religiosa de seguidores de [[Amaunator]] que rige [[Svitanie]]. Está liderada por la cámara de obispos conocida como [[La Cúpula]], siendo la líder de todos ellos [[Aurora]]. 
Su objetivo principal es quitar la [[Maldición del Eclipse]] que asola [[Svitanie]] para devolver la luz [[Sempiterna]] del sol de [[Amaunator]] a estas tierras. 

## Organización y gobierno

La Luminaria ejerce el gobierno religioso y civil de [[Svitanie]]. Su autoridad central se articula a través de [[La Cúpula]] y los [[Ministerios|ocho ministerios]]. En el territorio, la administración se organiza en diócesis, bajo la supervisión de los [[Sacerdote|sacerdotes]], en colaboración con los [[Regente|regentes]] locales.

El servicio público se integra en la estructura de la orden mediante los [[Lazarillo|lazarillos]] y los [[Cirio|cirios]]. Los [[Faros de la Luminaria|Faros]] y el [[Gremio del Noctívago]] dependen de [[Educación]]; la actividad militar de la [[Damas de la Llama Sempiterna|Llama Sempiterna]] corresponde a [[Defensa]].

Los conflictos de jurisdicción entre las distintas autoridades de la Luminaria son poco frecuentes y habitualmente se resuelven mediante la coordinación entre las partes implicadas. En el ámbito territorial, el [[Sacerdote|sacerdote]] suele contar con una posición política favorable ante estas discrepancias, aunque ello no le otorga autoridad sobre ámbitos ajenos a sus competencias. Los conflictos que no puedan resolverse localmente se elevan a [[La Cúpula]].

## Grupos miembros
```dataview 
table Agrupación, Líder, Ubicación
from #Grupo 
where startswith(file.folder, this.file.folder) and !regexmatch(file.name, this.file.name) and !contains(Afiliación, [[Gremio del Noctívago]])
sort Ubicación ASC
sort Agrupación ASC
```

## Conceptos
```dataview 
table
where file.folder = this.file.folder and !regexmatch(file.name, this.file.name) and !startswith(file.name, "_") and !contains(file.tags, "#Grupo")
sort file.name ASC
```
