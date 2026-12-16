---
Líder: "[[Howard Saville]]"
Agrupación: Ministerio
Afiliación:
  - "[[Orden de la Luminaria]]"
Ubicación: "[[Edén]]"
aliases:
tags:
  - "#Grupo"
---
Supervisa la administración local, el urbanismo, las infraestructuras, las comunicaciones, los servicios públicos territoriales y la recuperación de territorios. Comprende la iluminación pública, la red horaria, los cementerios, el correo, la cartografía, las obras y la administración de rutas y puertos del [[Arterial|río Arterial]].

En la recuperación territorial coordina la documentación y reconstrucción de zonas aseguradas por [[Defensa]] y el [[Gremio del Noctívago|gremio de noctívagos]]. La seguridad militar de las rutas corresponde a [[Defensa]], y su actividad comercial a [[Economía]].

## Profesiones vinculadas

- [[Farolero|Faroleros]]
- Relojeros
- [[Maestro relojero|maestros relojeros]]
- [[Custodio del camposanto|custodios del camposanto]]
- Cartógrafos
- Agrimensores
- Correos
- Administradores territoriales y portuarios
- Arquitectos
- Maestros de obras
- Canteros
- Albañiles
- Ingenieros
- Otros constructores

**Navegación y transporte:**

- Capitanes
- Pilotos
- Marineros
- Barqueros
- Estibadores

> [!narrativa]+ Nicodemus
> [[Nicodemus del Alba|Nicodemus]] es [[Diocesano|diocesano]] de [[Política Territorial]] y [[Regente|regente]] de [[Sinar]]. Reúne así la representación ministerial y el gobierno nobiliario de la ciudad.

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
