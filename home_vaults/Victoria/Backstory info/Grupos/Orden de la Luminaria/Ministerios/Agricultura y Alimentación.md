---
Líder: "[[Sylvia Courvoisier]]"
Agrupación: Ministerio
Afiliación:
  - "[[Orden de la Luminaria]]"
Ubicación: "[[Edén]]"
aliases:
tags:
  - "#Grupo"
---
Garantiza la producción y el abastecimiento alimentario de [[Svitanie]], mediante la supervisión de cultivos, ganadería, pesca, transformación de alimentos, reservas y comedores públicos. También comprende el cultivo y conservación de especies medicinales.

La producción en ausencia de luz solar exige instalaciones de cultivo adaptadas. Su explotación agrícola corresponde a este ministerio, mientras que las aplicaciones clínicas de las plantas medicinales corresponden a [[Sanidad]].

## Profesiones vinculadas

- Agricultores
- Invernaderistas
- Ganaderos
- Pescadores
- Fungicultores
- Molineros
- Panaderos
- Carniceros
- Charcuteros
- Queseros
- Conserveros
- Cerveceros
- Despenseros
- Cocineros públicos
- [[Herborista|herboristas]]

La regulación comercial de sus productos corresponde a [[Economía]].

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
