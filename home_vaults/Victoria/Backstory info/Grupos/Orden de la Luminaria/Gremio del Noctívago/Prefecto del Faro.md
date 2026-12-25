---
Líder:
Agrupación: Profesión
Afiliación:
  - "[[Orden de la Luminaria]]"
Ubicación: "[[Svitanie]]"
Ministerio:
  - "[[Educación]]"
Autoridad técnica:
  - "[[Gremio del Noctívago]]"
Régimen: Público
aliases:
  - Prefectos del Faro
  - Prefecta del Faro
  - Prefectas del Faro
tags:
  - "#Grupo"
  - "#Profesión"
---
El prefecto del [[Faros de la Luminaria|Faro]] es un [[Lazarillo|lazarillo]] responsable de la administración y coordinación logística de uno de los [[Faros de la Luminaria|Faros]]. Ejerce sus funciones bajo la autoridad del [[Guardián del Faro|guardián]], al que asesora en cuestiones organizativas.

## Competencias

- Administrar los presupuestos y recursos económicos del [[Faros de la Luminaria|Faro]], conforme al modelo de financiación de los [[Faros de la Luminaria|Faros]] y a las prioridades establecidas por el [[Guardián del Faro|guardián]].
- Gestionar el abastecimiento de materiales, suministros y artefactos necesarios para el funcionamiento de la sede.
- Coordinar el calendario de misiones de los [[Noctívago|noctívagos]] y tramitar las solicitudes de intervención.
- Organizar las visitas de especialistas de otras órdenes del [[Gremio del Noctívago]].
- Mantener los registros administrativos de la actividad de los [[Noctívago|noctívagos]].
- Coordinar al personal auxiliar y supervisar el funcionamiento administrativo de los distintos servicios del [[Faros de la Luminaria|Faro]].

## Autoridad y relaciones institucionales

El prefecto depende administrativamente del ministerio de [[Educación]] y está sujeto a la autoridad del [[Guardián del Faro|guardián]] en el desempeño de sus funciones. Gestiona tanto los recursos ministeriales como las aportaciones de las familias [[Regente|regentes]], sin que su procedencia altere la autonomía operativa del [[Faros de la Luminaria|Faro]].

Su responsabilidad sobre la organización de las misiones es administrativa y logística. La evaluación de las amenazas, la asignación operativa de los [[Noctívago|noctívagos]] y las decisiones estratégicas corresponden al [[Guardián del Faro|guardián]].

> [!narrativa]+ [[Wilbur del Alba|Wilbur]], prefecto de [[Lioncourt]]
> Tras no superar el examen de ingreso de los [[Noctívago|noctívagos]], [[Wilbur del Alba|Wilbur]] encontró su lugar en la administración del [[Faro del Lucero del Alba]]. Su interés por la actividad de los [[Noctívago|cazadores]] le ha permitido adquirir amplios conocimientos sobre sus procedimientos y herramientas, que aplica a la coordinación de misiones, el abastecimiento de artefactos y la organización de visitas de especialistas.
>
> A pesar de la frustración que le produce no haber accedido a la profesión que anhelaba, su meticulosidad y competencia administrativa lo convierten en un apoyo fundamental para [[Reginald del Alba|Reginald]] en la dirección del [[Faro del Lucero del Alba|Faro]].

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
