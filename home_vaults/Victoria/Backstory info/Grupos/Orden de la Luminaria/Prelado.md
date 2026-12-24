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
  - prelados
  - prelada
  - preladas
tags:
  - "#Grupo"
  - "#Profesión"
---
Un prelado es un [[Cirio|cirio]] que ejerce funciones especializadas al servicio de uno de los [[Ministerios|ministerios]] de la [[Orden de la Luminaria|Luminaria]]. Constituye el itinerario profesional no militar habitual tras completar su formación, desde el cual puede acceder al cargo de [[Diocesano|diocesano]].

Puede trabajar directamente para su [[Ministerios|ministerio]] en [[Edén]] o prestar servicio en otras poblaciones, sin estar necesariamente subordinado a un [[Diocesano|diocesano]]. El número de plazas depende de las necesidades ministeriales y no está limitado a una por demarcación.

## Competencias

- Asesorar a las autoridades ministeriales en asuntos especializados.
- Inspeccionar y evaluar los servicios públicos.
- Elaborar informes y propuestas ministeriales.
- Participar en proyectos de especial relevancia.
- Asistir a los [[Diocesano|diocesanos]] y obispos en sus responsabilidades.
- Aplicar sus conocimientos de magia [[Sempiterna]] en el ámbito de su [[Ministerios|ministerio]].

A diferencia de los [[Diocesano|diocesanos]], la profesión no implica por sí misma la representación de un obispo en una [[Diócesis|diócesis]]. El nombramiento como [[Diocesano|diocesano]] constituye una posible progresión profesional, no un ascenso obligatorio.

> [!todo]+ Desarrollo de la profesión
> Denominación provisional. Concretar competencias por ministerio, atribuciones, dependencia jerárquica, criterios de acceso y ascenso, y relación con los [[Delegado Ministerial|delegados ministeriales]]. Revisar la distribución de plazas y las aplicaciones de la magia [[Sempiterna]].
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
