---
Líder:
Agrupación: Profesión
Afiliación: []
Ubicación:
Ministerio: []
Autoridad técnica: []
Régimen:
aliases:
tags:
  - "#Grupo"
  - "#Profesión"
---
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
