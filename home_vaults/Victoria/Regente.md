---
Líder:
Agrupación: Profesión
Afiliación: []
Ubicación: "[[Svitanie]]"
Ministerio: []
Autoridad técnica: []
Régimen: Público
aliases:
  - regentes
tags:
  - "#Grupo"
  - "#Profesión"
---
El regente es el representante de la familia noble a la que la [[Orden de la Luminaria|Luminaria]] ha reconocido la autoridad civil sobre una población y sus territorios. Su poder deriva tanto de su patrimonio familiar como de su posición reconocida por el gobierno teocrático de [[Svitanie]]. La condición nobiliaria no implica por sí sola el ejercicio de la regencia.

## Competencias

- Promover el comercio y el desarrollo económico de la población.
- Impulsar el desarrollo urbano y contribuir a la financiación de infraestructuras.
- Administrar las propiedades y los recursos de su familia.
- Colaborar económicamente en el mantenimiento y la mejora de los servicios públicos.
- Participar en las decisiones gubernamentales junto a la autoridad eclesiástica local.

## Relación con la [[Orden de la Luminaria|Luminaria]]

Comparte el gobierno local con el [[Sacerdote|sacerdote]] o el [[Párroco|párroco]], según la población. Su autoridad civil se ejerce dentro del marco establecido por la [[Orden de la Luminaria|Luminaria]], cuya autoridad gubernamental prevalece. Su riqueza y prestigio familiar pueden conferirle una influencia política superior a la que se desprende de sus atribuciones formales.

La regencia no implica por sí misma la pertenencia orgánica a la [[Orden de la Luminaria|Luminaria]] ni la dependencia de un [[Ministerios|ministerio]] concreto.

## Relación con los [[Faros de la Luminaria|Faros]]

El regente puede contribuir a la construcción, mantenimiento y mejora de los [[Faros de la Luminaria|Faros]] de su territorio. Esta aportación complementa la financiación garantizada por [[Educación]] y no le confiere autoridad sobre la dirección operativa de los [[Gremio del Noctívago|noctívagos]].

## Acceso a la regencia

> [!narrativa]+ La recuperación de la regencia de [[Sinar]]
> [[Nicodemus del Alba|Nicodemus]], hijo de los antiguos regentes de [[Sinar]], recuperó el renombre de su apellido familiar tras haber crecido como huérfano en el [[Faro del Lucero del Alba]] de [[Lioncourt]]. Su posición como [[Diocesano|diocesano]] de [[Política Territorial]] le permitió participar en la reconstrucción de la ciudad y recuperar la regencia de sus padres. Su caso ilustra cómo la posición dentro de la [[Orden de la Luminaria|Luminaria]] puede favorecer la recuperación del poder nobiliario. Las implicaciones de su relación con la autoridad eclesiástica se desarrollan en la ficha de [[Sacerdote]].

> [!todo]+ Sucesión y legitimación de la regencia
> Definir, junto con la organización de la nobleza (A15), las condiciones de acceso, sucesión, ratificación y retirada de la regencia, así como las obligaciones específicas de las familias regentes. La posibilidad de una regencia hereditaria sujeta a ratificación de la [[Orden de la Luminaria|Luminaria]] sigue pendiente de confirmación.
> #TODO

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
