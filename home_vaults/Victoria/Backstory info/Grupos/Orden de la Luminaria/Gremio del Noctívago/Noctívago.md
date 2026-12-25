---
Líder:
Agrupación: Profesión
Afiliación:
  - "[[Orden de la Luminaria]]"
  - "[[Gremio del Noctívago]]"
Ubicación: "[[Svitanie]]"
Ministerio:
  - "[[Educación]]"
Autoridad técnica:
  - "[[Gremio del Noctívago]]"
Régimen: Público
aliases:
  - noctívagos
  - noctívaga
  - noctívagas
  - cazador
  - cazadores
  - cazadora
  - cazadoras
tags:
  - "#Grupo"
  - "#Profesión"
---
Los noctívagos son profesionales especializados en la caza y el estudio de los [[Noditas]] y en la investigación de la [[Maldición del Eclipse|maldición]]. Ejercen su actividad en el seno del [[Gremio del Noctívago]], bajo la responsabilidad del ministerio de [[Educación]].

## Acceso a la profesión

Las academias de los [[Faros de la Luminaria|Faros]] forman a los aspirantes a noctívagos. Para los menores acogidos en estas instalaciones, este itinerario constituye una alternativa al servicio como [[Lazarillo|lazarillos]] cuando no acceden a la condición de [[Cirio|cirios]].

Parte del examen de acceso consiste en comprobar la resistencia del aspirante a las sustancias tóxicas que se introducen en el organismo mediante las prácticas rituales de los noctívagos. La falta de resistencia suficiente supone la suspensión automática del examen. No está permitido realizar esta prueba anticipadamente, pues el ritual está prohibido en menores y puede llegar a provocar la muerte.

> [!secreto]- Motivo de la prohibición
> Aunque la prohibición se justifica públicamente por los riesgos para los menores, la [[Orden de la Luminaria|Luminaria]] pretende evitar que estas prácticas contaminen a posibles [[Cirio|cirios]] antes de que puedan ser identificados.

## Formación y especialización

La formación combina el combate, el estudio de los [[Noditas]], sus propiedades y vulnerabilidades, el manejo del equipo y el aprendizaje de prácticas mágicas destinadas a combatir la oscuridad. Cada orden del [[Gremio del Noctívago]] imparte conocimientos propios de su especialidad. Los aspirantes pueden trasladarse a otros [[Faros de la Luminaria|Faros]] para formarse en una orden diferente de aquella en cuya sede fueron educados.

Dentro de cada orden existe una formación común y conocimientos avanzados que permiten desarrollar especializaciones individuales, sin que estas constituyan itinerarios profesionales rígidos. Las prácticas y conocimientos aplicables a varias órdenes pueden compartirse entre ellas.

>[!todo]+ Desarrollo de los estudios
> Definir en más detalle:
> - Qué se estudia para el examen de entrada
> - Qué constituyen los estudios genéricos de la academia
> - Cuándo se empiezan los estudios especializados de la orden
> #TODO 

## Competencias y prácticas

Los noctívagos investigan amenazas, localizan y combaten [[Noditas]], protegen a la población e intervienen en operaciones que requieren conocimientos especializados sobre la [[Maldición del Eclipse|maldición]]. Sus responsabilidades concretas dependen de la orden a la que pertenecen y de su preparación individual.

El estudio y empleo autorizado de la magia [[Efímera]] les permite utilizar propiedades de la oscuridad contra las criaturas que la habitan. Entre sus prácticas se encuentra la [[Asimilación]], cuyo origen y funcionamiento se describen en su ficha correspondiente. El uso de estas prácticas entraña un riesgo de corrupción, que puede acumularse y dejar marcas visibles en el cuerpo.

## Protocolos operativos

### Trabajo en parejas

Los noctívagos trabajan habitualmente en parejas para prestarse asistencia durante las misiones, vigilar posibles signos de corrupción y facilitar la recuperación de un compañero herido o fallecido.

### Recuperación de compañeros fallecidos

Ante la muerte de un compañero, se procura recuperar su cuerpo y entregarlo a los [[Custodio del camposanto|custodios del camposanto]] para su tratamiento funerario, evitando que la [[Maldición del Eclipse|maldición]] propicie la aparición de [[Hambrientos]] o [[Inmateriales]].

Si la recuperación inmediata no es viable, se aplican las medidas de contención temporal disponibles, como el [[Clavo de la Quietud]] para prevenir la reanimación corpórea, y se informa al [[Faros de la Luminaria|Faro]] para solicitar una operación de recuperación. La obligación de recuperar al compañero no exige sacrificar la propia vida en un intento inviable.

> [!todo]+ Protección espiritual y protocolos de recuperación
> Definir el equivalente espiritual al [[Clavo de la Quietud]] y concretar las medidas de emergencia cuando no sea posible recuperar inmediatamente un cadáver, en coordinación con la [[Orden del Sudario]] y la [[Orden del Lucero del Alba]].
> #TODO

## Percepción pública

La población de [[Svitanie]] mantiene una actitud ambivalente hacia los noctívagos. Aunque reconoce la importancia de su labor y agradece la protección que proporcionan frente a los [[Noditas]], existe cierta reticencia a relacionarse con ellos debido a las prácticas mágicas que emplean y al riesgo de corrupción al que se exponen.

En contraste con la admiración que suscita la [[Damas de la Llama Sempiterna|Llama Sempiterna]], los noctívagos despiertan una mezcla de respeto, gratitud, temor y desconfianza.

> [!secreto]- Aprovechamiento político del temor
> La [[Orden de la Luminaria|Luminaria]] se beneficia políticamente del temor que despiertan los noctívagos, pues contribuye a reforzar la percepción de la magia [[Sempiterna]] como una alternativa segura frente a la magia [[Efímera]].
>
> Aunque depende de la labor de los noctívagos, la institución no tiene especial interés en erradicar por completo la desconfianza que suscitan entre la población.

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
