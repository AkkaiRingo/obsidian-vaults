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
  - párrocos
  - párroca
  - párrocas
tags:
  - "#Grupo"
  - "#Profesión"
---
El párroco es un [[Lazarillo|lazarillo]] que representa a la [[Orden de la Luminaria|Luminaria]] en una población menor. Dirige la vida religiosa de su parroquia y ejerce funciones administrativas y gubernamentales de ámbito local, bajo la autoridad del [[Sacerdote|sacerdote]] de su [[Diócesis|diócesis]].

## Competencias y relación con el [[Sacerdote|sacerdote]]

Sus responsabilidades son análogas a las del [[Sacerdote|sacerdote]], pero se circunscriben a su población. Supervisa al clero local, aplica las disposiciones de la [[Orden de la Luminaria|Luminaria]] y atiende los asuntos administrativos de la localidad conforme a las directrices del [[Sacerdote|sacerdote]], con quien coordina aquellas cuestiones que requieren una decisión de ámbito diocesano.

La presencia de un [[Faros de la Luminaria|Faro]] en su población no altera por sí sola su posición en la jerarquía eclesiástica ni le confiere autoridad operativa sobre los [[Gremio del Noctívago|noctívagos]].

> [!narrativa]+ La situación de [[Lioncourt]] tras la reconstrucción de [[Sinar]]
> Durante los años posteriores a la caída de [[Sinar]], [[Lioncourt]] acogió el [[Faro del Lucero del Alba]] y asumió temporalmente funciones que antes correspondían a la ciudad. Con la reconstrucción de [[Sinar]], el párroco de [[Lioncourt]] vuelve a depender de la autoridad eclesiástica de esta ciudad, pese a que ambas poblaciones conservan sus respectivos [[Faros de la Luminaria|Faros]] operativos.

> [!relacion]+ [[Barnaby del Alba|Barnaby]] e [[Isabella del Alba|Isabella]]
> [[Barnaby del Alba|Barnaby]], descendiente de una familia de la nobleza menor de [[Sinar]], ascendió dentro de la [[Orden de la Luminaria|Luminaria]] hasta convertirse en párroco de [[Lioncourt]]. Aspiraba, sin embargo, a ocupar el cargo de [[Sacerdote|sacerdote]] de la ciudad reconstruida.
>
> El nombramiento de [[Isabella del Alba|Isabella]] como [[Sacerdote|sacerdotisa]] de [[Sinar]] sitúa a [[Barnaby del Alba|Barnaby]] bajo su autoridad. Su ambición, su insatisfacción con la pérdida de su condición nobiliaria y sus aspiraciones frustradas pueden generar tensiones en su relación con [[Isabella del Alba|Isabella]], sin que ello determine de antemano su evolución.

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
