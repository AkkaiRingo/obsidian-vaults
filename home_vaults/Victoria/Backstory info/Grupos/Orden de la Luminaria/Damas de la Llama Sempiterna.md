---
Líder: "[[Emilio Cedrón]]"
Agrupación: Profesión
Afiliación:
  - "[[Orden de la Luminaria]]"
Ubicación: "[[Edén]]"
Ministerio:
  - "[[Defensa]]"
Autoridad técnica: []
Régimen: Público
aliases:
  - Caballeros de la Llama Sempiterna
  - Damas y Caballeros de la Llama Sempiterna
  - Dama de la Llama Sempiterna
  - Caballero de la Llama Sempiterna
  - Llama Sempiterna
tags:
  - "#Grupo"
  - "#Profesión"
---
Las Damas y Caballeros de la Llama Sempiterna son [[Cirio|cirios]] que han completado su instrucción y sirven militarmente a la [[Orden de la Luminaria|Luminaria]] mediante el dominio de la magia [[Sempiterna]] de [[Amaunator]]. Constituyen su fuerza militar especializada en el enfrentamiento directo contra los [[Noditas]], bajo la dirección de [[Defensa]].

## Competencias

- Defender las poblaciones y sus límites frente a los [[Noditas]].
- Participar en operaciones militares de reconquista y asegurar los territorios recuperados.
- Proteger las rutas y escoltar convoyes.
- Ejercer funciones de mando, planificación y estrategia militar conforme a su experiencia y rango.

Su magia permite combatir a los [[Noditas]] mediante la luz divina, sin que esta constituya luz solar. Su cometido militar es distinto de la investigación y la caza especializada del [[Gremio del Noctívago|gremio de noctívagos]].

## Acceso y trayectoria

Los [[Cirio|cirios]] con mayores aptitudes para la magia [[Sempiterna]] suelen ser orientados hacia esta profesión. La trayectoria militar admite una posterior transición al servicio ministerial, incluido el posible acceso al cargo de [[Diocesano|diocesano]].

> [!narrativa]+ La trayectoria militar de [[Thaddeus del Alba|Thaddeus]]
> Sus excepcionales aptitudes para la magia [[Sempiterna]] le permitieron ascender rápidamente entre los caballeros. Tras décadas de combate, ha ido reduciendo su participación directa para asumir funciones de general y estratega, bajo la tutela de [[Emilio Cedrón]]. Su posible transición al cargo de [[Diocesano|diocesano]] se recoge en la ficha de [[Cirio|cirios]].

> [!todo]+ Organización militar
> Concretar los rangos internos, la estructura de mando y la relación entre las Damas y Caballeros y el personal auxiliar de [[Defensa]].
> #TODO

## Relación con los [[Gremio del Noctívago|noctívagos]]

Aunque ambos colectivos combaten a los [[Noditas]] al servicio de la [[Orden de la Luminaria|Luminaria]], sus métodos y objetivos son diferentes.

La Llama Sempiterna afronta la oscuridad mediante el poder de la magia [[Sempiterna]], centrándose en la defensa de la población, la eliminación directa de las amenazas y la reconquista de territorios.

El empleo de prácticas mágicas vinculadas a la oscuridad por parte de los [[Gremio del Noctívago|noctívagos]] constituye una fuente de discrepancias entre ambos colectivos. Esta diferencia de métodos da lugar a una rivalidad institucional que, sin embargo, no impide su colaboración cuando las circunstancias lo requieren.

## Ilustraciones

![[Dama de la Llama Sempiterna 1.png]]

![[Dama de la Llama Sempiterna.png]]

![[Dama Sempiterna 2.png]]

![[Caballero de la Llama Sempiterna.png]]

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
