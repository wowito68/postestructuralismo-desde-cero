---
title: "01 · Jakobson y Lévi-Strauss: oposiciones, parentesco y mitos"
layout: default
nav_order: 1
permalink: /estructuralismo/jakobson-y-levi-strauss/
parent: "02 · El estructuralismo y su crisis"
---
# 01 · Jakobson y Lévi-Strauss: oposiciones, parentesco y mitos

**Duración sugerida:** 3 horas, repartidas en dos sesiones.

**Requisitos previos:** la clase 01 del módulo 01, sobre Saussure. Para el código basta saber leer diccionarios y bucles de Python.

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

Esta clase cuenta cómo una idea de lingüística, que los sonidos de una lengua valen por sus oposiciones, se convirtió en un método para estudiar el parentesco y los mitos. Sus protagonistas son el lingüista ruso Roman Jakobson (1896 a 1982) y el antropólogo francés Claude Lévi-Strauss (1908 a 2009). Sus obras tienen derechos de autor vigentes, así que las **lecturas guiadas** explican sus argumentos con mis palabras y citan solo frases breves. El mito de Edipo, que Lévi-Strauss analiza, es de dominio público, y lo cuento a partir de las fuentes griegas.

## Qué aprenderás

- Explicar qué es un **fonema** y un **rasgo distintivo**, y por qué la fonología fue el modelo del estructuralismo.
- Describir los dos ejes del lenguaje según Jakobson, la **selección** y la **combinación**, y su relación con la metáfora y la metonimia.
- Enumerar las seis funciones del lenguaje de Jakobson y explicar la **función poética**.
- Reconstruir la tesis de Lévi-Strauss sobre la **prohibición del incesto** como regla de intercambio.
- Aplicar el método del análisis estructural de los mitos al mito de Edipo, con sus columnas y su "fórmula".
- Comprobar con un programa que un sistema de vocales es un haz de oposiciones y que un mito puede leerse en columnas.
- Discutir las críticas al estructuralismo: el binarismo, la ausencia de historia y la pregunta por quién habla.

## 1. Intuición: por qué "pero" y "perro" son palabras distintas

Di en voz alta "pero" y "perro". La diferencia es una vibración más larga de la lengua. Para un hablante de español es enorme: son dos palabras que no tienen nada que ver. Para un hablante de inglés, en cambio, la diferencia es casi inaudible, porque su lengua no la usa para distinguir palabras.

Ahora piensa en el sonido de la *s* en "casa", como lo dicen un madrileño y un mexicano. Suena distinto, y sin embargo nadie cree que digan palabras diferentes. La diferencia existe, pero no cuenta.

Esta es la intuición que convirtió a la fonología en el modelo de las ciencias humanas a mediados del siglo XX. Lo que importa en un sonido no es cómo suena en sí, sino si se **opone** a otro dentro del sistema. Y si eso vale para los sonidos, que son lo más físico y medible de una lengua, quizá valga también para los términos de parentesco, para los platos de una cocina, para los personajes de un mito. Ese "quizá" es el programa estructuralista.

## 2. Jakobson y el círculo de Praga

Roman Jakobson nació en Moscú, participó en los años veinte en el formalismo ruso, un movimiento que estudiaba la literatura como un sistema de procedimientos, y se instaló luego en Checoslovaquia, donde fundó con Nikolái Trubetzkoy y otros el **Círculo Lingüístico de Praga**. Trubetzkoy escribió allí los *Principios de fonología*, publicados después de su muerte, en 1939, que sistematizaron la idea de Saussure para los sonidos. Jakobson huyó de la ocupación nazi a Escandinavia y luego a Nueva York, donde enseñó en la École Libre des Hautes Études, una universidad en el exilio fundada por intelectuales europeos refugiados. Allí, en 1942, conoció a Lévi-Strauss. Ese encuentro es el acta de nacimiento del estructuralismo.

## 3. Lectura guiada 1: fonemas y rasgos distintivos

**La idea.** Un **fonema** es la unidad mínima de sonido que distingue significados en una lengua. En español, /p/ y /b/ son fonemas distintos, porque "pala" y "bala" son palabras distintas. Las variantes de un fonema que no cambian el significado, como las dos *s* del ejemplo anterior, se llaman **alófonos**.

Trubetzkoy y Jakobson dieron un paso más. Un fonema no es una unidad indivisible, sino un **haz de rasgos distintivos**. /p/ y /b/ comparten casi todo: los dos se pronuncian cerrando los labios y soltando el aire. Solo difieren en un rasgo: en /b/ vibran las cuerdas vocales y en /p/ no. Ese rasgo, la **sonoridad**, es una oposición binaria: sonoro o sordo. Jakobson sostuvo que todos los fonemas de todas las lenguas del mundo se pueden describir con un número pequeño de oposiciones binarias de este tipo, unas doce, y que cada lengua elige cuáles usa.

En *Fundamentals of Language* (1956), escrito con Morris Halle, presentó esta teoría en su forma más acabada. Su atractivo era enorme: reducía la diversidad infinita de los sonidos humanos a un código pequeño, binario y universal. Es difícil no ver la semejanza con el código binario de las computadoras, que se estaba desarrollando en los mismos años, y el propio Jakobson se interesó por la teoría de la información de Claude Shannon.

**Preguntas guía.**

1. ¿Qué diferencia hay entre un sonido y un fonema?
2. ¿Por qué decir que un fonema es un "haz de rasgos" es más que decir que es un "sonido"?
3. ¿Qué relación tiene esta teoría con la tesis de Saussure de que en la lengua solo hay diferencias?
4. ¿Por qué el binarismo resultaba tan atractivo? ¿Qué riesgos tiene?

**Comentario.** La teoría de los rasgos distintivos es la versión más precisa de la tesis de Saussure. Un fonema no tiene contenido positivo: es solo el punto donde se cruzan ciertas oposiciones. /b/ es sonoro, bilabial, oclusivo, y cada una de esas palabras nombra una diferencia con otros fonemas. Lo que el oyente percibe como un sonido es, para el lingüista, una posición en una tabla.

El atractivo del binarismo tenía tres fuentes. Era **económico**: un pequeño número de oposiciones genera muchos fonemas. Era **universal**: las mismas oposiciones aparecen en lenguas sin contacto entre sí. Y parecía **natural**: la mente humana, se pensaba, organiza el mundo en pares de opuestos. El riesgo es el que veremos en las objeciones: que el analista encuentre oposiciones binarias en todas partes porque las busca, y que el método imponga su forma a fenómenos que no la tienen.

## 4. Lectura guiada 2: los dos ejes y las seis funciones

**Los dos ejes.** En un artículo de 1956 sobre las afasias, los trastornos del lenguaje causados por lesiones cerebrales, Jakobson retomó la distinción de Saussure entre relaciones sintagmáticas y asociativas y la reformuló como dos operaciones: la **selección**, que elige una palabra entre otras que podrían ocupar su lugar, y la **combinación**, que encadena las palabras elegidas. Observó que algunos pacientes conservaban una operación y perdían la otra. Los que tenían dañada la selección no encontraban la palabra exacta, pero seguían construyendo frases; los que tenían dañada la combinación encontraban palabras sueltas, pero no podían encadenarlas.

Jakobson asoció cada eje con una figura retórica. La **metáfora** pertenece al eje de la selección, porque sustituye una palabra por otra semejante: "la primavera de la vida" por "la juventud". La **metonimia** pertenece al eje de la combinación, porque toma una palabra por otra contigua: "beber una copa" por beber el vino que está en ella. Y propuso que estas dos figuras organizan no solo el lenguaje, sino estilos enteros: la poesía romántica sería metafórica, la novela realista, metonímica.

**Las seis funciones.** En "Lingüística y poética" (1960), Jakobson describió todo acto de comunicación con seis elementos: un emisor, un receptor, un mensaje, un contexto al que el mensaje se refiere, un código compartido y un contacto o canal. A cada elemento le corresponde una función del lenguaje, según en cuál se ponga el acento.

- La función **emotiva** se centra en el emisor: "¡Qué frío hace!".
- La función **conativa**, en el receptor: "Cierra la ventana".
- La función **referencial**, en el contexto: "La temperatura es de cinco grados".
- La función **fática**, en el contacto: "¿Me escuchas?", "Ajá".
- La función **metalingüística**, en el código: "¿Qué quiere decir 'fático'?".
- La función **poética**, en el mensaje mismo: el lenguaje que llama la atención sobre su propia forma.

Para la función poética dio una definición que se volvió famosa: la función poética proyecta el principio de equivalencia del eje de la selección sobre el eje de la combinación. Dicho de otro modo, en un poema las palabras no se encadenan solo por su sentido, sino también por semejanzas de sonido, de ritmo o de posición: la rima hace que dos palabras se parezcan porque ocupan lugares equivalentes en la cadena.

**Preguntas guía.**

1. Da un ejemplo de metáfora y otro de metonimia en el lenguaje cotidiano y explica a qué eje pertenecen.
2. ¿Qué función domina en un saludo como "¿Qué tal?" dicho al pasar? ¿Y en un instructivo de montaje?
3. Explica con un ejemplo de rima la definición de la función poética.
4. ¿Qué tiene que ver la distinción entre selección y combinación con los modelos de lenguaje que predicen la siguiente palabra?

**Comentario.** Los dos ejes son la contribución de Jakobson que más lejos viajó. Lacan los tomará para leer a Freud, identificando la condensación con la metáfora y el desplazamiento con la metonimia, como anticipamos en la clase 03 del módulo 01. Y en la computación actual reaparecen casi sin cambios: un modelo de lenguaje que predice la siguiente palabra hace una **selección** entre las palabras posibles, condicionada por la **combinación** de las anteriores. La distribución de probabilidades en cada posición es el eje paradigmático; la secuencia generada, el sintagmático.

La teoría de las seis funciones tiene un mérito y un límite. El mérito es recordar que el lenguaje no sirve solo para describir el mundo, la función referencial, sino también para expresar, mandar, mantener el contacto, hablar del propio código y jugar con la forma. El límite es que presenta la comunicación como la transmisión de un mensaje cifrado en un código compartido, de un emisor a un receptor. Los postestructuralistas pondrán en duda casi todos los términos de ese esquema: que el código esté fijado, que el emisor sepa lo que dice, que el mensaje tenga un sentido que llega intacto.

## 5. Lévi-Strauss y el parentesco

Claude Lévi-Strauss se formó en filosofía y derecho, enseñó sociología en la Universidad de São Paulo en los años treinta e hizo trabajo de campo con pueblos indígenas del Brasil, como los bororo y los nambikwara. Exiliado en Nueva York durante la guerra, escuchó los cursos de Jakobson sobre fonología y tuvo, según contó después, una revelación: los términos de parentesco funcionan como fonemas.

En *Las estructuras elementales del parentesco* (1949), su primera gran obra, partió de un hecho que la antropología conocía bien: todas las sociedades humanas prohíben el incesto, pero cada una lo define de manera distinta. En unas, un hombre no puede casarse con la hija de la hermana de su padre, pero sí con la hija del hermano de su madre; en otras, al revés. Si la prohibición fuera biológica, para evitar los efectos de la consanguinidad, debería ser igual en todas partes y debería prohibir por igual a los dos primos, que son igualmente cercanos. No lo es.

La tesis de Lévi-Strauss es que la **prohibición del incesto** no es primero una regla negativa, sino una regla positiva de **intercambio**. Prohibir que un hombre se case con las mujeres de su propio grupo obliga a los grupos a intercambiarlas entre sí, y ese intercambio crea alianzas entre familias que de otro modo serían extrañas o enemigas. La prohibición del incesto es, para Lévi-Strauss, el paso de la naturaleza a la cultura: es universal como lo natural, pero varía como lo cultural. Esta idea del intercambio como fundamento de la sociedad la tomó en parte del *Ensayo sobre el don* (1925) de Marcel Mauss, que había mostrado que en muchas sociedades el regalo crea la obligación de devolverlo y teje así los lazos sociales.

El punto metodológico es el que nos interesa. Lévi-Strauss no estudia cada término de parentesco por separado, sino el **sistema** de relaciones entre ellos: quién intercambia con quién, qué relaciones son de afecto y cuáles de distancia. En un artículo de 1945 sobre el análisis estructural en lingüística y antropología mostró que, en muchas sociedades, las actitudes entre parientes forman un sistema de oposiciones: si la relación entre padre e hijo es de familiaridad, la relación entre el hijo y el hermano de su madre suele ser de distancia y respeto, y al revés. Lo que importa no es cada actitud, sino su correlación.

Las mujeres, en este modelo, aparecen como objetos de intercambio entre hombres. Lévi-Strauss fue consciente de la objeción, y respondió que describía cómo funcionan ciertas sociedades, no cómo deberían funcionar, y que las mujeres también son signos y sujetos. La crítica feminista posterior, por ejemplo la de la antropóloga Gayle Rubin en "El tráfico de mujeres" (1975), tomó su análisis para mostrar que la opresión de las mujeres está inscrita en la estructura misma del parentesco.

## 6. Lectura guiada 3: la estructura de los mitos

**La idea.** En 1955, Lévi-Strauss publicó en una revista estadounidense de folclore un artículo titulado "La estructura de los mitos", que luego incluyó en *Antropología estructural* (1958). Allí planteó una pregunta: si los mitos son relatos arbitrarios, inventados libremente, ¿por qué se parecen tanto entre culturas muy distintas? Su respuesta fue tratar el mito como una lengua.

El método tiene tres pasos.

1. **Dividir el mito en mitemas.** Un mitema es la unidad mínima del mito, como un fonema lo es de la lengua: una frase breve que asigna una relación a un sujeto, como "Edipo mata a su padre".
2. **Ordenar los mitemas en columnas.** Se escriben como las notas de una partitura de orquesta: en el orden del relato, de izquierda a derecha y de arriba abajo, pero poniendo en la misma columna los mitemas que expresan la misma relación. Leer el relato es leer las filas; entender el mito es leer las columnas.
3. **Buscar las oposiciones entre las columnas.** Las columnas se agrupan en pares que se oponen, y la relación entre un par es la misma que la relación entre otro. Esa analogía es la estructura del mito.

Lévi-Strauss resumió la tesis con una frase que se cita mucho: el objeto del mito es proporcionar un modelo lógico capaz de superar una contradicción, una tarea irrealizable si la contradicción es real.

**El mito de Edipo.** Para ilustrar el método, Lévi-Strauss eligió un mito que sus lectores conocían bien. Lo cuento a partir de las fuentes antiguas, como las tragedias de Sófocles y la *Biblioteca* atribuida a Apolodoro, que son de dominio público.

Cadmo, príncipe fenicio, recorre el mundo buscando a su hermana Europa, raptada por Zeus. Llega a Grecia, mata a un dragón que custodiaba una fuente y, por consejo de la diosa Atenea, siembra sus dientes en la tierra. De los dientes nacen guerreros armados, los espartos, "los sembrados", que se matan entre sí hasta que solo quedan cinco. Con ellos, Cadmo funda la ciudad de Tebas. Generaciones después, el rey de Tebas es Lábdaco, cuyo nombre se interpretaba como "cojo". Su hijo Layo, "zurdo" o "torcido", recibe un oráculo: su hijo lo matará. Cuando nace el niño, Layo le perfora los tobillos y lo manda abandonar en el monte. El niño sobrevive, es criado en Corinto y se llama Edipo, "pie hinchado". Ya adulto, en un cruce de caminos, mata sin saberlo a Layo. Libera a Tebas de la Esfinge, un monstruo que devoraba a quienes no resolvían su enigma, y como premio se casa con la reina viuda, Yocasta, su madre. Cuando descubre la verdad, se arranca los ojos. Sus hijos Eteocles y Polinices se disputan el trono y se matan en combate. El nuevo rey, Creonte, prohíbe enterrar a Polinices, y su hermana Antígona lo entierra de todos modos, a costa de su vida.

**Las columnas.** Lévi-Strauss ordena los mitemas en cuatro columnas.

- **Primera columna: el parentesco sobrevalorado.** Cadmo busca a su hermana; Edipo se casa con su madre; Antígona entierra a su hermano contra la ley. Son relaciones de parentesco llevadas más allá de lo debido.
- **Segunda columna: el parentesco subvalorado.** Los espartos se exterminan entre sí; Edipo mata a su padre; Eteocles mata a su hermano. Son relaciones de parentesco negadas o destruidas.
- **Tercera columna: los monstruos vencidos.** Cadmo mata al dragón; Edipo vence a la Esfinge. Los dos monstruos están ligados a la tierra, son **ctónicos**, y deben ser vencidos para que los hombres vivan.
- **Cuarta columna: la dificultad para andar.** Lábdaco, "cojo"; Layo, "zurdo"; Edipo, "pie hinchado". En muchos mitos, dice Lévi-Strauss, los seres nacidos de la tierra no caminan bien al principio, como si todavía estuvieran pegados al suelo.

La tercera columna niega que los hombres nazcan de la tierra, porque vence a los monstruos que la representan; la cuarta lo afirma, porque marca a los héroes con el rasgo de los nacidos de la tierra. La **fórmula** es una analogía: la sobrevaloración del parentesco es a su subvaloración como la negación del origen en la tierra es a su afirmación. El mito no resuelve la contradicción entre dos creencias, que los hombres nacen de la tierra, como enseñaba la religión, y que nacen de un hombre y una mujer, como enseña la experiencia. Lo que hace es mostrar que esa contradicción tiene la misma forma que otra, entre sobrevalorar y subvalorar el parentesco, y así la vuelve pensable.

**Preguntas guía.**

1. ¿Qué diferencia hay entre leer el mito "por filas" y "por columnas"? ¿A qué distinción de Saussure se parece?
2. ¿Te convencen los criterios para poner cada mitema en su columna? ¿Podrías ordenarlos de otra manera?
3. La interpretación de los nombres como "cojo", "zurdo" y "pie hinchado" es discutida entre los filólogos. ¿Afecta eso al análisis?
4. Lévi-Strauss dice que todas las versiones de un mito, incluida la de Freud, forman parte del mito. ¿Qué consecuencias tiene esa idea?

**Comentario.** El análisis por columnas es la aplicación directa de los dos ejes. Leer por filas es leer la cadena sintagmática, la historia tal como se cuenta. Leer por columnas es leer el eje paradigmático, las relaciones de equivalencia entre elementos que ocupan posiciones análogas. Lévi-Strauss sostiene que el sentido del mito no está en la historia, sino en las columnas, de la misma manera que el sentido de un fonema no está en su sonido, sino en sus oposiciones.

Los criterios para formar las columnas son la parte más vulnerable del método, y Lévi-Strauss lo reconocía. No hay un procedimiento mecánico que diga que "Edipo se casa con su madre" y "Cadmo busca a su hermana" expresan la misma relación. El analista elige, y otro analista podría elegir de otra manera. Lo mismo pasa con la etimología de los nombres: si "Layo" no significara "zurdo", la cuarta columna perdería un elemento. Lévi-Strauss respondía que el análisis se confirma cuando las mismas columnas aparecen en muchas versiones y en mitos de otras culturas, y dedicó cuatro volúmenes, las *Mitológicas* (1964 a 1971), a mostrarlo con cientos de mitos americanos.

La tesis de que todas las versiones forman parte del mito es la más audaz y la más cercana al postestructuralismo. Lévi-Strauss incluye entre las versiones del mito de Edipo la interpretación de Freud: el complejo de Edipo sería una versión moderna del mito, que intenta resolver la misma pregunta sobre el origen, ¿cómo uno puede nacer de dos?, con otro vocabulario. Si eso es así, no hay una versión original y auténtica a la que las demás se acerquen; el mito es el conjunto de sus versiones. No hay un centro. Derrida, en la clase 03 de este módulo, tomará exactamente esta idea para mostrar que el estructuralismo, llevado hasta el final, se deshace del centro que necesitaba.

## 7. El argumento del estructuralismo

Podemos resumir el programa estructuralista en un argumento.

- P1. En la lengua, el valor de cada elemento está dado por sus oposiciones con los demás elementos del sistema (Saussure, Trubetzkoy, Jakobson).
- P2. El parentesco, los mitos, la cocina, la moda o la literatura son, como la lengua, sistemas de signos que se comunican.
- P3. Si un fenómeno es un sistema de signos, su sentido está en las oposiciones del sistema y no en cada elemento ni en la intención de quien lo usa.
- C. Por lo tanto, para entender el parentesco, los mitos o la literatura hay que reconstruir sus sistemas de oposiciones, no las intenciones de los individuos ni la historia de cada elemento.

El paso discutible es P2. Que algo **pueda describirse** como un sistema de signos no prueba que **sea** un sistema de signos en el mismo sentido que una lengua. El parentesco regula quién se casa con quién, y eso tiene consecuencias materiales que un sistema de fonemas no tiene. Lévi-Strauss reconocía la diferencia, pero sostenía que, en todos estos casos, la mente humana opera con las mismas reglas inconscientes, y que eso justificaba el método. Esta apelación a una mente universal es la que el postestructuralismo rechazará.

La conclusión tiene una consecuencia importante para el sujeto. Si el sentido está en el sistema, el individuo que habla, se casa o cuenta un mito no es el origen de ese sentido: lo usa sin conocerlo. Lévi-Strauss lo dijo con una frase que se volvió emblema: no pretendía mostrar cómo los hombres piensan en los mitos, sino cómo los mitos se piensan en los hombres, sin que ellos lo sepan. Es la culminación de la sospecha de Marx y Freud, ahora sin intereses de clase ni deseos ocultos: solo estructuras.

## 8. Ejemplo en Python sin dependencias

El programa tiene dos partes. La primera describe las cinco vocales del español con tres rasgos binarios, alta, baja y posterior, comprueba que esos rasgos bastan para distinguirlas, encuentra los pares que se oponen por un solo rasgo y muestra qué vocales se confundirían si la lengua perdiera uno de los rasgos. La segunda escribe los mitemas del mito de Edipo en el orden del relato y los ordena en las cuatro columnas de Lévi-Strauss.

```python
"""Módulo 02, clase 01: rasgos distintivos (Jakobson) y mitemas (Lévi-Strauss)."""
from itertools import combinations
import math

# 1. Las cinco vocales del español como haces de rasgos binarios.
vocales = {
    "i": {"alta": 1, "baja": 0, "posterior": 0},
    "e": {"alta": 0, "baja": 0, "posterior": 0},
    "a": {"alta": 0, "baja": 1, "posterior": 0},
    "o": {"alta": 0, "baja": 0, "posterior": 1},
    "u": {"alta": 1, "baja": 0, "posterior": 1},
}
rasgos = ["alta", "baja", "posterior"]
codigos = {v: tuple(r[x] for x in rasgos) for v, r in vocales.items()}
print("códigos:", codigos)
print("todas distintas:", len(set(codigos.values())) == len(codigos),
      f"- mínimo teórico: {math.log2(len(vocales)):.2f} rasgos, usamos {len(rasgos)}")

# Pares mínimos: vocales que se oponen por un solo rasgo.
for a, b in combinations(vocales, 2):
    dif = [x for x in rasgos if vocales[a][x] != vocales[b][x]]
    if len(dif) == 1:
        print(f"  /{a}/ y /{b}/ se oponen solo por '{dif[0]}'")

# ¿Qué pasa si una lengua pierde un rasgo? Las vocales que solo ese rasgo separaba se confunden.
for quitado in rasgos:
    resto = [x for x in rasgos if x != quitado]
    clases = {}
    for v, r in vocales.items():
        clases.setdefault(tuple(r[x] for x in resto), []).append(v)
    print(f"sin '{quitado}':", [c for c in clases.values() if len(c) > 1] or "ninguna confusión")

# 2. Lévi-Strauss: el mito de Edipo en columnas de relaciones.
mitemas = [
    ("Cadmo busca a su hermana Europa, raptada por Zeus", "sobrevalorar el parentesco"),
    ("Los espartos se exterminan entre sí", "subvalorar el parentesco"),
    ("Cadmo mata al dragón", "negar el origen en la tierra (matar a un monstruo ctónico)"),
    ("Lábdaco: 'cojo'", "afirmar el origen en la tierra (no andar derecho)"),
    ("Edipo mata a su padre, Layo", "subvalorar el parentesco"),
    ("Layo: 'zurdo'", "afirmar el origen en la tierra (no andar derecho)"),
    ("Edipo inmola a la Esfinge", "negar el origen en la tierra (matar a un monstruo ctónico)"),
    ("Edipo: 'pie hinchado'", "afirmar el origen en la tierra (no andar derecho)"),
    ("Edipo se casa con su madre, Yocasta", "sobrevalorar el parentesco"),
    ("Eteocles mata a su hermano Polinices", "subvalorar el parentesco"),
    ("Antígona entierra a Polinices pese a la prohibición", "sobrevalorar el parentesco"),
]
columnas = {}
for texto, relacion in mitemas:          # el orden del relato se conserva dentro de cada columna
    columnas.setdefault(relacion, []).append(texto)
for relacion, textos in columnas.items():
    print(f"\n[{relacion}]")
    for t in textos:
        print("   ", t)

# La "fórmula": dos pares de columnas que se oponen de la misma manera.
pares = [("sobrevalorar el parentesco", "subvalorar el parentesco"),
         ("negar el origen en la tierra (matar a un monstruo ctónico)", "afirmar el origen en la tierra (no andar derecho)")]
print("\nlectura sincrónica:", " es a ".join(pares[0]), "como", " es a ".join(pares[1]))

# Salida:
# códigos: {'i': (1, 0, 0), 'e': (0, 0, 0), 'a': (0, 1, 0), 'o': (0, 0, 1), 'u': (1, 0, 1)}
# todas distintas: True - mínimo teórico: 2.32 rasgos, usamos 3
#   /i/ y /e/ se oponen solo por 'alta'
#   /i/ y /u/ se oponen solo por 'posterior'
#   /e/ y /a/ se oponen solo por 'baja'
#   /e/ y /o/ se oponen solo por 'posterior'
#   /o/ y /u/ se oponen solo por 'alta'
# sin 'alta': [['i', 'e'], ['o', 'u']]
# sin 'baja': [['e', 'a']]
# sin 'posterior': [['i', 'u'], ['e', 'o']]
#
# [sobrevalorar el parentesco]
#     Cadmo busca a su hermana Europa, raptada por Zeus
#     Edipo se casa con su madre, Yocasta
#     Antígona entierra a Polinices pese a la prohibición
#
# [subvalorar el parentesco]
#     Los espartos se exterminan entre sí
#     Edipo mata a su padre, Layo
#     Eteocles mata a su hermano Polinices
#
# [negar el origen en la tierra (matar a un monstruo ctónico)]
#     Cadmo mata al dragón
#     Edipo inmola a la Esfinge
#
# [afirmar el origen en la tierra (no andar derecho)]
#     Lábdaco: 'cojo'
#     Layo: 'zurdo'
#     Edipo: 'pie hinchado'
#
# lectura sincrónica: sobrevalorar el parentesco es a subvalorar el parentesco como negar el origen en la tierra (matar a un monstruo ctónico) es a afirmar el origen en la tierra (no andar derecho)
```

**Cómo leer la salida.** Cada vocal es un código de tres bits, y los cinco códigos son distintos: el sistema vocálico del español es un pequeño código binario. Con cinco vocales harían falta, en teoría, al menos 2.32 rasgos, es decir, tres; el español usa exactamente esos tres. Los pares mínimos muestran que cada vocal está definida por sus oposiciones: /i/ es lo que no es /e/ por la altura y lo que no es /u/ por la posición. Y si la lengua perdiera la oposición de altura, /i/ y /e/ se confundirían, igual que /o/ y /u/. Eso ha pasado en la historia real de muchas lenguas, y el sistema completo se reorganiza cada vez que pasa, como el ajedrez de Saussure cuando cambia el número de piezas.

En la segunda parte, los mitemas entran en el orden del relato y salen agrupados por columnas. La historia de Edipo, que en el relato parece una cadena de desgracias, se convierte en una tabla de relaciones. La última línea escribe la fórmula como una analogía de cuatro términos.

**Lo que el ejemplo no muestra.** En la primera parte, los rasgos están elegidos de antemano, y otra elección, por ejemplo con un rasgo de "redondeada" en lugar de "posterior", también funcionaría para el español. En la segunda, la columna de cada mitema la decidí yo, siguiendo a Lévi-Strauss. El programa no descubre la estructura: la ejecuta. Es una buena imagen de la crítica principal al estructuralismo, que la estructura la pone el analista.

## 9. Objeciones y límites

**El binarismo.** La fonología mostró que muchas oposiciones de sonido son binarias, pero no todas: hay lenguas con tres o cuatro alturas de vocal, y la fonología posterior tuvo que complicar el modelo. En los mitos, la cocina o el parentesco, el riesgo de encontrar oposiciones binarias porque se las busca es mayor. Muchos críticos señalaron que las parejas de opuestos de Lévi-Strauss, como crudo y cocido, naturaleza y cultura, alto y bajo, a veces parecen más un hábito del analista que un rasgo de los mitos.

**La historia.** El estructuralismo estudia sistemas en un estado dado, como la sincronía de Saussure, y tiene dificultades para explicar cómo cambian. El filósofo Jean-Paul Sartre, en la *Crítica de la razón dialéctica* (1960), defendió la historia y la libertad humana contra lo que veía como un determinismo de las estructuras, y Lévi-Strauss le respondió en el último capítulo de *El pensamiento salvaje* (1962) que la historia es solo un código más, el de nuestra cultura. Fue una de las polémicas más famosas de la época.

**La verificación.** ¿Cómo se sabe que un análisis estructural es correcto? Lévi-Strauss apelaba a la coherencia entre muchas versiones y culturas, pero sus críticos, sobre todo antropólogos británicos y estadounidenses de orientación empírica, señalaron que la elección de los mitemas y de las columnas deja tanto margen al analista que casi cualquier mito puede encajar en casi cualquier esquema.

**La mente universal.** Lévi-Strauss justificaba el método con la hipótesis de que el espíritu humano opera en todas partes con las mismas reglas inconscientes. Pero esa hipótesis no se demostraba con el método; se suponía. Las ciencias cognitivas posteriores estudiaron los universales de la mente con experimentos, y encontraron algunos, pero no exactamente los que Lévi-Strauss postulaba.

**El sujeto.** Si los mitos se piensan en los hombres sin que lo sepan, ¿quién piensa el análisis estructural de los mitos? El analista también es un ser humano, con una mente sometida a las mismas estructuras. ¿Puede salir de ellas para describirlas? Lévi-Strauss respondía con modestia que su análisis era también un mito, el mito de la mitología. Derrida tomará esa respuesta en serio, y sacará de ella consecuencias que Lévi-Strauss no quería.

## 10. Ejercicios

1. Encuentra tres pares mínimos en español que muestren tres oposiciones de consonantes distintas, como "pala" y "bala".
2. En inglés, la diferencia entre la vocal de *ship* y la de *sheep* distingue palabras. ¿Por qué a muchos hispanohablantes les cuesta oírla? Explícalo con la noción de fonema.
3. Clasifica en metáfora o metonimia: "la Casa Blanca anunció", "es un pan de Dios", "leí a Cortázar", "la pluma es más fuerte que la espada", "un mar de dudas".
4. Escribe un mensaje breve en que domine la función fática y otro en que domine la metalingüística.
5. Explica por qué la prohibición del incesto no puede explicarse, según Lévi-Strauss, solo por razones biológicas.
6. Modifica el programa: agrega la vocal /ɛ/, una *e* abierta como la del francés *père* o del catalán. ¿Bastan los tres rasgos para distinguirla de /e/? ¿Qué rasgo agregarías?
7. Modifica el programa: agrega el mitema "Edipo se arranca los ojos" y decide en qué columna lo pondrías, o si necesitas una nueva. Justifica tu decisión.
8. Aplica el método de las columnas a un relato que conozcas bien, como un cuento de hadas o una película. Escribe al menos ocho mitemas y agrúpalos en dos pares de columnas opuestas.
9. **Sobre la lectura 3.** Lévi-Strauss incluye la versión de Freud entre las versiones del mito de Edipo. ¿Es eso una crítica al psicoanálisis, un elogio, o ninguna de las dos cosas?
10. **Para pensar con la computación.** ¿Qué tienen en común el análisis de los mitemas con la búsqueda de "temas" en un corpus de textos mediante técnicas de agrupamiento? ¿Qué tienen de distinto?

## 11. Respuestas razonadas

1. "Pala" y "bala" (sonoridad en las bilabiales); "casa" y "gasa" (sonoridad en las velares); "mata" y "nata" (lugar de articulación en las nasales); "pero" y "perro" (vibrante simple y múltiple); "cama" y "cana" (nasal bilabial y alveolar).
2. Porque en español esa diferencia no es distintiva: la vocal de *ship* y la de *sheep* serían alófonos de un mismo fonema /i/. El oído de un hablante está entrenado para atender a las oposiciones de su lengua y para no atender a las diferencias que su lengua no usa. Aprender una lengua extranjera es, en parte, aprender a oír oposiciones nuevas.
3. "La Casa Blanca anunció": metonimia, el edificio por el gobierno que trabaja en él. "Es un pan de Dios": metáfora, la bondad comparada con el pan. "Leí a Cortázar": metonimia, el autor por su obra. "La pluma es más fuerte que la espada": metonimias, la pluma por la escritura y la espada por la guerra, en una comparación. "Un mar de dudas": metáfora, la cantidad de dudas comparada con la extensión del mar.
4. Fática: "¿Sigues ahí? ¿Se escucha bien?". Metalingüística: "Cuando digo 'mañana' me refiero al día hábil siguiente, no al calendario".
5. Porque la prohibición varía entre sociedades de maneras que no corresponden a la proximidad genética: algunas prohíben casarse con un primo y permiten casarse con otro igualmente cercano. Si la razón fuera biológica, la regla debería ser la misma en todas partes. La variación indica una regla social, de intercambio, que organiza alianzas entre grupos.
6. Con los tres rasgos, /e/ y /ɛ/ tendrían el mismo código (no alta, no baja, anterior), así que el programa encontraría una confusión. Haría falta un rasgo nuevo, como "tensa" o "abierta", que separe la *e* cerrada de la abierta. Así lo hacen los sistemas fonológicos del francés, el italiano o el catalán.
7. Se puede defender que va en la segunda columna, porque es una violencia contra el propio cuerpo que el parentesco transgredido provoca, o abrir una columna nueva, la del castigo o la ceguera, que en otras versiones del mito aparece en otros personajes, como el adivino ciego Tiresias. Lo importante es notar que la decisión no es mecánica: depende de qué relación se considere pertinente, y esa es la crítica de la sección 9.
8. Con "La Cenicienta": la madrastra la maltrata y las hermanastras la desprecian (parentesco hostil); el hada madrina la ayuda y los ratones la sirven (ayuda de quien no es pariente); pierde un zapato y sus pies son pequeños (marca corporal); el príncipe la busca y se casa con ella (alianza fuera de la familia). Una analogía posible: el parentesco hostil es a la ayuda ajena como la familia de origen es a la alianza por matrimonio.
9. Es las dos cosas y ninguna. Es una crítica, porque niega que Freud haya descubierto la verdad oculta del mito: solo lo contó otra vez. Es un elogio, porque reconoce que Freud entendió la pregunta del mito, la del origen. Y no es ninguna de las dos, porque Lévi-Strauss no evalúa las versiones por su verdad, sino que las trata como transformaciones de una misma estructura.
10. Los dos buscan regularidades que agrupen elementos de muchos textos sin atender al orden del relato: el agrupamiento de temas, como el análisis de mitemas, lee "por columnas". La diferencia es que las técnicas de agrupamiento encuentran correlaciones de palabras sin decir qué relación expresan, mientras que Lévi-Strauss busca relaciones con sentido y, sobre todo, oposiciones entre columnas, que una técnica estadística no busca por sí misma.

## 12. Conexión con el resto del curso

Esta clase mostró el estructuralismo en su forma más ambiciosa: un método que pretende encontrar, detrás de los sonidos, los parentescos y los mitos, el mismo tipo de sistema de oposiciones. La siguiente clase lo muestra aplicado a la cultura de masas de los años cincuenta por Roland Barthes, que añade algo que Lévi-Strauss no tenía: una intención crítica, casi marxista, de desenmascarar los mitos de la sociedad moderna. Y la clase 03 muestra cómo, en 1966, Derrida leyó a Lévi-Strauss para mostrar que el estructuralismo descansaba sobre un supuesto que no podía sostener.

## Recursos para profundizar

**Panoramas (gratuitos)**

- [*Structural linguistics*, en Wikipedia](https://en.wikipedia.org/wiki/Structural_linguistics) — de Saussure al círculo de Praga y a la fonología de Trubetzkoy y Jakobson (inglés).
- [*Ferdinand de Saussure*, en New World Encyclopedia](https://www.newworldencyclopedia.org/entry/Ferdinand_de_Saussure) — incluye la recepción de Saussure en el estructuralismo (inglés).

**Para leer después**

- Roman Jakobson, *Ensayos de lingüística general* (Seix Barral; reeditado por Ariel) — reúne "Dos aspectos del lenguaje y dos tipos de afasia" y "Lingüística y poética".
- Claude Lévi-Strauss, *Antropología estructural* (Paidós) — los capítulos sobre el análisis estructural en lingüística y antropología y sobre la estructura de los mitos.
- Claude Lévi-Strauss, *Mito y significado* (Alianza) — cinco charlas radiales de 1977, la introducción más breve y accesible a su obra.
