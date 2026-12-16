---
Líder: "[[Juliette Dubois]]"
Agrupación: Ministerio
Afiliación:
  - "[[Orden de la Luminaria]]"
Ubicación: "[[Edén]]"
aliases:
tags:
  - "#Grupo"
---
Responsable de la legislación, los tribunales, la resolución de disputas jurídicas, los delitos, los derechos sucesorios y la aplicación de penas. Comprende los registros con efectos jurídicos, diferenciados de la conservación histórica y documental de [[Cultura]].

Interviene en la delimitación de derechos sobre propiedades y terrenos en colaboración con [[Política Territorial]] y [[Economía]]. Los conflictos de autoridad entre instituciones de la [[Orden de la Luminaria|Luminaria]] que no puedan resolverse localmente se elevan a [[La Cúpula]].

## Profesiones vinculadas

- Jueces
- Juristas
- Funcionarios judiciales

> [!todo]+ Organización judicial
> Desarrollar los oficios judiciales, la estructura de los tribunales y sus procedimientos.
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
