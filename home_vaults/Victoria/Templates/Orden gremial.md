---
Reliquia:
Especialidad:
Ubicación:
Apellido:
Líder:
Afiliación:
  - "[[Orden de la Luminaria]]"
  - "[[Ismael Orellana]]"
Agrupación: Orden
aliases:
tags:
  - "#Grupo"
  - Gremio
---

## Miembros actuales

```dataview
TABLE WITHOUT ID file.link AS Nombre, row["L. Destino"] AS Destino, Estado, embed(imagen) AS Retrato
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
