---
Líder: "[[Alma Laguna del Velado]]"
Agrupación: Ministerio
Afiliación:
  - "[[Orden de la Luminaria]]"
Ubicación: "[[Edén]]"
aliases:
tags:
  - "#Grupo"
---
Custodia la memoria histórica de [[Svitanie]] mediante archivos, bibliotecas, conservación y restauración del patrimonio, y supervisa las artes, la prensa y las publicaciones generales. Las imprentas locales autorizadas permiten reproducir publicaciones distribuidas entre diócesis.

La investigación y las publicaciones académicas del [[Gremio del Noctívago|gremio de noctívagos]] corresponden a [[Educación]]. La conservación documental no sustituye la función jurídica de los registros oficiales de [[Justicia]].

## Profesiones vinculadas

- [[Archivista|Archivistas]]
- Cronistas
- Historiadores
- Escribanos
- Registradores
- Bibliotecarios
- Reporteros
- Editores
- Impresores
- Restauradores

Las especialidades documentales se desarrollarán en la ficha de [[Archivista|archivistas]].

> [!todo]+ Artes y patrimonio
> Concretar los oficios artísticos y patrimoniales y su organización.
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
