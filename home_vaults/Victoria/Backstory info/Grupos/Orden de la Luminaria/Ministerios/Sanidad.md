---
Líder: "[[Beatrice St.Claire]]"
Agrupación: Ministerio
Afiliación:
  - "[[Orden de la Luminaria]]"
Ubicación: "[[Edén]]"
aliases:
tags:
  - "#Grupo"
---
Responsable de hospitales, atención médica ordinaria, salud pública, higiene, epidemias y regulación de tratamientos medicinales. Supervisa la aplicación clínica de los productos medicinales, mientras que su cultivo y conservación vegetal corresponden a [[Agricultura y Alimentación]].

La atención médica ordinaria se distingue del diagnóstico y tratamiento especializado de maldiciones y corrupción que desarrolla la [[Orden del Lirio de Plata]]. En la gestión de fallecidos, la evaluación médica corresponde a Sanidad, la custodia material a [[Política Territorial]] y el registro jurídico a [[Justicia]].

## Profesiones vinculadas

- Médicos
- Enfermeros
- Boticarios e inspectores sanitarios

> [!todo]+ Profesiones sanitarias
> Desarrollar las competencias particulares de médicos, boticarios y enfermeros y la organización de sus servicios.
> #TODO

## Miembros actuales

```dataview
TABLE WITHOUT ID
    file.link AS Nombre,
    Profesión,
    row["L. Destino"] AS Destino,
    embed(imagen) AS Retrato
FROM #Persona
WHERE contains(Afiliación, this.file.link)
    OR Ministerio = this.file.link
SORT choice(Ministerio = this.file.link, 0, 1) ASC,
    file.name ASC
```
