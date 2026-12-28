---
title: "01 · La muerte del autor"
layout: default
nav_order: 1
permalink: /autor-y-texto/muerte-del-autor/
parent: "04 · El texto y la muerte del autor"
---
# 01 · La muerte del autor

**Duración sugerida:** 2 a 3 horas.

**Requisitos previos:** la clase de Barthes del módulo 02 y el módulo 03, sobre Derrida. Para el código basta saber leer diccionarios y contadores de Python.

**Herramientas:** papel y lápiz; un libro que te guste, para los ejercicios; Python recomendado.

## Cómo leer esta clase

En 1967, Roland Barthes publicó un ensayo de pocas páginas que se volvió una de las consignas más repetidas de la teoría literaria: "La muerte del autor". Apareció primero en inglés, en una revista estadounidense, y al año siguiente en francés. El ensayo tiene derechos vigentes, así que lo explico con mis palabras y cito solo frases breves. Las lecturas de dominio público son la frase de Balzac con la que Barthes abre el ensayo, traducida del francés, y una frase de Mallarmé que Barthes presenta como precursora. Al final de la clase se presenta la objeción más seria a la tesis: la defensa de la intención del autor.

## Qué aprenderás

- Leer la frase de *Sarrasine* con la que Barthes abre su ensayo y responder a su pregunta: ¿quién habla?
- Reconstruir el argumento de "La muerte del autor": la escritura como espacio donde se pierde el origen de la voz.
- Distinguir el **autor** del **escritor** (*scripteur*) y explicar por qué Barthes prefiere el segundo término.
- Explicar la tesis de que "el nacimiento del lector se paga con la muerte del autor".
- Conocer la tradición anglosajona de la **falacia intencional** y la defensa de la intención de E. D. Hirsch.
- Comprobar con un programa que una frase puede ofrecer indicios de varias voces a la vez sin que ninguna se imponga.

## 1. Intuición: ¿qué quiso decir el autor?

En la escuela, la pregunta más común sobre un poema era "¿qué quiso decir el autor?". Parece una pregunta razonable. Pero piensa en lo que supone. Supone que el autor tenía un sentido en la mente antes de escribir, que el poema es el vehículo de ese sentido, y que leer bien es recuperarlo. Supone también que el autor es la autoridad final: si pudiéramos preguntarle, su respuesta zanjaría la discusión.

Ahora piensa en un caso concreto. Un poeta escribe un verso que, para muchos lectores, tiene una connotación que él no previó. ¿Está mal esa lectura? Si el poeta dice "no quise decir eso", ¿deja el verso de decirlo? Y si el poeta murió hace tres siglos y no dejó ninguna explicación, ¿significa que el verso no significa nada, o que significa lo que podamos reconstruir de su intención con documentos de su época?

La pregunta de esta clase es si la intención del autor es la medida del sentido de un texto. Barthes respondió que no, de una manera provocadora. Sus críticos respondieron que sí, o al menos que sin ella no hay manera de distinguir una lectura correcta de una incorrecta.

## 2. Lectura 1: la frase de *Sarrasine*

**Contexto.** *Sarrasine* es un cuento largo de Honoré de Balzac, publicado en 1830. En un baile en París, el narrador intenta seducir a una mujer contándole una historia: la del escultor francés Sarrasine, que en Roma, a mediados del siglo XVIII, se enamoró perdidamente de una cantante de ópera, Zambinella, sin saber que era un castrado, un cantante varón al que habían castrado de niño para conservar su voz aguda, como era costumbre en los teatros de la época. En un momento del relato, Sarrasine contempla a Zambinella y el narrador escribe:

> Era la mujer, con sus miedos repentinos, sus caprichos sin razón, sus turbaciones instintivas, sus audacias sin causa, sus bravatas y su deliciosa finura de sentimiento.
>
> — Balzac, *Sarrasine* (1830) (traducción propia)

Barthes abre "La muerte del autor" citando esta frase y haciendo una pregunta: ¿quién habla así? ¿Es el héroe del cuento, que quiere ignorar al castrado escondido bajo la mujer? ¿Es el individuo Balzac, a quien su experiencia personal le habría dado una filosofía de la mujer? ¿Es el autor Balzac, que profesa ideas "literarias" sobre la feminidad? ¿Es la sabiduría universal? ¿Es la psicología romántica? Y responde: nunca podremos saberlo, por la sencilla razón de que la escritura es la destrucción de toda voz, de todo origen.

**Preguntas guía.**

1. Lee la frase sin contexto. ¿Qué dice sobre las mujeres? ¿Te parece un elogio, un estereotipo o las dos cosas?
2. Ahora lee la frase sabiendo que Zambinella es un castrado. ¿Cambia su sentido? ¿Se vuelve falsa, irónica, trágica?
3. Revisa las cinco voces posibles que propone Barthes. ¿Hay algo en la frase que te permita decidir entre ellas?
4. ¿Por qué Barthes dice "nunca podremos saberlo"? ¿Es un problema de falta de información o algo más?

**Comentario.** La frase es un buen ejemplo porque su sentido depende de quién la diga. Dicha por Sarrasine, es la expresión de un deseo que se engaña: atribuye a Zambinella los rasgos de "la mujer", tal como los imagina, porque quiere que sea una mujer. Dicha por la sabiduría común de la época, es un estereotipo: las mujeres son caprichosas, instintivas, irracionales y deliciosas. Dicha por el narrador que conoce el final, es una ironía: describe a "la mujer" a propósito de alguien que no lo es. Dicha por Balzac, podría ser una opinión personal o una convención literaria.

Lo interesante es que la frase no nos da ningún indicio decisivo. El estilo indirecto libre, en el que la voz del narrador se mezcla con la del personaje sin comillas, es una técnica de la novela moderna que produce precisamente esta indecisión. Barthes no dice que no podamos hacer hipótesis sobre quién habla; dice que la escritura, a diferencia de la conversación, no lleva consigo a quien habla para que lo confirme. Es la crítica de Sócrates en el *Fedro*, la del huérfano sin padre, pero leída como una virtud y no como un defecto.

## 3. Lectura 2: Mallarmé y la desaparición del poeta

**Contexto.** Barthes presenta a varios escritores como precursores de su tesis. El primero es el poeta Stéphane Mallarmé (1842 a 1898), que buscó una poesía en la que las palabras valieran por sus relaciones entre sí, por su sonido y su disposición en la página, más que por la expresión de los sentimientos del poeta. En un ensayo de 1897, "Crisis de verso", escribió una frase que resume esa búsqueda:

> La obra pura implica la desaparición elocutoria del poeta, que cede la iniciativa a las palabras.
>
> — Mallarmé, "Crisis de verso" (1897) (traducción propia)

**Preguntas guía.**

1. ¿Qué es una desaparición "elocutoria"? ¿Desaparece el poeta como persona o como voz que habla?
2. ¿Qué querría decir que las palabras tengan "la iniciativa"?
3. Relaciona la frase con la teoría de Saussure: si las palabras valen por sus diferencias, ¿quién decide qué significan?

**Comentario.** La frase de Mallarmé no dice que el poeta deje de existir, sino que deja de ser la fuente de la que mana el poema. En la poesía romántica, el poema se pensaba como la expresión de los sentimientos de un yo: el poeta sufría, y el poema era su grito. Mallarmé propone lo contrario: el poeta se retira, y las palabras, con sus relaciones, sus ecos y sus choques, hacen el poema. La conexión con Saussure es directa, aunque Mallarmé no lo leyó: si el sentido de una palabra está en sus relaciones con otras, el poeta no controla del todo lo que sus palabras dicen. Las palabras traen consigo todo el sistema de la lengua.

## 4. Lectura guiada: "La muerte del autor"

**La tesis.** Barthes sostiene que el **autor**, tal como lo entendemos, es un personaje moderno, producido por la sociedad europea a partir del fin de la Edad Media, con el empirismo inglés, el racionalismo francés y la fe individual de la Reforma: es el resultado del descubrimiento del prestigio del individuo. La crítica literaria tradicional, dice, ha hecho del autor el centro del sentido: busca la explicación de la obra en el hombre que la produjo, en su vida, sus gustos, sus pasiones, como si la obra fuera siempre la confesión de una persona.

**La escritura como espacio neutro.** Contra esto, Barthes define la escritura como un espacio neutro, compuesto e indirecto, en el que se pierde toda identidad, empezando por la del cuerpo que escribe. Cuando un hecho se cuenta, dice, con fines que ya no son los de actuar sobre la realidad, sino solo los de contar, se produce una desconexión: la voz pierde su origen, el autor entra en su propia muerte, y la escritura empieza.

**El escritor en lugar del autor.** Barthes propone reemplazar la figura del autor por la del **escritor**, o *scripteur*, una palabra que en francés suena más técnica, casi como "el que hace la escritura". El autor se piensa como el padre de la obra, que existe antes que ella y la alimenta, como un padre a su hijo; la metáfora familiar que vimos en el *Fedro*. El escritor, en cambio, nace al mismo tiempo que el texto: no tiene una existencia que lo preceda o lo exceda, y todo texto está escrito eternamente aquí y ahora.

**El texto como tejido de citas.** Un texto, dice Barthes, no es una línea de palabras que libera un sentido único, el "mensaje" de un Autor-Dios, sino un espacio de múltiples dimensiones en el que se casan y se oponen escrituras variadas, ninguna de las cuales es original. El texto es un tejido de citas, provenientes de los mil focos de la cultura. El escritor solo puede imitar un gesto siempre anterior, nunca original; su único poder es mezclar las escrituras.

**El nacimiento del lector.** Si el texto es un tejido de citas, ¿dónde se reúne su multiplicidad? No en el autor, responde Barthes, sino en el **lector**. El lector es el espacio en el que se inscriben todas las citas de las que está hecho un texto, sin que ninguna se pierda; la unidad de un texto no está en su origen, sino en su destino. Y termina con la frase que se volvió consigna: el nacimiento del lector debe pagarse con la muerte del Autor.

**Preguntas guía.**

1. ¿Por qué Barthes dice que el autor es un personaje "moderno"? ¿Cómo se leían los textos antes?
2. Explica la diferencia entre autor y escritor. ¿Qué tiene que ver con la imagen del padre y el hijo?
3. ¿Qué quiere decir que el texto es un "tejido de citas"? ¿Es literalmente cierto?
4. ¿Por qué la unidad del texto estaría en su destino y no en su origen?
5. Barthes escribe "Autor" con mayúscula al final. ¿Qué indica esa mayúscula?

**Comentario.** El argumento tiene una parte histórica y una parte teórica. La histórica dice que la figura del autor como fuente y propietario del sentido es reciente. Es en buena parte cierta: en la Edad Media, muchos textos circulaban sin nombre o con nombres de autoridades atribuidos sin mucho cuidado, y la idea de que un libro expresa la personalidad única de quien lo escribe se consolida en el Renacimiento y sobre todo con el Romanticismo. El derecho de autor, que hace del escritor el propietario de su texto, nace en el siglo XVIII.

La parte teórica junta todo lo que vimos en los módulos anteriores. De Saussure, que el sentido está en el sistema y no en el hablante. De Lacan y de Freud, que el sujeto no es dueño de lo que dice. De Derrida, que la escritura funciona en ausencia de su autor y que no hay un origen pleno. Barthes saca de ahí una consecuencia para la crítica literaria: si el autor no es el origen del sentido, buscar el sentido en el autor es buscar en el lugar equivocado.

La mayúscula de "Autor" es importante. Barthes no mata a los escritores de carne y hueso, ni niega que Balzac haya escrito *Sarrasine*. Mata a una figura: el Autor como Dios del texto, el que garantiza su sentido único y verdadero, como Dios garantiza el sentido del mundo. La frase del ensayo es casi teológica: rechazar el sentido único del texto es, dice Barthes, una actividad que se podría llamar contrateológica, porque rechazar detener el sentido es, en el fondo, rechazar a Dios y a sus hipóstasis, la razón, la ciencia, la ley. La muerte del autor es una versión literaria de la muerte de Dios de Nietzsche.

## 5. El argumento, paso a paso

- P1. El sentido de las palabras depende de su lugar en un sistema que el que escribe no inventó ni controla.
- P2. Un texto escrito funciona en ausencia de quien lo escribió, y no lleva consigo su voz para confirmarlo.
- P3. Todo texto está hecho de palabras, frases y formas que vienen de otros textos: es un tejido de citas.
- C1. Por lo tanto, la intención del que escribe no puede fijar el sentido del texto.
- P4. Las múltiples dimensiones de un texto se reúnen en el acto de leerlo.
- C2. Por lo tanto, el lugar del sentido es el lector, no el autor.

C1 se sigue de P1 a P3 si se entiende "fijar" como "determinar por completo". Si se entiende como "contribuir a determinar", la conclusión es más débil y casi nadie la discute. Lo mismo pasa con C2: decir que el lector participa en el sentido es razonable; decir que el sentido está solo en el lector es mucho más fuerte, y Barthes oscila entre las dos versiones.

## 6. La tradición de la falacia intencional

Barthes no fue el primero en desconfiar del autor. En 1946, dos críticos estadounidenses, William Wimsatt y Monroe Beardsley, publicaron un artículo titulado "La falacia intencional", en el que sostenían que el diseño o la intención del autor no está disponible ni es deseable como criterio para juzgar el éxito de una obra literaria. Su argumento era más modesto que el de Barthes: el poema es un objeto público, hecho de lenguaje, y lo que dice se juzga por el lenguaje del poema, no por lo que el poeta haya declarado en cartas o entrevistas. Si la intención se logró, está en el poema; si no se logró, el poema no la expresa, y la declaración del poeta no la agrega. Esta posición fue central en la llamada **Nueva Crítica** estadounidense, que enseñó durante décadas a leer los poemas "en sí mismos".

La diferencia con Barthes es importante. Wimsatt y Beardsley querían liberar al poema del autor para estudiarlo como un objeto autónomo, con un sentido que el buen crítico puede determinar. Barthes quería liberar al texto del autor para abrirlo a la pluralidad de sentidos que el lector produce. Para los primeros, la muerte del autor da lugar a la crítica objetiva; para el segundo, al juego del lector.

## 7. Ejemplo en Python sin dependencias

El programa toma la frase de *Sarrasine* en francés y una lista de indicios que el texto ofrece sobre quién habla: la escena, una palabra evaluativa, el artículo genérico, el estereotipo, la posición del narrador, la firma del libro. Cada indicio apoya a una o dos de las cinco voces que propone Barthes. Después cuenta los indicios de cada voz. Los indicios y sus asignaciones son una lectura propuesta en esta clase a partir de Barthes, no un dato objetivo: el ejercicio es ver qué pasa cuando se intenta decidir con ellos.

```python
"""Módulo 04, clase 01: ¿quién habla? La frase de Sarrasine y sus posibles voces."""
from collections import Counter

frase = ("C'était la femme avec ses peurs soudaines, ses caprices sans raison, ses troubles "
         "instinctifs, ses audaces sans causes, ses bravades et sa délicieuse finesse de sentiment.")

# Indicios que el texto ofrece, y a qué "voz" apoya cada uno (lectura de esta clase, a partir de Barthes).
indicios = {
    "la escena: Sarrasine mira a Zambinella en el teatro": ["el personaje"],
    "'délicieuse': alguien que desea y se deja encantar": ["el personaje", "el individuo Balzac"],
    "'la femme': artículo genérico, habla de todas las mujeres": ["la sabiduría común", "la psicología de la época"],
    "lista de rasgos 'sin razón' y 'sin causa': estereotipo de época": ["la psicología de la época", "la sabiduría común"],
    "el narrador cuenta la historia años después": ["el autor Balzac"],
    "la frase está escrita en una novela firmada 'Balzac'": ["el autor Balzac", "el individuo Balzac"],
}
votos = Counter(v for vs in indicios.values() for v in vs)
print("frase:", frase, "\n")
for voz, n in votos.most_common():
    print(f"  {voz:26s} {n} indicios")
maximo = max(votos.values())
print("\nvoces empatadas en primer lugar:", [v for v, n in votos.items() if n == maximo])

# El giro del relato: Zambinella es un castrado, no una mujer.
# La frase afirma algo de "la mujer" a propósito de alguien que no lo es.
print("¿El referente de la frase es una mujer? No. ¿Deja de tener sentido la frase? Tampoco.")

# Salida:
# frase: C'était la femme avec ses peurs soudaines, ses caprices sans raison, ses troubles instinctifs, ses audaces sans causes, ses bravades et sa délicieuse finesse de sentiment. 
#
#   el personaje               2 indicios
#   el individuo Balzac        2 indicios
#   la sabiduría común         2 indicios
#   la psicología de la época  2 indicios
#   el autor Balzac            2 indicios
#
# voces empatadas en primer lugar: ['el personaje', 'el individuo Balzac', 'la sabiduría común', 'la psicología de la época', 'el autor Balzac']
# ¿El referente de la frase es una mujer? No. ¿Deja de tener sentido la frase? Tampoco.
```

**Cómo leer la salida.** Las cinco voces quedan empatadas, con dos indicios cada una. Esto no es un truco del programa: cada indicio razonable apoya más de una voz, y ninguno es exclusivo de una sola. La firma "Balzac" apoya al autor, pero también al individuo. El artículo genérico apoya a la sabiduría común y a la psicología de la época, pero no distingue entre ellas. La escena apoya al personaje, pero el narrador la cuenta. Un lector puede inclinarse por una voz, pero lo hará con argumentos que van más allá de la frase.

La última línea recuerda el giro del cuento. La frase habla de "la mujer" a propósito de alguien que no es una mujer, y sin embargo no pierde su sentido: al contrario, gana uno nuevo, el de la ilusión de Sarrasine y el de la feminidad como algo que se atribuye y no algo que se tiene. El referente falla, y el sentido se multiplica.

**Lo que el ejemplo no muestra.** Si yo hubiera elegido otros indicios, o los hubiera pesado distinto, el empate se rompería. Un crítico intencionalista diría que eso es justamente lo que hace un buen lector: pesar los indicios y decidir. Barthes diría que el peso que se da a cada indicio lo pone el lector, y que por eso el sentido está en el lector. El programa muestra la estructura del problema, no su solución.

## 8. Objeciones y límites

**La defensa de la intención.** En *Validez en la interpretación* (1967), el mismo año que el ensayo de Barthes, el crítico estadounidense E. D. Hirsch defendió que la intención del autor es el único criterio que permite distinguir una interpretación válida de una inválida. Hirsch distinguió el **sentido** de un texto, lo que el autor quiso decir, que es fijo, de su **significación**, la relación de ese sentido con otras cosas, como el lector, la época o el contexto actual, que cambia. Un lector moderno puede encontrar en un poema significaciones que el autor no previó, pero el sentido sigue siendo el del autor. Sin ese ancla, dice Hirsch, no hay manera de decir que una lectura es errónea, y la interpretación se vuelve arbitraria.

**El argumento del lenguaje privado.** Una respuesta a Hirsch es que la intención del autor solo es accesible a través del texto y de otros documentos, que también hay que interpretar. Si solo conocemos la intención por el texto, apelar a la intención para interpretar el texto es circular. Hirsch responde que la intención es una hipótesis que el intérprete reconstruye, y que unas reconstrucciones son más probables que otras.

**El autor como garante de responsabilidad.** Fuera de la literatura, la muerte del autor tiene consecuencias inquietantes. En un contrato, en una ley, en una promesa o en una amenaza, lo que el autor quiso decir importa mucho, y nadie aceptaría que el sentido de un contrato sea el que cada lector produce. Barthes hablaba de la literatura y del "texto" en un sentido particular, pero su consigna se aplicó a veces sin esa precaución.

**La paradoja de la firma.** "La muerte del autor" está firmado por Roland Barthes, y se lee y se cita como un texto de Barthes. Su autor se volvió más famoso por anunciar la muerte del autor. Esta paradoja no refuta la tesis, pero muestra que la figura del autor tiene funciones, de atribución, de prestigio, de clasificación, que no desaparecen por decreto. Foucault, en la clase 04 de este módulo, partirá exactamente de ahí.

## 9. Ejercicios

1. Elige un poema o una canción que conozcas bien. Escribe lo que crees que "quiso decir el autor" y después una lectura que el autor probablemente no previó. ¿Es ilegítima la segunda?
2. Reescribe la frase de *Sarrasine* tres veces, de modo que en cada versión quede claro quién habla: el personaje, el narrador irónico y la sabiduría de la época.
3. Explica la diferencia entre la muerte del autor de Barthes y la falacia intencional de Wimsatt y Beardsley.
4. Explica la distinción de Hirsch entre sentido y significación con un ejemplo.
5. ¿Por qué Barthes llama a su posición "contrateológica"? Relaciónalo con Nietzsche.
6. Modifica el programa: agrega un indicio que apoye solo al personaje, por ejemplo, que la frase siga a una descripción de su mirada. ¿Qué cambia? ¿Basta un indicio para decidir?
7. Modifica el programa: asigna un peso distinto a cada indicio. ¿Quién decide los pesos?
8. **Sobre las objeciones.** ¿En qué tipos de textos te parece que la intención del autor debe tener la última palabra? ¿En cuáles no?
9. **Sobre la lectura 2.** ¿Qué tienen en común la "desaparición elocutoria del poeta" de Mallarmé y el sujeto descentrado del postestructuralismo?
10. **Para pensar con la computación.** Si un modelo de lenguaje escribe un poema, ¿quién es el autor? ¿Tiene sentido preguntar qué "quiso decir"?

## 10. Respuestas razonadas

1. Respuesta abierta. Una lectura no prevista es legítima si se apoya en el texto: en sus palabras, sus imágenes, su estructura. Es dudosa si solo se apoya en asociaciones del lector que el texto no sostiene. La diferencia entre las dos no la decide el autor, sino la calidad de los argumentos que la lectura ofrece.
2. Personaje: "Sarrasine pensó que era la mujer misma, con sus miedos repentinos...". Narrador irónico: "Él creyó ver en ella a la mujer, con todos los rasgos que se atribuyen a las mujeres, sin sospechar...". Sabiduría de la época: "Como todo el mundo sabe, la mujer tiene miedos repentinos, caprichos sin razón...". Cada versión fija una voz y, al hacerlo, pierde la ambigüedad de la original.
3. Wimsatt y Beardsley excluyen la intención del autor como criterio de juicio, pero mantienen que el poema tiene un sentido que el crítico puede determinar en el lenguaje del poema. Barthes excluye la intención y, además, niega que haya un sentido único: el texto es plural y su unidad está en el lector.
4. Un poema del siglo XVII sobre la brevedad de la vida tiene un sentido, lo que el poeta quiso decir sobre la muerte en su contexto religioso. Leído hoy, en una época de esperanzas tecnológicas sobre la prolongación de la vida, adquiere una significación nueva, que el poeta no podía prever. Para Hirsch, la significación cambia; el sentido no.
5. Porque el Autor, como fuente única del sentido, cumple en la crítica el papel que Dios cumple en la teología: garantiza que hay un sentido verdadero y único. Rechazar al Autor es rechazar esa garantía, como Nietzsche, al anunciar la muerte de Dios, rechazaba la garantía de un sentido del mundo.
6. Con un indicio exclusivo del personaje, este pasa a tener tres indicios y gana. Pero la decisión depende de que ese indicio se lea como exclusivo; un lector podría decir que la descripción de la mirada la hace el narrador, y entonces apoyaría a dos voces. Un solo indicio basta para romper el empate, no para cerrar la discusión.
7. Los decide el lector, o el programador, que en este caso es un lector. Los pesos expresan qué tipo de evidencia se considera más importante: la escena, la firma, la gramática. Esa elección no está en la frase. Es la tesis de Barthes de que la unidad del texto la hace el lector.
8. En los contratos, las leyes, las instrucciones médicas y los mensajes personales, la intención tiene un peso decisivo, porque esos textos sirven para coordinar acciones y asignar responsabilidades. En la poesía, la novela o los mitos, la pluralidad de lecturas es parte de su valor, y la intención es un dato más.
9. Los dos niegan que el sentido nazca de un yo que lo controla. En Mallarmé, las palabras toman la iniciativa; en el postestructuralismo, el lenguaje, el inconsciente o las estructuras sociales hablan a través del sujeto. La diferencia es que Mallarmé lo propone como un programa poético, una decisión del poeta, y el postestructuralismo lo presenta como una condición de todo discurso.
10. El autor podría ser el modelo, la empresa que lo entrenó, la persona que escribió la instrucción o los millones de autores cuyos textos están en los datos de entrenamiento. Preguntar qué "quiso decir" el modelo es difícil, porque no está claro que tenga intenciones. Pero el poema puede tener sentido para sus lectores igual. Es casi un experimento de laboratorio de la muerte del autor: un texto con sentido y sin autor en el sentido tradicional. Volveremos a esto en la clase 04.

## 11. Conexión con el resto del curso

Barthes dijo que el texto es un tejido de citas. La siguiente clase toma esa frase al pie de la letra, con Julia Kristeva, que la convirtió en una teoría, la intertextualidad, y con tres textos de dominio público que la anticiparon: el prólogo del *Quijote*, un ensayo de Montaigne y los *Poemas* de Lautréamont.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Balzac, *Sarrasine*, en Project Gutenberg](https://www.gutenberg.org/ebooks/1826) — traducción inglesa del cuento completo (inglés).
- [Balzac, *Sarrasine*, texto francés en PDF](https://archives.ecole-alsacienne.org/CDI/pdf/1400/14028_BALZ.pdf) — edición escolar del texto original (francés).

**Para leer después**

- Roland Barthes, "La muerte del autor", en *El susurro del lenguaje* (Paidós) — el ensayo completo, de unas seis páginas.
- E. D. Hirsch, *Validity in Interpretation* (Yale University Press, 1967) — la defensa de la intención del autor (inglés).
- William Wimsatt y Monroe Beardsley, "The Intentional Fallacy", *The Sewanee Review* 54 (1946) — el artículo de la falacia intencional (inglés).
