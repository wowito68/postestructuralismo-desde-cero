---
title: "02 · Barthes: el signo, el mito y la cultura de masas"
layout: default
nav_order: 2
permalink: /estructuralismo/barthes-mitologias/
parent: "02 · El estructuralismo y su crisis"
---
# 02 · Barthes: el signo, el mito y la cultura de masas

**Duración sugerida:** 3 horas, repartidas en dos sesiones.

**Requisitos previos:** la clase 01 del módulo 01, sobre Saussure, y la clase 03, sobre Marx y la ideología. Para el código basta saber leer diccionarios y funciones de Python.

**Herramientas:** papel y lápiz; una revista, un anuncio o una red social a mano para los ejercicios; Python recomendado.

## Cómo leer esta clase

Esta clase presenta a Roland Barthes (1915 a 1980), el autor que llevó la semiología de Saussure de la universidad a la vida cotidiana: la publicidad, la comida, los autos, el deporte, las fotografías de revista. Sus obras tienen derechos de autor vigentes, así que las **lecturas guiadas** resumen sus argumentos con mis palabras y citan solo frases breves. Para comparar, la clase abre con una lectura de dominio público de Charles S. Peirce, el otro fundador de la teoría de los signos, traducida por mí desde el inglés.

Barthes es un autor de transición. Empezó como estructuralista, con la ambición de una ciencia de los signos, y terminó como uno de los principales autores del postestructuralismo, interesado en el placer de la lectura y en la muerte del autor. Esta clase se ocupa de su primera etapa; el módulo 04 volverá sobre la segunda.

## Qué aprenderás

- Comparar la teoría del signo de Saussure con la de Peirce, y distinguir **ícono**, **índice** y **símbolo**.
- Explicar qué entiende Barthes por **mito**: un sistema de signos segundo que toma un signo completo como significante.
- Analizar con el esquema de Barthes una imagen de prensa o un anuncio.
- Distinguir **denotación** y **connotación**, y las funciones de **anclaje** y **relevo** del texto en una imagen.
- Explicar la tesis de que el mito "transforma la historia en naturaleza" y su relación con la ideología de Marx.
- Comprobar con un programa que un mito es un signo apilado sobre otro, y que las connotaciones se refuerzan cuando varios elementos las sostienen.
- Discutir los límites del método: quién decide qué connota una imagen y qué hacen los lectores reales.

## 1. Intuición: una botella de vino

Piensa en una botella de vino en una mesa. Literalmente, es un recipiente de vidrio con una bebida alcohólica hecha de uva fermentada. Pero en una película, en un anuncio o en una cena con amigos, significa mucho más: celebración, sofisticación, tradición, quizá Francia o Italia, quizá un estilo de vida. Nadie dice esas cosas en voz alta, y sin embargo todos las entienden.

Barthes llamó a este segundo nivel de sentido **mito**. No en el sentido de una historia de dioses y héroes, como el mito de Edipo de la clase anterior, sino en el de un mensaje que se monta sobre otro y que parece natural. El vino no "dice" que es sofisticado; simplemente lo parece, como si la sofisticación fuera una propiedad de la uva fermentada. La tarea del **mitólogo**, como Barthes se llamó a sí mismo, es mostrar que esa naturalidad es una construcción, y preguntar a quién sirve.

## 2. Lectura 1: Peirce y los tres tipos de signos

**Contexto.** Casi al mismo tiempo que Saussure, y sin conocerlo, el filósofo y lógico estadounidense Charles Sanders Peirce (1839 a 1914) desarrolló una teoría general de los signos a la que llamó **semiótica**. Peirce publicó poco y dejó miles de páginas de manuscritos. En 1894 escribió un texto breve y claro, "¿Qué es un signo?", que empieza clasificando los signos según su relación con lo que representan.

> Hay tres tipos de signos. En primer lugar, hay semejanzas, o **íconos**, que sirven para transmitir ideas de las cosas que representan simplemente imitándolas. En segundo lugar, hay indicaciones, o **índices**, que muestran algo sobre las cosas porque están físicamente conectados con ellas. Así es un poste indicador, que señala el camino que hay que tomar, o un pronombre relativo, que se coloca justo después del nombre de la cosa que se quiere designar, o una exclamación vocativa, como "¡Eh, usted!", que actúa sobre los nervios de la persona a quien se dirige y fuerza su atención. En tercer lugar, hay **símbolos**, o signos generales, que se han asociado con sus significados por el uso. Así son la mayoría de las palabras, y las frases, y los discursos, y los libros, y las bibliotecas.
>
> — Peirce, "¿Qué es un signo?" (1894), §1 (traducción propia)

**Preguntas guía.**

1. Clasifica estos signos en íconos, índices o símbolos: un retrato, el humo que indica fuego, una huella en la arena, la palabra "árbol", un semáforo, un emoji de cara sonriente, un mapa.
2. ¿Qué tipo de signo es el signo de Saussure? ¿Qué tipos deja fuera su teoría?
3. ¿Por qué un pronombre relativo es un índice y no un símbolo, según Peirce?
4. Una fotografía, ¿es un ícono o un índice?

**Comentario.** La clasificación de Peirce muestra un límite de la teoría de Saussure. El signo lingüístico de Saussure, arbitrario e inmotivado, corresponde a lo que Peirce llama símbolo: un signo cuya relación con lo que representa se debe al uso, a la convención. Pero hay otros signos que no son arbitrarios. Un ícono se parece a lo que representa, como un retrato o un mapa. Un índice está causalmente conectado con lo que indica, como el humo con el fuego o la huella con el pie que la dejó. La semiología de Saussure, modelada sobre la lengua, tiende a tratar todos los signos como símbolos; Peirce recuerda que no todos lo son.

La fotografía es un caso fascinante, y Barthes lo discutirá toda su vida. Es un ícono, porque se parece a lo fotografiado, pero también un índice, porque es la huella física de la luz que rebotó en el objeto. Por eso una fotografía parece no ser un signo, sino la cosa misma: parece natural, sin código. Barthes sostendrá que justamente esa apariencia de naturalidad hace de la fotografía el soporte ideal del mito.

Hay un segundo rasgo de Peirce que conviene anotar, aunque no aparezca en este párrafo. Para Peirce, todo signo tiene tres términos: el signo mismo, el objeto que representa y el **interpretante**, el efecto que produce en una mente, que es a su vez otro signo. Ese nuevo signo tiene su propio interpretante, que es otro signo, y así sucesivamente. La semiosis, el proceso de los signos, es en principio ilimitada. Derrida citará a Peirce en *De la gramatología* (1967) como un autor que, sin proponérselo, mostró que no hay un significado final que detenga la cadena de los signos.

## 3. Barthes y las *Mitologías*

Entre 1954 y 1956, Barthes publicó cada mes, en la revista *Les Lettres nouvelles*, un texto breve sobre algún aspecto de la cultura francesa de la época: la lucha libre, el vino y la leche, el bistec con papas fritas, la cara de Greta Garbo, los detergentes, el plástico, la nueva Citroën, el cerebro de Einstein, una exposición de fotografía titulada "La gran familia de los hombres". En 1957 los reunió en un libro, *Mitologías*, al que agregó un ensayo teórico largo, "El mito, hoy".

Los textos breves son el corazón del libro y la mejor puerta de entrada. Resumo tres.

**La lucha libre.** En "El mundo del catch", Barthes sostiene que la lucha libre no es un deporte, sino un espectáculo, más cercano al teatro griego que al boxeo. Al público no le importa quién gana, sino que cada gesto signifique con claridad: el villano tiene que parecer villano, el sufrimiento tiene que exhibirse, la justicia tiene que cumplirse de manera visible. La lucha libre es un sistema de signos excesivamente legible, y por eso gusta.

**El vino.** En "El vino y la leche", Barthes muestra que en la Francia de los años cincuenta el vino es una "bebida tótem", un signo de pertenencia nacional: beber vino es ser francés, y no beberlo, sospechoso. Ese signo oculta, dice, que el vino es también una industria, con sus propietarios y sus trabajadores, y que su producción en Argelia, entonces colonia francesa, se hacía sobre tierras quitadas a los argelinos.

**El cerebro de Einstein.** En "El cerebro de Einstein", Barthes observa que la prensa trataba el cerebro del físico como un objeto mítico, una máquina prodigiosa que se podía pesar y estudiar. El mito hace del genio algo a la vez material y mágico: una máquina que produce verdades, y al mismo tiempo un misterio, el de la fórmula del universo que solo él conocía.

En los tres casos, el procedimiento es el mismo: tomar algo que parece obvio, natural o insignificante, mostrar que funciona como un sistema de signos, y preguntar qué esconde esa naturalidad. Barthes dice en el prefacio que lo movía la impaciencia ante la manera en que los diarios, el arte y el sentido común confundían constantemente la naturaleza y la historia.

## 4. Lectura guiada 1: "El mito, hoy"

**La tesis central.** En el ensayo teórico, Barthes define el mito como un **sistema semiológico segundo**. Parte del esquema de Saussure: un signo es la unión de un significante y un significado. El mito toma un signo completo de un primer sistema, la lengua o la imagen, y lo usa como significante de un segundo sistema. El signo del primer nivel se convierte en la forma del segundo.

Barthes propone un vocabulario para no confundir los niveles. En el mito, el significante se llama **forma**, el significado se llama **concepto**, y la unión de los dos, que en la lengua se llama signo, se llama **significación**.

**El ejemplo del soldado.** Barthes cuenta que, en una peluquería, le ofrecieron un número de la revista *Paris-Match*. En la portada, un joven soldado negro, con uniforme francés, hacía el saludo militar con los ojos levantados, probablemente hacia una bandera. Era 1955, en plena guerra de Argelia. En el primer nivel, la foto significa exactamente eso: un soldado negro saluda. En el segundo, dice Barthes, significa que Francia es un gran imperio, que todos sus hijos, sin distinción de color, la sirven fielmente, y que no hay mejor respuesta a los detractores de un supuesto colonialismo que el celo de ese joven al servir a sus supuestos opresores.

Lo decisivo es cómo se relacionan los dos niveles. El mito no oculta el primer sentido, el soldado que saluda; lo necesita. Pero lo vacía: la historia concreta de ese joven, quién es, de dónde viene, por qué lleva ese uniforme, desaparece, y la foto queda como un ejemplo, casi un decorado, al servicio del concepto. Y a la vez el primer sentido le sirve al mito de **coartada**: si alguien acusa a la revista de propaganda, se puede responder que la foto solo muestra a un soldado saludando, que es un hecho. El mito está siempre a la vez presente y ausente, dice Barthes; juega todo el tiempo entre el sentido literal y el concepto, y por eso es tan difícil de atrapar.

**La función del mito.** Barthes resume la función del mito en una fórmula: el mito transforma la historia en naturaleza. El imperio colonial es un hecho histórico, producto de conquistas y de intereses. El mito lo presenta como algo natural, como la armonía evidente de una gran familia. Y por eso Barthes llama al mito un **habla despolitizada**: no porque no tenga política, sino porque borra el carácter político de lo que dice, y lo convierte en un hecho que no se discute.

**Tres maneras de leer.** Barthes distingue tres lectores posibles del mito. El **productor** del mito, por ejemplo el editor de la revista, parte del concepto y busca una forma para él: quiere mostrar la imperialidad francesa y elige esa foto. El **mitólogo** separa la forma del concepto y ve la deformación: descifra el mito, lo desmonta. El **lector** común, en cambio, recibe el mito como un todo: no ve una foto elegida para ilustrar un concepto, sino un hecho que habla por sí mismo. Para él, el mito no es un mensaje, sino una evidencia. Ese tercer lector es el que el mito necesita.

**Preguntas guía.**

1. Dibuja el esquema de dos niveles para la portada de *Paris-Match*: ¿qué es el significante, el significado y el signo del primer nivel? ¿Y la forma, el concepto y la significación del segundo?
2. ¿Por qué el mito necesita el primer sentido, en vez de simplemente reemplazarlo?
3. Explica con tus palabras qué es una "coartada" y por qué el sentido literal sirve de coartada al mito.
4. ¿Qué relación hay entre "transformar la historia en naturaleza" y el concepto de ideología de Marx, de la clase 03 del módulo 01?
5. ¿Es el mitólogo un lector privilegiado? ¿Desde dónde lee?

**Comentario.** El esquema de los dos niveles es la contribución más duradera de Barthes y la más usada en los estudios de medios y de publicidad. Su fuerza está en explicar algo que la teoría de la propaganda no explicaba bien: por qué los mensajes ideológicos más eficaces no son los que mienten, sino los que dicen la verdad. La foto del soldado no es falsa. Es justamente su verdad literal lo que hace creíble el concepto que transporta.

La relación con Marx es directa, y Barthes no la oculta: el mito es una forma de ideología, y el mitólogo hace la crítica de la ideología con las herramientas de Saussure. "Transformar la historia en naturaleza" es casi la misma fórmula que vimos para la ideología: presentar como natural lo que es histórico. Y Barthes agrega, como Marx con el fetichismo, que esta operación beneficia a alguien: en la Francia de los años cincuenta, a lo que él llama la burguesía, que se presenta a sí misma no como una clase con intereses, sino como la naturaleza humana en general.

La pregunta por el lugar del mitólogo es la que el propio Barthes dejó abierta, y es la que abre la puerta al postestructuralismo. Al final del ensayo reconoce que el mitólogo está aislado: denuncia los mitos de su sociedad, pero vive en ella, habla su lengua y consume sus objetos. No puede salir del lenguaje para mirarlo desde fuera. Si todo habla es susceptible de volverse mito, también la del mitólogo. En los años siguientes, Barthes abandonará la ambición de una ciencia de los mitos y se interesará por la manera en que los textos se resisten a ser descifrados.

## 5. Denotación y connotación

En los años sesenta, Barthes reformuló el esquema del mito con dos términos del lingüista danés Louis Hjelmslev: **denotación** y **connotación**. La denotación es el sentido literal de un signo; la connotación, el sentido segundo que se apoya en el primero. La estructura es la misma que la del mito: un signo denotado se convierte en significante de un significado connotado.

**La retórica de la imagen.** En un artículo de 1964, "Retórica de la imagen", Barthes aplicó estos términos a un anuncio de la marca de pastas Panzani. La imagen muestra unos paquetes de pasta, una lata de salsa, un sobre de queso rallado, tomates, cebollas, pimientos y un hongo, que salen de una bolsa de red entreabierta, sobre un fondo rojo. Barthes distingue tres mensajes.

- El **mensaje lingüístico**: el nombre de la marca y las etiquetas, que en francés suenan italianos.
- El **mensaje icónico denotado**: lo que la foto muestra literalmente, unos objetos reconocibles.
- El **mensaje icónico connotado**: lo que esos objetos sugieren. La bolsa entreabierta connota la vuelta del mercado y, con ella, la frescura de los productos y la cocina casera. Los colores verde, blanco y rojo connotan la **italianidad**, una palabra que Barthes inventa para nombrar no Italia, sino la idea de Italia que tiene un consumidor francés. La reunión de productos distintos connota un servicio culinario completo. Y la composición recuerda las naturalezas muertas de la pintura.

**Anclaje y relevo.** Barthes añade una observación sobre la relación entre el texto y la imagen. Una imagen es **polisémica**: puede connotar muchas cosas distintas. El texto que la acompaña cumple a menudo una función de **anclaje**: elige, entre los sentidos posibles, el que el lector debe retener, y descarta los otros. En un pie de foto o en un eslogan, el texto dirige la lectura. En otros casos, como en un cómic, el texto y la imagen se complementan y avanzan juntos la historia; Barthes llama a esa función **relevo**.

## 6. El argumento de Barthes, paso a paso

- P1. Todo signo completo, la unión de un significante y un significado, puede usarse como significante de un segundo sistema.
- P2. Cuando esto ocurre, el primer sentido se conserva pero se vacía: deja de importar por su historia concreta y pasa a servir de ejemplo de un concepto.
- P3. El primer sentido sirve además de coartada: si se cuestiona el concepto, se puede apelar a la literalidad del primer nivel.
- P4. El lector que recibe el mito como un todo no ve un concepto transmitido, sino un hecho evidente.
- C. Por lo tanto, el mito presenta como natural un concepto histórico, y lo protege de la discusión.

El argumento es válido y sus premisas son plausibles. Lo que queda abierto es empírico: ¿los lectores reales reciben los mitos como Barthes dice? Volveremos a esto en las objeciones.

## 7. Ejemplo en Python sin dependencias

El programa modela el mito como un signo cuyo significante es otro signo, y cuenta los niveles. Después implementa las tres lecturas de Barthes: la del productor, la del mitólogo y la del consumidor. El concepto de la foto es una paráfrasis mía del que Barthes describe, no una cita. Por último, toma los elementos del anuncio de pastas analizado en "Retórica de la imagen", según el resumen de la sección 5, y cuenta cuántos elementos sostienen cada connotación.

```python
"""Módulo 02, clase 02: el mito como sistema semiológico segundo (Barthes)."""
from collections import Counter

def signo(significante, significado):
    return {"significante": significante, "significado": significado}

def nivel(s):
    """Cuántos sistemas de signos están apilados en s."""
    return 1 + (nivel(s["significante"]) if isinstance(s["significante"], dict) else 0)

# 1. Lengua: una foto y lo que muestra (sentido literal o denotación).
foto = signo("manchas de color en la portada de una revista",
             "un soldado joven, de uniforme, saluda mirando hacia arriba")
# 2. Mito: el signo entero se vuelve significante de un concepto nuevo.
mito = signo(foto, "el imperio es una gran familia a la que todos sirven con gusto")

print("niveles del mito:", nivel(mito))
print("significante del mito = signo completo:", mito["significante"]["significado"])

# Barthes distingue tres maneras de leer un mito.
def leer(m, lector):
    sentido, concepto = m["significante"]["significado"], m["significado"]
    if lector == "productor":   # parte del concepto y busca una forma para él
        return f"para ilustrar que {concepto}, elijo esta foto"
    if lector == "mitólogo":    # separa el sentido de la forma y ve la deformación
        return f"la foto de '{sentido}' se usa como coartada de que {concepto}"
    if lector == "consumidor":  # recibe el concepto como un hecho de la naturaleza
        return f"basta mirar: {concepto}"

for lector in ("productor", "mitólogo", "consumidor"):
    print(f"{lector:10s} ->", leer(mito, lector))

# 3. Connotación en un anuncio (inspirado en el análisis de Barthes de un anuncio de pastas).
anuncio = {
    "bolsa de red entreabierta": ["vuelta del mercado", "frescura"],
    "tomates y pimientos": ["frescura", "italianidad"],
    "colores verde, blanco y rojo": ["italianidad"],
    "paquetes de pasta y lata de salsa": ["servicio culinario completo"],
    "composición de objetos sobre fondo liso": ["naturaleza muerta", "arte"],
    "nombre de la marca": ["italianidad"],
}
connotados = Counter(c for cs in anuncio.values() for c in cs)
print("\nconnotaciones y cuántos elementos las sostienen:")
for c, n in connotados.most_common():
    print(f"  {c:30s} {n}")

# Salida:
# niveles del mito: 2
# significante del mito = signo completo: un soldado joven, de uniforme, saluda mirando hacia arriba
# productor  -> para ilustrar que el imperio es una gran familia a la que todos sirven con gusto, elijo esta foto
# mitólogo   -> la foto de 'un soldado joven, de uniforme, saluda mirando hacia arriba' se usa como coartada de que el imperio es una gran familia a la que todos sirven con gusto
# consumidor -> basta mirar: el imperio es una gran familia a la que todos sirven con gusto
#
# connotaciones y cuántos elementos las sostienen:
#   italianidad                    3
#   frescura                       2
#   vuelta del mercado             1
#   servicio culinario completo    1
#   naturaleza muerta              1
#   arte                           1
```

**Cómo leer la salida.** El mito tiene dos niveles, y su significante es el signo completo del primer nivel, con su sentido literal intacto: "un soldado joven, de uniforme, saluda mirando hacia arriba". Las tres lecturas muestran que el mismo mito se lee de tres maneras según la posición del lector. El productor va del concepto a la forma; el mitólogo separa los dos y ve la coartada; el consumidor recibe el concepto como una evidencia, "basta mirar". El código del consumidor es el más corto, y no es casual: el mito funciona mejor cuanto menos se nota.

La tabla de connotaciones muestra algo que Barthes dice de pasada: las connotaciones más fuertes de un anuncio no dependen de un solo elemento, sino de varios que se refuerzan. La italianidad está sostenida por los colores, por los tomates y pimientos y por el nombre de la marca; la frescura, por la bolsa y por los vegetales. Una connotación que depende de un solo elemento es frágil; una que se repite en tres se vuelve evidente.

**Lo que el ejemplo no muestra.** Las connotaciones del programa las escribí yo, siguiendo a Barthes. Un programa no puede "leer" connotaciones en una imagen sin que alguien le diga cuáles son, del mismo modo que el mitólogo no las encuentra escritas en la foto. Las connotaciones dependen de un código cultural compartido, y ese código no está en el anuncio, sino en sus lectores. Esta es la objeción principal al método de Barthes.

## 8. Objeciones y límites

**¿Quién decide qué connota una imagen?** El análisis de Barthes depende de su propia competencia cultural: sabe qué significa el vino para un francés de los años cincuenta porque es uno de ellos. Pero eso hace que su lectura sea difícil de contrastar. Otro mitólogo podría leer la misma imagen de otra manera, y no hay un procedimiento que decida entre los dos.

**Los lectores reales.** La investigación sobre la recepción de los medios, a partir de los años setenta, mostró que los lectores no son tan pasivos como el "consumidor" de Barthes. El sociólogo Stuart Hall, en un texto de 1973 sobre la codificación y la decodificación de la televisión, distinguió tres maneras de leer un mensaje: la lectura **dominante**, que acepta el sentido preferido; la **negociada**, que lo acepta en general pero lo discute en los detalles; y la **oposicional**, que lo rechaza. Un lector argelino de 1955 probablemente no leía la portada de *Paris-Match* como Barthes temía que la leyera el francés medio.

**La posición del mitólogo.** Si toda habla puede volverse mito, ¿por qué la del mitólogo no? Barthes lo reconoció, y en parte por eso abandonó el proyecto de una ciencia de los mitos. Pero la objeción pesa sobre todo el programa de la crítica de la ideología: el crítico supone que ve lo que los demás no ven, y no siempre justifica ese privilegio.

**El imperialismo de la semiología.** Saussure había presentado la lingüística como una parte de la semiología. Barthes, en *Elementos de semiología* (1964), propuso invertir la relación: toda semiología sería una parte de la lingüística, porque los otros sistemas de signos, la ropa, la comida, los autos, solo significan cuando se los nombra. La tesis es discutible, y muchos semiólogos posteriores, siguiendo a Peirce, defendieron que las imágenes y los gestos tienen modos de significar propios, que no se reducen al lenguaje.

## 9. Del Barthes estructuralista al postestructuralista

En la segunda mitad de los años sesenta, Barthes cambió de dirección. En "La muerte del autor" (1967) sostuvo que el sentido de un texto no está en la intención de quien lo escribió, sino en el lector, y terminó con una frase que se volvió consigna: el nacimiento del lector debe pagarse con la muerte del Autor. En *S/Z* (1970) analizó una novela corta de Balzac frase por frase, mostrando que en cada una se cruzan varios códigos, y distinguió los textos **legibles**, que el lector consume, de los **escribibles**, que el lector reescribe al leerlos. En *El placer del texto* (1973) defendió una lectura más cercana al goce que a la decodificación.

Lo que une estas obras es la renuncia a la idea de que un texto tiene una estructura cerrada que el analista puede describir de una vez. El texto se vuelve un tejido de citas, de códigos, de otros textos, sin centro y sin fin. Esta idea, que la crítica Julia Kristeva llamará **intertextualidad**, es el tema del módulo 04. Y la renuncia a la estructura cerrada es el tema de la clase siguiente, donde Derrida muestra por qué el estructuralismo no podía cerrarla.

## 10. Ejercicios

1. Clasifica según Peirce: una radiografía, un letrero de "prohibido fumar" con un cigarrillo tachado, la palabra "fuego", el olor a quemado, una veleta.
2. Explica por qué una fotografía es a la vez ícono e índice, y por qué eso la hace especialmente eficaz para el mito.
3. Elige una portada de revista o un anuncio actual y analízalo con el esquema de dos niveles: significante, significado y signo del primer nivel; forma, concepto y significación del segundo.
4. En el mismo anuncio, identifica el mensaje lingüístico y di si cumple una función de anclaje o de relevo.
5. Escribe un breve texto de "mitología" al estilo de Barthes, de una página, sobre un objeto de la cultura actual: un teléfono, una marca de café, un influencer, una serie de televisión.
6. Modifica el programa: agrega un tercer nivel al mito, por ejemplo, la portada de *Paris-Match* citada en un libro de teoría como ejemplo de mito. ¿Qué significa ese tercer nivel? ¿Tiene fin la serie?
7. Modifica el programa: agrega al anuncio un eslogan, como "pasta de verdad, como en casa", y decide qué connotaciones refuerza. ¿Cuál es ahora la connotación más fuerte?
8. **Sobre la lectura guiada 1.** ¿Por qué decir que el mito "despolitiza" no quiere decir que no tenga política? Da un ejemplo actual.
9. **Sobre las objeciones.** Lee una misma imagen desde las tres posiciones de Stuart Hall: dominante, negociada y oposicional.
10. **Para pensar con la computación.** Un sistema de visión artificial etiqueta una foto como "soldado, uniforme, saludo". ¿Qué nivel del esquema de Barthes describe esa etiqueta? ¿Podría un sistema aprender connotaciones? ¿De dónde las sacaría?

## 11. Respuestas razonadas

1. La radiografía es un índice, porque es la huella física de los rayos que atravesaron el cuerpo, y también un ícono, porque se parece a los huesos. El letrero de "prohibido fumar" es un ícono, el cigarrillo dibujado, combinado con un símbolo convencional, la línea que tacha. "Fuego" es un símbolo. El olor a quemado es un índice. La veleta es un índice, porque su posición está causada por el viento.
2. Es un ícono porque se parece a lo fotografiado, y un índice porque es una huella física de la luz. La combinación hace que parezca no tener código: no la vemos como un signo construido, sino como la cosa misma, y por eso el concepto que el mito monta sobre ella parece igualmente natural. Un dibujo o una pintura, que se ven como hechos por alguien, despiertan más fácilmente la pregunta de quién los hizo y para qué.
3. Por ejemplo, un anuncio de un auto en una carretera de montaña vacía al atardecer. Primer nivel: la imagen (significante) muestra un auto en una carretera (significado). Segundo nivel: ese signo (forma) significa libertad, aventura y éxito personal (concepto). La significación es que comprar ese auto es acceder a la libertad. Lo que el mito borra es que la mayor parte del tiempo los autos se usan en el tráfico de la ciudad.
4. Si el eslogan dice "Libertad sin límites", cumple una función de anclaje: elige entre todas las connotaciones posibles de la carretera vacía, que también podría connotar soledad o peligro, la de libertad. Si el anuncio fuera una secuencia de viñetas con diálogo, el texto haría de relevo.
5. Respuesta abierta. Un buen ejercicio tiene la estructura de Barthes: describir el objeto como si fuera extraño, mostrar qué significa más allá de su función, identificar qué presenta como natural y preguntar qué historia o qué intereses esa naturalidad oculta.
6. El tercer nivel podría ser: la portada (forma de segundo nivel) significa, en el libro de teoría, "un ejemplo clásico de mito" (concepto de tercer nivel). La foto deja de ser propaganda colonial para volverse un ejemplo académico, y pierde a su vez su historia concreta. La serie no tiene un fin lógico: cualquier signo puede volverse forma de otro. Es la semiosis ilimitada de Peirce, y la razón por la que el mitólogo no puede salir del mito.
7. Si el eslogan suma "frescura" y "cocina casera", la frescura pasa a estar sostenida por tres elementos y empata con la italianidad, o la supera si se cuentan las dos. El ejemplo muestra que el texto no solo ancla una connotación, sino que también la refuerza.
8. Despolitizar es presentar algo político como si no lo fuera, como si fuera natural o técnico. Por ejemplo, presentar una reforma económica como "lo que dicen los números", sin mencionar que hay distintas maneras de leer los números y que la reforma beneficia a unos más que a otros. El mensaje tiene política, pero la oculta.
9. Con un anuncio de una red de comida rápida que muestra a una familia feliz: la lectura dominante acepta que comer ahí es un momento familiar; la negociada acepta que es práctico pero desconfía de que sea saludable; la oposicional lo lee como una estrategia para vender comida barata a familias con poco tiempo, y critica el modelo de trabajo y de alimentación que oculta.
10. La etiqueta describe el primer nivel, la denotación: lo que la imagen muestra literalmente. Un sistema podría aprender connotaciones si se lo entrena con textos que las expresan, por ejemplo, con los pies de foto y los comentarios que acompañan imágenes en internet. Pero entonces aprendería las connotaciones de esos textos, con sus mitos incluidos. Un modelo de imágenes y lenguaje entrenado con millones de pies de foto aprende, en buena medida, los mitos de su corpus.

## 12. Conexión con el resto del curso

Barthes muestra el estructuralismo convertido en crítica de la cultura, y al mismo tiempo deja ver el problema que lo llevará más allá: el mitólogo no tiene un lugar fuera del sistema de signos desde donde describirlo. La siguiente clase presenta el momento en que ese problema se formuló con todas sus letras, en un coloquio en Baltimore, en 1966, cuando Jacques Derrida leyó una conferencia sobre Lévi-Strauss que muchos consideran el comienzo del postestructuralismo.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Peirce, "What Is a Sign?" (1894), en el Marxists Internet Archive](https://www.marxists.org/reference/subject/philosophy/works/us/peirce1.htm) — el texto completo, de unas pocas páginas (inglés).

**Panoramas (gratuitos)**

- [Stanford Encyclopedia of Philosophy, "Peirce's Theory of Signs"](https://plato.stanford.edu/entries/peirce-semiotics/) — la teoría del signo de Peirce, el interpretante y las clasificaciones (inglés).

**Para leer después**

- Roland Barthes, *Mitologías* (Siglo XXI) — los textos breves y el ensayo "El mito, hoy".
- Roland Barthes, *Lo obvio y lo obtuso* (Paidós) — incluye "Retórica de la imagen" y otros textos sobre la fotografía y el cine.
- Roland Barthes, *La cámara lúcida* (Paidós) — su último libro, sobre la fotografía como huella, escrito tras la muerte de su madre.
