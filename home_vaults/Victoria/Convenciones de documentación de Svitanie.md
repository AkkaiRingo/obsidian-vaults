# Convenciones de documentación de Svitanie

## Referencia temporal

El año de referencia es **1501**, inicio de la campaña. Las propiedades describen la situación del personaje en ese momento, salvo aquellas expresamente históricas. Los acontecimientos anteriores se desarrollan en el cuerpo de la nota. No se asignarán fechas exactas a acontecimientos cuya datación no esté confirmada.

## Estructura y redacción

- Utilizar la plantilla correspondiente al tipo de nota.
- No repetir el nombre de la nota como encabezado H1 en las fichas: el nombre del archivo ya cumple esa función. Utilizar encabezados H2 y H3 para organizar el contenido.
- Adaptar la extensión y los apartados a la información disponible, evitando secciones vacías innecesarias.
- Al revisar una ficha existente, partir de ella y conservar sus propiedades, aliases, etiquetas, enlaces, imágenes y contenido válido.
- Mantener la terminología propia de Svitanie y distinguir los hechos confirmados de las hipótesis, leyendas y cuestiones pendientes.
- Evitar fijar mecánicas de D&D que corresponda decidir al DJ.

## Enlaces y distribución de la información

Utilizar enlaces internos en todas las menciones a conceptos y personajes con nota propia, empleando aliases cuando sea necesario para mantener una redacción natural.

```markdown
[[Gremio del Noctívago|noctívagos]]
[[Agatha del Alba|Agatha]]
```

Dentro de tablas Markdown, escapar el separador de alias de los enlaces internos: `[[Orden del Lucero del Alba\|Lucero del Alba]]`. Fuera de las tablas, utilizar la sintaxis habitual.

Cada dato debe desarrollarse en la nota más específica que le corresponda. Las fichas generales deben limitarse al contexto propio, una definición breve de los conceptos subordinados y los enlaces a sus notas. No repetir funcionamiento, efectos, limitaciones ni ejemplos que ya se desarrollen en una ficha específica. Al crear una nota subordinada, revisar si procede retirar detalles de la nota general, sin eliminar información única. Respetar los nombres reales de los archivos y distinguir personajes homónimos.

## Personajes

Las propiedades de Persona se interpretan del siguiente modo:

| Propiedad | Significado |
| --- | --- |
| Estado | Situación del personaje en 1501. |
| Profesión | Profesión actual o última profesión ejercida si ha fallecido. |
| Afiliación | Lista de organizaciones a las que pertenece actualmente. |
| Afiliación anterior | Lista de organizaciones a las que perteneció anteriormente. |
| L. Nacimiento | Lugar de nacimiento. |
| L. Residencia | Localidad de residencia actual o última conocida si ha fallecido. |
| L. Destino | Sede o institución donde ejerce sus funciones. Vacío si ya no las ejerce. |
| imagen | Retrato principal utilizado en consultas Dataview. |

Los campos de afiliación deben contener enlaces internos, no nombres en texto plano. Las residencias anteriores se documentan en la historia personal. La propiedad Generación se añade solo cuando procede. Los fallecidos no conservan afiliaciones activas; estas pasan a Afiliación anterior. La clasificación de los estados vampíricos queda pendiente de la revisión de su plantilla.

No confundir profesión, afiliación, residencia y destino. Trabajar en un Faro no implica pertenecer a su orden gremial. El apellido del Alba y la pertenencia a una generación tampoco implican pertenencia actual a la orden.

## Órdenes gremiales y Dataview

Las consultas validadas de la plantilla Orden gremial obtienen los miembros actuales mediante Afiliación y los antiguos mediante Afiliación anterior. Se excluyen de la segunda tabla quienes vuelvan a pertenecer a la orden. No se excluyen automáticamente los desaparecidos de los miembros actuales.

```dataview
TABLE WITHOUT ID file.link AS Nombre, row["L. Destino"] AS Destino, Estado, embed(imagen) AS Retrato
FROM #Persona
WHERE contains(Afiliación, this.file.link)
SORT file.name ASC
```

```dataview
TABLE WITHOUT ID file.link AS Nombre, Estado, embed(imagen) AS Retrato
FROM #Persona
WHERE contains(row["Afiliación anterior"], this.file.link)
AND !contains(Afiliación, this.file.link)
SORT file.name ASC
```

Los listados Dataview sustituyen la propiedad Miembros. Las fichas pendientes de migración no aparecerán hasta que se actualicen sus afiliaciones. El personal de los Faros se documentará en las notas de los Faros mediante L. Destino, independientemente de los miembros de las órdenes. Las generaciones son agrupaciones biográficas independientes.

## Callouts y contexto narrativo

Consultar [[Guía de estilos de Svitanie]] para la sintaxis visual completa.

| Callout | Uso |
| --- | --- |
| narrativa | Contexto narrativo relevante para la campaña y ejemplos contextualizados. |
| relacion | Relaciones personales, especialmente con Victoria cuando sean relevantes. |
| interpretacion | Orientaciones para interpretar personajes. |
| secreto | Información reservada al DJ. |
| todo | Cuestiones pendientes de resolver. |
| ilustracion | Texto acompañado de una ilustración. |
| galeria | Una o varias imágenes del personaje u otras ilustraciones. |

Los callouts narrativos, de relación e interpretación se presentan normalmente abiertos y plegables. Los secretos se presentan plegados; esto no constituye un control de acceso.

Las cuestiones pendientes se colocan junto al apartado afectado, sin presentar una solución provisional como un hecho confirmado:

```markdown
> [!todo]+ Cuestión pendiente
> Descripción de lo que falta por decidir.
> #TODO
```

## Ilustraciones

Las fichas de órdenes gremiales utilizan su emblema en el callout inicial de ilustración. Los broches pueden documentarse por separado. El fichero del emblema utiliza el nombre de la reliquia seguido de `logo`, como `![[Lucero del Alba logo.png]]`. El diseño de tapices para las órdenes queda pendiente para más adelante.

Mantener una estética homogénea, semirrealista, gótica y victoriana. La galería predeterminada de Persona contiene una sola imagen etiquetada con el año de referencia:

```markdown
> [!galeria]+ Etapas del personaje
> ![[Imagen.png]]
> *1501*
```

Añadir otras etapas cuando existan ilustraciones correspondientes. No inventar fechas desconocidas. Mantener la propiedad imagen para el retrato principal de Dataview. Las galerías no recortan por defecto; utilizar `galeria|recorte` únicamente cuando se desee recortar.

## Mantenimiento del canon

- Desarrollar un tema cada vez y documentar lo acordado antes de ampliar otros temas.
- Las propuestas no cuestionadas en la siguiente respuesta se consideran confirmadas; las dudas expresas permanecen abiertas.
- Distinguir entre tema definido, ficha redactada y ficha validada.
- Mantener la agenda de desarrollo y registrar las cuestiones narrativas abiertas sin resolverlas por adelantado.
- No crear fichas biográficas nuevas de personajes ya documentados salvo petición expresa; incorporar el contexto pertinente en las notas temáticas.
- Reservar al DJ las revelaciones y decisiones que le correspondan, evitando spoilers del lore oficial.
