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
  - sacerdotes
  - sacerdotisa
  - sacerdotisas
tags:
  - "#Grupo"
  - "#Profesión"
---
El sacerdote es un [[Lazarillo|lazarillo]] que ejerce como representante local de la [[Orden de la Luminaria|Luminaria]] y principal autoridad eclesiástica y administrativa de una [[Diócesis|diócesis]]. Tiene su sede en la ciudad principal, donde dirige la vida religiosa de la catedral, y mantiene contacto directo con los obispos de [[La Cúpula]].

## Competencias

- Dirigir las ceremonias religiosas y supervisar al clero de su [[Diócesis|diócesis]], incluidos los [[Párroco|párrocos]].
- Transmitir y aplicar las disposiciones gubernamentales de [[La Cúpula]].
- Representar los intereses de la población ante los [[Ministerios|ministerios]].
- Supervisar los servicios públicos dependientes de la administración eclesiástica.
- Participar en las decisiones políticas, económicas y sociales de la localidad junto al [[Regente|regente]].
- Velar por el cumplimiento de los principios religiosos y las leyes de [[Svitanie]].

## Relación con los [[Ministerios|ministerios]]

Su autoridad territorial abarca todos los ámbitos ministeriales de su [[Diócesis|diócesis]]. Puede adoptar decisiones sin solicitar previamente la aprobación del [[Diocesano|diocesano]] correspondiente, siempre que respete las directrices del [[Ministerios|ministerio]].

Mantiene una comunicación regular con los [[Diocesano|diocesanos]] y supervisa habitualmente la gestión cotidiana de los [[Delegado Ministerial|delegados ministeriales]] de su localidad.

## Relación con el [[Regente|regente]]

Comparte el gobierno de la población con el [[Regente|regente]], aportando la autoridad eclesiástica y administrativa de la [[Orden de la Luminaria|Luminaria]]. Ambos colaboran en las decisiones que afectan a la población, pero el sacerdote ostenta una autoridad gubernamental superior a la del [[Regente|regente]].

> [!relacion]+ [[Nicodemus del Alba|Nicodemus]] e [[Isabella del Alba|Isabella]]
> [[Nicodemus del Alba|Nicodemus]], hijo de los antiguos [[Regente|regentes]] de [[Sinar]], creció como huérfano en el [[Faro del Lucero del Alba]] de [[Lioncourt]]. Su posición como [[Diocesano|diocesano]] de [[Política Territorial]] le permitió participar en la reconstrucción de [[Sinar]], recuperar el renombre de su apellido familiar y retomar el cargo de [[Regente|regente]] que habían ostentado sus padres.
>
> Una vez asegurada esa posición, promovió el nombramiento de [[Isabella del Alba|Isabella]] como sacerdotisa. Su carácter benévolo, gentil y cercano encajaba con la imagen de bienvenida y reacogida que se pretendía construir para la ciudad reconstruida.
> 
> La principal motivación de [[Nicodemus del Alba|Nicodemus]] al promover el nombramiento de [[Isabella del Alba|Isabella]] es preservar y ampliar su poder. Consciente de que la sacerdotisa posee mayor autoridad gubernamental que el [[Regente|regente]], pretende ejercer indirectamente esa autoridad mediante su influencia sobre ella. Conoce su carácter desde que ambos crecían en el [[Faro del Lucero del Alba]] de [[Lioncourt]], etapa en la que probablemente ya ejercía una influencia manipuladora sobre ella.
>
> Aspira así a alcanzar una posición de poder efectivo posiblemente superior a la que tuvieron sus padres. Que [[Isabella del Alba|Isabella]] termine sometiéndose a sus intereses o consiga enfrentarse a él permanece abierto al desarrollo de la historia.

## Relación con los [[Faros de la Luminaria|Faros]]

La autoridad administrativa del sacerdote no le atribuye la dirección operativa de los [[Gremio del Noctívago|noctívagos]]. Las decisiones especializadas relativas a sus actividades corresponden al [[Guardián del Faro|guardián del Faro]], con quien se coordina en los asuntos de interés común.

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
