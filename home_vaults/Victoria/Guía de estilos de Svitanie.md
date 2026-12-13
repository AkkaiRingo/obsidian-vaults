---
aliases:
  - Guía CSS
  - README Svitanie CSS
---
Guía de referencia del fragmento `Svitanie.css` (v5), probado con Prism 3.6.0, esquema Raven y modo oscuro.

## Callouts personalizados

| Tipo | Color | Uso |
| --- | --- | --- |
| `narrativa` | Morado | Contexto narrativo y relaciones entre instituciones. |
| `relacion` | Rosa | Relaciones personales, especialmente con [[Victoria del Alba\|Victoria]]. |
| `interpretacion` | Turquesa | Indicaciones para interpretar NPCs. |
| `secreto` | Rojo | Información reservada al DJ. |
| `todo` | Ámbar | Cuestiones pendientes de definir. |
| `galeria` | Gris plateado | Galerías de imágenes. |
| `ilustracion` | Invisible | Texto justificado junto a una imagen. |

### Ejemplos

```markdown
> [!narrativa]+ Contexto narrativo
> Información relevante para la historia.

> [!relacion]+ Relación con [[Victoria del Alba|Victoria]]
> Recuerdos compartidos, sentimientos y actitud hacia Victoria.

> [!interpretacion]+ Interpretación del personaje
> Gestos, forma de hablar y motivaciones del NPC.

> [!secreto]- Información reservada al DJ
> Secretos e intenciones ocultas.

> [!todo]+ Pendiente de definir
> #TODO
> Descripción de la cuestión pendiente.
```

### Plegado

- `[!narrativa]`: no plegable.
- `[!narrativa]+`: plegable, abierto inicialmente.
- `[!narrativa]-`: plegable, cerrado inicialmente.

Los signos funcionan también con otros tipos de callout. Por defecto, dejar abiertos los narrativos, relaciones, interpretación y TODO; cerrar los secretos. Plegar un secreto no restringe el acceso a su contenido.

## Texto junto a una imagen

```markdown
> [!ilustracion]
> Originalmente asentada en [[Sinar]], esta orden tiene actualmente su base en [[Lioncourt]].
>
> ![[Orden del Lucero del Alba Broche.png]]
```

El título del callout queda oculto. El texto se muestra justificado a la izquierda y la imagen a la derecha (30 % del ancho disponible). Mantener un único párrafo de texto, una línea vacía de cita y la imagen en un párrafo independiente. En pantallas estrechas se apilan las columnas.

## Galerías

### Sin recorte (predeterminado)

```markdown
> [!galeria]+ Etapas del personaje
> ![[Infancia.png]]
> *Infancia*
>
> ![[Graduacion.png]]
> *Graduación*
>
> ![[Actualidad.png]]
> *Actualidad*
```

Cada imagen ocupa un marco de proporción 2:3 y se muestra completa, aunque quede espacio libre. Escribir el pie justo debajo de la imagen, sin línea vacía; separar cada pareja de imagen y pie con una línea vacía de cita (`>`). Las columnas se adaptan al espacio disponible.

### Con recorte

```markdown
> [!galeria|recorte]+ Etapas del personaje
> ![[Infancia.png]]
> *Infancia*
>
> ![[Actualidad.png]]
> *Actualidad*
```

Las imágenes llenan el marco 2:3. El recorte es visual y no modifica los archivos originales. Sustituir los nombres de ejemplo por los archivos reales de la bóveda.

## Imágenes individuales

```markdown
![[Imagen.png|right|220]]
![[Imagen.png|left|220]]
![[Imagen.png|center|500]]
![[Imagen.png|600]]
```

- `right`: derecha; `left`: izquierda; `center`: centrada.
- El número indica el ancho solicitado en píxeles, sujeto al espacio disponible.
- En vista de lectura, las imágenes flotantes pueden permitir que el texto fluya alrededor. En vista previa en vivo solo se garantiza la intención de alineación, no el flujo del texto. Para texto e imagen juntos, preferir `ilustracion`.
- El ancho sin alineación es una función nativa de Obsidian.

## Instalación y mantenimiento

1. Abrir Ajustes → Apariencia → Fragmentos CSS.
2. Abrir la carpeta de fragmentos y copiar `Svitanie.css` en `.obsidian/snippets/`.
3. Actualizar la lista y activar el fragmento Svitanie.
4. Para actualizarlo, sustituir el fichero anterior, sin mantener varias versiones activas.

Los estilos personalizados requieren el fragmento activo en cada instalación. El Markdown y el plegado nativo siguen siendo utilizables sin él, aunque cambia la presentación. Si se cambia de tema, puede ser necesario revisar la compatibilidad visual.
