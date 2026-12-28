---
title: "02 · El texto sin centro: hipertexto"
layout: default
nav_order: 2
permalink: /computacion/hipertexto/
parent: "10 · Postestructuralismo y computación"
---
# 02 · El texto sin centro: hipertexto, lecturas y enlaces

**Duración sugerida:** 3 horas, repartidas en dos sesiones.

**Requisitos previos:** el módulo 04, sobre la intertextualidad y *S/Z*, y la clase sobre el rizoma del módulo 08.

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

Esta clase estudia el **hipertexto**, la escritura hecha de fragmentos enlazados entre los que el lector elige su camino, y su relación con las ideas de Barthes, Kristeva, Derrida y Deleuze sobre el texto. La lectura de dominio público es un capítulo célebre de *Vida y opiniones del caballero Tristram Shandy* (1759 a 1767), de Laurence Sterne, en el que el narrador dibuja las líneas que ha seguido su relato. Se lee en el inglés original con traducción propia. George Landow, Julio Cortázar, Jorge Luis Borges y los demás autores recientes tienen derechos vigentes y se explican con mis palabras.

## Qué aprenderás

- Explicar qué es un hipertexto y contar su historia, desde el Memex de Vannevar Bush hasta la web.
- Relacionar el hipertexto con las lexías de *S/Z*, la intertextualidad de Kristeva y el rizoma de Deleuze y Guattari.
- Conocer la tesis de George Landow sobre la **convergencia** entre la teoría crítica y la tecnología.
- Leer el capítulo de Sterne como una crítica temprana de la línea recta del relato.
- Comprobar con un programa cuántas lecturas distintas admite un texto con enlaces, y cómo un buscador fabrica autoridad a partir de los enlaces.
- Discutir si la web realizó la promesa del texto sin centro o creó centros nuevos.

## 1. Intuición: el libro que se puede leer de muchas maneras

Un libro impreso tiene un orden: la página 2 viene después de la 1, y el capítulo 3 después del 2. Podemos saltar páginas, volver atrás o leer el final primero, pero el libro nos propone una línea. Una enciclopedia es distinta: nadie la lee de principio a fin, sino que se salta de una entrada a otra siguiendo las referencias. Y una página web lo es todavía más: cada enlace es una invitación a irse a otro lugar, y cada lector arma su propio recorrido.

En 1963, el escritor argentino Julio Cortázar publicó *Rayuela*, una novela de 155 capítulos que, según su tablero de dirección, se puede leer de dos maneras: de corrido, del capítulo 1 al 56, o empezando por el 73 y siguiendo un orden salteado que intercala los capítulos restantes. Veintidós años antes, Borges había imaginado en "El jardín de senderos que se bifurcan" (1941) una novela infinita en la que, cada vez que un personaje enfrenta una alternativa, elige todas a la vez. Estas obras imaginaban con papel lo que la computación haría posible: un texto sin una línea única, en el que el orden lo decide el lector.

## 2. Lectura: las líneas de Tristram Shandy

**Contexto.** *Tristram Shandy* es una novela en nueve volúmenes, publicada entre 1759 y 1767 por el clérigo inglés Laurence Sterne. El narrador quiere contar su vida, pero se pierde en digresiones tan largas que tarda varios volúmenes en llegar a su propio nacimiento. La novela tiene una página negra, una página en blanco para que el lector dibuje, capítulos de una línea y otros que faltan. En el capítulo 40 del volumen VI, el narrador hace balance de su manera de contar, y lo hace con dibujos.

> Ahora empiezo a meterme de lleno en mi obra, y con ayuda de una dieta vegetal, con unas pocas semillas frías, no dudo de que podré seguir con la historia de mi tío Toby, y con la mía, en una línea tolerablemente recta. Ahora bien,
>
> [cuatro líneas dibujadas, llenas de curvas, rizos y vueltas atrás]
>
> Estas fueron las cuatro líneas por las que me moví a lo largo de mis volúmenes primero, segundo, tercero y cuarto. En el quinto volumen me he portado muy bien: la línea precisa que he descrito en él es esta:
>
> [otra línea, algo menos enredada]
>
> — Sterne, *Tristram Shandy*, volumen VI, capítulo 40 (1762) (traducción propia)

El capítulo sigue con el propósito del narrador de corregirse: si mejora a ese ritmo, dice, quizá llegue a avanzar por una línea recta, que dibuja con una regla de maestro de caligrafía pedida prestada para eso, sin torcer ni a la derecha ni a la izquierda. Y termina preguntándose, con ironía, si los escritores no habrán confundido esa línea recta con otras.

**Preguntas guía.**

1. ¿Qué representan las líneas que dibuja el narrador?
2. ¿Por qué un novelista del siglo XVIII se burla de la línea recta del relato?
3. ¿Qué parecido hay entre las digresiones de Tristram Shandy y los enlaces de un hipertexto?
4. El narrador promete enderezarse. ¿Le creemos? ¿Por qué?

**Comentario.** Sterne muestra que todo relato es un compromiso entre una línea que avanza y las ramificaciones que la interrumpen. La línea recta, la que sigue el orden del tiempo y no se detiene, es una convención, no una necesidad; y la novela de Sterne está hecha casi entera de lo que esa convención deja fuera. Los teóricos del hipertexto vieron en *Tristram Shandy* un antecedente: un libro impreso que quiere ser una red de digresiones, y que solo puede mostrarlo dibujando su propio recorrido. La broma de la regla prestada es una manera de decir que la línea recta solo existe cuando se la traza a la fuerza.

## 3. Lectura guiada: del Memex a la web

**El Memex.** En 1945, el ingeniero estadounidense Vannevar Bush publicó en la revista *The Atlantic* un artículo titulado "Como podríamos pensar". Allí imaginó una máquina, el **Memex**, un escritorio con microfilmes en el que una persona podría guardar todos sus libros, notas y cartas, y unirlos con **senderos** de asociaciones: al leer un documento, uno podría saltar al que le había hecho pensar en él. Bush decía que la mente humana funciona por asociación, y no por el orden alfabético de los índices.

**Ted Nelson y la palabra.** En 1965, el estadounidense Ted Nelson acuñó la palabra **hipertexto** para designar una escritura no secuencial, hecha de fragmentos unidos por enlaces que el lector elige. Nelson soñó con un sistema, Xanadú, en el que todos los textos del mundo estarían enlazados, cada cita conservaría su vínculo con el original y cada autor recibiría un pago por cada lectura. El sistema nunca se completó.

**La web.** En 1989, el físico británico Tim Berners-Lee propuso en el CERN, el laboratorio europeo de física de partículas, un sistema para enlazar documentos entre computadoras, que se convirtió en la World Wide Web. A diferencia de Xanadú, los enlaces de la web van en una sola dirección, pueden romperse y no conservan la cita. Fue menos ambiciosa, y por eso funcionó.

**Landow y la convergencia.** En 1992, el crítico estadounidense George Landow publicó *Hipertexto: la convergencia de la teoría crítica contemporánea y la tecnología*. Su tesis era que el hipertexto realiza en la práctica lo que Barthes, Derrida, Foucault, Kristeva y Deleuze habían descrito en teoría. Landow toma de *S/Z* la palabra **lexía**, que Barthes usaba para los fragmentos en que cortaba la novela de Balzac, y la usa para los fragmentos de un hipertexto. Recuerda que Barthes distinguía el texto **legible**, que el lector consume, del texto **escribible**, que el lector produce, y ve en el hipertexto un texto escribible. Y ve en la red de enlaces la intertextualidad de Kristeva, el descentramiento de Derrida y el rizoma de Deleuze y Guattari, en el que cualquier punto puede conectarse con cualquier otro.

**La ficción hipertextual.** En 1987, el escritor estadounidense Michael Joyce publicó *afternoon, a story*, una de las primeras novelas hipertextuales, escrita para computadora, en la que el lector avanza haciendo clic en palabras que lo llevan a distintos fragmentos. En los años noventa hubo un pequeño movimiento de ficción hipertextual. Hoy sus herederos más visibles son los videojuegos narrativos y las ficciones interactivas, en las que el jugador decide cómo sigue la historia.

**Preguntas guía.**

1. ¿Qué tenía de nuevo el Memex de Bush?
2. ¿En qué se diferencia la web del Xanadú de Ted Nelson?
3. ¿Qué toma Landow de *S/Z*?
4. ¿Qué diferencia hay entre un texto legible y uno escribible?
5. ¿Qué tienen en común una novela hipertextual y un videojuego narrativo?

## 4. El argumento, paso a paso

- P1. Barthes, Kristeva, Derrida y Deleuze describieron el texto como un tejido de citas sin un centro ni un orden único, que el lector recorre y produce.
- P2. El hipertexto es una forma técnica de escritura hecha de fragmentos enlazados, sin un orden único, en la que el lector elige su recorrido.
- C1 (Landow). Por lo tanto, el hipertexto realiza en la práctica la teoría postestructuralista del texto.
- P3. Pero la web, el hipertexto más grande que existe, organizó sus enlaces mediante buscadores, que ordenan los resultados y los ponen en una lista.
- C2. Por lo tanto, la red sin centro produjo centros nuevos: las páginas más enlazadas, las plataformas y los algoritmos que deciden qué se ve primero.

## 5. Ejemplo en Python sin dependencias

El programa hace tres cosas. Primero, construye un hipertexto de doce fragmentos, en el que cada uno enlaza al azar con otros dos o tres, y cuenta cuántas **lecturas** distintas hay desde el primer fragmento, sin pasar dos veces por el mismo, para cada largo de recorrido. Segundo, cuenta cuántas lecturas distintas tendría un texto de veinte fragmentos si cada uno ofreciera una, dos o tres continuaciones. Tercero, calcula el **PageRank**, el algoritmo con que Google ordenaba los resultados de búsqueda desde 1998, en un grafo simplificado de quién discute a quién entre los autores de este curso. El PageRank mide la autoridad de un nodo por los enlaces que recibe, pero pondera cada enlace por la autoridad de quien lo da. El grafo es una simplificación hecha para el ejemplo, no un estudio de citas.

```python
"""Módulo 10, clase 02: el hipertexto, las lecturas posibles y la autoridad que emerge de los enlaces."""
import random

# 1. Un hipertexto de 12 fragmentos: cada uno enlaza a otros dos o tres.
random.seed(1965)
F = 12
enlaces = {i: sorted(random.sample([j for j in range(F) if j != i], random.choice((2, 3)))) for i in range(F)}
print("1. Hipertexto de 12 fragmentos")
for i in range(4):
    print(f"   fragmento {i:2d} enlaza a {enlaces[i]}")
print("   ...")

def lecturas(largo):
    """Cuenta los recorridos de 'largo' fragmentos que empiezan en el 0 sin repetir fragmento."""
    def rec(camino):
        if len(camino) == largo:
            return 1
        return sum(rec(camino + [j]) for j in enlaces[camino[-1]] if j not in camino)
    return rec([0])

print("   largo  lecturas distintas desde el fragmento 0")
for L in (2, 4, 6, 8, 10, 12):
    print(f"   {L:5d}  {lecturas(L)}")

# 2. Un libro impreso tiene una sola lectura; uno como Rayuela, dos; uno con enlaces, muchas.
def cuenta_libro_enlaces(n, salidas):
    return salidas ** (n - 1)
print("\n2. Lecturas de 20 fragmentos, si cada fragmento ofrece s continuaciones")
for s in (1, 2, 3):
    print(f"   s = {s}: {cuenta_libro_enlaces(20, s):,}".replace(",", "."))

# 3. Autoridad que emerge de los enlaces: PageRank en un grafo simplificado de quién discute a quién.
discute = {
    "Saussure": [],
    "Hegel": [],
    "Nietzsche": [],
    "Marx": ["Hegel"],
    "Freud": [],
    "Heidegger": ["Nietzsche", "Hegel"],
    "Lévi-Strauss": ["Saussure", "Freud", "Marx"],
    "Barthes": ["Saussure", "Lévi-Strauss", "Marx"],
    "Lacan": ["Freud", "Saussure", "Hegel", "Lévi-Strauss"],
    "Derrida": ["Saussure", "Lévi-Strauss", "Heidegger", "Nietzsche", "Freud", "Hegel", "Lacan"],
    "Foucault": ["Nietzsche", "Marx", "Freud", "Heidegger"],
    "Kristeva": ["Saussure", "Barthes", "Lacan", "Freud"],
    "Deleuze": ["Nietzsche", "Freud", "Lacan", "Marx"],
    "Lyotard": ["Marx", "Freud", "Hegel"],
    "Baudrillard": ["Marx", "Saussure", "Foucault"],
    "Habermas": ["Hegel", "Marx", "Nietzsche", "Heidegger", "Derrida", "Foucault"],
}
nodos = list(discute)
def pagerank(grafo, d=0.85, vueltas=100):
    n = len(grafo)
    pr = {v: 1 / n for v in grafo}
    for _ in range(vueltas):
        nuevo = {v: (1 - d) / n for v in grafo}
        for v, salientes in grafo.items():
            if salientes:
                for w in salientes:
                    nuevo[w] += d * pr[v] / len(salientes)
            else:
                for w in grafo:
                    nuevo[w] += d * pr[v] / n
        pr = nuevo
    return pr

pr = pagerank(discute)
entrantes = {v: sum(v in s for s in discute.values()) for v in nodos}
print("\n3. Autoridad por enlaces (PageRank) en el grafo de quién discute a quién")
print("   autor          enlaces recibidos  PageRank")
for v in sorted(nodos, key=pr.get, reverse=True)[:8]:
    print(f"   {v:14s} {entrantes[v]:8d}           {pr[v]:.3f}")

# Salida:
# 1. Hipertexto de 12 fragmentos
#    fragmento  0 enlaza a [6, 9, 10]
#    fragmento  1 enlaza a [2, 10]
#    fragmento  2 enlaza a [3, 5, 8]
#    fragmento  3 enlaza a [1, 4]
#    ...
#    largo  lecturas distintas desde el fragmento 0
#        2  3
#        4  12
#        6  30
#        8  32
#       10  10
#       12  1
#
# 2. Lecturas de 20 fragmentos, si cada fragmento ofrece s continuaciones
#    s = 1: 1
#    s = 2: 524.288
#    s = 3: 1.162.261.467
#
# 3. Autoridad por enlaces (PageRank) en el grafo de quién discute a quién
#    autor          enlaces recibidos  PageRank
#    Hegel                 6           0.171
#    Marx                  7           0.102
#    Freud                 7           0.099
#    Saussure              6           0.093
#    Nietzsche             5           0.081
#    Lévi-Strauss          3           0.060
#    Heidegger             3           0.052
#    Lacan                 3           0.052
```

**Cómo leer la salida.** La primera tabla tiene una forma curiosa. Las lecturas crecen con el largo, de 3 a 32, y después bajan, hasta que solo hay una lectura que pasa por los doce fragmentos sin repetir ninguno. Si se prohíbe repetir, el hipertexto se agota: cuantos más fragmentos ya se leyeron, menos caminos quedan. Un hipertexto pequeño es casi un libro.

La segunda tabla muestra la otra cara. Si se permite volver, o si cada fragmento ofrece siempre nuevas continuaciones, el número de lecturas crece de manera exponencial: con dos continuaciones por fragmento, un texto de veinte fragmentos tiene más de medio millón de lecturas; con tres, más de mil millones. Es el jardín de senderos que se bifurcan de Borges: cada elección multiplica los mundos.

La tercera tabla muestra cómo se fabrica la autoridad en una red. Hegel recibe menos enlaces que Marx o que Freud, y sin embargo tiene el PageRank más alto. La razón es que lo enlazan autores que a su vez reciben muchos enlaces, como Marx, Heidegger y Lacan: la autoridad se hereda. Es una manera de ver cómo una red sin centro produce un centro. Ningún autor decidió que Hegel fuera el más importante; el centro emerge de la estructura de los enlaces, como la función autor de Foucault emerge de un sistema de atribuciones.

**Lo que el ejemplo no muestra.** Un hipertexto de doce fragmentos con enlaces al azar no se parece a una obra escrita con intención, en la que los enlaces tienen sentido. Y el PageRank de un grafo de dieciséis nodos no se parece a un buscador real, que combina cientos de señales, entre ellas el comportamiento de los usuarios y los anuncios pagados. El ejemplo muestra dos principios: la explosión de las lecturas posibles y la emergencia de centros en una red.

## 6. Objeciones y límites

**La convergencia era una ilusión.** Varios críticos señalaron que Landow confundía una metáfora con una realización. Cuando Barthes hablaba del texto escribible, no pensaba en un lector que hace clic en enlaces que otro escribió, sino en un lector que produce sentido en cualquier texto, incluso en uno impreso. Un hipertexto también tiene un autor que decide qué enlaces hay, y el lector solo elige entre los caminos previstos. En cierto sentido, *Tristram Shandy* es más libre que muchos hipertextos.

**El centro vuelve.** La web prometía un espacio sin centro, pero en pocas décadas se organizó alrededor de unos pocos buscadores, redes sociales y plataformas. Como muestra el PageRank del ejemplo, las redes tienden a concentrar la autoridad en pocos nodos, y los algoritmos que ordenan lo que vemos son centros con un poder enorme y poco visible. Es la paradoja que plantea Deleuze en la próxima clase: la red no libera del poder, sino que lo transforma.

**La lectura fragmentada.** Algunos autores, como el escritor estadounidense Nicholas Carr en *Superficiales* (2010), sostienen que la lectura en la web, saltando de enlace en enlace, empobrece la atención y la comprensión profunda. Otros responden que la lectura nunca fue tan lineal como se cree, y que la de enciclopedias, glosas y notas al pie es tan antigua como los libros. La discusión sigue abierta, y depende mucho de qué se lee y para qué.

## 7. Ejercicios

1. Dibuja la línea de tu último día, como Sterne dibujó las de sus volúmenes. ¿Fue una línea recta?
2. Explica con tus palabras qué es un hipertexto, y da un ejemplo de uno que uses todos los días.
3. ¿En qué se parecen las lexías de Barthes y los fragmentos de un hipertexto? ¿En qué se diferencian?
4. ¿Qué perdió la web al tener enlaces de una sola dirección, que pueden romperse, a diferencia del Xanadú de Nelson?
5. Piensa en un buscador. ¿Qué es lo primero que ves cuando buscas algo? ¿Quién decide ese orden?
6. Modifica el programa: permite que la lectura pase más de una vez por el mismo fragmento. ¿Cuántas lecturas de doce fragmentos hay ahora desde el fragmento 0?
7. Modifica el programa: quita el enlace de Marx a Hegel. ¿Qué le pasa al PageRank de Hegel? ¿Y al de Marx?
8. **Sobre Landow.** ¿El hipertexto realiza la teoría postestructuralista del texto, o la traiciona? Argumenta a favor de una posición y presenta la mejor objeción.
9. **Sobre el centro.** ¿Puede existir una red sin centro? Argumenta, con ejemplos.
10. **Para pensar con la computación.** Un asistente basado en un modelo de lenguaje responde a una pregunta con un texto único, en lugar de una lista de enlaces. ¿Qué cambia para el lector, comparado con un buscador? Relaciona tu respuesta con el hipertexto.

## 8. Respuestas razonadas

1. Respuesta abierta. Casi nadie tiene un día en línea recta: hay interrupciones, desvíos, cosas que se dejaron a medias y se retomaron. El ejercicio muestra que la línea recta del relato es una construcción, como sugiere Sterne: para contar el día como una línea, hay que dejar fuera casi todo.
2. Un hipertexto es un texto hecho de fragmentos unidos por enlaces, que el lector recorre en el orden que elige. Ejemplos de uso diario: una enciclopedia en línea, cualquier sitio web con enlaces, o un hilo de mensajes con respuestas que se abren.
3. En los dos casos el texto se corta en unidades de lectura que se pueden combinar. La diferencia es que las lexías de Barthes son cortes que el crítico hace en un texto lineal para mostrar los códigos que se cruzan en él; el texto de Balzac sigue siendo lineal. Los fragmentos de un hipertexto están escritos para ser recorridos en distintos órdenes, y los enlaces son parte de la obra.
4. Perdió la posibilidad de saber quién cita a quién, de seguir una cita hasta su original y de pagar a los autores por cada uso. Por eso los enlaces de la web se rompen con el tiempo, y por eso hoy es tan difícil rastrear el origen de un texto o una imagen que circula. Lo que ganó fue simplicidad: cualquiera podía publicar y enlazar sin pedir permiso.
5. Respuesta abierta. Lo primero suelen ser anuncios pagados, después los resultados que el buscador considera más relevantes, según criterios que no son públicos del todo. Ese orden lo decide un algoritmo diseñado por una empresa, y tiene un poder enorme, porque casi nadie pasa de los primeros resultados.
6. Si se permite repetir, las lecturas ya no se agotan: desde el fragmento 0 hay 36.798 lecturas de doce fragmentos, en lugar de una sola. Las lecturas crecen de manera exponencial, multiplicándose por algo más de seis cada dos pasos, como predice la segunda tabla.
7. Hegel baja de 0,171 a 0,093, y deja de ser el primero. Marx sube a 0,111 y pasa a ocupar el primer lugar. Hegel perdía mucho porque Marx, que es muy enlazado, le pasaba toda su autoridad a través de un único enlace. Sin él, Marx ya no transmite su autoridad a nadie en particular, y el programa la reparte entre todos. La autoridad de un nodo depende de toda la estructura, no solo de sus enlaces.
8. Respuesta abierta. A favor de que la realiza: el hipertexto no tiene un orden único, hace del lector un coautor del recorrido y vuelve visibles los vínculos entre textos. A favor de que la traiciona: el hipertexto tiene un autor que decide los enlaces, y el lector solo elige entre caminos previstos, mientras que Barthes pensaba en un lector que produce sentido en cualquier texto. La mejor objeción a la primera posición es la historia de la web, que se centralizó; a la segunda, que el hipertexto al menos muestra los vínculos que en el libro quedan implícitos.
9. Respuesta abierta. Las redes reales tienden a tener nodos con muchos más enlaces que el resto, como vimos con el rizoma en el módulo 08, porque los nodos más enlazados atraen nuevos enlaces. Una red sin centro es posible en teoría, como una malla en la que todos los nodos tienen el mismo número de enlaces, pero en las redes humanas los centros emergen casi siempre. La pregunta política es quién controla esos centros.
10. Respuesta abierta. Con un buscador, el lector ve varias fuentes, puede compararlas y elegir su camino, como en un hipertexto. Con un asistente, recibe un texto único, que no muestra sus fuentes o las muestra de manera secundaria, y que vuelve a la línea recta: una sola respuesta, con la apariencia de un autor. Es una vuelta del texto legible, que se consume, frente al escribible. A la vez, el asistente puede responder a preguntas de seguimiento, lo que es una forma nueva de recorrido.

## 9. Conexión con el resto del curso

La próxima clase, la última del curso, pasa de los enlaces a los algoritmos que deciden por nosotros. Deleuze anunció en 1990 el paso de las sociedades disciplinarias de Foucault a las **sociedades de control**, en las que el poder ya no encierra a las personas, sino que las modula sin pausa mediante códigos y datos.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Sterne, *Tristram Shandy*, volumen VI, capítulo 40, en Standard Ebooks](https://standardebooks.org/ebooks/laurence-sterne/the-life-and-opinions-of-tristram-shandy-gentleman/text/chapter-6-40) — el capítulo con las líneas dibujadas (inglés).

**Para leer después**

- George Landow, *Hipertexto 3.0* (Paidós) — la versión actualizada del libro de 1992.
- Julio Cortázar, *Rayuela* (Alfaguara) — la novela de 1963, con su tablero de dirección.
- Jorge Luis Borges, "El jardín de senderos que se bifurcan", en *Ficciones* (Debolsillo) — el cuento de 1941.
