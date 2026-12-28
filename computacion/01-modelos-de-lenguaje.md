---
title: "01 · La máquina de Lagado: modelos de lenguaje y différance"
layout: default
nav_order: 1
permalink: /computacion/modelos-de-lenguaje/
parent: "10 · Postestructuralismo y computación"
---
# 01 · La máquina de Lagado: modelos de lenguaje y *différance*

**Duración sugerida:** 3 horas, repartidas en dos sesiones.

**Requisitos previos:** el módulo 01, sobre Saussure y el valor, y el módulo 03, sobre Derrida y la *différance*. Ayuda haber leído la clase sobre el caso Sokal del módulo 09.

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

Esta clase compara las ideas de Saussure y Derrida sobre el sentido con lo que hace un **modelo de lenguaje**, un programa que aprende a predecir la siguiente palabra de un texto. La lectura de dominio público es un pasaje de *Los viajes de Gulliver* (1726), de Jonathan Swift, en el que un profesor de la Academia de Lagado muestra una máquina para escribir libros sin saber nada. Se lee en el inglés original con traducción propia. Derrida y los autores recientes sobre modelos de lenguaje tienen derechos vigentes y se explican con mis palabras.

## Qué aprenderás

- Explicar la **hipótesis distribucional**, según la cual el sentido de una palabra depende de las palabras que la rodean, y su parentesco con el valor de Saussure.
- Describir cómo funciona un modelo de lenguaje que predice la siguiente palabra, desde los modelos de Shannon hasta los actuales.
- Comparar la predicción de la siguiente palabra con la *différance*: el sentido diferido y nunca presente del todo.
- Leer el pasaje de Swift sobre la máquina de Lagado como una sátira de la producción mecánica de textos.
- Distinguir entre producir texto, repetir texto y decir algo.
- Comprobar con un programa que un modelo con más contexto se vuelve más seguro y, con pocos datos, termina copiando su fuente.

## 1. Intuición: completar la frase

Si te digo "Más vale pájaro en mano que...", completas la frase sin pensar. Si te digo "El perro ladró al...", dudas un poco más: cartero, gato, vecino, ruido. Si te digo solo "El...", la lista de posibilidades es enorme. Cada palabra que se añade reduce la incertidumbre sobre la siguiente. Un hablante sabe esto sin saber que lo sabe, porque ha oído y leído millones de frases.

Un **modelo de lenguaje** es un programa que hace lo mismo de manera explícita. Lee una gran cantidad de texto y aprende, para cada contexto, qué palabras suelen venir después y con qué frecuencia. Luego, dado un comienzo, puede escoger una palabra probable, añadirla, y repetir el proceso. Así produce un texto que nadie escribió. Los modelos de lenguaje actuales, como los que hay detrás de los asistentes conversacionales, hacen esto con redes neuronales enormes y contextos de miles de palabras, pero la tarea de base sigue siendo la misma: predecir lo que viene después.

Para este curso, la pregunta interesante es esta: un programa así no tiene acceso al mundo, ni a las cosas de las que hablan las palabras. Solo tiene relaciones entre palabras. Y sin embargo produce frases que parecen tener sentido. ¿Qué nos dice eso sobre el sentido? ¿Le da la razón a Saussure, que decía que en la lengua solo hay diferencias? ¿O muestra, al contrario, lo que falta cuando solo hay diferencias?

## 2. Lectura: la máquina de Lagado

**Contexto.** En la tercera parte de *Los viajes de Gulliver*, el protagonista visita la isla voladora de Laputa y el país de Balnibarbi, donde hay una Academia de proyectistas que intentan aplicar la ciencia a todo, con resultados absurdos. Swift se burla de la Royal Society de Londres y de la confianza de su época en los métodos mecánicos. En el capítulo 5, Gulliver entra en la sala de un profesor que ha inventado una máquina para escribir libros.

> El primer profesor que vi estaba en una sala muy grande, con cuarenta alumnos a su alrededor. Después del saludo, al notar que yo miraba con atención un bastidor que ocupaba la mayor parte del largo y del ancho de la sala, me dijo que quizás me sorprendería verlo ocupado en un proyecto para mejorar el conocimiento especulativo mediante operaciones prácticas y mecánicas. Pero el mundo pronto se daría cuenta de su utilidad, y se jactaba de que jamás había brotado en la cabeza de otro hombre un pensamiento más noble y elevado. Todos sabían lo laborioso que es el método habitual para llegar a las artes y las ciencias; en cambio, con su invento, la persona más ignorante, a un precio razonable y con un poco de trabajo corporal, podría escribir libros de filosofía, poesía, política, leyes, matemáticas y teología, sin la menor ayuda del genio ni del estudio.
>
> Luego me llevó al bastidor, a cuyos lados estaban formados todos sus alumnos. Tenía veinte pies en cuadro y estaba en medio de la sala. La superficie estaba hecha de pedacitos de madera del tamaño de un dado, aunque algunos más grandes que otros. Estaban todos unidos por alambres delgados. Esos pedacitos de madera estaban cubiertos, en cada cara, con papel pegado, y en esos papeles estaban escritas todas las palabras de su lengua, en sus diversos modos, tiempos y declinaciones, pero sin ningún orden. El profesor me pidió entonces que observara, porque iba a poner en marcha su máquina. Los alumnos, a su orden, tomaron cada uno una manivela de hierro, de las cuarenta que había fijadas alrededor del bastidor, y al darles una vuelta repentina, la disposición de las palabras cambió por completo. Luego ordenó a treinta y seis de los muchachos que leyeran en voz baja las líneas tal como aparecían en el bastidor, y donde encontraran tres o cuatro palabras juntas que pudieran formar parte de una frase, las dictaban a los otros cuatro muchachos, que eran escribas. Este trabajo se repetía tres o cuatro veces, y a cada vuelta la máquina estaba dispuesta de tal modo que las palabras pasaban a nuevos lugares, a medida que los pedacitos de madera se daban vuelta. Los jóvenes estudiantes trabajaban en esta tarea seis horas al día, y el profesor me mostró varios volúmenes en folio grande...
>
> — Swift, *Los viajes de Gulliver*, parte III, capítulo 5 (1726) (traducción propia)

El pasaje sigue: esos volúmenes son frases rotas que el profesor piensa unir para dar al mundo un cuerpo completo de todas las artes y las ciencias. El trabajo iría más rápido, dice, si el público pagara quinientos bastidores como ese en Lagado y los encargados juntaran sus colecciones. Y le asegura que ha vaciado todo el vocabulario en su máquina y ha calculado con la mayor exactitud la proporción que hay en los libros entre las partículas, los nombres, los verbos y las demás partes de la oración.

**Preguntas guía.**

1. ¿Qué promete la máquina? ¿Qué es lo que vuelve innecesario?
2. ¿Quién decide qué frases se conservan? ¿Es la máquina o los alumnos?
3. ¿Qué diferencia hay entre la máquina de Lagado y la gramática del caso Sokal del módulo 09?
4. Al final, el profesor pide quinientas máquinas, quiere juntar todas las colecciones y ha calculado la proporción de las partes de la oración en los libros. ¿Por qué esos detalles hacen que la sátira se parezca más a un modelo de lenguaje?

**Comentario.** La máquina de Lagado combina palabras al azar, y la selección la hacen los alumnos, que reconocen los fragmentos de tres o cuatro palabras que podrían formar parte de una frase. La máquina sola no produce nada; el sentido lo pone el lector humano que filtra. Swift se ríe de la idea de que el conocimiento se pueda producir sin genio ni estudio, combinando signos. Pero los detalles del final son inquietantes. El profesor quiere más máquinas y más colecciones, y ya cuenta cómo se distribuyen las palabras en los libros. Si la máquina, en lugar de mezclar las palabras al azar, las ordenara según lo que suele venir después en los libros, los fragmentos útiles serían muchos más. Eso es, en germen, un modelo de lenguaje, con su hambre de datos y de máquinas. La sátira de Swift plantea una pregunta que hoy ya no es una broma: si una máquina produce frases que un lector reconoce como frases, ¿quién está diciendo algo?

## 3. Lectura guiada: del valor a la predicción

**La hipótesis distribucional.** En los años cincuenta, el lingüista estadounidense Zellig Harris, en un artículo de 1954 titulado "Estructura distribucional", propuso que el significado de las palabras se puede estudiar por su distribución: dos palabras que aparecen en contextos parecidos tienen significados parecidos. El lingüista británico J. R. Firth lo resumió en 1957 en una frase muy citada: conocerás una palabra por la compañía que tiene. Es una versión empírica de la teoría del valor de Saussure, que vimos en el módulo 01: el sentido de un signo no está en él, sino en su posición dentro del sistema, en sus diferencias con los demás. La diferencia es que Saussure hablaba del sistema de la lengua, y Harris de los textos concretos, que se pueden contar.

**Shannon y la siguiente letra.** En 1948, el ingeniero estadounidense Claude Shannon publicó "Una teoría matemática de la comunicación", el artículo que fundó la teoría de la información. En él construyó aproximaciones al inglés escogiendo cada letra, y luego cada palabra, según su probabilidad dada la anterior. Con más contexto, las frases parecían cada vez más inglés. Es el primer modelo de lenguaje, y es exactamente lo que hace el programa de esta clase.

**De las tablas a las redes.** Durante décadas, los modelos de lenguaje fueron tablas de frecuencias como las de Shannon. Desde los años 2010, se reemplazaron por redes neuronales que representan cada palabra como un vector de números, de modo que las palabras que aparecen en contextos parecidos quedan cerca, como en el experimento del módulo 01. En 2017, un artículo de investigadores de Google, "La atención es todo lo que necesitas", presentó la arquitectura llamada **transformador**, que permite tener en cuenta contextos muy largos. Los modelos actuales se entrenan con una parte enorme de los textos disponibles en internet.

**Derrida y la siguiente palabra.** Recordemos la *différance* del módulo 03: el sentido de un signo nunca está presente del todo, porque depende de su diferencia con los otros signos, y se difiere, se aplaza, hacia los signos que vienen después. En un modelo de lenguaje, cada palabra se elige por su relación con las anteriores, y su sentido, si tiene alguno, depende de lo que vendrá. Nada en el modelo es un significado presente: solo hay probabilidades condicionales, diferencias y aplazamientos. Por eso varios autores, desde los años noventa, vieron en la computación del lenguaje una realización técnica de las ideas de Derrida.

**La iterabilidad.** En "Firma, acontecimiento, contexto" (1972), Derrida sostiene que toda marca escrita puede ser repetida, citada e injertada en otros contextos, sin su autor y sin la intención que tuvo. Llama a eso **iterabilidad**, y dice que es una condición de toda escritura: un signo que no pudiera repetirse fuera de su contexto no sería un signo. Un modelo de lenguaje es una máquina de iterabilidad: recombina fragmentos de millones de textos sin sus autores, sin sus contextos y sin sus intenciones.

**Los loros estocásticos.** En 2021, la lingüista Emily Bender, la informática Timnit Gebru y otras autoras publicaron un artículo muy discutido, "Sobre los peligros de los loros estocásticos", en el que sostenían que los modelos de lenguaje combinan secuencias de palabras según probabilidades, sin ninguna referencia al significado, y que el sentido que les atribuimos lo pone el lector. Es la posición del lector de Lagado. Otros investigadores respondieron que los modelos grandes aprenden algo más que frecuencias, como estructuras del mundo, y que el debate sobre si entienden sigue abierto.

**Preguntas guía.**

1. ¿Qué relación hay entre la hipótesis distribucional y el valor de Saussure?
2. ¿Qué hacía Shannon en 1948, y por qué sus frases parecían más inglés con más contexto?
3. ¿En qué sentido un modelo de lenguaje es una máquina de *différance*? ¿En qué sentido no lo es?
4. ¿Qué es la iterabilidad, y por qué un modelo de lenguaje la lleva al extremo?
5. ¿Quién pone el sentido, según el argumento de los loros estocásticos?

## 4. El argumento, paso a paso

- P1. Según Saussure y Harris, el sentido de una palabra depende de sus relaciones con otras palabras.
- P2. Un modelo de lenguaje aprende solo relaciones entre palabras, y con eso produce textos que los lectores reconocen como dotados de sentido.
- C1. Por lo tanto, una buena parte de lo que llamamos sentido puede obtenerse de las diferencias entre signos, como sostenían los estructuralistas y Derrida.
- P3. Pero un modelo de lenguaje no tiene, por sí solo, una relación con lo que las palabras designan, ni intenciones, ni responsabilidad por lo que dice.
- C2. Por lo tanto, o bien el sentido completo exige algo más que diferencias, como la referencia, el cuerpo, la acción o la intención, o bien ese algo más lo pone el lector.
- C3. En los dos casos, la pregunta de Swift se vuelve real: cuando una máquina produce frases, hay que preguntar quién dice, a quién y con qué responsabilidad.

## 5. Ejemplo en Python sin dependencias

El programa usa como corpus el propio pasaje de Swift, en inglés, unas cuatrocientas palabras. Hace tres cosas. Primero, imita la máquina de Lagado: forma mil líneas de ocho palabras escogidas al azar y cuenta cuántos pares de palabras seguidas aparecen también en el texto de Swift. Segundo, construye un modelo de lenguaje como los de Shannon, que elige cada palabra según las **k** anteriores, para k igual a 1, 2 y 3, y mide dos cosas: la **incertidumbre** media sobre la siguiente palabra, en bits, y la proporción de grupos de cuatro palabras generadas que son una **copia literal** del texto original. Tercero, muestra qué palabras siguen a tres palabras del texto, para ver que el sentido de una palabra queda abierto a lo que viene después.

```python
"""Módulo 10, clase 01: la máquina de Lagado y un modelo de lenguaje de juguete."""
import math
import random
from collections import Counter, defaultdict

# Swift, Los viajes de Gulliver (1726), parte III, cap. 5. Dominio público.
SWIFT = """The first professor I saw, was in a very large room, with forty pupils about him.
After salutation, observing me to look earnestly upon a frame, which took up the greatest part
of both the length and breadth of the room, he said, Perhaps I might wonder to see him employed
in a project for improving speculative knowledge, by practical and mechanical operations. But the
world would soon be sensible of its usefulness; and he flattered himself, that a more noble,
exalted thought never sprang in any other man's head. Everyone knew how laborious the usual method
is of attaining to arts and sciences; whereas, by his contrivance, the most ignorant person, at a
reasonable charge, and with a little bodily labour, might write books in philosophy, poetry,
politics, laws, mathematics, and theology, without the least assistance from genius or study.
He then led me to the frame, about the sides, whereof all his pupils stood in ranks. It was twenty
feet square, placed in the middle of the room. The superfices was composed of several bits of wood,
about the bigness of a die, but some larger than others. They were all linked together by slender
wires. These bits of wood were covered, on every square, with paper pasted on them; and on these
papers were written all the words of their language, in their several moods, tenses, and
declensions; but without any order. The professor then desired me to observe; for he was going to
set his engine at work. The pupils, at his command, took each of them hold of an iron handle,
whereof there were forty fixed round the edges of the frame; and giving them a sudden turn, the
whole disposition of the words was entirely changed. He then commanded six-and-thirty of the lads,
to read the several lines softly, as they appeared upon the frame; and where they found three or
four words together that might make part of a sentence, they dictated to the four remaining boys,
who were scribes. This work was repeated three or four times, and at every turn, the engine was so
contrived, that the words shifted into new places, as the square bits of wood moved upside down.
Six hours a day the young students were employed in this labour; and the professor showed me
several volumes in large folio"""

palabras = [w.strip(".,;").lower() for w in SWIFT.split()]
palabras = [w for w in palabras if w]
N = len(palabras)

def ngramas(seq, n):
    return [tuple(seq[i:i + n]) for i in range(len(seq) - n + 1)]

bigramas = set(ngramas(palabras, 2))
print(f"Corpus: {N} palabras, {len(set(palabras))} distintas, {len(bigramas)} pares de palabras seguidas")

# 1. La máquina de Lagado: las palabras en desorden.
random.seed(1726)
pares_ok = 0
fragmentos = 0
for vuelta in range(1000):
    linea = random.sample(palabras, 8)
    pares_ok += sum(1 for p in ngramas(linea, 2) if p in bigramas)
    if any(all(p in bigramas for p in ngramas(linea[i:i + 3], 2)) for i in range(6)):
        fragmentos += 1
print("\n1. Máquina de Lagado (1000 líneas de 8 palabras al azar)")
print("   ejemplo:", " ".join(random.sample(palabras, 8)))
print(f"   pares de palabras que aparecen en el texto de Swift: {pares_ok / 7000:.1%}")
print(f"   líneas con tres palabras seguidas como en el texto: {fragmentos / 10:.1f}%")

# 2. Un modelo de lenguaje: la siguiente palabra depende de las k anteriores.
def modelo(k):
    tabla = defaultdict(Counter)
    for i in range(N - k):
        tabla[tuple(palabras[i:i + k])][palabras[i + k]] += 1
    return tabla

def entropia_condicional(k):
    tabla = modelo(k)
    total = sum(sum(c.values()) for c in tabla.values())
    h = 0.0
    for c in tabla.values():
        n = sum(c.values())
        for x in c.values():
            h -= (x / total) * math.log2(x / n)
    return h

def generar(k, largo, semilla):
    random.seed(semilla)
    tabla = modelo(k)
    inicio = random.randrange(N - k)
    texto = palabras[inicio:inicio + k]
    while len(texto) < largo:
        c = tabla.get(tuple(texto[-k:]))
        if not c:
            break
        texto.append(random.choices(list(c), weights=list(c.values()))[0])
    return texto

cuatrigramas = set(ngramas(palabras, 4))
print("\n2. Modelo que predice la siguiente palabra a partir de las k anteriores")
print("   k  incertidumbre  copia literal  ejemplo")
for k in (1, 2, 3):
    h = entropia_condicional(k)
    copias = []
    for s in range(20):
        t = generar(k, 40, 100 + s)
        g = ngramas(t, 4)
        copias.append(sum(1 for x in g if x in cuatrigramas) / len(g))
    ej = " ".join(generar(k, 14, 7))
    print(f"   {k}  {h:5.2f} bits     {sum(copias) / len(copias):6.1%}      {ej}")

# 3. Différance: el sentido de una palabra queda diferido a lo que viene después.
tabla1 = modelo(1)
for w in ("the", "frame", "words"):
    c = tabla1[(w,)]
    tot = sum(c.values())
    top = ", ".join(f"{x} {n / tot:.0%}" for x, n in c.most_common(4))
    print(f"\n3. Después de '{w}' ({tot} veces): {top}")

# Salida:
# Corpus: 392 palabras, 217 distintas, 364 pares de palabras seguidas
#
# 1. Máquina de Lagado (1000 líneas de 8 palabras al azar)
#    ejemplo: i of the who and might then professor
#    pares de palabras que aparecen en el texto de Swift: 4.2%
#    líneas con tres palabras seguidas como en el texto: 1.5%
#
# 2. Modelo que predice la siguiente palabra a partir de las k anteriores
#    k  incertidumbre  copia literal  ejemplo
#    1   1.33 bits      35.7%      the square with forty fixed round the engine at a reasonable charge and breadth
#    2   0.13 bits      95.8%      the middle of the room the superfices was composed of several bits of wood
#    3   0.03 bits     100.0%      the middle of the room he said perhaps i might wonder to see him
#
# 3. Después de 'the' (30 veces): frame 10%, words 10%, room 7%, professor 7%
#
# 3. Después de 'frame' (4 veces): and 50%, which 25%, about 25%
#
# 3. Después de 'words' (4 veces): of 25%, was 25%, together 25%, shifted 25%
```

**Cómo leer la salida.** La máquina de Lagado es casi inútil: solo uno de cada veinticinco pares de palabras aparece en el texto, y apenas una línea de cada sesenta y tantas tiene tres palabras seguidas como en el original. Los alumnos de Swift tenían mucho trabajo.

El modelo de lenguaje con k igual a 1 ya produce algo que se parece a una frase: cada par de palabras aparece en el texto, aunque el conjunto no tenga sentido. Con k igual a 2, la incertidumbre baja casi a cero, y el texto generado es en su mayor parte una copia del original. Con k igual a 3, la copia es total: el modelo recita a Swift. Es la lección más importante del experimento. Con pocos datos y mucho contexto, un modelo de lenguaje no inventa, sino que repite. Los modelos reales se entrenan con tantos textos que, para la mayoría de los contextos, hay muchas continuaciones posibles, y recombinan en lugar de copiar. Pero el riesgo de la copia literal sigue existiendo, y es uno de los problemas jurídicos actuales sobre los derechos de autor de los textos con que se entrenan.

La tercera parte muestra que, después de "the", el modelo duda entre muchas palabras, y después de "words", entre cuatro, cada una con la misma probabilidad. El sentido de "words" en el texto, si es el de las palabras que se mueven, que se juntan o que forman frases, depende de lo que viene después. Es una imagen, modesta, de la *différance*.

**Lo que el ejemplo no muestra.** Un modelo de cuatrocientas palabras no se parece a uno actual, que tiene miles de millones de parámetros y se entrena con billones de palabras. Los modelos actuales no se limitan a contar pares de palabras: aprenden representaciones que capturan relaciones entre conceptos, y pueden responder preguntas sobre textos que nunca vieron. El experimento muestra el principio de la predicción y dos de sus extremos, el azar y la copia. Lo que pasa en medio, donde están los modelos reales, es mucho más difícil de interpretar.

## 6. Objeciones y límites

**La analogía es demasiado fácil.** La *différance* de Derrida no es una teoría de la probabilidad, sino una crítica de la idea de que el sentido pueda estar presente en algún lugar. Decir que un modelo de lenguaje realiza la *différance* puede ser una manera de domesticarla: el modelo, después de todo, calcula probabilidades presentes y elige palabras concretas. Derrida probablemente diría que el modelo también supone un centro, el corpus, y que lo que hace es una economía de la repetición, no una apertura del sentido.

**El símbolo y el mundo.** El filósofo John Searle propuso en 1980 el argumento de la **habitación china**: una persona que manipula símbolos chinos según reglas, sin entender chino, puede dar respuestas correctas sin entender nada. Muchos han aplicado ese argumento a los modelos de lenguaje. Otros, como los partidarios de la semántica distribucional, responden que el entendimiento humano también es, en parte, manejo de relaciones. La discusión enlaza con el curso de filosofía de la mente.

**La muerte del autor, otra vez.** Barthes anunció la muerte del autor en 1967 como una liberación del lector. Un texto producido por un modelo de lenguaje no tiene autor en ningún sentido tradicional. ¿Es la realización de la muerte del autor, o su caricatura? Barthes hablaba de textos escritos por personas cuyo sentido no se agota en su intención; un modelo de lenguaje produce textos sin ninguna intención. Y, como vimos con Foucault, la función autor sirve también para atribuir responsabilidades: cuando un texto generado causa daño, ¿a quién se le atribuye?

## 7. Ejercicios

1. Escribe tres frases que un modelo de lenguaje completaría con una sola palabra muy probable, y tres en que dudaría mucho. ¿Qué tienen en común las primeras?
2. Explica con tus palabras la diferencia entre la hipótesis distribucional y la teoría del valor de Saussure.
3. ¿En qué se parecen y en qué se diferencian los alumnos de Lagado y el lector de un texto generado por un modelo de lenguaje?
4. ¿Por qué la iterabilidad de Derrida es una condición de toda escritura, y no solo de los textos generados?
5. Busca en el texto de Swift otra palabra y piensa qué palabras la podrían seguir. ¿Cómo cambia su sentido según lo que viene después?
6. Modifica el programa: haz que la máquina de Lagado forme líneas de cuatro palabras en lugar de ocho. ¿Cambia la proporción de pares que aparecen en el texto?
7. Modifica el programa: entrena el modelo solo con la primera mitad del texto. ¿Qué pasa con la copia literal para k igual a 1? ¿Por qué?
8. **Sobre Derrida.** ¿Un modelo de lenguaje realiza la *différance* o la traiciona? Argumenta a favor de una posición y presenta la mejor objeción.
9. **Sobre el autor.** ¿Quién es el autor de un texto producido por un modelo de lenguaje: el modelo, quien lo entrenó, quien escribió la pregunta o los autores de los textos con que se entrenó? Argumenta.
10. **Para pensar con la computación.** Si un modelo de lenguaje produce un texto que nadie lee, ¿ese texto tiene sentido? Relaciona tu respuesta con los alumnos de Lagado.

## 8. Respuestas razonadas

1. Respuesta abierta. Ejemplos de una sola palabra probable: "Más vale tarde que...", "Érase una...", "Feliz año...". Ejemplos con mucha duda: "Ayer compré un...", "Me gusta...", "La casa era...". Las primeras son expresiones fijas, refranes o fórmulas que se repiten mucho en la lengua, y que el modelo ha visto miles de veces con la misma continuación.
2. La teoría del valor de Saussure dice que el sentido de un signo depende de su posición en el sistema de la lengua, en sus diferencias con todos los otros signos, y es una teoría del sistema, no del uso. La hipótesis distribucional dice que el sentido de una palabra depende de los contextos en que aparece en los textos, y es una hipótesis empírica que se puede medir contando. Saussure hablaba de la lengua, Harris del habla registrada.
3. En los dos casos, la máquina produce combinaciones de palabras y un ser humano reconoce cuáles tienen sentido. La diferencia es la proporción: en Lagado casi todo es basura y los alumnos hacen casi todo el trabajo; un modelo de lenguaje produce casi siempre frases bien formadas, y el lector solo tiene que juzgar si son verdaderas o útiles, lo que es más difícil porque parecen razonables.
4. Porque un signo escrito tiene que poder leerse en ausencia de quien lo escribió, en otro momento y en otro lugar, y por lo tanto tiene que poder separarse de su contexto. Una carta, una lista de compras o una ley funcionan porque se pueden repetir sin su autor. El modelo de lenguaje solo lleva esa posibilidad al extremo: separa todos los fragmentos de todos sus contextos y los recombina.
5. Respuesta abierta. Por ejemplo, después de "frame" el texto pone "and", "which" o "about". "Frame, which took up the greatest part" describe un objeto físico; "the frame, about the sides" lo describe como un lugar en el que se forman los alumnos. La palabra es la misma, pero su papel cambia según lo que sigue.
6. No cambia: con líneas de cuatro palabras, la proporción de pares que aparecen en el texto es de 4,4%, casi la misma que con ocho, 4,2%. La proporción depende de cuántos pares distintos tiene el texto en relación con todos los pares posibles, no del largo de la línea. Lo que cambia es la cantidad de fragmentos útiles por línea.
7. La copia literal sube de 36% a 50%, y la incertidumbre baja de 1,33 a 0,86 bits. Con la mitad del texto hay menos continuaciones posibles para cada palabra, de modo que el modelo tiene menos opciones y tiende a seguir el único camino que conoce. Cuantos menos datos, más copia.
8. Respuesta abierta. A favor de que la realiza: el modelo no tiene significados presentes, solo diferencias y aplazamientos, y cada palabra recibe su sentido de lo que viene antes y después. A favor de que la traiciona: el modelo reduce la *différance* a probabilidades calculables, con un centro en el corpus, y elige siempre una palabra concreta, cerrando lo que Derrida quería mantener abierto. La mejor objeción a cualquiera de las dos posiciones es que Derrida pensaba en la escritura humana, y que el modelo es otra cosa a la que solo se puede aplicar la palabra por analogía.
9. Respuesta abierta. Una posición posible: no hay un autor en sentido tradicional, pero hay responsables, y la función autor de Foucault sirve para distinguirlos: quien publica un texto generado responde por él, aunque no lo haya escrito. Otra posición: los autores de los textos de entrenamiento son una especie de autores colectivos, y merecen reconocimiento o pago.
10. Respuesta abierta. Una respuesta posible: un texto que nadie lee tiene una forma que podría tener sentido, pero el sentido se realiza en la lectura, como sostenían Barthes y la teoría de la recepción. Los volúmenes en folio del profesor de Lagado estaban llenos de frases que nadie entendía; tenían forma de frase, pero el sentido estaba en suspenso, esperando un lector que lo pusiera.

## 9. Conexión con el resto del curso

La próxima clase pasa del modelo que produce textos al texto que se ramifica: el **hipertexto**, en el que el lector elige su camino entre fragmentos enlazados. Es la realización técnica más directa de la intertextualidad de Kristeva y de las lexías de Barthes en *S/Z*, que vimos en el módulo 04.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Swift, *Gulliver's Travels*, parte III, capítulo 5, en Standard Ebooks](https://standardebooks.org/ebooks/jonathan-swift/gullivers-travels/text/chapter-3-5) — el capítulo completo de la Academia de Lagado (inglés).

**Para leer después**

- Jacques Derrida, "Firma, acontecimiento, contexto", en *Márgenes de la filosofía* (Cátedra) — el ensayo de 1972 sobre la iterabilidad.
- Claude Shannon y Warren Weaver, *Teoría matemática de la comunicación* — la versión en libro del artículo de 1948, con las aproximaciones al inglés.
- Emily Bender, Timnit Gebru y otras, "On the Dangers of Stochastic Parrots" (2021) — el artículo sobre los riesgos de los modelos de lenguaje grandes (inglés).
