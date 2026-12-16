---
Líder: "[[Emilio Cedrón]]"
Agrupación: Ministerio
Afiliación:
  - "[[Orden de la Luminaria]]"
Ubicación: "[[Edén]]"
aliases:
tags:
  - "#Grupo"
---
Responsable de la seguridad pública, la defensa militar, la protección de las instituciones gubernamentales y la formación de los [[Cirio|cirios]]. Dirige a las [[Damas de la Llama Sempiterna|Damas y Caballeros de la Llama Sempiterna]], encargados de la defensa frente a los [[Noditas]] y de asegurar territorios durante las operaciones de reconquista.

Organiza la protección militar de las rutas y las escoltas de convoyes. La administración de rutas y puertos corresponde a [[Política Territorial]], y la investigación especializada de los [[Noditas]] al [[Gremio del Noctívago|gremio de noctívagos]], dependiente de [[Educación]].

## Personal vinculado

- [[Cirio|Cirios]] en formación
- [[Damas de la Llama Sempiterna|Damas y Caballeros de la Llama Sempiterna]]
- Personal auxiliar de defensa

Los [[Diocesano|diocesanos]] de los demás ministerios no dependen de Defensa por el mero hecho de proceder de los [[Cirio|cirios]].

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
