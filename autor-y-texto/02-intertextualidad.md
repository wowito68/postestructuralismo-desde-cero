---
title: "02 · La intertextualidad"
layout: default
nav_order: 2
permalink: /autor-y-texto/intertextualidad/
parent: "04 · El texto y la muerte del autor"
---
# 02 · La intertextualidad: todo texto es un tejido de citas

**Duración sugerida:** 3 horas, repartidas en dos sesiones.

**Requisitos previos:** la clase anterior. Para el código basta saber leer diccionarios y listas de Python.

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

La palabra **intertextualidad** fue inventada por la crítica búlgaro-francesa Julia Kristeva en 1966, en un ensayo sobre el pensador ruso Mijaíl Bajtín. Kristeva y Bajtín tienen derechos de autor vigentes, así que sus argumentos se explican con mis palabras. Pero la idea que Kristeva nombró es mucho más antigua, y esta clase la busca en tres textos de dominio público: el prólogo de la primera parte del *Quijote* (1605), que se lee en el español de Cervantes; un ensayo de Montaigne (1588), traducido desde la versión inglesa de Charles Cotton revisada por William Hazlitt; y una frase de Lautréamont (1870), traducida del francés. Al final, un cuento de Borges, también con derechos vigentes, sirve de experimento mental.

## Qué aprenderás

- Leer el prólogo del *Quijote* como una parodia del aparato de citas con que los libros se daban autoridad.
- Leer el pasaje de Montaigne sobre los comentarios de comentarios.
- Explicar el **dialogismo** de Bajtín y cómo Kristeva lo transformó en intertextualidad.
- Distinguir intertextualidad de influencia, de cita y de plagio.
- Conocer la clasificación de Gérard Genette: intertexto, paratexto, metatexto, hipertexto y architexto.
- Analizar el experimento de "Pierre Menard, autor del *Quijote*" de Borges.
- Comprobar con un programa que un texto generado a partir de otros puede rastrear el origen de cada una de sus transiciones, y que ninguna fuente es su autor.

## 1. Intuición: memes, remezclas y citas

Piensa en un meme: una imagen conocida, con un texto nuevo encima, que solo es gracioso si reconoces la imagen y el uso que otros le dieron antes. Piensa en una canción que usa un fragmento de otra, como hace el *sampling* del hip hop. Piensa en un artículo de Wikipedia, hecho de frases que resumen otras fuentes, con notas que remiten a ellas. En los tres casos, el sentido del texto nuevo depende de su relación con textos anteriores. Sin esa relación, el meme no es gracioso, la canción pierde su capa de homenaje o de ironía, y el artículo pierde su autoridad.

La intuición de la intertextualidad es que esto no es una excepción de la cultura digital, sino la condición de todo texto. Ningún texto empieza de cero. Todo texto usa una lengua que otros hablaron, géneros que otros fijaron, frases hechas, citas, alusiones, ecos. Y su sentido depende de esa red.

## 2. Lectura 1: el prólogo del *Quijote*

**Contexto.** La primera parte del *Quijote* se publicó en 1605. En el prólogo, Miguel de Cervantes se dirige al lector y le cuenta lo difícil que le resultó escribirlo. El pasaje es famoso por su humor y por lo que revela de las costumbres editoriales de la época, en las que los libros solían ir precedidos de sonetos de elogio escritos por personajes famosos y llenos de citas latinas y notas al margen que demostraban la erudición del autor.

> Solo quisiera dártela monda y desnuda, sin el ornato de prólogo, ni de la inumerabilidad y catálogo de los acostumbrados sonetos, epigramas y elogios que al principio de los libros suelen ponerse. Porque te sé decir que, aunque me costó algún trabajo componerla, ninguno tuve por mayor que hacer esta prefación que vas leyendo. Muchas veces tomé la pluma para escribille, y muchas la dejé, por no saber lo que escribiría; y estando una suspenso, con el papel delante, la pluma en la oreja, el codo en el bufete y la mano en la mejilla, pensando lo que diría, entró a deshora un amigo mío, gracioso y bien entendido, el cual, viéndome tan imaginativo, me preguntó la causa, y, no encubriéndosela yo, le dije que pensaba en el prólogo que había de hacer a la historia de don Quijote, y que me tenía de suerte que ni quería hacerle, ni menos sacar a luz las hazañas de tan noble caballero.
>
> —Porque ¿cómo queréis vos que no me tenga confuso el qué dirá el antiguo legislador que llaman vulgo cuando vea que, al cabo de tantos años como ha que duermo en el silencio del olvido, salgo ahora, con todos mis años a cuestas, con una leyenda seca como un esparto, ajena de invención, menguada de estilo, pobre de concetos y falta de toda erudición y doctrina, sin acotaciones en las márgenes y sin anotaciones en el fin del libro, como veo que están otros libros, aunque sean fabulosos y profanos, tan llenos de sentencias de Aristóteles, de Platón y de toda la caterva de filósofos, que admiran a los leyentes y tienen a sus autores por hombres leídos, eruditos y elocuentes?
>
> — Cervantes, *Don Quijote de la Mancha*, primera parte, prólogo (1605)

En lo que sigue del prólogo, que resumo, el amigo se ríe de la preocupación de Cervantes y le da una solución. Los sonetos de elogio los puede escribir él mismo y atribuirlos a quien quiera, por ejemplo al Preste Juan de las Indias o al emperador de Trapisonda, personajes legendarios que nadie podrá desmentir. Las citas latinas las puede sacar de cualquier parte, de las que se saben de memoria. Y las notas al final, con una lista de autores ordenada alfabéticamente, como hacen otros, que nadie se tomará el trabajo de verificar. El amigo concluye que el libro no necesita nada de eso, porque es una invectiva contra los libros de caballerías y no tiene por qué citar a filósofos.

**Preguntas guía.**

1. ¿Qué tipo de textos menciona Cervantes que suelen acompañar a un libro? ¿Para qué sirven?
2. ¿Qué crítica hace a los libros "llenos de sentencias de Aristóteles"? ¿A quién admiran esas citas?
3. Explica la ironía del consejo del amigo: inventar sonetos y atribuirlos a personajes legendarios.
4. El prólogo mismo, ¿está libre de los textos que critica, o es también un tejido de alusiones?
5. ¿Qué nos dice este prólogo sobre la relación entre la autoridad de un libro y sus citas?

**Comentario.** El prólogo del *Quijote* es una reflexión sobre la intertextualidad cuatro siglos antes de que existiera la palabra. Cervantes muestra que un libro de su época no se presentaba solo: llegaba rodeado de otros textos, elogios, citas, notas, que le daban autoridad. Y muestra que esa autoridad era en buena parte una apariencia, que se podía fabricar. La cita de Aristóteles no prueba que el autor sea sabio; prueba que sabe usar los signos de la sabiduría. Es casi la crítica de Thamus en el *Fedro*: la apariencia de la sabiduría sin la realidad.

La ironía es que el prólogo, al burlarse de esas convenciones, las usa. Es un prólogo sobre la imposibilidad de escribir un prólogo; habla de sonetos de elogio, y después del prólogo el libro trae, en efecto, sonetos de elogio burlescos, atribuidos a personajes de los libros de caballerías como Amadís de Gaula o Rocinante. Y todo el *Quijote* es una novela hecha de otros libros: su protagonista enloqueció leyendo novelas de caballerías, y vive como si fuera un personaje de ellas. El *Quijote* es, entre muchas otras cosas, una novela sobre la intertextualidad: sobre lo que pasa cuando alguien lee la realidad a través de otros textos.

## 3. Lectura 2: Montaigne y los comentarios de comentarios

**Contexto.** Michel de Montaigne (1533 a 1592) inventó el ensayo como género: textos breves, personales, en los que reflexionaba sobre cualquier tema a partir de su experiencia y de sus lecturas. Sus *Ensayos* están llenos de citas de autores latinos y griegos, que Montaigne incorporaba, a veces sin decir de dónde venían. En el último ensayo, "De la experiencia", reflexiona sobre la interpretación.

> Hay más que hacer en interpretar las interpretaciones que en interpretar las cosas, y más libros sobre los libros que sobre cualquier otro tema; no hacemos más que glosarnos unos a otros. Todo está lleno de comentarios; de autores hay gran escasez. ¿No es acaso el principal y más reputado saber de nuestros siglos el de entender a los sabios? ¿No es ese el fin común y último de todos los estudios? Nuestras opiniones se injertan unas en otras; la primera sirve de tronco a la segunda, la segunda a la tercera, y así sucesivamente; así subimos la escalera peldaño a peldaño; de donde resulta que el que está más alto tiene a menudo más honor que mérito, porque solo ha subido un dedo sobre los hombros del anterior.
>
> — Montaigne, *Ensayos*, III, 13, "De la experiencia" (traducción propia a partir de Cotton y Hazlitt)

Donde la versión inglesa dice *we do nothing but comment upon one another*, el francés de Montaigne usa un verbo inventado por él, *s'entregloser*: glosarse unos a otros, comentarse mutuamente.

**Preguntas guía.**

1. ¿Qué quiere decir "hay más que hacer en interpretar las interpretaciones que en interpretar las cosas"?
2. ¿Por qué dice Montaigne que "de autores hay gran escasez"? ¿Qué distingue a un autor de un comentarista?
3. Explica la imagen del injerto. ¿Qué tiene de botánico y qué tiene de crítico?
4. La imagen de subir sobre los hombros del anterior recuerda la frase "a hombros de gigantes". ¿Qué cambia en la versión de Montaigne?
5. Montaigne mismo escribe ensayos llenos de citas. ¿Se incluye en su crítica?

**Comentario.** Montaigne describe una cultura del comentario, la del Renacimiento humanista, en la que la mayor parte del trabajo intelectual consistía en editar, traducir, comentar y comentar los comentarios de los textos antiguos. Y saca una conclusión irónica: en esa cultura sobran los comentaristas y faltan los autores. Pero la imagen del injerto es más profunda que la queja. Las opiniones no nacen de la nada; cada una se injerta en otra, que le sirve de tronco. Una cultura es una cadena de injertos. Y el último eslabón recibe a menudo más honor que mérito, porque parece haber llegado más alto, cuando solo se apoyó en los anteriores.

Montaigne no se excluye. Sus *Ensayos* son un caso extremo de lo que describe: textos hechos de citas, de paráfrasis, de comentarios sobre lo que otros dijeron. Pero en ellos aparece algo nuevo, la voz de un yo que piensa con esos materiales, y por eso Montaigne es considerado un autor. Quizá la diferencia entre un autor y un comentarista no sea que el primero no cite, sino lo que hace con lo que cita.

## 4. Lectura 3: Lautréamont y el plagio necesario

**Contexto.** Isidore Ducasse (1846 a 1870), que firmó con el seudónimo de conde de Lautréamont, fue un poeta francés nacido en Montevideo, autor de *Los cantos de Maldoror*. Poco antes de morir, a los veinticuatro años, publicó dos cuadernos de prosa titulados *Poesías*, hechos en buena parte de frases de moralistas franceses del siglo XVII, como Pascal y La Rochefoucauld, a las que cambiaba unas pocas palabras para invertir su sentido. En el segundo cuaderno escribió:

> El plagio es necesario. El progreso lo implica.
>
> — Lautréamont, *Poesías*, II (1870) (traducción propia)

Y en el mismo cuaderno, una frase que los surrealistas convirtieron en consigna:

> La poesía debe ser hecha por todos. No por uno.
>
> — Lautréamont, *Poesías*, II (1870) (traducción propia)

**Preguntas guía.**

1. ¿Qué diferencia hay entre el plagio que Lautréamont defiende y el que se castiga en una universidad?
2. ¿Por qué el progreso "implicaría" el plagio?
3. ¿Qué tiene en común la segunda frase con la muerte del autor de Barthes?

**Comentario.** Lautréamont practicaba lo que defendía: tomaba frases ajenas y las transformaba. Su "plagio" no ocultaba la fuente; la exhibía para alterarla, de modo que el lector viera a la vez la frase original y su inversión. Es un procedimiento cercano a la parodia, y muy distinto del plagio que se esconde para hacer pasar el texto ajeno por propio. La segunda frase lleva la idea más lejos: si todo texto está hecho de otros, la poesía es obra colectiva, y la figura del poeta individual es una ilusión. Barthes y Kristeva leyeron a Lautréamont con mucha atención, y Kristeva le dedicó su tesis doctoral.

## 5. Lectura guiada: Bajtín y Kristeva

**Bajtín y el dialogismo.** Mijaíl Bajtín (1895 a 1975) fue un teórico ruso de la literatura que trabajó buena parte de su vida en condiciones difíciles bajo el régimen soviético. En su libro sobre Dostoievski, de 1929 y revisado en 1963, sostuvo que las novelas de Dostoievski son **polifónicas**: en ellas hablan muchas voces, las de los personajes, cada una con su visión del mundo, sin que la voz del autor las reduzca a una sola verdad. Más en general, Bajtín propuso que toda palabra es **dialógica**: no es una palabra neutra del diccionario, sino una palabra que ya fue usada por otros, en otros contextos, con otras intenciones, y que lleva consigo esos usos. Cuando hablo, respondo a palabras anteriores y anticipo palabras futuras. Ningún hablante es Adán, el primero en nombrar las cosas.

**Kristeva y la intertextualidad.** En 1966, Julia Kristeva, que acababa de llegar a París desde Bulgaria, presentó a Bajtín ante el público francés en un ensayo titulado "La palabra, el diálogo y la novela", recogido en *Semiótica* (1969). Allí escribió la fórmula que dio origen al término: todo texto se construye como un mosaico de citas, todo texto es absorción y transformación de otro texto. Y agregó que, en lugar de la noción de **intersubjetividad**, la relación entre sujetos, se instala la de **intertextualidad**, la relación entre textos.

El desplazamiento es importante. Para Bajtín, el diálogo era entre voces, entre sujetos con visiones del mundo. Para Kristeva, la relación pasa a ser entre textos, y el sujeto que escribe se vuelve un lugar de cruce. Ya no es el autor el que dialoga con otros autores; son los textos los que se absorben y se transforman unos a otros, y el autor es el nombre del lugar donde ocurre.

**Preguntas guía.**

1. Explica la diferencia entre una novela "monológica" y una "polifónica". Da un ejemplo de cada una.
2. ¿Qué quiere decir que ningún hablante es Adán?
3. ¿Qué gana Kristeva al reemplazar la intersubjetividad por la intertextualidad? ¿Qué pierde?
4. ¿Es lo mismo "absorber" un texto que "citarlo"?

**Comentario.** El aporte de Bajtín es haber visto que la palabra no es nunca de un solo hablante. La palabra "libertad", por ejemplo, llega a nosotros cargada de todos los discursos en que se usó: políticos, publicitarios, filosóficos, religiosos. Cuando la usamos, entramos en diálogo con todos ellos, lo sepamos o no. El aporte de Kristeva es haber generalizado esa idea a los textos completos, y haberla separado de los sujetos. La intertextualidad no es la influencia de un autor sobre otro, que es una relación entre personas; es la presencia de un texto en otro, que es una relación entre escrituras.

Lo que se pierde, señalaron algunos críticos, es precisamente lo que Bajtín quería conservar: la responsabilidad y la singularidad de cada voz. Para Bajtín, el diálogo es ético: cada voz responde a otra y es responsable de su respuesta. En la intertextualidad de Kristeva, esa dimensión se diluye en una red impersonal.

## 6. Genette y los tipos de relación entre textos

En *Palimpsestos* (1982), el crítico francés Gérard Genette ordenó el campo con una clasificación que sigue siendo útil. Llamó **transtextualidad** a todo lo que pone a un texto en relación con otros, y distinguió cinco tipos.

- **Intertextualidad**, en sentido estricto: la presencia efectiva de un texto en otro, por **cita**, con comillas y referencia; por **plagio**, sin ellas; o por **alusión**, cuando el lector tiene que reconocer la referencia.
- **Paratextualidad**: la relación del texto con lo que lo rodea, como el título, el prólogo, las notas, la portada o las solapas. El prólogo del *Quijote* es un paratexto que reflexiona sobre los paratextos.
- **Metatextualidad**: la relación de comentario, cuando un texto habla de otro sin necesariamente citarlo. Los comentarios de Montaigne.
- **Hipertextualidad**: la relación de un texto con otro anterior del que deriva por transformación o imitación, como la parodia, el pastiche o la reescritura. El *Ulises* de Joyce respecto de la *Odisea*.
- **Architextualidad**: la relación de un texto con el género al que pertenece, como novela, soneto o tragedia.

La clasificación es útil porque permite precisar lo que la palabra "intertextualidad" de Kristeva dejaba vago, y porque distingue fenómenos que funcionan de manera distinta.

## 7. Un experimento mental: Pierre Menard

En 1939, Jorge Luis Borges publicó un cuento titulado "Pierre Menard, autor del *Quijote*". Tiene la forma de una reseña crítica sobre la obra de un escritor francés imaginario de comienzos del siglo XX. La obra principal de Menard, dice el narrador, es inconclusa: consiste en dos capítulos y un fragmento de otro de la primera parte del *Quijote*. Pero Menard no copió el *Quijote*, ni lo reescribió con otras palabras. Se propuso producir unas páginas que coincidieran, palabra por palabra y línea por línea, con las de Cervantes, sin copiarlas, siendo Pierre Menard, un francés del siglo XX.

El narrador compara después un fragmento de Cervantes con el mismo fragmento de Menard, idéntico letra por letra, y sostiene que el de Menard es mucho más rico. Lo que en Cervantes era un elogio retórico de la historia, en Menard, contemporáneo del filósofo pragmatista William James, es una tesis audaz sobre la verdad. Lo que en Cervantes era el español natural de su época, en Menard es un arcaísmo afectado.

El cuento es una broma, y también un argumento. Si el mismo texto, palabra por palabra, significa cosas distintas según quién lo escriba y cuándo, entonces el sentido no está solo en las palabras: depende del contexto, de la red de textos en que se inscribe, de la enciclopedia del lector. El texto de Menard es "otro" texto porque se inscribe en otra intertextualidad. Borges anticipó así, casi treinta años antes, la muerte del autor de Barthes y la intertextualidad de Kristeva, pero con una vuelta: en su cuento, el autor no muere, sino que se vuelve decisivo. El mismo texto cambia de sentido según quién se lo atribuya.

## 8. El argumento, paso a paso

- P1. Toda palabra llega al que escribe con los usos que otros le dieron (Bajtín).
- P2. Todo texto usa palabras, frases hechas, géneros y formas que vienen de otros textos.
- P3. El sentido de un texto depende de su relación con esos otros textos, que el lector reconoce o no.
- C1. Por lo tanto, todo texto es, en algún grado, absorción y transformación de otros textos (Kristeva).
- P4. Si el sentido depende de la relación con otros textos, cambia cuando cambia la red de textos en que se lee (Pierre Menard).
- C2. Por lo tanto, el sentido de un texto no está fijado de una vez: depende de la intertextualidad en que se inscribe en cada lectura.

C1 es difícil de negar en su versión débil: todo texto usa una lengua heredada. El problema es si esa versión débil dice algo interesante. C2 es más fuerte, y es la que conecta la intertextualidad con la muerte del autor y con la *différance*.

## 9. Ejemplo en Python sin dependencias

El programa construye un pequeño generador de texto a partir de cuatro fuentes breves: una frase del prólogo del *Quijote*, una de Saussure, una de Nietzsche y una de Montaigne, en las versiones españolas de este curso. Para cada par de palabras consecutivas de cada fuente, guarda la transición y su origen. Después genera textos nuevos eligiendo transiciones al azar, y anota de qué fuente vino cada una. Es una versión mínima de lo que en la Antigüedad se llamaba un **centón**: un poema hecho de versos tomados de otros poemas. Y es, a una escala muy pequeña, el principio de los modelos estadísticos de lenguaje.

```python
"""Módulo 04, clase 02: un texto hecho de otros textos, con el origen de cada transición."""
import random
from collections import defaultdict, Counter

random.seed(1605)
fuentes = {
    "Cervantes": "solo quisiera dártela monda y desnuda sin el ornato de prólogo ni de los acostumbrados "
                 "sonetos que al principio de los libros suelen ponerse",
    "Saussure": "la lengua es un sistema de signos que expresan ideas y en la lengua no hay más que "
                "diferencias sin términos positivos",
    "Nietzsche": "las verdades son ilusiones de las que se ha olvidado que lo son y los libros de la "
                 "verdad son monedas que han perdido su imagen",
    "Montaigne": "hay más que hacer en interpretar las interpretaciones que en interpretar las cosas y "
                 "más libros sobre los libros que sobre cualquier otro tema",
}
transiciones = defaultdict(list)     # palabra -> [(siguiente, fuente)]
for autor, texto in fuentes.items():
    p = texto.split()
    for a, b in zip(p, p[1:]):
        transiciones[a].append((b, autor))

def generar(inicio, largo=22):
    palabras, origenes = [inicio], []
    for _ in range(largo):
        opciones = transiciones.get(palabras[-1])
        if not opciones:
            break
        siguiente, autor = random.choice(opciones)
        palabras.append(siguiente)
        origenes.append(autor)
    return " ".join(palabras), origenes

def generar_largo(inicio, minimo=10):
    """Repite hasta obtener un texto de al menos `minimo` palabras."""
    while True:
        texto, origenes = generar(inicio)
        if len(texto.split()) >= minimo:
            return texto, origenes

for inicio in ("los", "la", "hay"):
    texto, origenes = generar_largo(inicio)
    print("texto:", texto)
    print("  transiciones por fuente:", dict(Counter(origenes)))
    cambios = sum(a != b for a, b in zip(origenes, origenes[1:]))
    print("  cambios de fuente dentro del texto:", cambios, "\n")

# ¿Qué palabras sirven de "cruce" entre textos de autores distintos?
cruces = sorted(w for w, ops in transiciones.items() if len({a for _, a in ops}) > 1)
print("palabras de cruce entre fuentes:", cruces)

# Salida:
# texto: los libros que hacer en interpretar las que al principio de las cosas y desnuda sin términos positivos
#   transiciones por fuente: {'Nietzsche': 3, 'Montaigne': 7, 'Cervantes': 5, 'Saussure': 2}
#   cambios de fuente dentro del texto: 7 
#
# texto: la verdad son monedas que lo son ilusiones de la lengua no hay más que se ha olvidado que se ha olvidado que
#   transiciones por fuente: {'Nietzsche': 17, 'Saussure': 4, 'Montaigne': 1}
#   cambios de fuente dentro del texto: 3 
#
# texto: hay más que se ha olvidado que en interpretar las que expresan ideas y desnuda sin términos positivos
#   transiciones por fuente: {'Saussure': 6, 'Montaigne': 4, 'Nietzsche': 5, 'Cervantes': 2}
#   cambios de fuente dentro del texto: 7 
#
# palabras de cruce entre fuentes: ['de', 'en', 'hay', 'la', 'las', 'libros', 'los', 'más', 'que', 'sin', 'y']
```

**Cómo leer la salida.** Los textos generados son extraños, pero reconocibles: "la verdad son monedas", "los libros que hacer en interpretar". Cada uno mezcla varias fuentes y cambia de fuente varias veces en una sola frase. Ninguna fuente es su autor: el texto no estaba en ninguna de ellas. Y tampoco hay otro autor: el programa no "quiso decir" nada. Es literalmente un tejido de citas, y cada hilo tiene su origen anotado.

La última línea muestra las palabras que permiten pasar de una fuente a otra: "de", "en", "la", "que", "y", pero también "libros" y "más". Son palabras que varios textos comparten, y que funcionan como cruces. Las palabras más comunes de la lengua, las que no pertenecen a nadie, son las que hacen posible la intertextualidad; las palabras raras, que pertenecen a un solo texto, son las que lo marcan.

**Lo que el ejemplo no muestra.** Un generador de este tipo solo copia transiciones de dos palabras, y por eso produce frases sin estructura. Los modelos de lenguaje actuales trabajan con contextos mucho más largos y producen textos coherentes, en los que ya no es posible señalar el origen de cada transición. En ellos, la intertextualidad no desaparece: se vuelve invisible. Por eso uno de los debates actuales sobre esos modelos es cuándo reproducen pasajes de sus datos de entrenamiento casi literalmente, lo que plantea problemas de derechos de autor, y cuándo los transforman.

## 10. Objeciones y límites

**Si todo es intertextual, nada lo es.** La objeción más frecuente es la misma que se hizo a la archiescritura de Derrida: si todo texto es intertextual, el concepto pierde capacidad de distinguir. Genette respondió restringiendo el término a la presencia efectiva de un texto en otro, y distinguiéndolo de las otras relaciones. Otros críticos propusieron hablar de grados: hay textos más y menos intertextuales, más y menos conscientes de sus relaciones.

**Influencia e intertextualidad.** La historia literaria tradicional estudiaba la **influencia**: cómo un autor leyó a otro y lo imitó o se apartó de él. La intertextualidad pretendía reemplazar esa noción, centrada en las personas, por una relación entre textos. Pero en la práctica, muchos estudios intertextuales siguen hablando de autores que leyeron a otros autores, y el crítico Harold Bloom, en *La ansiedad de la influencia* (1973), devolvió el foco a la lucha de los poetas con sus predecesores.

**El derecho y el plagio.** El derecho de autor y las normas académicas necesitan distinguir con precisión entre la cita legítima, la alusión, la paráfrasis y el plagio. La teoría de la intertextualidad, al mostrar que todo texto está hecho de otros, no resuelve ese problema práctico, y algunos críticos la acusaron de borrar una distinción ética. Sus defensores responden que mostrar la intertextualidad de todo texto no impide distinguir la cita honesta del robo, sino que obliga a pensar esa distinción como una convención social, no como un hecho natural.

**La lectura que reconoce.** La intertextualidad depende del lector: una alusión que nadie reconoce no funciona. Eso la vuelve relativa a la enciclopedia de cada lector, y abre el riesgo de encontrar alusiones donde no las hay. Umberto Eco, que vimos en el módulo 03, propuso como límite la coherencia del texto: una alusión es plausible si ayuda a entender el conjunto, y dudosa si solo responde a las asociaciones del lector.

## 11. Ejercicios

1. Elige un meme, una canción o un anuncio y describe los textos anteriores de los que depende su sentido.
2. ¿Qué paratextos acompañan a un libro de hoy? Haz una lista y di para qué sirve cada uno, comparando con el prólogo del *Quijote*.
3. Explica con tus palabras la imagen del injerto de Montaigne y aplícala a la historia de una disciplina que conozcas, como la computación.
4. Clasifica según Genette: una nota al pie con una referencia, una parodia de una película, una reseña de un libro, el subtítulo "novela" en una portada, una frase de otro autor usada sin comillas.
5. Explica la diferencia entre el dialogismo de Bajtín y la intertextualidad de Kristeva.
6. Modifica el programa: agrega una quinta fuente, con una frase de Barthes o de Derrida en tus palabras. ¿Cuántas palabras de cruce nuevas aparecen?
7. Modifica el programa: haz que el generador use transiciones de tres palabras en lugar de dos. ¿Los textos se parecen más o menos a sus fuentes? ¿Por qué?
8. **Sobre Pierre Menard.** Si hoy alguien publicara el *Quijote* palabra por palabra como obra propia, ¿qué sentido tendría el libro? ¿Y si lo publicara una inteligencia artificial?
9. **Sobre las objeciones.** ¿Dónde pondrías la frontera entre la intertextualidad y el plagio? Da un criterio y un caso límite.
10. **Para pensar con la computación.** Un modelo de lenguaje entrenado con millones de textos produce un párrafo nuevo. ¿Es un caso extremo de intertextualidad? ¿Quién es el autor del párrafo, según Barthes, según Kristeva y según la ley?

## 12. Respuestas razonadas

1. Respuesta abierta. Un buen análisis identifica al menos la imagen o melodía de origen, el uso que se volvió convención, y la transformación que hace el texto nuevo: invertir el sentido, aplicarlo a otro tema, exagerarlo. El sentido nace de la diferencia entre el original y el nuevo uso.
2. Portada, título, subtítulo, nombre del autor, biografía en la solapa, reseñas en la contracubierta, frases de elogio de otros escritores, dedicatoria, epígrafe, índice, notas. Las frases de elogio en la contracubierta cumplen hoy exactamente la función de los sonetos de elogio que Cervantes parodiaba: darle autoridad al libro con el prestigio de otros nombres.
3. En computación, el lenguaje C se injertó en lenguajes anteriores; C++ y Java se injertaron en C; Python tomó elementos de varios. Cada lenguaje nuevo parece una invención, pero se apoya en un tronco previo. Y, como dice Montaigne, el último en llegar recibe a veces más honor que mérito, porque parece haber inventado lo que solo extendió.
4. La nota al pie con referencia es intertextualidad por cita. La parodia de una película es hipertextualidad. La reseña es metatextualidad. El subtítulo "novela" es architextualidad, porque declara el género. La frase usada sin comillas es intertextualidad por plagio, o por alusión si el autor espera que el lector la reconozca.
5. El dialogismo de Bajtín es una relación entre voces, es decir, entre sujetos con perspectivas y responsabilidades: cada palabra responde a otras palabras dichas por alguien. La intertextualidad de Kristeva es una relación entre textos, en la que el sujeto que escribe se vuelve un lugar de cruce. Bajtín pone el acento en la respuesta responsable; Kristeva, en la red impersonal.
6. Depende de la frase que elijas. Si usa palabras comunes como "la", "que" o "el texto", aparecerán cruces nuevos; si usa palabras raras, como "différance", no. Lo interesante es ver que las palabras de cruce son casi siempre las más frecuentes de la lengua.
7. Con transiciones de tres palabras, los textos se parecen más a sus fuentes, porque hay menos maneras de pasar de una a otra: hacen falta dos palabras seguidas compartidas para cambiar de fuente. Con contextos más largos, el generador copia más y mezcla menos. Esa es la tensión de los modelos de lenguaje: contextos largos dan coherencia, pero aumentan el riesgo de reproducir textos casi literalmente.
8. Publicado hoy como obra propia, sería un plagio para la ley y una provocación para la crítica, como el Menard de Borges. Su sentido dependería del gesto: ¿una burla del concepto de autor, una obra conceptual, un fraude? Publicado por una inteligencia artificial, sería probablemente un caso de memorización de sus datos, y la pregunta sería quién es responsable de la publicación. En los dos casos, el texto es el mismo y el sentido cambia con la atribución.
9. Un criterio posible: hay plagio cuando se presenta como propio un texto ajeno con la intención o el efecto de que el lector crea que es original, y no hay plagio cuando la fuente se declara o cuando el lector competente la reconoce. Un caso límite es la alusión a un verso muy conocido sin comillas: para unos lectores es un homenaje evidente, para otros un plagio, porque no lo reconocen.
10. Es un caso extremo de intertextualidad, porque el párrafo está hecho de regularidades aprendidas de millones de textos, ninguno de los cuales es su fuente única. Según Barthes, el autor no importa y el sentido está en el lector. Según Kristeva, el párrafo es un cruce de textos sin un sujeto que lo origine. Según la ley de muchos países, hoy, una obra sin autor humano no tiene protección de derecho de autor, y la pregunta de quién responde por ella se plantea en términos de quién la publicó. Los detalles cambian según el país y están en discusión.

## 13. Conexión con el resto del curso

Barthes dijo que el texto es un tejido de citas, y Kristeva le dio a esa idea un nombre. Pero ¿cómo se lee un tejido? La siguiente clase presenta la respuesta que el propio Barthes dio en *S/Z* (1970): leer un texto por fragmentos, siguiendo en cada uno los códigos que se cruzan en él, como hilos de colores distintos. Y presenta la distinción que acompañó esa lectura: entre los textos que se consumen y los que se reescriben al leerlos.

## Recursos para profundizar

**Textos completos de las lecturas (gratuitos, dominio público)**

- [Cervantes, *Don Quijote*, primera parte, prólogo, en el Centro Virtual Cervantes](https://cvc.cervantes.es/literatura/clasicos/quijote/edicion/parte1/prologo/default.htm) — con notas del Instituto Cervantes (español).
- [Montaigne, "Of Experience", en Wikisource](https://en.wikisource.org/wiki/The_Essays_of_Montaigne/Book_III/Chapter_XIII) — el ensayo completo en la traducción de Cotton y Hazlitt (inglés).

**Para leer después**

- Julia Kristeva, "La palabra, el diálogo y la novela", en *Semiótica* (Fundamentos) — el ensayo de 1966 donde aparece la palabra "intertextualidad".
- Gérard Genette, *Palimpsestos: la literatura en segundo grado* (Taurus) — la clasificación de la sección 6.
- Jorge Luis Borges, "Pierre Menard, autor del *Quijote*", en *Ficciones* — el cuento de la sección 7.
- Mijaíl Bajtín, *Problemas de la poética de Dostoievski* (Fondo de Cultura Económica) — el libro de la polifonía.
