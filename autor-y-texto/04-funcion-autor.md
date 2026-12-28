---
title: "04 · La función autor"
layout: default
nav_order: 4
permalink: /autor-y-texto/funcion-autor/
parent: "04 · El texto y la muerte del autor"
---
# 04 · Foucault y la función autor: ¿qué es un autor?

**Duración sugerida:** 3 horas, repartidas en dos sesiones.

**Requisitos previos:** las tres clases anteriores de este módulo. Para el código conviene recordar qué es una media y una desviación estándar.

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

En febrero de 1969, un año después de "La muerte del autor" de Barthes, Michel Foucault dio una conferencia en la Sociedad Francesa de Filosofía titulada "¿Qué es un autor?". Foucault tiene derechos vigentes, así que su argumento se explica con mis palabras y solo se citan frases breves. La segunda mitad de la clase pasa de la teoría a la práctica: la **atribución de autoría**, el oficio de decidir quién escribió un texto anónimo o disputado, que existe desde la Antigüedad y que hoy se hace con estadística. El experimento usa fragmentos en alemán de Nietzsche y de Marx, de dominio público, que ya leímos en el módulo 01.

## Qué aprenderás

- Explicar por qué Foucault cambia la pregunta "¿quién habla?" por "¿qué función cumple el nombre de autor?".
- Distinguir el nombre de autor de un nombre propio cualquiera.
- Enumerar las cuatro características de la **función autor** según Foucault.
- Explicar qué son los **fundadores de discursividad**.
- Conocer los criterios de atribución que Foucault toma de la tradición cristiana y su parecido con la estilometría.
- Entender cómo funciona la atribución estadística de autoría, desde el caso de los *Federalist Papers* hasta el método Delta.
- Comprobar con un programa que dos métodos de atribución pueden dar respuestas distintas sobre el mismo fragmento, y entender por qué.
- Discutir qué significa la autoría de un texto producido por un modelo de lenguaje.

## 1. Intuición: el nombre en la portada

Imagina que encuentras en una librería de viejo un cuaderno manuscrito sin firma, con poemas. Ahora imagina que un experto demuestra que los escribió Gabriela Mistral en su juventud. Las palabras del cuaderno no cambiaron. Pero todo lo demás sí: el cuaderno vale ahora una fortuna, se publica con notas, se estudia en las universidades, se lee buscando en él los temas de la obra madura, se discute si la autora habría querido publicarlo, y alguien tiene derechos sobre él. El nombre de autor no es un dato más sobre el texto. Transforma lo que el texto es, cómo circula y cómo se lee.

Lo mismo pasa al revés. Si un cuadro atribuido a un pintor famoso resulta ser de un discípulo, pierde casi todo su valor, aunque sea el mismo cuadro. Si se descubre que una frase que circula en internet atribuida a Einstein no la dijo nunca, pierde su autoridad, aunque diga lo mismo. Esa es la intuición de Foucault: el autor no es solo la persona que escribió un texto. Es una función que cumple un nombre en la manera en que una sociedad clasifica, valora y controla los discursos.

## 2. Lectura guiada: "¿Qué es un autor?"

**El punto de partida.** Foucault empieza tomando distancia del tema de moda. Que el autor ha desaparecido, que la escritura ya no expresa a un sujeto, era casi un lugar común en el París de 1969, después de Barthes y de Blanchot. Foucault lo cita con una frase de Samuel Beckett, "qué importa quién habla", y dice que no basta con repetirla. Las nociones que debían reemplazar al autor, como la de **obra** o la de **escritura**, conservan en secreto sus privilegios. ¿Qué es una obra? ¿Todo lo que escribió alguien, incluidas sus listas de compras? Si Nietzsche anotó en un cuaderno una dirección o una cita, ¿eso es parte de su obra? Sin la noción de autor, no sabemos qué cosas pertenecen a una obra. La muerte del autor deja sin resolver los problemas que el autor resolvía.

**El nombre de autor.** Foucault observa que el nombre de un autor no funciona como cualquier nombre propio. Si descubro que Pierre Dupont no tiene los ojos azules, o no nació en París, el nombre "Pierre Dupont" sigue designando a la misma persona. Pero si descubro que Shakespeare no escribió los sonetos que se le atribuyen, el nombre "Shakespeare" cambia de función, porque lo que designa no es solo una persona, sino un conjunto de textos. El nombre de autor clasifica textos, los agrupa, los separa de otros, establece entre ellos relaciones de homogeneidad, de filiación, de explicación mutua. Caracteriza un modo de ser del discurso.

**Las cuatro características.** Foucault llama **función autor** a ese modo de ser, y le atribuye cuatro rasgos.

- **Primero, la apropiación.** Los textos con autor son objetos de propiedad, y lo son desde que el autor pudo ser castigado por lo que escribía. Foucault sostiene que el autor surgió históricamente como alguien a quien se podía responsabilizar de un discurso transgresor, y que solo después, con el derecho de autor del siglo XVIII y XIX, el texto se volvió una propiedad de su autor.
- **Segundo, la variabilidad histórica.** La función autor no se aplica a todos los discursos de la misma manera ni en todas las épocas. Foucault propone un quiasmo, que ha sido discutido por los historiadores: en la Edad Media, los textos literarios circulaban a menudo sin autor, mientras que los textos científicos solo valían si llevaban un nombre de autoridad, como Hipócrates o Plinio. En los siglos XVII y XVIII, la relación se habría invertido: los textos científicos se aceptan por su verdad demostrable, sin importar quién los firma, mientras que los literarios exigen un autor.
- **Tercero, la construcción.** La función autor no se forma espontáneamente atribuyendo un texto a quien lo escribió. Es el resultado de operaciones complejas, que construyen un "ser de razón" llamado autor: le atribuyen una profundidad, un poder creador, un proyecto, una evolución. Y esas operaciones, dice Foucault, se parecen mucho a las que usaba la exégesis cristiana para decidir qué textos pertenecían a un autor sagrado.
- **Cuarto, la pluralidad de yo.** En un texto con autor, el "yo" no remite a un solo sujeto. El "yo" del prólogo de un tratado de matemáticas, que cuenta cómo se escribió el libro, no es el mismo que el "yo" que dice "concluyo" en una demostración, que podría ser cualquier matemático. La función autor reparte el texto entre varias posiciones de sujeto.

**Los cuatro criterios de san Jerónimo.** Para ilustrar el tercer rasgo, Foucault resume los criterios con los que la tradición cristiana, desde san Jerónimo en el siglo IV, decidía si un texto atribuido a un autor era auténtico. Los resumo como los presenta Foucault:

1. Si entre varios libros atribuidos a un autor, uno es inferior a los otros, hay que retirarlo de la lista de sus obras. El autor se define como un **nivel constante de valor**.
2. Si un texto contradice la doctrina expuesta en las otras obras del autor, hay que retirarlo. El autor se define como un **campo de coherencia conceptual o teórica**.
3. Si un texto está escrito en un estilo distinto, con palabras y giros que no se encuentran en las otras obras, hay que retirarlo. El autor se define como una **unidad estilística**.
4. Si un texto menciona hechos o personajes posteriores a la muerte del autor, hay que retirarlo. El autor se define como un **momento histórico** determinado.

Foucault sostiene que la crítica literaria moderna usa los mismos criterios, aunque no lo diga: define al autor como lo que explica la presencia de ciertos acontecimientos en una obra, lo que resuelve sus contradicciones, lo que da unidad a su estilo.

**Los fundadores de discursividad.** En la última parte, Foucault distingue un caso especial. Algunos autores no son solo autores de sus libros, sino de la posibilidad de otros textos: abren un campo de discurso en el que otros podrán escribir. Sus ejemplos son Marx y Freud, los mismos maestros de la sospecha del módulo 01. Freud no es solo el autor de *La interpretación de los sueños*; es el fundador de un discurso, el psicoanálisis, dentro del cual otros escriben textos que se remiten a él, lo corrigen, lo desarrollan. Por eso, en esos campos, existe el gesto del **retorno a**: el retorno a Freud, que proponía Lacan, o el retorno a Marx, que proponía Althusser. Volver al texto fundador no es repetirlo, sino transformar el campo desde su origen.

**El final.** Foucault termina imaginando una cultura en la que los discursos circularan sin la función autor, en el anonimato de un murmullo. En esa cultura ya no se preguntaría quién habló realmente, con qué autenticidad, con qué originalidad. Se preguntaría cuáles son los modos de existencia de este discurso, dónde ha sido utilizado, cómo puede circular, quién puede apropiárselo. Y retoma la frase de Beckett: qué importa quién habla.

**Preguntas guía.**

1. ¿Por qué no basta, según Foucault, con declarar muerto al autor?
2. Explica con un ejemplo la diferencia entre un nombre propio y un nombre de autor.
3. ¿Qué relación hay entre la responsabilidad penal y la aparición del autor?
4. ¿Por qué los criterios de san Jerónimo definen al autor como valor, coherencia, estilo y momento histórico?
5. ¿Qué diferencia hay entre un autor y un fundador de discursividad?
6. La frase final de Foucault, ¿es la misma conclusión que la de Barthes, o es otra?

**Comentario.** La diferencia con Barthes es de método. Barthes declara la muerte del autor y anuncia el nacimiento del lector: es un manifiesto. Foucault no declara nada; describe. El autor no ha muerto, porque sigue funcionando en la manera en que clasificamos los libros, en las bibliotecas, en las leyes, en las universidades. Lo que Foucault muestra es que esa función es histórica, que se formó en ciertas condiciones y para ciertos fines, y que podría cambiar. Es la misma estrategia que usará para estudiar la locura, la prisión o la sexualidad, como veremos en los módulos 05 y 06: mostrar que lo que parece natural tiene una historia, y que esa historia está atravesada por relaciones de poder.

Los criterios de san Jerónimo son uno de los hallazgos más fecundos de la conferencia, porque revelan que el autor es una construcción del que lee. Para decidir si un texto es de un autor, ya necesito saber quién es ese autor: qué nivel de calidad tiene, qué doctrina defiende, qué estilo usa, cuándo vivió. Y ese saber lo construí a partir de los textos que ya le atribuyo. El argumento es circular, y ese círculo es la función autor.

## 3. De la exégesis a la estadística

El tercer criterio de san Jerónimo, el estilo, se convirtió en el siglo XX en una disciplina técnica: la **estilometría**, la medición estadística del estilo. Su caso más famoso es el de los *Federalist Papers*.

Los *Federalist Papers* son 85 artículos publicados en Nueva York entre 1787 y 1788, con el seudónimo "Publius", para defender la nueva Constitución de los Estados Unidos. Se sabía que los habían escrito Alexander Hamilton, James Madison y John Jay, pero la autoría de doce artículos estaba en disputa entre Hamilton y Madison, que habían dejado listas contradictorias. Los historiadores habían discutido el caso con los argumentos de siempre, la doctrina y el estilo, sin llegar a un acuerdo.

En 1963, los estadísticos Frederick Mosteller y David Wallace publicaron un estudio que usaba un procedimiento nuevo. En lugar de mirar las ideas o las palabras significativas, contaron las palabras más comunes y menos significativas: preposiciones, conjunciones, artículos, palabras como *by*, *from*, *to*, *upon*, *while*, *whilst*. La razón es que esas palabras se usan sin pensar, y por eso reflejan hábitos que el autor no controla y que un imitador difícilmente copiaría. Hamilton usaba *upon* con mucha frecuencia; Madison casi nunca. Madison prefería *whilst*; Hamilton, *while*. Con un análisis estadístico de muchas de esas palabras, Mosteller y Wallace concluyeron que los doce artículos disputados eran muy probablemente de Madison, una conclusión que la mayoría de los historiadores acepta.

En 2002, el crítico John Burrows propuso un método más simple, llamado **Delta**, que se volvió estándar. Se toman las palabras más frecuentes del conjunto de textos. Para cada una, se calcula su frecuencia en cada texto y se la expresa como una distancia a la media de todos los textos, medida en desviaciones estándar. La distancia entre dos textos es la media de las diferencias absolutas entre esas cifras. El autor atribuido es aquel cuyos textos están más cerca del texto anónimo.

Otro método, que funciona sorprendentemente bien, ignora las palabras y cuenta secuencias de letras, por ejemplo de tres letras seguidas, llamadas **trigramas**. Captura a la vez el vocabulario, la morfología, la ortografía y hasta la puntuación de un autor.

## 4. El argumento, paso a paso

- P1. El nombre de autor no designa solo a una persona: agrupa y clasifica un conjunto de textos.
- P2. Para atribuir un texto a un autor, se usan criterios de valor, coherencia, estilo y época.
- P3. Esos criterios se extraen de los textos que ya se atribuyen al autor.
- C1. Por lo tanto, el autor es una construcción de la lectura: una función, no un dato previo.
- P4. Esa función tiene efectos institucionales: propiedad, responsabilidad, valor, canon.
- C2. Por lo tanto, la pregunta crítica no es quién escribió realmente un texto, sino cómo funciona en él el nombre de autor y qué efectos produce.

La estilometría parece contradecir C1, porque pretende descubrir al verdadero autor con un método objetivo. Pero, como mostrará el experimento, también ella depende de los textos que ya se atribuyen a cada autor, y de las decisiones de quien elige el método.

## 5. Ejemplo en Python sin dependencias

El programa intenta atribuir dos fragmentos en alemán a Nietzsche o a Marx. El entrenamiento son pasajes que ya leímos en el módulo 01: de Nietzsche, el comienzo de "Sobre verdad y mentira", la hoja y la definición de la verdad, y el pasaje del rayo de *La genealogía de la moral*; de Marx, el comienzo de *El dieciocho Brumario*, el prólogo de 1859 y el pasaje del fetichismo de *El capital*. En total, 464 palabras de Nietzsche y 340 de Marx. Los fragmentos para atribuir no están en el entrenamiento: el A es otro pasaje de "Sobre verdad y mentira", sobre la cosa en sí; el B es el final del pasaje del fetichismo. Sabemos la respuesta correcta, y el programa la imprime para poder comparar.

Se prueban dos métodos. El primero es el Delta de Burrows con 24 palabras funcionales del alemán, como *der*, *und*, *nicht* o *sich*: para calcular las medias y las desviaciones, el entrenamiento se corta en trozos de 60 palabras. El segundo es la similitud por coseno entre los conteos de trigramas de letras.

```python
"""Módulo 04, clase 04: atribución de autoría con dos métodos: Delta de Burrows y trigramas de letras."""
import math
import re
from collections import Counter

# Fragmentos de dominio público en alemán: Nietzsche (1873-1889) y Marx (1852-1867).
NIETZSCHE = """In irgend einem abgelegenen Winkel des in zahllosen Sonnensystemen flimmernd ausgegossenen Weltalls gab es einmal ein Gestirn, auf dem kluge Tiere das Erkennen erfanden. Es war die hochmütigste und verlogenste Minute der Weltgeschichte: aber doch nur eine Minute. Nach wenigen Atemzügen der Natur erstarrte das Gestirn, und die klugen Tiere mußten sterben. So könnte jemand eine Fabel erfinden und würde doch nicht genügend illustriert haben, wie kläglich, wie schattenhaft und flüchtig, wie zwecklos und beliebig sich der menschliche Intellekt innerhalb der Natur ausnimmt. Es gab Ewigkeiten, in denen er nicht war; wenn es wieder mit ihm vorbei ist, wird sich nichts begeben haben. Denn es gibt für jenen Intellekt keine weitere Mission, die über das Menschenleben hinausführte. Sondern menschlich ist er, und nur sein Besitzer und Erzeuger nimmt ihn so pathetisch, als ob die Angeln der Welt sich in ihm drehten. Könnten wir uns aber mit der Mücke verständigen, so würden wir vernehmen, daß auch sie mit diesem Pathos durch die Luft schwimmt und in sich das fliegende Zentrum dieser Welt fühlt.
Jeder Begriff entsteht durch Gleichsetzen des Nichtgleichen. So gewiß nie ein Blatt einem andern ganz gleich ist, so gewiß ist der Begriff Blatt durch beliebiges Fallenlassen dieser individuellen Verschiedenheiten, durch ein Vergessen des Unterscheidenden gebildet und erweckt nun die Vorstellung, als ob es in der Natur außer den Blättern etwas gäbe, das Blatt wäre, etwa eine Urform, nach der alle Blätter gewebt, gezeichnet, abgezirkelt, gefärbt, gekräuselt, bemalt wären, aber von ungeschickten Händen, so daß kein Exemplar korrekt und zuverlässig als treues Abbild der Urform ausgefallen wäre.
Was ist also Wahrheit? Ein bewegliches Heer von Metaphern, Metonymien, Anthropomorphismen, kurz eine Summe von menschlichen Relationen, die, poetisch und rhetorisch gesteigert, übertragen, geschmückt wurden, und die nach langem Gebrauch einem Volke fest, kanonisch und verbindlich dünken: die Wahrheiten sind Illusionen, von denen man vergessen hat, daß sie welche sind, Metaphern, die abgenutzt und sinnlich kraftlos geworden sind, Münzen, die ihr Bild verloren haben und nun als Metall, nicht mehr als Münzen, in Betracht kommen.
Ein Quantum Kraft ist ein eben solches Quantum Trieb, Wille, Wirken, vielmehr, es ist gar nichts anderes als eben dieses Treiben, Wollen, Wirken selbst, und nur unter der Verführung der Sprache, welche alles Wirken als bedingt durch ein Wirkendes, durch ein Subjekt versteht und missversteht, kann es anders erscheinen. Ebenso nämlich, wie das Volk den Blitz von seinem Leuchten trennt und letzteres als Thun, als Wirkung eines Subjekts nimmt, das Blitz heisst, so trennt die Volks-Moral auch die Stärke von den Äusserungen der Stärke ab, wie als ob es hinter dem Starken ein indifferentes Substrat gäbe, dem es freistünde, Stärke zu äussern oder auch nicht. Aber es giebt kein solches Substrat; es giebt kein Sein hinter dem Thun, Wirken, Werden; der Thäter ist zum Thun bloss hinzugedichtet, das Thun ist Alles."""

MARX = """Die Menschen machen ihre eigene Geschichte, aber sie machen sie nicht aus freien Stücken, nicht unter selbstgewählten, sondern unter unmittelbar vorgefundenen, gegebenen und überlieferten Umständen. Die Tradition aller toten Geschlechter lastet wie ein Alp auf dem Gehirne der Lebenden. Und wenn sie eben damit beschäftigt scheinen, sich und die Dinge umzuwälzen, noch nicht Dagewesenes zu schaffen, gerade in solchen Epochen revolutionärer Krise beschwören sie ängstlich die Geister der Vergangenheit zu ihrem Dienste herauf, entlehnen ihnen Namen, Schlachtparole, Kostüm, um in dieser altehrwürdigen Verkleidung und mit dieser erborgten Sprache die neue Weltgeschichtsszene aufzuführen.
In der gesellschaftlichen Produktion ihres Lebens gehen die Menschen bestimmte, notwendige, von ihrem Willen unabhängige Verhältnisse ein, Produktionsverhältnisse, die einer bestimmten Entwicklungsstufe ihrer materiellen Produktivkräfte entsprechen. Die Gesamtheit dieser Produktionsverhältnisse bildet die ökonomische Struktur der Gesellschaft, die reale Basis, worauf sich ein juristischer und politischer Überbau erhebt und welcher bestimmte gesellschaftliche Bewußtseinsformen entsprechen. Die Produktionsweise des materiellen Lebens bedingt den sozialen, politischen und geistigen Lebensprozeß überhaupt. Es ist nicht das Bewußtsein der Menschen, das ihr Sein, sondern umgekehrt ihr gesellschaftliches Sein, das ihr Bewußtsein bestimmt.
Das Geheimnisvolle der Warenform besteht also einfach darin, daß sie den Menschen die gesellschaftlichen Charaktere ihrer eignen Arbeit als gegenständliche Charaktere der Arbeitsprodukte selbst, als gesellschaftliche Natureigenschaften dieser Dinge zurückspiegelt, daher auch das gesellschaftliche Verhältnis der Produzenten zur Gesamtarbeit als ein außer ihnen existierendes gesellschaftliches Verhältnis von Gegenständen. Durch dies Quidproquo werden die Arbeitsprodukte Waren, sinnlich übersinnliche oder gesellschaftliche Dinge. So stellt sich der Lichteindruck eines Dings auf den Sehnerv nicht als subjektiver Reiz des Sehnervs selbst, sondern als gegenständliche Form eines Dings außerhalb des Auges dar. Aber beim Sehen wird wirklich Licht von einem Ding, dem äußeren Gegenstand, auf ein andres Ding, das Auge, geworfen. Es ist ein physisches Verhältnis zwischen physischen Dingen. Dagegen hat die Warenform und das Wertverhältnis der Arbeitsprodukte, worin sie sich darstellt, mit ihrer physischen Natur und den daraus entspringenden dinglichen Beziehungen absolut nichts zu schaffen. Es ist nur das bestimmte gesellschaftliche Verhältnis der Menschen selbst, welches hier für sie die phantasmagorische Form eines Verhältnisses von Dingen annimmt."""

# Dos fragmentos "anónimos" que no están en el entrenamiento.
ANONIMOS = {
    "A": """Das Ding an sich, das würde eben die reine folgenlose Wahrheit sein, ist auch dem Sprachbildner ganz unfaßlich und ganz und gar nicht erstrebenswert. Er bezeichnet nur die Relationen der Dinge zu den Menschen und nimmt zu deren Ausdrucke die kühnsten Metaphern zu Hilfe. Ein Nervenreiz, zuerst übertragen in ein Bild! Erste Metapher. Das Bild wieder nachgeformt in einem Laut! Zweite Metapher. Und jedesmal vollständiges Überspringen der Sphäre, mitten hinein in eine ganz andre und neue. Wir glauben etwas von den Dingen selbst zu wissen, wenn wir von Bäumen, Farben, Schnee und Blumen reden, und besitzen doch nichts als Metaphern der Dinge, die den ursprünglichen Wesenheiten ganz und gar nicht entsprechen.""",
    "B": """Um daher eine Analogie zu finden, müssen wir in die Nebelregion der religiösen Welt flüchten. Hier scheinen die Produkte des menschlichen Kopfes mit eignem Leben begabte, untereinander und mit den Menschen in Verhältnis stehende selbständige Gestalten. So in der Warenwelt die Produkte der menschlichen Hand. Dies nenne ich den Fetischismus, der den Arbeitsprodukten anklebt, sobald sie als Waren produziert werden, und der daher von der Warenproduktion unzertrennlich ist.""",
}

FUNCIONALES = ["der", "die", "das", "und", "ist", "es", "nicht", "sie", "ein", "als", "von", "den",
               "dem", "des", "in", "auf", "wie", "so", "auch", "nur", "sich", "zu", "mit", "eine"]

def perfil(texto):
    palabras = re.findall(r"[a-zäöüß]+", texto.lower())
    c = Counter(palabras)
    return [100 * c[w] / len(palabras) for w in FUNCIONALES]

def trozos(texto, n=60):
    p = texto.split()
    return [" ".join(p[i:i + n]) for i in range(0, len(p) - n + 1, n)]

# Media y desviación de cada palabra funcional en todos los trozos de entrenamiento.
entrenamiento = [perfil(t) for t in trozos(NIETZSCHE) + trozos(MARX)]
medias = [sum(col) / len(col) for col in zip(*entrenamiento)]
desv = [math.sqrt(sum((x - m) ** 2 for x in col) / len(col)) or 1 for col, m in zip(zip(*entrenamiento), medias)]

def z(perf):
    return [(x - m) / s for x, m, s in zip(perf, medias, desv)]

def delta(a, b):
    return sum(abs(x - y) for x, y in zip(z(a), z(b))) / len(FUNCIONALES)

def trigramas(texto):
    t = re.sub(r"\s+", " ", texto.lower())
    return Counter(t[i:i + 3] for i in range(len(t) - 2))

def coseno(a, b):
    comunes = set(a) & set(b)
    num = sum(a[k] * b[k] for k in comunes)
    return num / math.sqrt(sum(v * v for v in a.values()) * sum(v * v for v in b.values()))

autores = {"Nietzsche": NIETZSCHE, "Marx": MARX}
print("palabras de entrenamiento:", len(NIETZSCHE.split()), "Nietzsche,", len(MARX.split()), "Marx")
print("verdad: A es de Nietzsche, B es de Marx\n")
for nombre, texto in ANONIMOS.items():
    d = {a: round(delta(perfil(texto), perfil(t)), 3) for a, t in autores.items()}
    c = {a: round(coseno(trigramas(texto), trigramas(t)), 3) for a, t in autores.items()}
    print(f"fragmento {nombre}")
    print(f"  Delta con 24 palabras funcionales (menor es más parecido): {d} -> {min(d, key=d.get)}")
    print(f"  coseno de trigramas de letras (mayor es más parecido):    {c} -> {max(c, key=c.get)}")

# Salida:
# palabras de entrenamiento: 464 Nietzsche, 340 Marx
# verdad: A es de Nietzsche, B es de Marx
#
# fragmento A
#   Delta con 24 palabras funcionales (menor es más parecido): {'Nietzsche': 0.814, 'Marx': 0.803} -> Marx
#   coseno de trigramas de letras (mayor es más parecido):    {'Nietzsche': 0.716, 'Marx': 0.634} -> Nietzsche
# fragmento B
#   Delta con 24 palabras funcionales (menor es más parecido): {'Nietzsche': 1.152, 'Marx': 1.027} -> Marx
#   coseno de trigramas de letras (mayor es más parecido):    {'Nietzsche': 0.671, 'Marx': 0.712} -> Marx
```

**Cómo leer la salida.** El fragmento B, de Marx, se atribuye correctamente con los dos métodos. El fragmento A, de Nietzsche, se atribuye a Marx con el método Delta, aunque por muy poco, 0,803 contra 0,814, y a Nietzsche con los trigramas, con una diferencia más clara, 0,716 contra 0,634. El mismo fragmento, con el mismo entrenamiento, recibe dos autores distintos según el método que se elija.

El error del Delta tiene una explicación. El método necesita muchas palabras para estimar bien la frecuencia de cada palabra funcional, y aquí hay menos de quinientas por autor y un fragmento de unas noventa. En los estudios reales se usan textos de varios miles de palabras. Con tan poco texto, unas pocas apariciones más o menos de *und* o *nicht* cambian el resultado. Los trigramas tienen la ventaja de que hay miles de ellos aun en un texto breve, y por eso dan una señal más estable.

Pero hay que leer el acierto de los trigramas con cuidado. El fragmento A habla de metáforas y de cosas, como el pasaje de Nietzsche del entrenamiento; el B habla de productos del trabajo y de mercancías, como el de Marx. Los trigramas capturan también el tema, no solo el estilo. Y el texto de Nietzsche del entrenamiento mezcla dos ortografías del alemán, la de 1873 y la de 1887, con formas como *giebt* y *Thun*, que podrían dejar su huella en los trigramas; el ejercicio 8 pone a prueba esa sospecha. Un método de atribución que acierta no siempre acierta por las razones que creemos.

**Lo que el ejemplo no muestra.** Los estudios serios usan corpus grandes, muchos candidatos, textos del mismo género y de la misma época, y validan el método con textos de autoría conocida antes de aplicarlo al texto disputado. Aun así, la estilometría da probabilidades, no certezas, y sus resultados dependen de decisiones: qué palabras contar, cuántas, qué textos usar como entrenamiento, qué ediciones. Esas decisiones son exactamente las que Foucault describe con los criterios de san Jerónimo: para atribuir un texto a un autor, ya hay que haber decidido qué textos son de ese autor.

## 6. La autoría y los modelos de lenguaje

Los modelos de lenguaje actuales producen textos que no tienen un autor en el sentido tradicional. Eso plantea las preguntas de Foucault de una manera nueva y práctica.

**¿Quién es el autor?** Cuando alguien le pide a un modelo un ensayo y lo publica, ¿quién es el autor: la persona que escribió la instrucción, la empresa que entrenó el modelo, los millones de personas cuyos textos forman los datos de entrenamiento, o nadie? Las cuatro características de Foucault ayudan a ordenar la pregunta. La apropiación: ¿de quién es el texto? La responsabilidad: ¿quién responde si contiene una difamación o un error grave? La construcción: ¿qué unidad, qué estilo, qué coherencia tiene la "obra" de un modelo? La pluralidad de yo: cuando un modelo escribe "yo creo", ¿quién cree?

**La respuesta jurídica.** En muchos países, el derecho de autor protege solo obras de autores humanos. En Estados Unidos, la oficina de registro y los tribunales han rechazado registrar obras producidas por un sistema de inteligencia artificial sin intervención creativa humana suficiente, y la línea entre la intervención suficiente y la insuficiente está en discusión. Las leyes cambian según el país y están cambiando.

**La detección.** La estilometría tiene hoy una aplicación inesperada: distinguir textos escritos por personas de textos producidos por modelos de lenguaje. Los detectores existentes son poco fiables, con muchos falsos positivos, que pueden acusar injustamente a estudiantes, sobre todo a quienes escriben en una lengua que no es la suya. Una empresa conocida retiró en 2023 su propio detector por su baja precisión. Las alternativas en estudio incluyen marcas de agua estadísticas, que el propio modelo inserta en la elección de las palabras.

**La función autor sin autor.** Desde la perspectiva de Foucault, lo interesante es que la función autor no desaparece con los modelos de lenguaje: se desplaza. Los textos generados siguen necesitando a alguien que los firme, los publique, responda por ellos, los clasifique. Lo que cambia es que ya no podemos suponer que detrás de esa función hay una persona que escribió el texto.

## 7. Objeciones y límites

**La historia del quiasmo.** Los historiadores de la Edad Media y de la ciencia moderna han discutido la inversión que propone Foucault entre textos literarios y científicos. En la Edad Media muchas obras literarias tenían autor reconocido, y en la ciencia moderna el nombre del descubridor nunca dejó de importar: hay leyes, teoremas y enfermedades que llevan nombres de personas. La tesis de Foucault es sugerente, pero simplifica una historia más complicada.

**San Jerónimo.** Los cuatro criterios que Foucault atribuye a san Jerónimo no aparecen así ordenados en un solo texto de Jerónimo. Son una síntesis de prácticas de la crítica antigua y cristiana, que Foucault presenta de manera esquemática. El argumento no depende de la exactitud histórica de la atribución, pero conviene saberlo, y es una ironía que un texto sobre la atribución de autoría atribuya con cierta libertad.

**La responsabilidad.** Si el autor es solo una función, ¿desaparece la responsabilidad de quien escribe? Foucault no dice eso: describe cómo la responsabilidad se asigna históricamente. Pero sus críticos señalaron que la descripción puede leerse como una disolución del sujeto que deja sin respuesta preguntas éticas y políticas. Sin un autor responsable, ¿quién responde por un texto que daña?

**La estilometría funciona.** Si el autor es una construcción, ¿cómo se explica que los métodos estadísticos acierten tanto con textos de autoría conocida? Una respuesta es que el estilo es un hábito real de una persona real, y que la estilometría mide algo que existe independientemente de la función autor. Otra es que lo que mide es una regularidad de los textos, que solo después se atribuye a una persona. Las dos respuestas pueden ser compatibles.

## 8. Ejercicios

1. Elige un texto famoso cuya autoría se haya discutido, como una obra atribuida a Shakespeare o una frase atribuida a Einstein, e investiga qué argumentos se usaron. Clasifícalos según los cuatro criterios de san Jerónimo.
2. ¿Qué cambiaría en tu lectura de un libro si descubrieras que lo escribió otra persona? Da un ejemplo concreto.
3. Explica con tus palabras las cuatro características de la función autor.
4. Da un ejemplo actual de fundador de discursividad, fuera de Marx y Freud. Justifica.
5. ¿Por qué las palabras funcionales serían mejores para atribuir autoría que las palabras con contenido?
6. Modifica el programa: reduce la lista de palabras funcionales a las 10 primeras. ¿Cambian las atribuciones del método Delta?
7. Modifica el programa: usa bigramas de letras en lugar de trigramas. ¿Siguen siendo correctas las atribuciones?
8. **Sobre los datos.** Elimina del entrenamiento de Nietzsche el pasaje de *La genealogía de la moral*, que tiene la ortografía de 1887. ¿Qué pasa con las atribuciones de cada método? ¿Qué te dice sobre la cantidad de texto y sobre la influencia de la edición?
9. **Sobre las objeciones.** ¿Contradice el éxito de la estilometría la tesis de Foucault de que el autor es una construcción?
10. **Para pensar con la computación.** Un estudiante entrega un ensayo que un detector clasifica como "escrito por inteligencia artificial". ¿Qué preguntas de Foucault se plantean? ¿Qué debería hacer el profesor?

## 9. Respuestas razonadas

1. Respuesta abierta. En el caso de Shakespeare, se discutió si ciertas obras eran de él con argumentos de calidad, porque algunas serían demasiado débiles, que es el primer criterio; de estilo, con estudios de vocabulario y métrica, que es el tercero; y de época, cuando una obra alude a hechos posteriores a su muerte en 1616, que es el cuarto. En el caso de frases atribuidas a Einstein, el argumento más usado es que no aparecen en ningún texto suyo ni en testimonios de su época, y que su estilo o su contenido no coinciden con lo que escribió.
2. Respuesta abierta. Si descubriera que una novela de un autor joven y desconocido la escribió en realidad un escritor consagrado, buscaría en ella los temas de su obra, la juzgaría con otros criterios y le atribuiría otro valor, aunque el texto fuera el mismo. Es el efecto que Foucault describe y que Borges llevó al extremo con Pierre Menard.
3. La apropiación: el texto con autor es una propiedad y una responsabilidad. La variabilidad: no todos los discursos tienen autor, y la exigencia cambia según la época y el tipo de texto. La construcción: el autor es el resultado de operaciones de lectura que le atribuyen valor, coherencia, estilo y época. La pluralidad de yo: el "yo" de un texto con autor se reparte en varias posiciones.
4. Respuesta abierta. Un candidato razonable es Alan Turing, porque su artículo de 1936 abrió el campo de la teoría de la computación, en el que otros escriben textos que se remiten a él, y su artículo de 1950 abrió la discusión sobre la inteligencia de las máquinas. Otro es Ferdinand de Saussure para la lingüística estructural, con la particularidad de que el texto fundador lo escribieron sus alumnos.
5. Las palabras con contenido dependen del tema: un autor que escribe sobre economía usará "mercancía", y otro que escribe sobre lo mismo también. Las palabras funcionales se usan en todos los temas, en proporciones que reflejan hábitos sintácticos del autor, y que el autor no controla conscientemente. Por eso son más difíciles de imitar y menos dependientes del tema.
6. Con las 10 primeras palabras, las atribuciones no cambian: A sigue atribuyéndose a Marx y B también. Pero el error con A se agranda: la distancia a Marx queda en 0,593 y la distancia a Nietzsche en 0,697, una diferencia mucho mayor que con las 24 palabras. Menos palabras funcionales dan menos información, y con tan poco texto la señal se vuelve más ruidosa. El resultado depende de la lista elegida, que es una decisión del investigador.
7. Con bigramas, las atribuciones siguen siendo correctas, pero las diferencias entre los dos autores se achican, porque los pares de letras son más comunes a toda la lengua alemana y menos característicos de cada autor. Hay un punto intermedio en el que las secuencias son lo bastante largas para ser características y lo bastante cortas para ser frecuentes.
8. Al quitar el pasaje de 1887, el entrenamiento de Nietzsche baja a 333 palabras. Los trigramas casi no cambian: A sigue yendo a Nietzsche, con 0,719 contra 0,634, así que la mezcla de ortografías pesaba poco en este caso. El Delta, en cambio, empeora: el error con A se agranda, 0,799 para Marx contra 0,885 para Nietzsche, y B pasa a atribuirse a Nietzsche por una milésima, 1,101 contra 1,102. Con menos texto, el método que depende de estimar frecuencias se vuelve inestable. La lección es doble: la elección y la cantidad de textos de entrenamiento cambian el resultado, y hay que comprobar cada sospecha, como la de la ortografía, en lugar de darla por cierta.
9. No necesariamente. La estilometría mide regularidades de los textos, y esas regularidades son reales. Pero para medirlas necesita un corpus de textos ya atribuidos, elegidos con criterios que son los de la función autor. Lo que muestra el éxito de la estilometría es que la función autor no es arbitraria: se apoya en regularidades. Lo que muestra Foucault es que la manera de usarlas, y los efectos de la atribución, son históricos e institucionales.
10. Se plantean la apropiación, porque se discute si el texto es propiedad del estudiante; la responsabilidad, porque se lo puede sancionar; y la construcción, porque el detector construye una imagen de lo que es un texto "humano" a partir de ciertos rasgos estadísticos. El profesor no debería tratar el resultado del detector como prueba, porque esos detectores son poco fiables y dan falsos positivos. Lo razonable es conversar con el estudiante, pedirle que explique su proceso y sus fuentes, y comparar el ensayo con otros trabajos suyos, que es, curiosamente, el tercer criterio de san Jerónimo.

## 10. Conexión con el resto del curso

Con esta clase termina el módulo 04. Hemos visto al autor morir en Barthes, disolverse en una red de textos en Kristeva, convertirse en cinco códigos en *S/Z*, y reaparecer como una función institucional en Foucault. Esta última clase abre el camino al módulo 05, dedicado a Foucault. Allí veremos que la función autor es solo un caso de un problema más general: cómo se ordenan los discursos en una sociedad, quién puede hablar y de qué, qué cuenta como verdadero en cada época. Es lo que Foucault llamó el **orden del discurso**, y lo estudió en la historia de la locura, de la medicina y de las ciencias humanas.

## Recursos para profundizar

**Para leer después**

- Michel Foucault, "¿Qué es un autor?", en *Entre filosofía y literatura. Obras esenciales, volumen I* (Paidós) — la conferencia de 1969.
- Frederick Mosteller y David Wallace, *Inference and Disputed Authorship: The Federalist* (Addison-Wesley, 1964) — el estudio clásico de la sección 3.
- John Burrows, "'Delta': a Measure of Stylistic Difference and a Guide to Likely Authorship", *Literary and Linguistic Computing* 17 (2002) — el artículo del método Delta.
- Los *Federalist Papers* completos son de dominio público y se encuentran en el Proyecto Gutenberg y en Wikisource.
