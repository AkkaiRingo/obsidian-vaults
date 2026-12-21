---
Líder:
Agrupación: Profesión
Afiliación:
  - "[[Orden de la Luminaria]]"
Ubicación: "[[Svitanie]]"
Ministerio: []
Autoridad técnica: []
Régimen: Público
aliases:
  - delegados ministeriales
  - delegada ministerial
  - delegadas ministeriales
  - delegado
  - delegados
  - delegada
  - delegadas
tags:
  - "#Grupo"
  - "#Profesión"
---
Un delegado ministerial es un [[Lazarillo|lazarillo]] encargado de gestionar los asuntos de un [[Ministerios|ministerio]] en una población de [[Svitanie]]. Su actividad se integra en la administración local de la [[Orden de la Luminaria|Luminaria]], sin constituir una autoridad gubernamental independiente.

## Competencias

- Gestionar las actividades y los servicios locales correspondientes a su [[Ministerios|ministerio]].
- Ejecutar las disposiciones ministeriales y las decisiones de las autoridades competentes.
- Trasladar las necesidades e incidencias de los servicios a las autoridades que supervisan su actividad.

## Relación con el [[Sacerdote|sacerdote]] y el [[Diocesano|diocesano]]

El delegado ministerial responde tanto ante el [[Sacerdote|sacerdote]] de su [[Diócesis|diócesis]] como ante el [[Diocesano|diocesano]] de su [[Ministerios|ministerio]]. El primero supervisa la administración territorial general, mientras que el segundo vela por el cumplimiento de las directrices ministeriales en su ámbito de actuación.

A diferencia del [[Diocesano|diocesano]], el delegado ministerial no representa directamente al obispo ni dispone de autoridad ministerial autónoma. Sus decisiones requieren la supervisión de al menos una de estas dos autoridades, habitualmente el [[Sacerdote|sacerdote]], sin que sea necesaria la aprobación simultánea de ambas.

## Profesionales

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
