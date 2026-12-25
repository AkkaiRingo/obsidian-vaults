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
  - Guardianes del Faro
  - Guardiana del Faro
  - Guardianas del Faro
tags:
  - "#Grupo"
  - "#Profesión"
---
El guardián del Faro es un [[Noctívago|noctívago]] veterano responsable de dirigir la sede local de su orden y supervisar la protección del territorio que le ha sido encomendado. Ejerce como máxima autoridad interna del Faro y representa a su orden ante la [[Orden de la Luminaria|Luminaria]] y las autoridades locales.

## Competencias

- Evaluar las amenazas de los [[Noditas]], establecer prioridades de defensa y asignar misiones a los [[Noctívago|noctívagos]].
- Supervisar la formación de los aspirantes a [[Noctívago|noctívagos]] y la disciplina de los miembros de su orden.
- Velar por la salud de los miembros de su orden y establecer protocolos de prevención y control de la corrupción.
- Supervisar las instalaciones y servicios de los [[Faros de la Luminaria|Faros]] bajo su responsabilidad.
- Determinar las prioridades estratégicas y de empleo de los recursos de su sede.

## Autoridad y relaciones institucionales

El guardián depende de la jerarquía de su orden dentro del [[Gremio del Noctívago]] y, en última instancia, del ministerio de [[Educación]]. El [[Prefecto del Faro|prefecto]] se encarga de la gestión administrativa, económica y logística bajo su autoridad, sin asumir el mando operativo.

Colabora con el [[Sacerdote|sacerdote]] o [[Párroco|párroco]] y el [[Regente|regente]] de la localidad, pero no está subordinado directamente a ellos en el ejercicio de sus competencias especializadas. No necesita su autorización para organizar cacerías, desplegar [[Noctívago|noctívagos]], establecer protocolos contra la corrupción o adoptar medidas de protección propias de su ámbito de actuación.

> [!narrativa]+ [[Reginald del Alba|Reginald]], guardián de [[Lioncourt]]
> [[Reginald del Alba|Reginald]] dirige el [[Faro del Lucero del Alba]] de [[Lioncourt]]. Aunque conserva su actividad como [[Noctívago|noctívago]] y forma pareja operativa con [[Elvira del Alba|Elvira]], dedica actualmente la mayor parte de su tiempo a la enseñanza, el cuidado de los niños y la dirección del Faro. Cuenta con [[Wilbur del Alba|Wilbur]] como [[Prefecto del Faro|prefecto]] para la gestión administrativa y logística.

> [!todo]+ Autoridad entre las sedes de [[Sinar]] y [[Lioncourt]]
> La coexistencia de dos Faros de la [[Orden del Lucero del Alba]] plantea una situación inédita. Queda pendiente determinar cómo se distribuirá la autoridad entre ambas sedes y cómo se relacionará la dirección de cada Faro con el liderazgo de la orden. No se presupone la creación de nuevos rangos.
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
