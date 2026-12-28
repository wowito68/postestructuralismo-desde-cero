---
title: '03 · 1966: "La estructura, el signo y el juego"'
layout: default
nav_order: 3
permalink: /estructuralismo/estructura-signo-juego/
parent: "02 · El estructuralismo y su crisis"
---
# 03 · 1966: "La estructura, el signo y el juego"

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones.

**Requisitos previos:** las clases 01 y 02 del módulo 01 y la clase 01 de este módulo, sobre Lévi-Strauss. Para el código basta saber leer diccionarios y recorridos de grafos en Python.

**Herramientas:** papel y lápiz; un diccionario de papel, si tienes uno; Python recomendado.

## Cómo leer esta clase

En octubre de 1966, un filósofo francés de treinta y seis años, Jacques Derrida, leyó una conferencia en un coloquio de la Universidad Johns Hopkins, en Baltimore. Se titulaba "La estructura, el signo y el juego en el discurso de las ciencias humanas". Muchos historiadores de las ideas la consideran el acta de nacimiento del postestructuralismo. Esta clase la reconstruye paso a paso.

La conferencia tiene derechos de autor vigentes, así que no la reproduzco. Las **lecturas guiadas** explican el argumento con mis palabras, citan frases muy breves y remiten al texto completo, que está en *La escritura y la diferencia* (1967). Recomiendo leerla entera después de esta clase: son unas veinte páginas, difíciles pero no imposibles, y esta clase está pensada como un mapa para no perderse en ellas.

## Qué aprenderás

- Situar el coloquio de Baltimore en el año 1966, el apogeo del estructuralismo francés.
- Explicar la tesis de Derrida de que el concepto de estructura ha dependido siempre de un **centro** que la estructura no puede justificar.
- Entender por qué Derrida dice que el centro está, paradójicamente, dentro y fuera de la estructura.
- Seguir la lectura que Derrida hace de Lévi-Strauss: la prohibición del incesto, el *bricolage* y el mito de la mitología.
- Explicar las nociones de **juego**, **suplemento** y **significado trascendental**.
- Distinguir las "dos interpretaciones de la interpretación" con las que termina la conferencia.
- Comprobar con un programa que el centro de una red es una elección, y que en un diccionario cada palabra remite a otras sin llegar nunca a algo que no sea una palabra.
- Caracterizar el postestructuralismo y conocer sus críticas más serias, incluido el problema del anclaje de los símbolos en inteligencia artificial.

## 1. Intuición: un diccionario que nunca termina

Toma un diccionario y busca una palabra cualquiera, por ejemplo "sentido". La definición usa otras palabras: "significado", "razón de ser". Busca "significado": te remite a "sentido", "concepto", "signo". Busca "signo": te remite a "señal", "indicio", "representación". Puedes seguir así toda la tarde. Nunca llegarás a una definición que no esté hecha de palabras. En algún momento, volverás a una palabra que ya buscaste.

Esto no es un defecto del diccionario. Es la condición de cualquier diccionario, y, si Saussure tiene razón, de cualquier lengua: cada signo vale por sus diferencias con otros signos, y esos signos por sus diferencias con otros. No hay un punto en el que la cadena se detenga en un significado puro, que no sea a su vez un signo.

Para la mayoría de la gente, esta observación es una curiosidad. Para Derrida, era una tesis filosófica con consecuencias enormes. Si no hay un punto de detención, entonces no hay un **centro** que organice el sistema desde fuera, y todo sistema de signos está, en algún sentido, abierto. El estructuralismo había descubierto que el sentido es diferencial. Derrida sostuvo que no había sacado todas las consecuencias de su propio descubrimiento.

## 2. El año 1966

Para entender la conferencia de Derrida hay que entender el momento. En 1966, el estructuralismo estaba en la cima de su prestigio en Francia. En pocos meses aparecieron *Las palabras y las cosas* de Michel Foucault, que se vendió como una novela; los *Escritos* de Jacques Lacan, que reunían veinte años de seminarios; *Crítica y verdad* de Roland Barthes, su respuesta a un crítico académico que lo había atacado; la *Semántica estructural* de Algirdas Julien Greimas; los *Problemas de lingüística general* de Émile Benveniste. La revista *Communications* dedicaba un número entero al análisis estructural del relato. En los cafés de París se hablaba de "la muerte del hombre" y del "sujeto descentrado".

En Estados Unidos, el estructuralismo apenas se conocía. Dos profesores de la Universidad Johns Hopkins, Richard Macksey y Eugenio Donato, organizaron un coloquio para presentarlo: "Los lenguajes de la crítica y las ciencias del hombre", del 18 al 21 de octubre de 1966. Invitaron a Barthes, a Lacan, a Tzvetan Todorov, a Lucien Goldmann, a Jean-Pierre Vernant, a Jean Hyppolite y a otros. Y a un joven profesor de la Escuela Normal Superior que había publicado poco: Jacques Derrida.

Derrida habló el último día. Su conferencia no presentaba el estructuralismo: lo criticaba desde dentro. Las actas se publicaron en inglés en 1970, con el título *The Structuralist Controversy*, y el coloquio que debía presentar el estructuralismo en Estados Unidos terminó presentando su crisis.

## 3. Lectura guiada 1: la estructura y su centro

**El argumento.** Derrida empieza con una afirmación histórica: el concepto de estructura es tan viejo como la filosofía occidental. Pero siempre, dice, ha estado gobernado por la idea de un **centro**, un punto de presencia o de origen fijo. El centro tiene una función doble. Organiza la estructura, da coherencia a sus elementos, pero también **limita el juego** de la estructura: impide que los elementos se sustituyan unos por otros sin fin. Una estructura sin centro sería, para el pensamiento clásico, impensable.

Ahora bien, el centro tiene una propiedad extraña. Es el punto donde la sustitución de los elementos ya no es posible: el centro no puede ser reemplazado por otro elemento de la estructura, porque es lo que la ordena. Pero entonces el centro escapa a la estructuralidad, a la ley que vale para todos los demás elementos. Derrida resume esta paradoja con una fórmula breve: el centro está en el centro de la totalidad y, sin embargo, como no pertenece a la totalidad, la totalidad tiene su centro en otra parte. Por eso, dice, "el centro no es el centro".

La historia de la metafísica occidental, sostiene, puede leerse como la historia de una serie de sustituciones de centro por centro, de nombres para el fundamento: la idea, el origen, el fin, la esencia, la sustancia, la verdad, la conciencia, Dios, el hombre. Todos estos nombres designan, según Derrida, una **presencia**: algo que está ahí, pleno, idéntico a sí mismo, que no remite a otra cosa.

Luego viene lo que Derrida llama el **acontecimiento**, una ruptura. En algún momento se empezó a pensar la estructuralidad misma de la estructura, y con eso se pensó que el centro no era un lugar fijo, sino una **función**, una especie de no lugar en el que se suceden sustituciones de signos. En ese momento, dice, el lenguaje invade el campo de la pregunta, y todo se vuelve discurso, es decir, un sistema en el que el significado central, originario o **trascendental** nunca está absolutamente presente fuera de un sistema de diferencias. La ausencia de un significado trascendental, concluye, extiende hasta el infinito el campo y el juego de la significación.

**Preguntas guía.**

1. Da un ejemplo de una estructura con un centro: una institución, un relato, una teoría. ¿Qué elemento no puede sustituirse por los demás?
2. ¿Por qué el centro "limita el juego"? ¿Qué sería el juego de una estructura?
3. Explica con tus palabras la paradoja de que el centro esté a la vez dentro y fuera de la estructura.
4. ¿Qué tienen en común los nombres de la lista: idea, origen, fin, esencia, Dios, conciencia, hombre?
5. ¿Qué es un "significado trascendental"? ¿Qué relación tiene con el diccionario de la sección 1?

**Comentario.** El argumento combina la tesis de Saussure con una lectura de la historia de la filosofía que Derrida toma, sobre todo, de Heidegger. De Saussure toma la idea de que en un sistema de signos todo es diferencial. De Heidegger, la idea de que la metafísica occidental ha pensado siempre el ser como **presencia**, como lo que está ahí, disponible, idéntico a sí. Derrida junta las dos: si todo en un sistema de signos es diferencial, entonces nada en él está plenamente presente, ni siquiera el significado que parecía darle sentido.

La palabra "juego" (*jeu*) es importante y fácil de malentender. No quiere decir frivolidad. En francés, como en español, *jeu* es también el juego de una pieza mecánica, la holgura que le permite moverse: una puerta tiene juego si no está completamente ajustada a su marco. El juego de una estructura es la posibilidad de que sus elementos se sustituyan unos por otros, de que el sentido se desplace. El centro, en el pensamiento clásico, ajusta la puerta al marco. Su ausencia le devuelve el juego.

El **significado trascendental** es un significado que no sería a su vez un significante: el punto final de la cadena del diccionario, la cosa misma, el sentido puro. Derrida sostiene que ese punto final es una ilusión necesaria del pensamiento, pero una ilusión. Cada vez que creemos haber llegado a él, descubrimos que es otro signo, que remite a otros. Es la semiosis ilimitada de Peirce, que vimos en la clase anterior, convertida en tesis general sobre el sentido.

## 4. Lectura guiada 2: tres nombres para el descentramiento

**El argumento.** ¿Cuándo ocurrió esa ruptura? Derrida dice que no se puede fechar con precisión, porque es un movimiento de toda una época, pero propone tres nombres que la representan. El primero es **Nietzsche**, por su crítica de la metafísica, de los conceptos de ser y de verdad, sustituidos por los de juego, interpretación y signo sin verdad presente. El segundo es **Freud**, por su crítica de la presencia a sí, de la conciencia, del sujeto, de la identidad consigo mismo. El tercero es **Heidegger**, por su destrucción de la metafísica y de la determinación del ser como presencia.

Pero Derrida añade enseguida una advertencia que es el corazón de su método. Todos estos discursos destructores, dice, están atrapados en una especie de círculo. No hay ningún sentido en prescindir de los conceptos de la metafísica para atacarla. No disponemos de ningún lenguaje, de ninguna sintaxis ni de ningún léxico, que sea ajeno a esa historia. No podemos enunciar ninguna proposición destructiva que no haya tenido que deslizarse ya en la forma, la lógica y los postulados implícitos de lo que querría impugnar.

Da un ejemplo. El concepto de **signo** es metafísico, porque supone la distinción entre un significante sensible y un significado inteligible, que es una herencia platónica. Para criticar la metafísica de la presencia, uno podría querer eliminar la distinción y decir que no hay significados, solo significantes. Pero entonces la palabra "significante" pierde su sentido, que dependía de su oposición al significado. No se puede salir de la oposición borrando uno de sus términos. Lo que se puede hacer es usar los viejos conceptos sabiendo que son viejos, señalando sus límites mientras se los usa.

**Preguntas guía.**

1. Relaciona cada uno de los tres nombres con lo que vimos en el módulo 01: ¿qué crítica de Nietzsche y de Freud encaja con la descripción de Derrida?
2. ¿Por qué no se puede criticar la metafísica con un lenguaje "ajeno" a ella?
3. Explica el ejemplo del signo. ¿Por qué decir "solo hay significantes" no resuelve el problema?
4. ¿Esta advertencia es una debilidad del argumento de Derrida o una parte de él?

**Comentario.** La lista de los tres nombres conecta la conferencia con todo el módulo 01. Nietzsche había sustituido la verdad por un ejército de metáforas, y el ser por el hacer, como en el ejemplo del rayo. Freud había mostrado que el yo no es dueño en su propia casa. Derrida lee a los dos como pioneros de un descentramiento que el estructuralismo prolonga sin saberlo del todo.

La advertencia sobre el círculo es lo que distingue a Derrida de un simple escéptico. No dice "la metafísica está equivocada y yo tengo la verdad". Dice que no hay un afuera desde el cual juzgar la metafísica, y que la única manera de trabajar es desde dentro, con sus propios conceptos, mostrando dónde fallan. Este será su método, la **deconstrucción**, que estudiaremos en el módulo 03: no destruir los conceptos, sino mostrar las tensiones internas que los sostienen. Es, además, una respuesta anticipada a la objeción de autorrefutación que vimos con Nietzsche: Derrida acepta que su propio discurso está atrapado en lo que critica, y hace de esa aceptación un principio.

## 5. Lectura guiada 3: Lévi-Strauss, el incesto y el *bricolage*

**El escándalo del incesto.** El resto de la conferencia es una lectura de Lévi-Strauss, elegido porque es el autor que más lejos llevó el método estructural. Derrida parte de la oposición entre **naturaleza** y **cultura**, que organiza *Las estructuras elementales del parentesco*. Lo natural es universal y espontáneo; lo cultural, variable y sometido a normas. Pero Lévi-Strauss mismo reconoce que hay un hecho que no encaja: la prohibición del incesto es universal, como lo natural, y es una norma, como lo cultural. Lévi-Strauss la llama un **escándalo**.

Derrida observa que el escándalo no es un dato empírico que la teoría deba explicar, sino un efecto de la teoría misma. La prohibición del incesto escapa a la oposición entre naturaleza y cultura porque es la condición de esa oposición: es lo que, según Lévi-Strauss, hace pasar de la naturaleza a la cultura. Está en el origen del sistema, y por eso no se puede situar dentro de él. Es como el centro de la sección 3: lo que funda la estructura escapa a ella.

Lévi-Strauss, dice Derrida, es consciente de este problema y lo resuelve de una manera característica: conserva la oposición entre naturaleza y cultura como un **instrumento**, sabiendo que no es verdadera en un sentido absoluto. La usa porque sirve, no porque corresponda a la realidad.

**El *bricolage*.** Esta actitud tiene un nombre en la obra de Lévi-Strauss. En *El pensamiento salvaje* (1962), distingue al **ingeniero** del ***bricoleur***. El *bricoleur*, el que hace arreglos con lo que tiene a mano, usa instrumentos y materiales heredados, que no fueron hechos para la tarea que emprende, y los adapta. El ingeniero, en cambio, concibe sus herramientas a partir de un plan, desde cero. Lévi-Strauss compara el pensamiento mítico con el *bricolage* y la ciencia con la ingeniería.

Derrida da un paso más. Si el *bricolage* consiste en usar conceptos heredados que no fueron hechos para la tarea, entonces **todo discurso es bricolage**, porque nadie inventa su lengua desde cero. El ingeniero que construiría su lenguaje y sus conceptos sin herencia es un mito, producido por el *bricoleur*. La diferencia entre el pensamiento mítico y el científico, que Lévi-Strauss mantenía, se vuelve inestable.

**El mito de la mitología.** En la "Obertura" de *Lo crudo y lo cocido* (1964), el primer volumen de las *Mitológicas*, Lévi-Strauss admite que el estudio de los mitos no tiene una unidad ni un origen fijo. No hay un mito de referencia del que los demás deriven: cada mito es una transformación de otros, y el que elige como punto de partida es arbitrario. Y concluye que su propio libro es también un mito, el mito de la mitología. Derrida lee este gesto como la confirmación de su tesis: el discurso sobre los mitos no tiene centro, igual que los mitos.

**La totalización imposible y el suplemento.** Lévi-Strauss reconoce que su análisis no puede abarcar todos los mitos. Derrida distingue dos maneras de entender esa imposibilidad. La clásica dice que no se puede totalizar porque el campo es demasiado grande, porque hay infinitos mitos y un analista finito. La otra, que es la suya, dice que no se puede totalizar porque al campo **le falta un centro** que detenga el juego de las sustituciones. No es que haya demasiado: es que hay algo de menos.

Ese "algo de menos" se cubre, dice Derrida, con un signo que viene a ocupar el lugar vacío del centro. Lo llama **suplemento**: algo que se agrega para completar una falta, y que al mismo tiempo revela que había una falta. Encuentra un ejemplo en la introducción que Lévi-Strauss escribió en 1950 a la obra de Marcel Mauss: Lévi-Strauss había descrito ciertas palabras, como el *mana* de los pueblos melanesios, como **significantes flotantes**, signos sin un significado fijo que sirven para llenar el desajuste entre los significantes y los significados de una lengua. El suplemento, el significante flotante y el centro vacío son tres nombres para la misma estructura.

**Preguntas guía.**

1. ¿Por qué la prohibición del incesto es un "escándalo" para la oposición entre naturaleza y cultura?
2. ¿Qué diferencia hay entre usar un concepto porque es verdadero y usarlo porque sirve? ¿Hay algo de Nietzsche en esto?
3. ¿Estás de acuerdo con que todo discurso es *bricolage*? ¿Qué pasa con las matemáticas o con un lenguaje de programación?
4. Explica la diferencia entre no poder totalizar por exceso y no poder totalizar por falta.
5. Da un ejemplo de un suplemento en la vida cotidiana: algo que se agrega para completar algo que, en principio, debía estar completo.

**Comentario.** La lectura de Lévi-Strauss es un modelo del método que Derrida aplicará después a Platón, a Rousseau, a Husserl o a Saussure. No acusa a Lévi-Strauss de equivocarse; muestra que su texto dice más de lo que su autor quería decir. Lévi-Strauss mantiene la oposición entre naturaleza y cultura, entre *bricolage* e ingeniería, entre mito y ciencia; Derrida muestra que esas oposiciones se deshacen en el propio texto de Lévi-Strauss, en sus notas, en sus confesiones metodológicas, en sus ejemplos.

El suplemento es una de las nociones más fértiles de Derrida, y volveremos a ella en el módulo 03, cuando la veamos aplicada a la escritura en Rousseau. Su lógica es esta: si algo necesita un suplemento, no estaba completo; pero si no estaba completo, el suplemento no es un agregado exterior, sino una parte esencial. La escritura, que Saussure trataba como un suplemento de la voz, resultará ser, para Derrida, lo que revela la estructura de toda lengua.

## 6. Lectura guiada 4: las dos interpretaciones de la interpretación

**El argumento.** La conferencia termina con una distinción. Hay, dice Derrida, dos interpretaciones de la interpretación, de la estructura, del signo y del juego.

- La primera **sueña con descifrar** una verdad o un origen que escape al juego y al orden del signo, y vive la necesidad de la interpretación como un exilio. Es la actitud que Derrida encuentra en Lévi-Strauss, en su nostalgia por las sociedades arcaicas, por una inocencia anterior a la escritura, una actitud que asocia con Rousseau.
- La segunda **ya no se vuelve hacia el origen**: afirma el juego e intenta ir más allá del hombre y del humanismo. Es una afirmación de tipo nietzscheano, alegre, que acepta un mundo de signos sin verdad, sin origen, sin falta.

Lo sorprendente es que Derrida no elige. Dice que no se trata de escoger entre las dos, porque ambas están presentes en las ciencias humanas y conviven en un mismo texto, y porque todavía no podemos pensar lo que vendría después de ellas. Termina con una imagen inquietante: lo que se anuncia es una especie de nacimiento, algo que todavía no tiene nombre y que solo puede anunciarse bajo la especie de la no especie, la forma informe, muda, aterradora, de la monstruosidad.

**Preguntas guía.**

1. ¿Qué tiene de "exilio" la primera interpretación? ¿De qué origen se siente alejada?
2. ¿Por qué la segunda interpretación tendría que ir "más allá del hombre y del humanismo"? ¿Qué tiene que ver el hombre con el centro?
3. ¿Por qué Derrida no elige? ¿Es una evasión o una tesis?
4. ¿Qué podría ser el "nacimiento" monstruoso que anuncia el final?

**Comentario.** Las dos interpretaciones corresponden a dos maneras de vivir la pérdida del centro. La primera es nostálgica: lamenta la pérdida y busca, aunque sea en el horizonte, el origen perdido. La segunda es afirmativa: celebra la pérdida y juega. Muchos lectores de Derrida lo han leído como un defensor de la segunda, y muchos críticos lo han acusado de frivolidad por eso. Pero el final de la conferencia es más ambiguo. Derrida dice que las dos interpretaciones son irreconciliables y que no se puede elegir entre ellas, y su propia obra posterior oscilará entre ambas: la afirmación del juego y una atención casi melancólica a lo que se pierde.

El "hombre" aparece en la lista de los centros de la sección 3, y aquí reaparece. El humanismo, la idea de que el ser humano es el centro y la medida de todas las cosas, el sujeto que da sentido al mundo, es para Derrida el último de los nombres del centro. Ir más allá del humanismo no quiere decir despreciar a los seres humanos, sino dejar de pensar que el sentido viene de un sujeto que lo controla. En el mismo año, 1966, Foucault había terminado *Las palabras y las cosas* con una imagen famosa: el hombre es una invención reciente, y quizá esté a punto de borrarse, como en el límite del mar un rostro de arena. Los dos textos, escritos sin conocerse, anuncian lo mismo.

## 7. Qué es, entonces, el postestructuralismo

La conferencia de Baltimore permite dar una caracterización del postestructuralismo, con la advertencia de que la palabra es una etiqueta posterior, inventada sobre todo en las universidades de habla inglesa, y que casi ninguno de los autores a los que se aplica la aceptó. Podemos describirlo con cinco rasgos, que reaparecerán en todo el curso.

1. **Sin centro ni cierre.** Los sistemas de signos no tienen un centro que los organice desde fuera ni un límite que los cierre. El sentido se desplaza sin detenerse.
2. **La diferencia antes que la identidad.** Las identidades, del sentido, del sujeto, de un concepto, son efectos de diferencias, y no al revés. Es la radicalización de Saussure.
3. **El sujeto descentrado.** El sujeto que habla, piensa o desea no es el origen del sentido, sino un efecto del lenguaje, del inconsciente o de las relaciones de poder. Es la herencia de Marx, Nietzsche y Freud.
4. **La textualidad.** Todo, incluido lo que parecía estar fuera del lenguaje, se lee como un texto, como un tejido de signos que remiten a otros signos.
5. **La historia de los sistemas.** Contra la sincronía estructuralista, los sistemas tienen una historia, y esa historia es de rupturas, luchas y azares. Es la genealogía de Nietzsche, que Foucault convertirá en método.

El postestructuralismo, entonces, no es un antiestructuralismo. Es el estructuralismo llevado hasta sus últimas consecuencias, hasta el punto en que el propio concepto de estructura se deshace.

## 8. El argumento, paso a paso

- P1. En un sistema de signos, cada elemento vale por sus diferencias con los demás (Saussure).
- P2. Si cada elemento vale por sus diferencias, ningún elemento está plenamente presente en sí mismo, sin remitir a otros.
- P3. Un centro sería un elemento plenamente presente, que organiza el sistema sin remitir a otros.
- C1. Por lo tanto, ningún elemento del sistema puede ser un centro en ese sentido.
- P4. Todo lo que pensamos, incluidos los conceptos con los que pensamos los sistemas, está hecho de signos.
- C2. Por lo tanto, no hay un significado trascendental, fuera del sistema de signos, que pueda servir de centro.

El argumento es válido. Las premisas discutibles son P2 y P4. Contra P2, se puede responder que un elemento puede valer por sus diferencias y, sin embargo, estar perfectamente determinado, como una posición en un tablero de ajedrez o un número en el sistema decimal. Contra P4, se puede responder que no todo lo que pensamos está hecho de signos: percibimos, actuamos, tocamos el mundo. Estas dos objeciones aparecen en las críticas de la sección 10.

## 9. Ejemplo en Python sin dependencias

El programa tiene tres partes. La primera construye una pequeña red de oposiciones al estilo de Lévi-Strauss, con lo crudo, lo cocido, lo podrido, la naturaleza y la cultura, y calcula qué tan bien serviría cada nodo como centro, midiendo las distancias a los demás. La segunda construye un diccionario mínimo en el que cada palabra se define con otras, sigue la cadena de definiciones y busca alguna palabra que esté definida por algo que no sea otra palabra. La tercera agrega una sola remisión nueva, un suplemento, y mide cómo cambia el sistema.

```python
"""Módulo 02, clase 03: el centro de una estructura y la cadena sin fin de los signos."""
from collections import deque

# 1. Una estructura como red de relaciones. ¿Cuál es su centro?
relaciones = [("crudo", "cocido"), ("cocido", "podrido"), ("crudo", "podrido"),
              ("cocido", "cultura"), ("crudo", "naturaleza"), ("naturaleza", "cultura"),
              ("podrido", "naturaleza")]
red = {}
for a, b in relaciones:
    red.setdefault(a, set()).add(b)
    red.setdefault(b, set()).add(a)

def distancias(desde):
    d, cola = {desde: 0}, deque([desde])
    while cola:
        x = cola.popleft()
        for y in red[x]:
            if y not in d:
                d[y] = d[x] + 1
                cola.append(y)
    return d

for nodo in sorted(red):
    d = distancias(nodo)
    print(f"centro en {nodo:10s} -> distancia máxima {max(d.values())}, total {sum(d.values())}")
# Varios nodos pueden servir de centro: elegirlo es una decisión, no un dato de la estructura.

# 2. Un diccionario: cada palabra se define con otras palabras.
diccionario = {
    "signo": ["significado", "marca"],
    "significado": ["sentido"],
    "sentido": ["signo"],
    "marca": ["huella"],
    "huella": ["rastro"],
    "rastro": ["marca"],
}

def seguir(palabra, pasos):
    """Busca el sentido siguiendo siempre la primera palabra de la definición."""
    camino = [palabra]
    for _ in range(pasos):
        palabra = diccionario[palabra][0]
        camino.append(palabra)
    return camino

def alcanzables(palabra):
    """Todas las palabras a las que remite una palabra, directa o indirectamente."""
    vistos, pila = set(), [palabra]
    while pila:
        p = pila.pop()
        for q in diccionario[p]:
            if q not in vistos:
                vistos.add(q)
                pila.append(q)
    return vistos

print("\nbuscar el sentido de 'sentido':", " -> ".join(seguir("sentido", 9)))
fuera = [p for p, defs in diccionario.items() if not set(defs) <= set(diccionario)]
print("palabras definidas por algo que no es otra palabra:", fuera or "ninguna")
print("'marca' remite a:", sorted(alcanzables("marca")))
print("'sentido' remite a:", sorted(alcanzables("sentido")))

# 3. Un suplemento: agregar una sola remisión cambia el sistema entero.
diccionario["huella"].append("signo")
print("tras definir 'huella' también por 'signo':")
print("'marca' remite a:", sorted(alcanzables("marca")))
print("palabras que ahora remiten a todas las demás:",
      sorted(p for p in diccionario if alcanzables(p) >= set(diccionario) - {p}))

# Salida:
# centro en cocido     -> distancia máxima 2, total 5
# centro en crudo      -> distancia máxima 2, total 5
# centro en cultura    -> distancia máxima 2, total 6
# centro en naturaleza -> distancia máxima 2, total 5
# centro en podrido    -> distancia máxima 2, total 5
#
# buscar el sentido de 'sentido': sentido -> signo -> significado -> sentido -> signo -> significado -> sentido -> signo -> significado -> sentido
# palabras definidas por algo que no es otra palabra: ninguna
# 'marca' remite a: ['huella', 'marca', 'rastro']
# 'sentido' remite a: ['huella', 'marca', 'rastro', 'sentido', 'significado', 'signo']
# tras definir 'huella' también por 'signo':
# 'marca' remite a: ['huella', 'marca', 'rastro', 'sentido', 'significado', 'signo']
# palabras que ahora remiten a todas las demás: ['huella', 'marca', 'rastro', 'sentido', 'significado', 'signo']
```

**Cómo leer la salida.** En la red de oposiciones, cuatro de los cinco nodos son igualmente buenos como centro: todos están a una distancia máxima de dos pasos de los demás, con la misma suma total. Elegir uno como centro no es leer un dato de la estructura, sino tomar una decisión. Si el análisis estructural pone "cultura" o "crudo" en el centro, es porque el analista lo elige, no porque la estructura lo imponga. Es la tesis de Derrida de que el centro no pertenece a la estructura.

En el diccionario, buscar el sentido de "sentido" lleva a "signo", que lleva a "significado", que lleva de nuevo a "sentido": el círculo no termina. Y ninguna palabra está definida por algo que no sea otra palabra: no hay significado trascendental en este diccionario. Al principio, el sistema tiene dos partes separadas: "marca", "huella" y "rastro" remiten solo entre sí. Una sola remisión nueva, definir "huella" también por "signo", conecta todo: ahora cada palabra remite a todas las demás. Un suplemento pequeño no se agrega a un sistema completo; lo reorganiza entero. Es la lógica del suplemento de la sección 5.

**Lo que el ejemplo no muestra.** Un diccionario real no es un sistema cerrado: los hablantes que lo usan aprendieron muchas palabras no por definiciones, sino viendo, tocando, actuando. Un niño aprende "perro" señalando un perro. El programa muestra que, dentro del diccionario, no hay salida; no muestra que no haya salida en absoluto. Esa diferencia es la objeción más importante a Derrida, y tiene una versión técnica en la inteligencia artificial, como veremos ahora.

## 10. Objeciones y límites

**El problema del anclaje de los símbolos.** En 1990, el científico cognitivo Stevan Harnad publicó un artículo titulado "El problema del anclaje de los símbolos". Imagina que intentas aprender chino solo con un diccionario de chino a chino: cada palabra te remite a otras palabras en chino, que no entiendes, y nunca llegas a ninguna que puedas entender. Harnad sostiene que un sistema que solo manipula símbolos, como un programa clásico de inteligencia artificial, está en esa situación, y que para que los símbolos signifiquen algo tienen que estar **anclados** en algo que no sea un símbolo: en la percepción, en la acción, en el contacto con el mundo. Es casi la misma observación de Derrida, pero con la conclusión opuesta: Derrida dice que no hay salida de la cadena de signos; Harnad dice que, si no la hubiera, nada significaría nada, y que por eso tiene que haberla. La discusión sobre si los modelos de lenguaje actuales, entrenados solo con texto, "entienden" lo que dicen, es la continuación de este debate. Volveremos a ella en el módulo 10.

**Diferencial no es indeterminado.** Que un elemento valga por sus diferencias no implica que su valor sea indeterminado. En el ajedrez, el valor de cada pieza depende de las demás, y sin embargo está perfectamente fijado por las reglas. En el sistema decimal, cada número vale por su posición, y no hay ninguna indeterminación. Los críticos de Derrida, como el filósofo John Searle, sostuvieron que de la tesis de Saussure no se sigue la inestabilidad del sentido que Derrida le atribuye. La respuesta de Derrida, que veremos en el módulo 03, es que las lenguas naturales no tienen reglas cerradas como el ajedrez, y que su apertura es justamente lo que les permite usarse en contextos nuevos.

**La contradicción performativa.** El filósofo alemán Jürgen Habermas, en *El discurso filosófico de la modernidad* (1985), acusó a Derrida y a Foucault de una contradicción performativa: usan la razón y la argumentación para mostrar que la razón no tiene fundamento, y por eso socavan las condiciones de su propio discurso. Es la objeción de autorrefutación que vimos con Nietzsche, en una versión más elaborada. Derrida respondería, como vimos en la sección 4, que acepta estar dentro de lo que critica; Habermas replicaría que entonces no puede pretender que su crítica sea mejor que otra.

**¿Relativismo?** Si no hay centro ni significado trascendental, ¿todo vale? Derrida rechazó siempre esa conclusión. Dijo que la deconstrucción no es un relativismo, que exige una lectura muy rigurosa de los textos, y que no todas las interpretaciones son iguales. Pero sus críticos señalaron que no es fácil ver qué criterio permite distinguir una buena lectura de una mala si no hay un sentido que la lectura deba respetar.

**La oscuridad.** Una objeción menos filosófica pero muy frecuente es el estilo. Muchos lectores, incluidos simpatizantes, encuentran los textos de Derrida innecesariamente oscuros. La conferencia de Baltimore es de las más claras, y aun así exige mucho. Esta clase intentó mostrar que detrás de la dificultad hay argumentos reconstruibles; queda a juicio de cada lector si el estilo agrega algo que una exposición más llana no podría dar.

## 11. Ejercicios

1. Resume en cinco oraciones el argumento de la conferencia de Derrida, sin usar las palabras "deconstrucción" ni "metafísica".
2. Elige una institución, como una universidad o un club deportivo, y di cuál sería su "centro". ¿Ese centro pertenece a la institución o está fuera de ella?
3. Busca en un diccionario de papel o en línea la palabra "verdad" y sigue la cadena de definiciones hasta volver a una palabra que ya buscaste. ¿Cuántos pasos necesitaste?
4. Explica por qué la prohibición del incesto es, para Derrida, un ejemplo de lo que escapa a la oposición que funda.
5. Da un ejemplo de *bricolage* conceptual en la ciencia o en la programación: un concepto heredado que se usa para una tarea para la que no fue hecho.
6. Modifica el programa: agrega a la red de oposiciones un nodo "quemado" conectado solo con "cocido". ¿Cambia el mejor centro? ¿Sigue habiendo empate?
7. Modifica el programa: agrega al diccionario una palabra "perro" con la definición `["animal"]`, sin que "animal" esté en el diccionario. ¿Qué devuelve ahora la búsqueda de palabras definidas por algo que no es otra palabra? ¿Qué representaría eso en un diccionario real?
8. **Sobre la lectura guiada 4.** ¿Con cuál de las dos interpretaciones de la interpretación te identificas más? Justifica tu respuesta con un ejemplo de tu propia experiencia de lectura.
9. **Sobre las objeciones.** Reconstruye la objeción de Harnad como un argumento con premisas, y di qué premisa del argumento de la sección 8 ataca.
10. **Para pensar con la computación.** Un modelo de lenguaje aprende cada palabra solo por su relación con otras palabras en textos. ¿Es un caso del diccionario sin salida de Derrida, o del problema de anclaje de Harnad? ¿Cambia algo si el modelo también se entrena con imágenes?

## 12. Respuestas razonadas

1. Durante mucho tiempo se pensó que toda estructura necesita un punto fijo que la organice. Pero ese punto, al organizar el resto, no se rige por las mismas reglas, y por eso no pertenece del todo a la estructura. Cuando se empezó a pensar que los sistemas de signos solo tienen diferencias, se vio que ningún elemento puede ser ese punto fijo. Sin punto fijo, el sentido queda abierto, sin límite definido. Esto se puede vivir como una pérdida o como una liberación, y no es fácil elegir entre las dos.
2. En una universidad, el centro podría ser su misión, el "saber" o la "verdad" que dice perseguir. Esa misión ordena todo lo demás, las carreras, los exámenes, los títulos, pero no es en sí misma una carrera ni un examen. Está fuera de la estructura, como su razón de ser, y a la vez dentro, como el valor que se invoca en cada decisión. Si alguien pregunta "¿qué es el saber?", la universidad no tiene una respuesta que no use sus propios términos.
3. Respuesta abierta. En la mayoría de los diccionarios se vuelve a una palabra ya buscada en tres a seis pasos. Lo importante es notar que nunca se sale de las palabras.
4. Lévi-Strauss distingue lo natural, universal, de lo cultural, normativo. La prohibición del incesto es universal y normativa a la vez, así que no cabe en ninguno de los dos lados. Y es, según el propio Lévi-Strauss, lo que funda el paso de la naturaleza a la cultura. Por eso es como el centro: funda la oposición y escapa a ella.
5. El concepto de "árbol" en informática se tomó de la botánica para una estructura de datos que no tiene nada de vegetal. El de "memoria" se tomó de la psicología para un dispositivo de almacenamiento. El de "virus", de la biología. En los tres casos, el concepto heredado arrastra connotaciones que no fueron diseñadas para la tarea y que a veces orientan, o desorientan, el pensamiento.
6. Con "quemado" conectado solo con "cocido", "cocido" pasa a tener la menor suma de distancias, 6, contra 7 de "crudo" y "podrido" y 8 de "cultura" y "naturaleza". Pero en distancia máxima sigue empatado con "crudo", "cultura" y "podrido", todos a dos pasos de cualquier nodo, mientras que "naturaleza" queda a tres. El empate se rompe o no según qué medida de centralidad elijas. La lección es doble: agregar un elemento cambia el centro, y además la medida que define qué es "central" también es una elección.
7. Ahora la búsqueda devuelve `['perro']`, porque su definición usa una palabra que no está en el diccionario. En un diccionario real, eso representaría una palabra cuyo sentido se apoya en algo exterior al sistema, como un objeto que se señala. Es exactamente lo que Harnad llama anclaje, y lo que Derrida diría que, al examinarlo, resulta ser otro signo: "animal" también tendría que estar definido en alguna parte. De hecho, el programa falla en la tercera parte, al intentar seguir las remisiones de "perro" y no encontrar la entrada "animal": el sistema no sabe qué hacer con un término que no remite a ningún otro término.
8. Respuesta abierta. Un buen ejemplo puede ser la diferencia entre leer un libro buscando "lo que el autor quiso decir", que es la primera, y leerlo dejando que el texto abra asociaciones que el autor no previó, que es la segunda.
9. P1: los símbolos solo significan si están anclados en algo que no sea un símbolo. P2: un sistema en el que cada símbolo se define solo por otros no tiene anclaje. C: en ese sistema, los símbolos no significan nada. Ataca P4 del argumento de la sección 8: sostiene que no todo lo que pensamos está hecho de signos, porque la percepción y la acción proporcionan el anclaje.
10. Un modelo entrenado solo con texto se parece al diccionario sin salida: cada palabra está definida por sus relaciones con otras palabras. Para Harnad, eso implica que no entiende; para un derridiano, que su situación no es tan distinta de la nuestra. Si el modelo se entrena también con imágenes, tiene una forma de anclaje, porque relaciona palabras con algo que no son palabras. Pero la imagen digital es a su vez una codificación, una matriz de números, y se puede discutir si es un anclaje en el mundo o solo otro sistema de signos.

## 13. Conexión con el resto del curso

Con esta clase termina la parte del curso dedicada a los antecedentes y al estructuralismo. Tenemos ya todas las piezas: el signo diferencial de Saussure, la genealogía de Nietzsche, la sospecha de Marx y Freud, el método estructural de Jakobson, Lévi-Strauss y Barthes, y su crisis en 1966. El módulo 03 estudia en detalle el pensamiento de Derrida: la *différance*, la crítica de la primacía de la voz sobre la escritura, la lógica del suplemento en Rousseau y del *fármaco* en Platón, y lo que significa, en la práctica, deconstruir una oposición.

## Recursos para profundizar

**Panoramas (gratuitos)**

- [Stanford Encyclopedia of Philosophy, "Jacques Derrida"](https://plato.stanford.edu/archives/sum2026/entries/derrida/) — panorama de su obra, con una sección sobre la conferencia de 1966 y la noción de presencia (inglés).
- [Stanford Encyclopedia of Philosophy, "Peirce's Theory of Signs"](https://plato.stanford.edu/entries/peirce-semiotics/) — útil para comparar la semiosis ilimitada de Peirce con el juego de Derrida (inglés).

**Para leer después**

- Jacques Derrida, "La estructura, el signo y el juego en el discurso de las ciencias humanas", en *La escritura y la diferencia* (Anthropos) — la conferencia completa, unas veinte páginas.
- Richard Macksey y Eugenio Donato (eds.), *The Structuralist Controversy* (Johns Hopkins University Press) — las actas del coloquio de 1966, con las discusiones posteriores a cada conferencia (inglés).
- Stevan Harnad, "The Symbol Grounding Problem", *Physica D* 42 (1990) — el artículo de la objeción de la sección 10 (inglés).
