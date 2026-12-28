---
title: "03 · El rizoma contra el árbol"
layout: default
nav_order: 3
permalink: /deleuze/rizoma/
parent: "08 · Deleuze y Guattari"
---
# 03 · *Mil mesetas*: el rizoma contra el árbol

**Duración sugerida:** 3 horas, repartidas en dos sesiones.

**Requisitos previos:** las dos clases anteriores. Para el código conviene saber qué es un grafo, con nodos y aristas.

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

"Rizoma" se publicó en 1976 como un librito independiente y se convirtió en la introducción de *Mil mesetas* (1980), el segundo volumen de *Capitalismo y esquizofrenia*. Tiene derechos vigentes y se explica con mis palabras, con frases breves. La lectura de dominio público es la imagen contra la que el rizoma se define: el pasaje del capítulo IV de *El origen de las especies* en el que Darwin compara la historia de la vida con un gran árbol, en el inglés de la sexta edición de 1872 con traducción propia.

## Qué aprenderás

- Explicar por qué Deleuze y Guattari critican el modelo del **árbol** en el pensamiento, la lingüística, el psicoanálisis y la biología.
- Enumerar y explicar los principios del **rizoma**: conexión, heterogeneidad, multiplicidad, ruptura asignificante, cartografía y calcomanía.
- Explicar el ejemplo de la avispa y la orquídea y el concepto de **devenir**.
- Conocer otros conceptos de *Mil mesetas*: lo **liso** y lo **estriado**, el **nómada** y el Estado.
- Leer el pasaje de Darwin sobre el árbol de la vida y saber cómo la biología actual lo ha corregido.
- Discutir el uso del rizoma como metáfora de internet y sus límites.
- Comprobar con un programa que la resistencia de una red no viene de no tener raíz, sino de tener conexiones laterales.

## 1. Intuición: dos maneras de organizar

Piensa en el organigrama de una empresa: un director arriba, gerentes debajo, jefes de área más abajo, empleados al final. Cada persona tiene un solo jefe, y la información sube y baja por las ramas. Si el director se va, la estructura se desorganiza. Para que dos empleados de áreas distintas se comuniquen oficialmente, el mensaje tiene que subir hasta el jefe común y volver a bajar. Es un **árbol**.

Ahora piensa en cómo circula de verdad la información en esa empresa: por los pasillos, en el almuerzo, por mensajes entre personas de áreas distintas, en grupos que se forman por un proyecto y se disuelven. No hay un centro, cualquier persona puede conectarse con cualquier otra, y si alguien se va, la información encuentra otros caminos. Es un **rizoma**: la palabra viene de la botánica, y designa los tallos subterráneos que crecen en horizontal, como los de la grama o el jengibre, y que brotan por cualquier punto. Deleuze y Guattari proponen que el pensamiento occidental se organizó casi siempre como un árbol, y que hay que aprender a pensar como un rizoma.

## 2. Lectura: el árbol de Darwin

**Contexto.** En el capítulo IV de *El origen de las especies*, publicado en 1859 y revisado hasta la sexta edición de 1872, Darwin explica cómo la selección natural produce la divergencia de las especies a partir de antepasados comunes. El capítulo incluye el único diagrama del libro, un árbol de ramificaciones, y termina con este pasaje.

> Las afinidades de todos los seres de una misma clase se han representado a veces como un gran árbol. Creo que este símil dice en gran parte la verdad. Las ramitas verdes y que echan brotes pueden representar las especies existentes, y las producidas en años anteriores pueden representar la larga sucesión de especies extinguidas. En cada período de crecimiento, todas las ramitas en crecimiento han intentado ramificarse por todos lados, y sobrepasar y matar a las ramitas y ramas que las rodeaban, del mismo modo en que las especies y los grupos de especies han dominado en todo tiempo a otras especies en la gran batalla por la vida.
>
> — Darwin, *El origen de las especies*, capítulo IV, sexta edición (1872) (traducción propia)

El párrafo continúa con la imagen del gran Árbol de la Vida, que, dice Darwin, llena con sus ramas muertas y rotas la corteza de la tierra.

**Preguntas guía.**

1. ¿Qué representa cada parte del árbol: las ramitas verdes, las ramas antiguas, el tronco?
2. ¿Qué tipo de relación entre especies representa el árbol? ¿Puede una rama unirse con otra?
3. ¿Qué tiene de violento la imagen de las ramas que se matan unas a otras?
4. ¿Por qué Darwin dice que el símil dice la verdad "en gran parte" y no del todo?

**Comentario.** El árbol de Darwin es una imagen muy precisa de la descendencia con modificación: cada especie viene de una sola especie anterior, las ramas se separan y no vuelven a juntarse, y todas se remontan a un tronco común. Es una estructura en la que entre dos puntos hay un solo camino, el que pasa por el antepasado común. Deleuze y Guattari no discuten a Darwin, pero toman el árbol como el modelo de un tipo de pensamiento: el que busca un origen, una raíz, una jerarquía de géneros y especies, un camino único de lo general a lo particular. Es el árbol de Porfirio de la lógica medieval, el árbol genealógico de las familias, el árbol sintáctico de la lingüística de Noam Chomsky, el árbol de las pulsiones del psicoanálisis.

Lo interesante es que la biología misma ha corregido el árbol de Darwin. Desde fines del siglo XX se sabe que las bacterias intercambian genes entre especies distintas, por lo que se llama **transferencia horizontal de genes**, y que algunos virus transportan material genético de una especie a otra. En la base de la vida, el árbol se parece más a una red, y algunos biólogos, como Ford Doolittle en un artículo del año 2000, propusieron "desarraigar" el árbol de la vida. Deleuze y Guattari mencionan un caso de este tipo en "Rizoma": un virus que pasaría de una especie de mono a una de gato llevando genes consigo.

## 3. Lectura guiada: los principios del rizoma

"Rizoma" empieza con una explicación: el libro fue escrito por dos, y como cada uno era varios, eso ya hacía mucha gente. Después opone dos tipos de libro. El **libro raíz**, el libro clásico, imita al mundo como un árbol imita a la naturaleza: tiene un centro, un desarrollo, un principio y un fin. El **sistema raicilla**, o raíz fasciculada, parece más múltiple, porque la raíz principal se atrofia y crecen muchas raíces secundarias, pero sigue teniendo una unidad oculta. El rizoma es otra cosa, y los autores lo definen con seis principios, que resumo agrupados.

- **Conexión y heterogeneidad.** Cualquier punto de un rizoma puede conectarse con cualquier otro, y debe hacerlo. A diferencia del árbol, que fija un orden, el rizoma conecta elementos de naturaleza muy distinta: una cadena de signos con una organización de poder, con un acontecimiento del arte, de la ciencia o de la lucha social. Contra Chomsky, sostienen que una lengua no es un árbol de reglas, sino una realidad heterogénea, hecha de dialectos, jergas, poderes y usos.
- **Multiplicidad.** Lo múltiple no es una suma de unidades, ni una unidad que se divide, sino una **multiplicidad** que cambia de naturaleza cuando aumenta sus conexiones. No hay un sujeto ni un objeto, sino dimensiones y líneas.
- **Ruptura asignificante.** Un rizoma puede ser roto en cualquier parte, y retoma su crecimiento por alguna de sus líneas o por otras. Los autores dan el ejemplo de las hormigas: se puede destruir la mayor parte de un hormiguero, y las hormigas lo reconstruyen.
- **Cartografía y calcomanía.** Un rizoma no se reproduce copiando un modelo, como una calcomanía que calca una estructura previa, sino que se hace como un **mapa**: abierto, conectable en todas sus dimensiones, desmontable, que se puede modificar y al que se puede entrar por cualquier lado. El psicoanálisis, dicen, hace calcomanías: calca el deseo sobre el árbol de Edipo.

**La avispa y la orquídea.** El ejemplo más famoso del texto viene de la biología. Algunas orquídeas tienen flores que se parecen a la hembra de una especie de avispa, y los machos intentan aparearse con ellas y, al hacerlo, transportan el polen. La orquídea, dicen los autores, no imita a la avispa: se desterritorializa formando una imagen de avispa, y la avispa se convierte en una pieza del aparato reproductor de la orquídea. No hay imitación, sino una captura de código, un **devenir**: un devenir avispa de la orquídea y un devenir orquídea de la avispa. Dos series heterogéneas forman un rizoma, sin descender una de la otra.

**Preguntas guía.**

1. Da un ejemplo de algo que funcione como libro raíz y de algo que funcione como rizoma.
2. ¿Por qué la conexión de cualquier punto con cualquier otro es incompatible con un árbol?
3. ¿Qué diferencia hay entre un mapa y una calcomanía?
4. ¿Qué quiere decir que la orquídea no imita a la avispa?

**Comentario.** Los autores no dicen que todo árbol sea malo ni que todo rizoma sea bueno. Escriben que hay nudos de arborescencia en los rizomas y brotes rizomáticos en las raíces, y que el rizoma puede producir sus propias jerarquías y sus propios déspotas. El rizoma no es un ideal moral, sino otro modo de organización, con sus peligros. Pero el texto tiene un tono de manifiesto, y se leyó como un llamado a abandonar los árboles: haced rizoma y no raíz, dicen al final.

## 4. Otros conceptos de *Mil mesetas*

*Mil mesetas* no tiene capítulos, sino **mesetas**, palabra que los autores tomaron del antropólogo Gregory Bateson, que la usaba para hablar de intensidades que se mantienen sin llegar a un clímax. Cada meseta tiene una fecha en el título y se puede leer en cualquier orden. Tres conceptos del libro se volvieron muy influyentes.

- **El devenir.** Devenir no es imitar ni identificarse con algo, sino entrar en una zona de vecindad con otro, como la avispa y la orquídea. Los autores hablan de devenir animal, devenir mujer, devenir imperceptible: no se trata de convertirse en un animal, sino de que algo pase entre los dos términos.
- **Lo liso y lo estriado.** El espacio **estriado** es el espacio medido, dividido, cuadriculado, como el de las ciudades, los campos cultivados o los mapas con coordenadas; es el espacio del Estado. El espacio **liso** es el espacio abierto, sin divisiones fijas, que se recorre según las intensidades y los acontecimientos, como el desierto, la estepa o el mar de los navegantes antiguos; es el espacio del **nómada**.
- **La máquina de guerra.** Los autores llaman así, de modo provocativo, a las formas de organización que escapan al Estado y que vienen de los nómadas, y que el Estado intenta siempre capturar. No es necesariamente la guerra, sino una exterioridad respecto del aparato de Estado.

## 5. El argumento, paso a paso

- P1. El pensamiento occidental se organizó a menudo como un árbol: un origen, una jerarquía, un camino único entre dos puntos.
- P2. Ese modelo funciona en la lógica, la biología, la lingüística y el psicoanálisis, y en las organizaciones del poder.
- P3. Pero muchas realidades no son árboles: las lenguas, el deseo, las poblaciones, incluso la historia de la vida, se parecen más a redes en las que cualquier punto puede conectarse con cualquier otro.
- C1. Por lo tanto, el modelo del árbol no describe bien esas realidades, y hace falta otro modelo: el rizoma.
- P4. Un rizoma no tiene centro, conecta elementos heterogéneos, puede romperse y rehacerse, y se construye como un mapa.
- C2. Por lo tanto, pensar en rizoma es pensar las conexiones y las multiplicidades en lugar de los orígenes y las jerarquías.

## 6. Ejemplo en Python sin dependencias

El programa construye tres redes de 63 puntos. La primera es un **árbol jerárquico**: un árbol binario completo de seis niveles, con una raíz, dos hijos, cuatro nietos y así sucesivamente, 62 conexiones. La segunda es una **red sin jerarquía**, construida uniendo cada punto con uno anterior elegido al azar: tampoco tiene ciclos, también tiene 62 conexiones, pero no tiene niveles ni una raíz privilegiada. La tercera es un **rizoma**: la segunda red con 31 conexiones laterales más, entre puntos cualesquiera. Para cada red, el programa calcula la distancia media entre dos puntos y el diámetro, que es la mayor distancia; quita el punto más importante, la raíz en el árbol y el más conectado en las otras, y mide el trozo mayor que queda unido; y quita 6 puntos al azar, 200 veces, y mide en promedio qué parte de la red sigue unida.

```python
"""Módulo 08, clase 03: árbol y rizoma. La misma cantidad de puntos, dos maneras de conectarlos."""
import random
from collections import deque

random.seed(1980)
N = 63                                     # un árbol binario completo de 6 niveles

def arbol():
    g = {i: set() for i in range(N)}
    for i in range(1, N):
        padre = (i - 1) // 2
        g[i].add(padre)
        g[padre].add(i)
    return g

def rizoma(extra=31):
    # Las mismas conexiones del árbol, mezcladas: cada punto se une a uno anterior cualquiera,
    # y se agregan conexiones laterales entre puntos cualesquiera.
    g = {i: set() for i in range(N)}
    for i in range(1, N):
        j = random.randrange(i)
        g[i].add(j)
        g[j].add(i)
    while sum(len(v) for v in g.values()) // 2 < N - 1 + extra:
        a, b = random.sample(range(N), 2)
        g[a].add(b)
        g[b].add(a)
    return g

def distancias(g, origen, quitados=frozenset()):
    d, cola = {origen: 0}, deque([origen])
    while cola:
        n = cola.popleft()
        for v in g[n]:
            if v not in d and v not in quitados:
                d[v] = d[n] + 1
                cola.append(v)
    return d

def mayor_componente(g, quitados):
    vistos, mayor = set(quitados), 0
    for i in g:
        if i not in vistos:
            comp = distancias(g, i, frozenset(quitados))
            vistos |= set(comp)
            mayor = max(mayor, len(comp))
    return mayor

def describir(nombre, g, centro):
    aristas = sum(len(v) for v in g.values()) // 2
    todas = [distancias(g, i) for i in g]
    media = sum(sum(d.values()) for d in todas) / (N * (N - 1))
    diametro = max(max(d.values()) for d in todas)
    print(f"{nombre}: {aristas} conexiones, distancia media {media:.2f}, diámetro {diametro}")
    print(f"   si se quita el punto {centro}, el trozo mayor que queda unido tiene "
          f"{mayor_componente(g, {centro})} de {N - 1} puntos")
    restos = [mayor_componente(g, set(random.sample(range(N), 6))) / (N - 6) for _ in range(200)]
    print(f"   al quitar 6 puntos al azar, el trozo mayor conserva en promedio el {100 * sum(restos) / len(restos):.0f}%")

a = arbol()
describir("árbol jerárquico", a, centro=0)
sin_laterales = rizoma(extra=0)
describir("red sin jerarquía y sin conexiones laterales", sin_laterales,
          centro=max(sin_laterales, key=lambda n: len(sin_laterales[n])))
r = rizoma(extra=31)
describir("rizoma, con 31 conexiones laterales", r, centro=max(r, key=lambda n: len(r[n])))

# Salida:
# árbol jerárquico: 62 conexiones, distancia media 6.59, diámetro 10
#    si se quita el punto 0, el trozo mayor que queda unido tiene 31 de 62 puntos
#    al quitar 6 puntos al azar, el trozo mayor conserva en promedio el 70%
# red sin jerarquía y sin conexiones laterales: 62 conexiones, distancia media 6.24, diámetro 14
#    si se quita el punto 1, el trozo mayor que queda unido tiene 30 de 62 puntos
#    al quitar 6 puntos al azar, el trozo mayor conserva en promedio el 72%
# rizoma, con 31 conexiones laterales: 93 conexiones, distancia media 3.70, diámetro 7
#    si se quita el punto 2, el trozo mayor que queda unido tiene 61 de 62 puntos
#    al quitar 6 puntos al azar, el trozo mayor conserva en promedio el 97%
```

**Cómo leer la salida.** En el árbol jerárquico, la distancia media entre dos puntos es de 6,59 pasos, porque casi todo camino tiene que subir hacia un antepasado común y volver a bajar. Si se quita la raíz, la red se parte en dos mitades exactas de 31 puntos. Y si se quitan seis puntos al azar, el trozo mayor conserva en promedio el 70 por ciento.

La segunda red es la sorpresa. No tiene jerarquía ni raíz, pero es igual de frágil: si se quita su punto más conectado, el trozo mayor tiene 30 de 62 puntos, y al quitar seis al azar conserva el 72 por ciento, casi lo mismo que el árbol. Lo que la hace frágil no es la jerarquía, sino que entre dos puntos hay un solo camino. En matemática, cualquier red conectada sin ciclos se llama, precisamente, un árbol, tenga o no una raíz.

El rizoma es otra cosa. Con 31 conexiones laterales, la distancia media baja a 3,70 y el diámetro a 7. Si se quita el punto más conectado, quedan unidos 61 de 62. Y al quitar seis al azar, el trozo mayor conserva el 97 por ciento. La resistencia del rizoma no viene de no tener centro, sino del primer principio de Deleuze y Guattari: la conexión de cualquier punto con cualquier otro, que crea muchos caminos entre dos puntos. Es la ruptura asignificante del tercer principio, en números: el rizoma puede ser roto en cualquier parte, y se mantiene.

**Lo que el ejemplo no muestra.** El rizoma del programa tiene más conexiones que los árboles, y la comparación no es neutral: más conexiones siempre dan más resistencia. Lo interesante es que la red sin jerarquía, con las mismas 62 conexiones que el árbol, no gana nada. Además, el rizoma del programa es una red al azar, en la que todos los puntos tienen más o menos las mismas conexiones. Las redes reales, como internet o las redes sociales, no son así, como veremos en las objeciones.

## 7. Objeciones y límites

**Internet no es un rizoma.** En los años noventa, el rizoma se volvió una metáfora de internet: una red sin centro, en la que cualquiera puede conectarse con cualquiera. Pero los estudios sobre redes reales, como los del físico Albert-László Barabási a fines de esa década, mostraron que internet y muchas redes sociales tienen una estructura muy desigual: unos pocos nodos, los **concentradores**, tienen una enorme cantidad de conexiones, y la mayoría tiene muy pocas. Esas redes resisten bien la pérdida de nodos al azar, pero son muy vulnerables a un ataque contra sus concentradores. Y la historia reciente de internet, con unas pocas plataformas que concentran la mayor parte del tráfico, muestra que las redes abiertas pueden producir nuevos centros.

**El rizoma en la empresa.** Las ideas de *Mil mesetas*, como la red, la flexibilidad, el nomadismo y la desterritorialización, fueron adoptadas a partir de los años noventa por la literatura de gestión empresarial y por las ideologías del capitalismo de redes. Los sociólogos Luc Boltanski y Ève Chiapello, en *El nuevo espíritu del capitalismo* (1999), mostraron cómo el vocabulario de la crítica de los años sesenta y setenta se convirtió en el vocabulario de la nueva gestión: el trabajador flexible, conectado, móvil, sin raíces. El rizoma puede ser también la forma de una nueva explotación.

**La metáfora y el concepto.** Los críticos señalan que el rizoma es más una imagen sugestiva que un concepto preciso, y que los principios se pueden aplicar a casi todo. Los defensores responden que Deleuze y Guattari no pretendían construir una teoría de redes, sino un instrumento para pensar, y que su valor está en lo que permite ver en la literatura, la política o la clínica.

**¿Y el árbol?** Los autores mismos advierten que no hay que convertir el rizoma en un nuevo dogma. Hay buenas razones para pensar en árboles: la descendencia de las especies animales, la sintaxis de muchas frases, la organización de un archivo. La pregunta no es si el mundo es árbol o rizoma, sino qué modelo describe mejor cada caso y qué efectos tiene usarlo.

## 8. Ejercicios

1. Dibuja el organigrama formal de una institución que conozcas y, al lado, la red de comunicación real. ¿Cuál se parece más a un árbol y cuál a un rizoma?
2. Explica con tus palabras los principios de conexión y de ruptura asignificante.
3. ¿Qué diferencia hay entre un mapa y una calcomanía? Da un ejemplo de cada uno en el estudio o en el trabajo.
4. Busca otro ejemplo de devenir en la naturaleza, como el de la avispa y la orquídea.
5. Da un ejemplo de espacio liso y de espacio estriado en tu ciudad.
6. Modifica el programa: agrega a la red sin jerarquía solo 10 conexiones laterales. ¿Cuánto mejora la resistencia? ¿Hacen falta muchas?
7. Modifica el programa: construye una red con concentradores, en la que cada punto nuevo se une con más probabilidad a los puntos que ya tienen muchas conexiones. ¿Qué pasa si se quita el punto más conectado?
8. **Sobre la biología.** ¿Qué consecuencias tiene para la imagen del árbol de la vida la transferencia horizontal de genes?
9. **Sobre las objeciones.** ¿Es el rizoma un concepto emancipador o puede servir para nuevas formas de dominación? Argumenta.
10. **Para pensar con la computación.** Una base de datos relacional, un sistema de archivos con carpetas y un sistema de enlaces como la web: ¿cuál es árbol, cuál rizoma, cuál ambas cosas?

## 9. Respuestas razonadas

1. Respuesta abierta. En una escuela, el organigrama formal es un árbol: director, coordinadores, profesores, alumnos. La red real incluye conversaciones entre profesores de distintas áreas, grupos de alumnos de distintos cursos, padres que hablan con el portero, y se parece más a un rizoma. Casi toda institución combina las dos.
2. La conexión dice que cualquier punto puede conectarse con cualquier otro, sin pasar por un centro o por un antepasado común, y que las conexiones pueden unir elementos de naturaleza distinta. La ruptura asignificante dice que un rizoma puede romperse por cualquier parte sin destruirse, porque las conexiones restantes permiten que vuelva a crecer. La segunda depende de la primera: hay muchos caminos, y por eso perder uno no es grave.
3. Una calcomanía reproduce una estructura que ya existe, como cuando se estudia copiando el índice de un manual. Un mapa construye un recorrido propio, abierto, que se puede modificar, como cuando se estudia un tema conectando fuentes de distinto tipo, haciendo un esquema propio, que cambia a medida que se aprende.
4. Respuesta abierta. Un ejemplo: las hormigas que crían pulgones y se alimentan de la sustancia azucarada que estos producen, mientras los protegen de sus depredadores. O el pez limpiador y los peces más grandes que lo dejan entrar en su boca. En los dos casos, dos especies heterogéneas forman un sistema sin que una imite a la otra ni descienda de ella.
5. Respuesta abierta. Un espacio estriado: una avenida con carriles, semáforos y señales, o un estacionamiento con lugares numerados. Un espacio liso: una plaza grande donde la gente se mueve en todas direcciones, se detiene, se reúne y se dispersa, o un parque sin senderos marcados. Muchos espacios cambian de uno a otro según la hora y el uso.
6. Con solo 10 conexiones laterales, la resistencia mejora mucho. En una prueba, al quitar el punto más conectado quedan unidos 61 de 62 puntos; al quitar seis al azar, el trozo mayor conserva el 90 por ciento, frente al 72 sin conexiones laterales; y la distancia media baja de 6,24 a 4,62. Lo interesante es que no hacen falta muchas conexiones laterales: unas pocas alcanzan para crear caminos alternativos entre las ramas. Es un resultado conocido de la teoría de redes, el de los mundos pequeños.
7. En una red con concentradores, quitar el punto más conectado es mucho más grave que quitar un punto al azar, porque muchos puntos dependían de él. En una prueba con 62 conexiones, el punto más conectado tenía 14; al quitarlo, el trozo mayor que quedaba unido tenía solo 14 de 62 puntos, mientras que quitar seis puntos al azar dejaba unido en promedio el 80 por ciento. Si los puntos nuevos solo se unen a uno anterior, la red es un árbol con un centro muy poderoso, y quitarlo la fragmenta en muchos pedazos. Es la vulnerabilidad de las redes reales que señaló Barabási, y muestra que una red sin jerarquía formal puede producir centros de hecho.
8. Que la historia de la vida no es solo un árbol de descendencia, en el que cada especie viene de una sola especie anterior, sino también una red, en la que los genes pasan de una rama a otra. Sobre todo en las bacterias, eso hace difícil reconstruir un árbol único. Los biólogos no han abandonado el árbol, que sigue siendo muy útil para los animales y las plantas, pero lo combinan con modelos de red.
9. Puede ser las dos cosas. Es emancipador cuando permite pensar formas de organización sin jefes ni centros, como algunas redes de ayuda mutua o movimientos sociales sin líderes, y cuando muestra que las jerarquías no son naturales. Puede servir a la dominación cuando la flexibilidad, la conexión permanente y la falta de raíces se imponen a los trabajadores como exigencias, como mostraron Boltanski y Chiapello. El concepto no garantiza su uso.
10. El sistema de archivos con carpetas es un árbol: cada archivo está en una sola carpeta, y hay un camino único desde la raíz. La web, con sus enlaces, es más cercana a un rizoma, porque cualquier página puede enlazar a cualquier otra, aunque tenga concentradores, como vimos. La base de datos relacional es ambas cosas: tiene una estructura definida de tablas, pero las relaciones entre registros pueden formar redes complejas. Y los sistemas de archivos modernos agregan enlaces y etiquetas, que introducen conexiones laterales en el árbol.

## 10. Conexión con el resto del curso

Con esta clase terminan los módulos dedicados a los autores. Hemos visto a Saussure y a los maestros de la sospecha, al estructuralismo y su crisis, a Derrida, Barthes, Kristeva, Foucault, Lacan, Deleuze y Guattari. El módulo 09 da un paso atrás: presenta a los autores que llevaron estas ideas hacia la **posmodernidad**, como Lyotard y Baudrillard, y a sus críticos más duros, de Habermas a Sokal, para preguntar qué queda en pie.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Darwin sobre la filogenia y el árbol, en TalkOrigins](https://talkorigins.org/faqs/comdesc/CDphylogeny.html) — una selección de pasajes de Darwin sobre el árbol de la vida (inglés).

**Para leer después**

- Gilles Deleuze y Félix Guattari, *Rizoma. Introducción* (Pre-Textos) — el texto de 1976, breve.
- Gilles Deleuze y Félix Guattari, *Mil mesetas. Capitalismo y esquizofrenia* (Pre-Textos) — el libro de 1980; las mesetas se pueden leer por separado.
- Albert-László Barabási, *Linked: The New Science of Networks* (Perseus) — la ciencia de las redes con concentradores (inglés; hay traducción española).
- Luc Boltanski y Ève Chiapello, *El nuevo espíritu del capitalismo* (Akal) — el uso empresarial del vocabulario de la red.
