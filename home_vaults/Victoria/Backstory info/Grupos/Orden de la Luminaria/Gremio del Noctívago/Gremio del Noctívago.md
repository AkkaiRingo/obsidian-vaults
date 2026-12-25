---
Líder: "[[Ismael Orellana]]"
Agrupación: Gremio
Afiliación:
  - "[[Orden de la Luminaria]]"
Ubicación: "[[Svitanie]]"
aliases:
  - Gremio de Noctívagos
  - gremio de noctívagos
tags:
  - "#Grupo"
---

El Gremio del Noctívago es la organización de la [[Orden de la Luminaria|Luminaria]] dedicada al estudio y la caza especializada de [[Noditas]], así como a la investigación de la [[Maldición del Eclipse|maldición]]. Sus integrantes ejercen la profesión de [[Noctívago|noctívago]].

## Origen

El gremio fue fundado originalmente por [[Penélope]] y [[Ismael Orellana]].

> [!todo]+ Historia del gremio
> Desarrollar las circunstancias de su fundación y su evolución institucional.
> #TODO

## Organización y gobierno

El gremio depende del ministerio de [[Educación]], dirigido por [[Ismael Orellana]], y se organiza en siete órdenes especializadas. Dispone de autonomía técnica y operativa en el ejercicio de sus competencias, dentro de la estructura de la [[Orden de la Luminaria|Luminaria]].

Las órdenes tienen sus sedes en los [[Faros de la Luminaria|Faros]], donde desarrollan sus actividades de investigación, formación y caza. La dirección local corresponde al [[Guardián del Faro|guardián]], asistido en la gestión administrativa por el [[Prefecto del Faro|prefecto]].

## Órdenes

Cada orden se especializa en una de las siete categorías de [[Noditas]] y posee una reliquia que forma parte de su identidad. La especialización determina sus principales ámbitos de investigación y actuación, sin impedir que sus integrantes intervengan frente a otras amenazas.

![[Ordenes del gremio de noctívagos.png]]

```dataview
TABLE Especialidad, Reliquia, Apellido, Ubicación
FROM #Gremio
WHERE Agrupación = "Orden" AND contains(Afiliación, this.file.link)
SORT choice(Especialidad = [[Hambrientos]], 1,
choice(Especialidad = [[Malditos]], 2,
choice(Especialidad = [[Inmateriales]], 3,
choice(Especialidad = [[Bestias]], 4,
choice(Especialidad = [[Engendros]], 5,
choice(Especialidad = [[Consumidos]], 6,
choice(Especialidad = [[Cultistas]], 7, 8))))))) ASC
```

## Colaboración entre órdenes

Las siete órdenes comparten una finalidad común y colaboran cuando una investigación, una amenaza o una operación requiere competencias de distintas especialidades. La distribución territorial de sus sedes no limita su actuación a las inmediaciones de sus respectivos [[Faros de la Luminaria|Faros]].

Además de la caza de [[Noditas]], las órdenes desarrollan funciones complementarias de investigación, asistencia especializada, exploración y mantenimiento de los medios de protección frente a la [[Maldición del Eclipse|maldición]]. Estas competencias pueden ponerse al servicio de otros [[Faros de la Luminaria|Faros]] y órdenes mediante la asignación de especialistas y la colaboración en operaciones conjuntas.

Las órdenes comparten conocimientos y prácticas cuando resultan aplicables a otras especialidades. La distribución concreta de competencias y las particularidades de cada orden se recogen en sus respectivas fichas.

## Relación con la [[Damas de la Llama Sempiterna|Llama Sempiterna]]

A diferencia de la [[Damas de la Llama Sempiterna|Llama Sempiterna]], cuya actividad depende de [[Defensa]], los [[Noctívago|noctívagos]] desarrollan su labor bajo la dirección de [[Educación]], combinando la caza especializada de [[Noditas]] con su estudio y la investigación de la [[Maldición del Eclipse|maldición]].

Mientras que la [[Damas de la Llama Sempiterna|Llama Sempiterna]] intenta acallar la oscuridad con una luz brillante y aplastante, los [[Noctívago|noctívagos]] vagan en la oscuridad para encontrar su núcleo y arrancarlo de raíz.

Esta diferencia de filosofía origina una rivalidad entre ambos colectivos, pese al carácter complementario de sus actividades y a la necesidad de colaborar en determinadas operaciones.

## Miembros actuales

```dataview
TABLE WITHOUT ID file.link AS Nombre, Profesión, row["L. Destino"] AS Destino, Estado, embed(imagen) AS Retrato
FROM #Persona
WHERE contains(Afiliación, this.file.link)
SORT file.name ASC
```

## Antiguos miembros

```dataview
TABLE WITHOUT ID file.link AS Nombre, Estado, embed(imagen) AS Retrato
FROM #Persona
WHERE contains(row["Afiliación anterior"], this.file.link)
AND !contains(Afiliación, this.file.link)
SORT file.name ASC
```
