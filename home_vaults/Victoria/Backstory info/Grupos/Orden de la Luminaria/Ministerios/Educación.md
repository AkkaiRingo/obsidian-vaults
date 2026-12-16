---
Líder: "[[Ismael Orellana]]"
Agrupación: Ministerio
Afiliación:
  - "[[Orden de la Luminaria]]"
Ubicación: "[[Edén]]"
aliases:
tags:
  - "#Grupo"
---
Supervisa los [[Faros de la Luminaria|Faros]], sus orfanatos, colegios y academias, la escolarización pública y la formación especializada del [[Gremio del Noctívago|gremio de noctívagos]]. Dirige administrativamente las siete órdenes y sostiene su investigación y publicaciones académicas, respetando su autonomía operativa especializada.

Garantiza la financiación necesaria para el funcionamiento de los [[Faros de la Luminaria|Faros]] y del [[Gremio del Noctívago|gremio de noctívagos]], incluida la formación, los salarios, el instrumental y la investigación. Las aportaciones de las familias regentes complementan esa financiación.

## Profesiones vinculadas

- [[Guardián del Faro|Guardianes del Faro]]
- [[Prefecto del Faro|prefectos]]
- [[Gremio del Noctívago|noctívagos]]
- Profesores
- Cuidadores

La presencia de otros profesionales en un [[Faros de la Luminaria|Faro]] no implica su adscripción administrativa a Educación.

La formación profesional de los [[Lazarillo|lazarillos]] se realiza en las instalaciones apropiadas para cada oficio, no necesariamente en los [[Faros de la Luminaria|Faros]].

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
