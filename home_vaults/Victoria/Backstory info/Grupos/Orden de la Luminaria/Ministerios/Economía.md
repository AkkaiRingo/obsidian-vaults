---
Líder: "[[Cordelia Renaud de la Vigilia]]"
Agrupación: Ministerio
Afiliación:
  - "[[Orden de la Luminaria]]"
Ubicación: "[[Edén]]"
aliases:
tags:
  - "#Grupo"
---
Administra la hacienda, los impuestos, la moneda, los presupuestos públicos y la financiación estatal. Regula el comercio, la industria y la artesanía, incluidas las licencias y las condiciones de ejercicio de las actividades económicas.

La regulación económica no implica que todos los profesionales estén empleados por la [[Orden de la Luminaria|Luminaria]]. Los artesanos privados pueden prestar servicios mediante contratos públicos sin adquirir por ello la condición de [[Lazarillo|lazarillos]].

## Profesiones vinculadas

- Comerciantes
- Recaudadores
- Contables
- Tasadores e inspectores económicos

**Oficios regulados:**

- Herreros
- Joyeros
- Curtidores
- Talabarteros
- Sastres
- Zapateros
- Carpinteros
- Vidrieros
- Constructores navales
- Comerciantes fluviales

La competencia económica sobre una actividad no sustituye la autoridad técnica del ministerio correspondiente: por ejemplo, [[Agricultura y Alimentación]] en la producción alimentaria o [[Sanidad]] en los productos medicinales.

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
