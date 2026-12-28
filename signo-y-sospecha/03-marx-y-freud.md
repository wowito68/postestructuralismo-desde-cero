---
title: "03 · Marx y Freud: la conciencia que no es dueña de sí"
layout: default
nav_order: 3
permalink: /signo-y-sospecha/marx-y-freud/
parent: "01 · El signo y la sospecha"
---
# 03 · Marx y Freud: la conciencia que no es dueña de sí

**Duración sugerida:** 3 a 4 horas, repartidas en dos o tres sesiones. La mitad del tiempo es lectura de fuentes.

**Requisitos previos:** las clases 01 y 02 ayudan a ver las conexiones, pero esta se puede leer sola. Para el código basta saber leer conjuntos y diccionarios de Python.

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

Esta clase lee juntos a dos autores que rara vez se estudian en la misma sesión: Karl Marx, el crítico de la economía política, y Sigmund Freud, el inventor del psicoanálisis. Los une una idea que el filósofo Paul Ricoeur, en 1965, atribuyó también a Nietzsche: lo que la conciencia cree de sí misma no es la verdad sobre ella, y hay que descifrarlo como se descifra un texto disfrazado. Ricoeur llamó a los tres "maestros de la sospecha".

Las lecturas son fragmentos de *El dieciocho brumario de Luis Bonaparte* (1852), del prólogo a la *Contribución a la crítica de la economía política* (1859) y de *El capital* (1867), de Marx; y de *La interpretación de los sueños* (1900) y de "Una dificultad del psicoanálisis" (1917), de Freud. Todos son de dominio público, y las traducciones al español son propias, desde el alemán. Al final están los enlaces a los textos completos.

Marx y Freud son autores sobre los que se discute mucho fuera de la filosofía, por razones políticas o clínicas. Esta clase no pretende decidir si el marxismo o el psicoanálisis tienen razón como teorías de la sociedad o de la mente. Le interesa algo más limitado: la **forma** de sospecha que inventaron y que el estructuralismo y el postestructuralismo heredarán.

## Qué aprenderás

- Explicar qué quiere decir que "no es la conciencia la que determina el ser, sino el ser social el que determina la conciencia", y qué no quiere decir.
- Leer el análisis del **fetichismo de la mercancía** y entender por qué una relación entre personas puede aparecer como una relación entre cosas.
- Distinguir una teoría de la **ideología** de una simple acusación de mentir.
- Explicar la distinción de Freud entre el contenido **manifiesto** y los pensamientos **latentes** del sueño, y por qué compara el sueño con un jeroglífico.
- Definir la **condensación** y el **desplazamiento** y la **sobredeterminación**.
- Reconstruir las "tres heridas" del narcisismo humano según Freud.
- Comprobar con un programa que un valor puede cambiar sin que cambie ninguna cosa, y que un sueño breve puede ser la compresión de muchos pensamientos.
- Reconocer la estructura común de la "hermenéutica de la sospecha" y las críticas de Popper y otros.

## 1. Intuición: ¿sabes por qué piensas lo que piensas?

Piensa en algo que te parezca evidente: que el dinero tiene valor, que el trabajo duro merece recompensa, que tus sueños de anoche no significaban nada, que elegiste tu carrera por vocación. Ahora pregúntate cómo llegaste a pensar eso. Si la respuesta es "porque es verdad" o "porque lo decidí", tanto Marx como Freud te dirían que esa es exactamente la respuesta que la conciencia da cuando no ve lo que la determina.

Para Marx, muchas ideas que nos parecen naturales y universales, como que las cosas valen por sí mismas o que el mercado es libre, son producto de una forma particular de organizar la producción, y nos parecen naturales porque esa forma se oculta a sí misma. Para Freud, muchos actos que nos parecen accidentales, como un olvido, un lapsus o un sueño absurdo, son producto de deseos que no queremos reconocer, y nos parecen accidentales porque la censura de la mente los disfraza.

En los dos casos, la conciencia no miente a sabiendas. Cree sinceramente lo que cree. Pero lo que cree es un **síntoma** de algo que no ve, y para entenderlo hay que leerlo como se lee un texto en clave. Esta idea de leer la conciencia como un texto cifrado es el puente entre los maestros de la sospecha y el postestructuralismo, para el cual todo, incluido el sujeto, es un texto que hay que leer.

## 2. Marx: contexto mínimo

Karl Marx (1818 a 1883) estudió derecho y filosofía en Bonn y Berlín, donde se formó en el ambiente de los jóvenes hegelianos. Fue periodista, fue expulsado de Alemania, de Francia y de Bélgica, y vivió desde 1849 en Londres, donde escribió la mayor parte de su obra con el apoyo de su amigo Friedrich Engels. Su proyecto principal fue una "crítica de la economía política", es decir, un análisis de las categorías con las que los economistas de su tiempo, como Adam Smith y David Ricardo, describían la sociedad capitalista. El primer tomo de *El capital* apareció en 1867.

Para esta clase importan tres ideas de Marx: que la historia se hace bajo condiciones heredadas, que las formas de conciencia dependen de las relaciones sociales de producción, y que en la sociedad capitalista las relaciones entre personas aparecen como relaciones entre cosas. Las tres anticipan, cada una a su manera, la tesis estructuralista de que el sujeto no es el origen del sentido.

## 3. Lectura 1: la historia y el disfraz

**Contexto.** *El dieciocho brumario de Luis Bonaparte* (1852) analiza el golpe de Estado con el que Luis Napoleón Bonaparte, sobrino de Napoleón, disolvió la república francesa en diciembre de 1851. El título es irónico: el 18 de brumario, en el calendario revolucionario, fue el día del golpe del primer Napoleón, en 1799. Marx abre el libro con una observación sobre la manera en que los hombres hacen la historia.

> Los hombres hacen su propia historia, pero no la hacen a su libre arbitrio, bajo circunstancias elegidas por ellos mismos, sino bajo circunstancias que encuentran inmediatamente, que les son dadas y transmitidas. La tradición de todas las generaciones muertas oprime como una pesadilla el cerebro de los vivos. Y cuando parecen ocupados precisamente en transformarse y transformar las cosas, en crear algo que nunca existió, es precisamente en esas épocas de crisis revolucionaria cuando conjuran temerosos en su ayuda los espíritus del pasado, toman prestados sus nombres, sus consignas de guerra, su vestuario, para representar, con ese disfraz de antigüedad venerable y ese lenguaje prestado, la nueva escena de la historia universal.
>
> — Marx, *El dieciocho brumario de Luis Bonaparte*, cap. I (traducción propia)

Marx da ejemplos: Lutero se disfrazó de apóstol Pablo; la Revolución francesa se vistió alternativamente de república romana y de imperio romano. Y compara ese disfraz con el aprendizaje de una lengua: el principiante traduce todo a su lengua materna, y solo se apropia del espíritu de la nueva cuando puede moverse en ella sin recordar la vieja.

**Preguntas guía.**

1. ¿Qué parte de la primera frase afirma la libertad humana y qué parte la limita?
2. ¿Qué es "la tradición de todas las generaciones muertas"? Piensa en instituciones, en palabras, en costumbres.
3. ¿Por qué las épocas revolucionarias, que quieren crear algo nuevo, recurrirían precisamente a disfraces del pasado?
4. ¿Qué relación hay entre la imagen del "lenguaje prestado" y la lengua de Saussure, que el individuo "registra pasivamente"?

**Comentario.** La primera frase es una de las más citadas de Marx, y su equilibrio es lo que la hace interesante. No dice que la historia la hagan las fuerzas impersonales sin que los hombres intervengan, ni que los hombres hagan lo que quieren. Dice que la hacen, pero con materiales que no eligieron. Es la misma estructura que vimos en Saussure: el hablante produce frases nuevas, pero con una lengua que no inventó y que no puede cambiar a voluntad.

La imagen del disfraz agrega algo que Saussure no tiene: la idea de que los actores de la historia no entienden del todo lo que hacen, y que se lo representan con un vocabulario que no corresponde a su situación. Los revolucionarios franceses de 1789 creían estar restaurando las virtudes de la república romana; Marx sostiene que, en realidad, estaban abriendo paso a la sociedad burguesa moderna. Lo que decían de sí mismos no era la verdad de lo que hacían. Esa distancia entre lo que se dice y lo que se hace es el núcleo de la teoría de la ideología.

La comparación con el aprendizaje de una lengua es especialmente fértil para este curso. Marx sugiere que pensar la historia es como hablar una lengua, y que se puede hablar una lengua prestada sin dominarla. El estructuralismo llevará esta analogía hasta el final, y tratará las sociedades, los mitos y las ideologías como lenguas.

## 4. Lectura 2: el ser social y la conciencia

**Contexto.** En el prólogo a la *Contribución a la crítica de la economía política* (1859), Marx resume en un párrafo el "hilo conductor" de sus investigaciones. Es el texto clásico del llamado **materialismo histórico**.

> En la producción social de su vida, los hombres entran en relaciones determinadas, necesarias, independientes de su voluntad, relaciones de producción que corresponden a una determinada fase de desarrollo de sus fuerzas productivas materiales. El conjunto de estas relaciones de producción forma la estructura económica de la sociedad, la base real sobre la que se levanta una superestructura jurídica y política, y a la que corresponden determinadas formas sociales de conciencia. El modo de producción de la vida material condiciona el proceso de la vida social, política y espiritual en general. **No es la conciencia de los hombres la que determina su ser, sino, por el contrario, su ser social el que determina su conciencia.**
>
> — Marx, *Contribución a la crítica de la economía política*, prólogo (traducción propia)

**Preguntas guía.**

1. ¿Qué son las "relaciones de producción"? Da un ejemplo de la sociedad medieval y otro de la actual.
2. ¿Por qué Marx dice que esas relaciones son "independientes de su voluntad"?
3. ¿Qué cosas formarían parte de la "superestructura"? ¿La lengua? ¿La ciencia? ¿El arte?
4. Distingue "determinar" y "condicionar". ¿Usa Marx los dos verbos en el mismo sentido?
5. ¿Qué querría decir lo contrario: que la conciencia determina el ser? ¿Qué filósofos lo habrían sostenido?

**Comentario.** El pasaje distingue dos niveles. La **base** es la manera en que una sociedad produce lo que necesita para vivir: quién posee la tierra o las fábricas, quién trabaja para quién, con qué herramientas. La **superestructura** es todo lo que se levanta sobre esa base: el derecho, el Estado, la religión, la filosofía, el arte, las formas de conciencia. La tesis es que la base condiciona la superestructura, y no al revés.

Lo contrario, que la conciencia determina el ser, es la tesis que Marx atribuye a Hegel y a la tradición idealista: que la historia es la historia del espíritu, de las ideas que una época tiene de sí misma, y que los cambios sociales son consecuencia de cambios en las ideas. Marx invierte el orden. Para entender por qué una época piensa lo que piensa, hay que mirar primero cómo produce su vida.

Conviene notar que Marx usa dos verbos, "condiciona" (*bedingt*) y "determina" (*bestimmt*). El primero es más débil que el segundo. Una lectura mecánica del pasaje, según la cual cada idea es un reflejo directo de la economía, fue muy criticada dentro del propio marxismo. El mismo Engels escribió en 1890, en una carta a Joseph Bloch, que la producción es "en última instancia" el factor determinante, pero que ni él ni Marx habían afirmado nunca que fuera el único, y que la superestructura actúa a su vez sobre la base. El filósofo francés Louis Althusser, en los años sesenta, hablará de una causalidad "en última instancia" y de **sobredeterminación**, una palabra que tomará, como veremos, de Freud.

Para el curso, lo importante es la estructura de la tesis: la conciencia no es transparente para sí misma, porque lo que la determina no está en ella. Una persona puede creer que sus ideas sobre la justicia vienen de su razón, cuando en realidad, según Marx, expresan su posición en las relaciones de producción.

## 5. Lectura 3: el fetichismo de la mercancía

**Contexto.** El primer capítulo de *El capital* analiza la mercancía, el objeto que se produce para ser vendido. Marx empieza por una observación sencilla: en el mercado, las cosas se intercambian en ciertas proporciones, por ejemplo, veinte varas de lienzo por una levita. Esa proporción parece una propiedad de las cosas, como su peso o su color. Marx sostiene que no lo es: el valor de una mercancía depende del trabajo social necesario para producirla. En la sección 4 del capítulo explica por qué, sin embargo, aparece como una propiedad natural.

> El misterio de la forma mercancía consiste sencillamente, pues, en que devuelve a los hombres, como un espejo, los caracteres sociales de su propio trabajo como caracteres objetivos de los productos del trabajo mismos, como propiedades naturales sociales de estas cosas; y por eso también devuelve la relación social de los productores con el trabajo total como una relación social entre objetos, existente fuera de ellos. Por este *quid pro quo*, los productos del trabajo se convierten en mercancías, en cosas sensiblemente suprasensibles o sociales. [...] Es solo la relación social determinada de los hombres mismos la que adopta aquí para ellos la forma fantasmagórica de una relación entre cosas. Para encontrar una analogía, tenemos que huir a la región nebulosa del mundo religioso. Allí, los productos de la cabeza humana parecen figuras independientes, dotadas de vida propia, que se relacionan entre sí y con los hombres. Así ocurre en el mundo de las mercancías con los productos de la mano humana. A esto llamo el **fetichismo** que se adhiere a los productos del trabajo en cuanto se producen como mercancías, y que por eso es inseparable de la producción de mercancías.
>
> — Marx, *El capital*, libro I, cap. 1, §4 (traducción propia)

En el mismo párrafo, entre las dos partes citadas, Marx hace una comparación con la vista: la luz que un objeto refleja nos parece la forma del objeto mismo y no un estímulo de nuestro nervio óptico, pero en la vista hay realmente una relación física entre dos cosas, el objeto y el ojo. En la mercancía, en cambio, el valor no tiene nada que ver con la naturaleza física del objeto.

**Preguntas guía.**

1. ¿Qué es un "fetiche" en el uso antropológico de la palabra? ¿Por qué Marx la elige?
2. Explica con tus palabras el *quid pro quo*: ¿qué se toma por qué?
3. ¿Qué querría decir que una cosa es "sensiblemente suprasensible"? Piensa en un billete.
4. ¿Por qué la comparación con la vista no es perfecta, según el propio Marx?
5. Compara este pasaje con la imagen de las monedas gastadas de Nietzsche, en la clase 02.

**Comentario.** Un fetiche, en la antropología del siglo XIX, era un objeto al que se atribuían poderes sobrenaturales: un amuleto que protege, una figura que cura. Marx usa la palabra con ironía: los economistas modernos, que se creían racionales, atribuyen a las mercancías un poder casi mágico, el de valer por sí mismas, cuando ese valor es en realidad el producto del trabajo humano organizado de cierta manera.

El *quid pro quo*, "algo por algo", es una confusión: se toma una relación entre personas por una relación entre cosas. Cuando digo que una levita vale veinte varas de lienzo, parece que hablo de la levita y del lienzo. Pero, según Marx, hablo de la relación entre el sastre y el tejedor, y de la cantidad de trabajo que la sociedad dedica a cada cosa. Esa relación social desaparece de la vista y queda solo la relación entre los objetos.

"Sensiblemente suprasensible" es una fórmula paradójica que describe muy bien un billete: es un pedazo de papel que se puede tocar, pero lo que lo hace valioso no se puede tocar, porque depende de una red de acuerdos sociales. Nadie puede ver el valor de un billete examinando el papel con un microscopio.

La comparación con Saussure es inevitable, y los estructuralistas la hicieron. Saussure dice que el valor de una palabra depende de su posición en un sistema; Marx dice que el valor de una mercancía depende de su posición en un sistema de trabajo social. Saussure dice que el hablante olvida el sistema y cree que la palabra significa por sí misma; Marx dice que el productor olvida las relaciones sociales y cree que la mercancía vale por sí misma. La diferencia es que Marx añade una pregunta política: ¿a quién beneficia ese olvido?

## 6. Qué es la ideología

Los tres textos permiten precisar una palabra que se usa mucho y se entiende poco: **ideología**. En el sentido que la tradición marxista le dio, una ideología no es simplemente un conjunto de ideas políticas, como cuando se habla de "la ideología de un partido", ni una mentira deliberada. Es un conjunto de representaciones que:

- presentan como natural, universal o eterno algo que es histórico y particular;
- ocultan las relaciones sociales que las producen;
- son creídas sinceramente por quienes las sostienen;
- y cumplen una función: mantienen ciertas relaciones de poder.

En *La ideología alemana*, un manuscrito de 1845 y 1846 que Marx y Engels no publicaron, aparecen dos fórmulas que lo resumen. Una dice que las ideas de la clase dominante son, en cada época, las ideas dominantes. La otra compara la ideología con una cámara oscura, en la que la imagen aparece invertida. Engels, en una carta a Franz Mehring de 1893, la describió como un proceso que el pensador realiza con conciencia, pero con una "falsa conciencia": no conoce las fuerzas que lo mueven.

El rasgo decisivo es el tercero: la ideología se cree. Por eso no se combate desmintiendo, como se desmiente una mentira, sino explicando su origen, mostrando las relaciones que oculta. Es una crítica **genealógica**, en un sentido muy cercano al de Nietzsche: no dice "esto es falso", sino "esto tiene una historia que olvidaste".

## 7. Freud: contexto mínimo

Sigmund Freud (1856 a 1939) fue un médico neurólogo vienés. Trabajando con pacientes histéricos, primero con el método hipnótico de su colega Josef Breuer y luego con un método propio de "asociación libre", llegó a la conclusión de que muchos síntomas sin causa orgánica tenían un sentido: expresaban de manera disfrazada deseos o recuerdos que el paciente no podía admitir conscientemente. Llamó **inconsciente** a esa parte de la vida psíquica que actúa sin que el sujeto lo sepa, y **represión** al mecanismo que la mantiene fuera de la conciencia.

*La interpretación de los sueños*, publicada a fines de 1899 con fecha de 1900, es el libro en que Freud presenta por primera vez su teoría de manera completa. Sostiene que todo sueño es la realización disfrazada de un deseo, y que el sueño se puede interpretar como se descifra una escritura.

## 8. Lectura 4: el sueño como escritura

**Contexto.** El capítulo VI del libro, titulado "El trabajo del sueño", empieza distinguiendo dos cosas que las teorías anteriores confundían: el **contenido manifiesto** del sueño, lo que recordamos al despertar, y los **pensamientos latentes**, lo que el sueño quiere decir y que la interpretación descubre.

> Los pensamientos del sueño y el contenido del sueño se nos presentan como dos exposiciones del mismo contenido en dos lenguas distintas, o, mejor dicho, el contenido del sueño se nos aparece como una transferencia de los pensamientos del sueño a otro modo de expresión, cuyos signos y leyes de construcción debemos aprender a conocer comparando el original con la traducción.
>
> — Freud, *La interpretación de los sueños*, cap. VI (traducción propia)

> El contenido del sueño está dado, por así decirlo, en una escritura de imágenes, cuyos signos hay que transferir uno por uno a la lengua de los pensamientos del sueño. [...] Pues bien, el sueño es un jeroglífico de ese tipo, y nuestros predecesores en el campo de la interpretación de los sueños cometieron el error de juzgar el jeroglífico como una composición pictórica. Como tal, les pareció absurdo y sin valor.
>
> — *La interpretación de los sueños*, cap. VI

En la parte que omití, Freud da un ejemplo. Imagina un acertijo de imágenes, lo que en francés y alemán se llama *rebus*: una casa con un bote en el techo, luego una letra suelta, luego una figura que corre y a la que le falta la cabeza. Si lo miramos como un cuadro, es absurdo: los botes no van en los techos y la gente no corre sin cabeza. Pero si leemos cada figura como una sílaba o una palabra, el conjunto forma una frase con sentido. El error, dice Freud, es tratar el sueño como un cuadro en vez de tratarlo como una escritura.

**Preguntas guía.**

1. ¿Qué tienen en común un sueño, un jeroglífico y un *rebus*?
2. ¿Por qué Freud corrige "dos lenguas distintas" por "una transferencia a otro modo de expresión"? ¿Qué diferencia hay?
3. Si el contenido del sueño es una traducción, ¿cuál es la lengua original y cuál la de llegada?
4. Freud dice que hay que aprender los "signos y leyes de construcción" del sueño. ¿A qué se parece eso en la lingüística de Saussure?
5. ¿Por qué el *rebus* es absurdo como cuadro y sensato como escritura?

**Comentario.** La metáfora central es lingüística, y eso no es un detalle. Freud no dice que el sueño sea una imagen que hay que contemplar, sino un texto que hay que leer. Y un texto en una escritura peculiar, en la que las imágenes no valen por lo que representan, sino por su función en una cadena, como en el *rebus*, donde un bote no significa "bote" sino un sonido. Es exactamente la distinción entre significación y valor de Saussure, aplicada a las imágenes: lo que importa no es lo que la figura representa, sino lo que hace en el sistema.

La corrección de "dos lenguas" por "transferencia" también es significativa. Dos lenguas son dos sistemas completos y simétricos, y se puede traducir de una a otra en las dos direcciones. Freud prefiere decir que el sueño transfiere los pensamientos a otro modo de expresión, que tiene sus propias reglas y que no es simétrico: el sueño deforma, comprime y desplaza. Lo que se pierde en esa transferencia, y lo que se gana, es lo que estudia el resto del capítulo.

Esta idea, que el inconsciente funciona como una escritura con sus propias leyes, será la base de la lectura de Jacques Lacan en los años cincuenta, resumida en su fórmula: "el inconsciente está estructurado como un lenguaje". Y Jacques Derrida, en "Freud y la escena de la escritura" (1966), se apoyará en este capítulo y en un breve texto de Freud de 1925 sobre una "pizarra mágica", un juguete para escribir y borrar, para sostener que Freud pensaba la mente como una forma de escritura y no de voz.

## 9. Lectura 5: condensación y desplazamiento

**Contexto.** Freud identifica varios mecanismos del trabajo del sueño. Los dos principales son la **condensación** y el **desplazamiento**.

> Lo primero que le queda claro al investigador que compara el contenido del sueño con los pensamientos del sueño es que aquí se ha realizado un grandioso trabajo de condensación. El sueño es escueto, pobre, lacónico, comparado con la amplitud y la riqueza de los pensamientos del sueño.
>
> — *La interpretación de los sueños*, cap. VI, A (traducción propia)

> El sueño está, por así decirlo, centrado de otra manera: su contenido está ordenado alrededor de elementos distintos de los pensamientos del sueño.
>
> — *La interpretación de los sueños*, cap. VI, B

En el resto de la sección A, Freud muestra con sus propios sueños que cada elemento del contenido manifiesto está conectado con varios pensamientos latentes a la vez. Un personaje del sueño puede tener la cara de una persona, el nombre de otra y la profesión de una tercera. Llama a esto **sobredeterminación**: cada elemento del sueño está determinado no por una causa, sino por varias, que convergen en él. En la sección B muestra que lo que en el sueño parece más importante, lo más vívido o lo que ocupa más espacio, a menudo es un detalle secundario de los pensamientos latentes, mientras que lo esencial aparece de pasada o no aparece. La intensidad psíquica se ha desplazado de un elemento a otro.

**Preguntas guía.**

1. Explica la condensación con un ejemplo inventado: un sueño de una sola imagen que exprese tres pensamientos distintos.
2. ¿Qué diferencia hay entre decir que un elemento del sueño tiene **una** causa oculta y decir que está **sobredeterminado**?
3. ¿Para qué serviría el desplazamiento? ¿Qué gana la mente al poner el acento en un detalle secundario?
4. ¿Se te ocurren casos fuera del sueño en los que algo importante se disimula desplazando la atención a un detalle?

**Comentario.** La condensación es una forma de compresión. Un sueño de diez segundos puede requerir páginas de interpretación, porque cada imagen anuda varios pensamientos. La sobredeterminación es la consecuencia: si una imagen condensa varios pensamientos, no tiene una sola causa, sino un haz de causas. Esto tiene una consecuencia metodológica importante: la interpretación de un sueño nunca está completa, porque cada elemento remite a varios hilos, y cada hilo a otros. Freud llamó **ombligo del sueño** al punto en que la interpretación toca lo desconocido y ya no puede seguir.

El desplazamiento tiene una función: la **censura**. Los pensamientos latentes que más importan son, a menudo, los más inaceptables para la conciencia, porque expresan deseos reprimidos. El sueño los deja pasar, pero disfrazados: les quita intensidad y se la da a un elemento inocente que está asociado con ellos. Así el deseo se expresa sin despertar al durmiente, sin escandalizar a la conciencia. Lo que en el sueño parece central es una cortina; lo importante está en los márgenes.

Este último punto es crucial para el postestructuralismo. Derrida hará de la lectura de los márgenes, de las notas al pie, de las palabras que un texto usa de pasada, un método: lo que un texto dice de sí mismo en su centro no es necesariamente lo que lo sostiene. Y Lacan, siguiendo al lingüista Roman Jakobson, identificará la condensación con la **metáfora**, una palabra en lugar de otra, y el desplazamiento con la **metonimia**, una palabra junto a otra. Veremos esa identificación en el módulo 07.

## 10. Lectura 6: las tres heridas del narcisismo

**Contexto.** En un artículo breve de 1917, "Una dificultad del psicoanálisis", Freud explica por qué su teoría encuentra tanta resistencia. No es, dice, por dificultades intelectuales, sino afectivas: el psicoanálisis hiere el amor propio de la humanidad. Y lo hace en una serie con otras dos heridas anteriores. La primera, cosmológica, fue la de Copérnico, que sacó a la Tierra del centro del universo. La segunda, biológica, fue la de Darwin, que mostró que el ser humano desciende de otros animales. La tercera es la psicológica.

> Cuando [la teoría de Copérnico] encontró reconocimiento general, el amor propio humano había sufrido su primera ofensa, la cosmológica. [...] Esta es la segunda ofensa al narcisismo humano, la biológica.
>
> — Freud, "Una dificultad del psicoanálisis" (traducción propia)

Para explicar la tercera, Freud imagina que el psicoanálisis le habla al yo de un paciente que sufre síntomas que no entiende, como pensamientos que lo asaltan o impulsos que no puede controlar:

> "No ha entrado en ti nada extraño; una parte de tu propia vida anímica se ha sustraído a tu conocimiento y al dominio de tu voluntad. Por eso eres tan débil en la defensa: luchas con una parte de tu fuerza contra la otra parte, y no puedes reunir toda tu fuerza como contra un enemigo exterior. [...] Ellas se rebelaron y siguieron sus propios caminos oscuros para sustraerse a la represión, se procuraron su derecho de un modo que ya no puede parecerte bien. Cómo lo consiguieron y qué caminos recorrieron, eso no lo supiste; solo el resultado de ese trabajo, el síntoma que sientes como sufrimiento, llegó a tu conocimiento."
>
> — "Una dificultad del psicoanálisis"

Y concluye:

> Pero las dos revelaciones, que la vida pulsional de la sexualidad no se puede domar del todo en nosotros, y que los procesos anímicos son en sí inconscientes y solo son accesibles al yo y sometidos a él a través de una percepción incompleta y poco fiable, equivalen a la afirmación de que **el yo no es dueño en su propia casa**.
>
> — "Una dificultad del psicoanálisis"

**Preguntas guía.**

1. ¿Qué tienen en común las tres heridas? ¿Qué lugar privilegiado pierde el ser humano en cada una?
2. ¿Por qué Freud dice que la resistencia al psicoanálisis es afectiva y no intelectual? ¿Es un buen argumento a favor del psicoanálisis?
3. En el discurso al yo, ¿quién es el "enemigo"? ¿Por qué no puede combatirlo como a uno exterior?
4. ¿Qué quiere decir que los procesos psíquicos son accesibles al yo solo por una "percepción incompleta y poco fiable"? Compara con Descartes, para quien lo que pienso es lo más cierto.
5. ¿Hay una cuarta herida? Piensa en la neurociencia o en la inteligencia artificial.

**Comentario.** Las tres heridas tienen la misma forma: el ser humano creía ocupar un centro y descubre que no lo ocupa. No está en el centro del universo, no está en la cima de una creación separada de los animales, y no está en el centro de su propia mente. Freud se coloca a sí mismo en la serie de Copérnico y Darwin, lo cual es, por cierto, poco modesto. Pero la estructura de la serie es útil para entender el postestructuralismo, que a menudo se presenta como una cuarta herida: el descentramiento del sujeto respecto del lenguaje.

El argumento de la resistencia afectiva tiene un problema que sus críticos señalaron pronto: sirve para descalificar cualquier objeción. Si alguien critica el psicoanálisis, el psicoanalista puede responder que esa crítica es una resistencia, y la crítica queda neutralizada sin ser discutida. Es una estrategia que encontraremos de nuevo, y que la sección de objeciones examina.

La comparación con Descartes es la más profunda. Para Descartes, como vimos en el curso de filosofía de la mente, lo único de lo que no puedo dudar es de mi pensamiento, y conozco mi mente mejor que cualquier otra cosa. Freud sostiene exactamente lo contrario: mi mente es lo que conozco peor, porque la mayor parte de ella es inconsciente y lo que percibo de ella es incompleto y engañoso. El sujeto cartesiano, transparente para sí mismo, es el que el psicoanálisis y luego el postestructuralismo ponen en crisis.

## 11. Lo que tienen en común: la hermenéutica de la sospecha

Ricoeur describió lo que une a Marx, Nietzsche y Freud con tres rasgos, que podemos reconstruir así.

1. **La conciencia como efecto.** Lo que la conciencia cree de sí misma no es un punto de partida, sino un resultado. En Marx, de las relaciones sociales; en Nietzsche, de la historia de los valores y de la gramática; en Freud, del deseo inconsciente.
2. **El sentido como disfraz.** El sentido manifiesto, lo que se dice o se cree, oculta un sentido latente. La ideología disfraza las relaciones de poder; la moral disfraza el resentimiento; el sueño disfraza el deseo.
3. **La interpretación como desciframiento.** Entender no es aceptar lo que se dice, sino reconstruir el proceso que lo produjo. Las tres teorías son, en ese sentido, teorías de la **lectura**.

Hay una diferencia importante con el postestructuralismo, que conviene marcar desde ahora. Los tres maestros de la sospecha creen que detrás del disfraz hay una verdad: las relaciones de producción, la voluntad de poder, el deseo reprimido. El intérprete que descifra el disfraz llega a esa verdad. Los postestructuralistas serán más radicales, o más escépticos, según se mire: pondrán en duda que haya un último nivel, una verdad final debajo de los disfraces. Para Derrida, debajo de cada texto hay otro texto. Para Foucault, debajo de cada discurso no hay una verdad reprimida, sino otros discursos y otras relaciones de poder. La sospecha se vuelve contra sí misma.

## 12. Ejemplo en Python sin dependencias

El programa ilustra dos ideas de esta clase. La primera es la de Marx: el valor de una mercancía parece una propiedad de las cosas, pero se calcula a partir de una relación social, las horas de trabajo, y puede cambiar sin que cambie ninguna cosa. El ejemplo de las veinte varas de lienzo por una levita es del propio Marx. Las horas son inventadas.

La segunda es la de Freud: un sueño breve puede condensar muchos pensamientos, y el desplazamiento puede mover la intensidad de un elemento penoso a uno inocente. Los pensamientos latentes son inventados y no pretenden ser una interpretación clínica, solo un modelo de la estructura que Freud describe.

```python
"""Clase 03: el valor como relación social (Marx) y el trabajo del sueño (Freud)."""

# 1. Marx: "20 varas de lienzo = 1 levita". La equivalencia parece una propiedad
#    de las cosas, pero se calcula a partir de las horas de trabajo social.
horas = {"lienzo (vara)": 0.5, "levita": 10, "té (libra)": 2.5, "trigo (cuartal)": 5}

def equivalencias(horas, base="levita"):
    return {cosa: round(horas[base] / h, 2) for cosa, h in horas.items() if cosa != base}

print("1 levita =", equivalencias(horas))

# Un telar nuevo reduce a la mitad el trabajo del lienzo. Ninguna vara cambia físicamente.
horas_telar = dict(horas, **{"lienzo (vara)": 0.25})
print("con el telar nuevo, 1 levita =", equivalencias(horas_telar))

# 2. Freud: la condensación. Cada pensamiento latente es un conjunto de elementos.
latentes = {
    "temo no terminar la tesis":       {"examen", "reloj", "profesor"},
    "mi padre esperaba más de mí":     {"profesor", "casa", "reloj"},
    "envidio a mi hermana":            {"casa", "vestido", "fiesta"},
    "quiero irme de viaje":            {"tren", "reloj", "fiesta"},
    "me avergüenza el dinero":         {"vestido", "examen", "casa"},
    "extraño la casa de la infancia":  {"casa", "jardín", "tren"},
}

def condensar(latentes):
    """Elige pocos elementos manifiestos que toquen todos los pensamientos (cobertura voraz)."""
    sin_cubrir, sueño = set(latentes), []
    while sin_cubrir:
        candidatos = {e for t in sin_cubrir for e in latentes[t]}
        mejor = max(sorted(candidatos), key=lambda e: sum(e in latentes[t] for t in sin_cubrir))
        sueño.append(mejor)
        sin_cubrir = {t for t in sin_cubrir if mejor not in latentes[t]}
    return sueño

sueño = condensar(latentes)
total = len({e for es in latentes.values() for e in es})
print("sueño manifiesto:", sueño, f"({len(sueño)} elementos para {len(latentes)} pensamientos y {total} elementos latentes)")
for e in sueño:
    print(f"  '{e}' está sobredeterminado por {sum(e in es for es in latentes.values())} pensamientos")

# 3. Freud: el desplazamiento. La censura quita intensidad a lo penoso y la pasa a un vecino inocente.
afecto = {"temo no terminar la tesis": 3, "mi padre esperaba más de mí": 9,
          "envidio a mi hermana": 7, "quiero irme de viaje": 1,
          "me avergüenza el dinero": 6, "extraño la casa de la infancia": 2}
penoso = {"profesor", "vestido"}          # elementos que la censura no deja pasar con su carga
inocente = {"profesor": "reloj", "vestido": "jardín"}

def intensidades(desplazar):
    carga = {}
    for t, es in latentes.items():
        for e in es:
            destino = inocente[e] if desplazar and e in penoso else e
            carga[destino] = carga.get(destino, 0) + afecto[t]
    return sorted(carga.items(), key=lambda kv: -kv[1])

print("intensidad sin censura:", intensidades(False)[:3])
print("intensidad con censura:", intensidades(True)[:3])

# Salida:
# 1 levita = {'lienzo (vara)': 20.0, 'té (libra)': 4.0, 'trigo (cuartal)': 2.0}
# con el telar nuevo, 1 levita = {'lienzo (vara)': 40.0, 'té (libra)': 4.0, 'trigo (cuartal)': 2.0}
# sueño manifiesto: ['casa', 'reloj'] (2 elementos para 6 pensamientos y 8 elementos latentes)
#   'casa' está sobredeterminado por 4 pensamientos
#   'reloj' está sobredeterminado por 3 pensamientos
# intensidad sin censura: [('casa', 24), ('reloj', 13), ('vestido', 13)]
# intensidad con censura: [('reloj', 25), ('casa', 24), ('jardín', 15)]
```

**Cómo leer la salida.** La primera línea es la tabla de equivalencias de un mercado: una levita vale veinte varas de lienzo, cuatro libras de té o dos cuartales de trigo. Parece una propiedad de la levita, como su peso. La segunda línea muestra que no lo es. Un telar nuevo reduce a la mitad el trabajo necesario para producir lienzo, y la levita pasa a valer cuarenta varas, aunque ni la levita ni el lienzo cambiaron en nada físico. Lo que cambió es una relación social, la distribución del trabajo, y ese cambio aparece como un cambio en las cosas. Es el *quid pro quo* del fetichismo.

El sueño manifiesto tiene solo dos elementos, "casa" y "reloj", para seis pensamientos latentes y ocho elementos distintos. Esa es la condensación: el sueño es "escueto, pobre, lacónico" comparado con lo que expresa. Cada elemento está sobredeterminado: "casa" toca cuatro pensamientos y "reloj" tres. Si se interpretara "casa" con una sola causa, se perdería la mayor parte de su sentido.

El desplazamiento se ve en las intensidades. Sin censura, "casa" es el elemento más cargado de afecto, seguido de "reloj" y "vestido". Con censura, la carga de "profesor", ligado al pensamiento más penoso, el del padre, se desplaza a "reloj", que pasa a ser el elemento más intenso, y la de "vestido" se desplaza a "jardín". El soñante recordaría sobre todo un reloj y un jardín, y no vería por qué; el analista sospecharía que lo importante está en otra parte.

**Lo que el ejemplo no muestra.** En el modelo, los pensamientos latentes están escritos de antemano, y el programa sabe qué elementos son penosos. En la clínica, el analista no tiene esa lista; la reconstruye a partir de las asociaciones del paciente, y nada garantiza que la reconstrucción sea única. Esa es, precisamente, una de las objeciones más serias al psicoanálisis, como veremos ahora. Algo parecido pasa con Marx: el modelo supone que las horas de trabajo social se pueden medir, y esa suposición es una de las más discutidas de su teoría.

## 13. Objeciones y límites

**La falsabilidad.** El filósofo de la ciencia Karl Popper, en *Conjeturas y refutaciones* (1963), contó que en su juventud lo impresionó que el marxismo y el psicoanálisis pudieran explicarlo todo. Cualquier conducta, la de quien se sacrifica por otro y la de quien lo traiciona, encontraba una explicación psicoanalítica. Cualquier hecho político confirmaba la teoría marxista. Popper concluyó que esa capacidad no era una virtud, sino un defecto: una teoría que ningún hecho posible puede contradecir no dice nada sobre el mundo. Propuso la **falsabilidad** como criterio para distinguir la ciencia de lo que no lo es, y puso al marxismo y al psicoanálisis del lado de lo segundo, aunque reconoció que el marxismo había hecho predicciones falsables en su origen y que sus seguidores las habían reinterpretado cuando fallaron.

**La resistencia como argumento.** Es la objeción de la sección 10, generalizada. Si cada crítica al psicoanálisis es una resistencia, y cada crítica al marxismo es ideología burguesa, las dos teorías se blindan contra toda objeción. Esto no prueba que sean falsas, pero sí que ese modo de responder no es legítimo. Una teoría de la sospecha tiene que poder aplicarse también a sí misma: ¿qué intereses o deseos ocultos tienen sus defensores?

**La falacia genética.** Explicar el origen de una creencia no prueba que sea falsa. Si alguien cree en la igualdad ante la ley porque es burgués, eso no muestra que la igualdad ante la ley sea mala. Si alguien es científico porque sublimó un deseo infantil de curiosidad sexual, eso no hace falsas sus teorías. La sospecha puede mostrar por qué alguien cree algo; no basta para mostrar si lo que cree es verdadero. Esta objeción también se aplica a la genealogía de Nietzsche.

**Las pruebas del psicoanálisis.** El filósofo Adolf Grünbaum, en *Los fundamentos del psicoanálisis* (1984), sostuvo, contra Popper, que el psicoanálisis sí hace afirmaciones contrastables, pero que las pruebas clínicas que Freud ofreció son débiles, porque las asociaciones del paciente pueden estar influidas por las expectativas del analista. La investigación posterior en psicología ha confirmado algunas ideas generales, como la importancia de los procesos mentales no conscientes, y ha rechazado otras, más específicas, de la teoría freudiana.

**El valor y el trabajo.** La teoría del valor trabajo, que Marx tomó de Ricardo y transformó, fue abandonada por la economía académica a partir de la llamada revolución marginalista de la década de 1870, que explicó los precios por la utilidad y la escasez y no por el trabajo. Los debates sobre si el análisis del fetichismo depende de esa teoría, o se puede sostener sin ella, siguen abiertos.

**El determinismo.** Las dos teorías corren el riesgo de reducir la conciencia a un mero reflejo, sea de la economía o del deseo. Ese riesgo lo vieron sus propios herederos: Engels, con la causalidad "en última instancia"; muchos psicoanalistas, con la importancia del yo y de la historia del sujeto. La versión más interesante de cada teoría no es la que dice que la conciencia no cuenta, sino la que dice que no es la única ni la primera en contar.

## 14. Qué hará el estructuralismo y el postestructuralismo con Marx y Freud

- **Louis Althusser** leerá a Marx con herramientas estructuralistas en *Pour Marx* y *Lire le Capital* (1965), y tomará de Freud la palabra **sobredeterminación** para describir cómo una contradicción social está determinada por muchas causas a la vez. Su ensayo sobre los "aparatos ideológicos del Estado" (1970) describirá la ideología como lo que convierte a los individuos en sujetos, y será una referencia para Foucault, que fue su alumno, aunque luego se apartará del concepto de ideología.
- **Jacques Lacan** propondrá un "retorno a Freud" leído con Saussure y Jakobson, y hará del inconsciente una cadena de significantes.
- **Gilles Deleuze y Félix Guattari**, en *El anti-Edipo* (1972), combinarán y criticarán a Marx y a Freud a la vez, acusando al psicoanálisis de encerrar el deseo en el triángulo familiar.
- **Michel Foucault** desconfiará de la idea de una verdad reprimida que el intérprete libera. En *La voluntad de saber* (1976) criticará lo que llama la "hipótesis represiva": la idea de que la sexualidad estuvo silenciada y el psicoanálisis la liberó.

La lección general es que el postestructuralismo hereda la sospecha, pero desconfía del punto final. Ya no hay una base económica ni un deseo originario que lo explique todo; hay sistemas, discursos y diferencias que se remiten unos a otros.

## 15. Ejercicios

1. Explica con un ejemplo actual la frase "los hombres hacen su propia historia, pero no bajo circunstancias elegidas por ellos mismos".
2. Da un ejemplo de algo que forme parte de la superestructura según Marx y explica cómo podría depender de la base. Luego da un argumento de que también actúa sobre la base.
3. Aplica el análisis del fetichismo a un objeto de hoy, como un teléfono, una marca de ropa o una criptomoneda. ¿Qué relación social aparece como propiedad de la cosa?
4. Distingue con un ejemplo una mentira, un error y una ideología.
5. Inventa un sueño breve, de dos o tres imágenes, y escribe cuatro pensamientos latentes que podría condensar. Señala qué elemento está más sobredeterminado.
6. Modifica el programa: agrega un pensamiento latente nuevo con elementos nuevos. ¿Cuántos elementos necesita ahora el sueño manifiesto? ¿Cambia el elemento más sobredeterminado?
7. Modifica el programa: cambia el destino del desplazamiento de "profesor" de "reloj" a "jardín". ¿Cuál es ahora el elemento más intenso? ¿Qué te dice eso sobre cómo el desplazamiento depende de las asociaciones?
8. **Sobre la lectura 6.** ¿Te parece que la inteligencia artificial es una cuarta herida del narcisismo humano? Escribe un párrafo con la forma de los de Freud.
9. **Sobre las objeciones.** Reconstruye como argumento la objeción de la falacia genética y aplícala a la genealogía de Nietzsche de la clase 02.
10. **Para conectar.** Compara el valor en Saussure y en Marx. ¿En qué se parecen, y qué agrega Marx que Saussure no tiene?

## 16. Respuestas razonadas

1. Una persona que funda una empresa toma una decisión propia, pero lo hace con las leyes, el idioma, la tecnología, los mercados y las costumbres que encuentra, que no eligió. Puede innovar, pero sus innovaciones tienen sentido solo dentro de ese mundo heredado, y a menudo se describe con palabras prestadas, como cuando una empresa tecnológica se presenta como una "revolución".
2. El derecho de propiedad es parte de la superestructura. Depende de la base porque su forma cambia con la manera de producir: en una sociedad feudal la tierra se hereda con obligaciones; en una capitalista se compra y se vende. Pero también actúa sobre la base: las leyes de patentes, por ejemplo, determinan qué tecnologías se desarrollan y quién se beneficia de ellas. Por eso Engels habla de acción recíproca y de determinación "en última instancia".
3. Con una marca de ropa: una camiseta con un logotipo cuesta mucho más que una idéntica sin él. La diferencia de precio aparece como una propiedad de la camiseta, su "valor de marca", pero lo que expresa es una red de relaciones sociales: el trabajo de quienes la cosieron, el de los publicistas, el prestigio social que el logotipo confiere. Ninguna de esas relaciones se ve en la tela.
4. Una mentira: decir que el producto es nuevo sabiendo que es usado. Un error: creer sinceramente que es nuevo porque el vendedor lo dijo. Una ideología: creer sinceramente que comprar productos nuevos es lo que una persona exitosa hace, sin ver que esa creencia la produce y la sostiene una industria que necesita vender. La mentira se corrige con la verdad; el error, con información; la ideología, con una explicación de su origen y su función.
5. Por ejemplo, un sueño con un tren que sale de una escuela. Pensamientos: quiero terminar mis estudios, temo dejar a mi familia, quiero viajar, extraño a un amigo que se fue en tren. El elemento más sobredeterminado es el tren, que toca tres pensamientos. La escuela toca uno o dos.
6. Si el pensamiento nuevo tiene solo elementos nuevos, el sueño necesita un elemento más, porque ninguno de los anteriores lo cubre. El más sobredeterminado sigue siendo "casa", porque el pensamiento nuevo no le suma ni le quita. Si el pensamiento nuevo incluyera "casa", "casa" pasaría a estar sobredeterminado por cinco pensamientos.
7. Con el desplazamiento de "profesor" a "jardín", "jardín" recibe la carga de "profesor" y la de "vestido", y pasa a ser el elemento más intenso del sueño, con 27, mientras "reloj" queda con su carga propia, 13. El elemento que domina el sueño depende de qué asociaciones usa la censura, no de qué pensamiento es más importante. Por eso Freud dice que el sueño está "centrado de otra manera".
8. Un ejemplo: "La cuarta ofensa, la computacional, nos la infligieron las máquinas que escriben, conversan y resuelven problemas que creíamos exclusivos de la inteligencia humana. No nos sacaron del centro del universo ni de la naturaleza ni de nuestra mente, sino de lo que creíamos nuestro privilegio más propio: el lenguaje y la razón." La pregunta es si es una herida comparable, o si lo que hiere es solo la imagen que teníamos de la inteligencia.
9. P1: la creencia en el valor de la humildad tiene su origen en el resentimiento de los débiles (Nietzsche). P2: el origen de una creencia no determina su verdad ni su valor. C: de la genealogía de la humildad no se sigue que la humildad no sea valiosa. Nietzsche podría responder que no pretende refutar la humildad, sino mostrar que no es eterna ni natural, y que una vez vista su historia ya no se la puede sostener con la misma inocencia.
10. Los dos sostienen que el valor no es una propiedad intrínseca del objeto, sino un efecto de su posición en un sistema: el sistema de la lengua en Saussure, el sistema del trabajo social en Marx. Los dos sostienen que ese sistema se olvida y el valor parece natural. Marx agrega tres cosas: una historia, porque el sistema cambia; una sustancia del valor, el trabajo, que Saussure no tiene, ya que para él el valor es puramente diferencial; y una pregunta política sobre quién se beneficia del olvido.

## 17. Conexión con el resto del curso

Con este módulo tenemos las tres piezas: el sistema de diferencias de Saussure, la genealogía de los conceptos de Nietzsche y la sospecha de Marx y Freud sobre la conciencia. El módulo 02 muestra cómo, en los años cincuenta y sesenta, un grupo de autores franceses combinó estas piezas en un programa ambicioso, el **estructuralismo**, que pretendía estudiar los mitos, el parentesco, la literatura y la cultura de masas como si fueran lenguas. Y muestra también cómo ese programa entró en crisis, en un coloquio de 1966, de la mano de un joven filósofo llamado Jacques Derrida.

## Recursos para profundizar

**Textos completos de las lecturas (gratuitos, dominio público)**

- [Marx, *Der achtzehnte Brumaire des Louis Bonaparte*, en el Marxists Internet Archive](https://www.marxists.org/deutsch/archiv/marx-engels/1852/brumaire/index.htm) — el texto completo, por capítulos (alemán).
- [Marx, *Zur Kritik der politischen Ökonomie*, en Projekt Gutenberg](https://projekt-gutenberg.org/authors/karl-marx/books/zur-kritik-der-politischen-oekonomie/) — con el prólogo de 1859 (alemán).
- [Marx, *Das Kapital*, cap. 1, §4, en textlog](https://www.textlog.de/kapital-fetischcharakter.html) — la sección sobre el fetichismo de la mercancía (alemán).
- [Freud, *Die Traumdeutung*, cap. VI, en Projekt Gutenberg](https://projekt-gutenberg.org/authors/sigmund-freud/books/sigmund-freud-die-traumdeutung/chapter/6) — el capítulo sobre el trabajo del sueño (alemán).
- [Freud, *Eine Schwierigkeit der Psychoanalyse*, en Project Gutenberg](https://www.gutenberg.org/ebooks/29097) — el artículo de 1917 completo (alemán).

**Panoramas (gratuitos)**

- [Stanford Encyclopedia of Philosophy, "Karl Marx"](https://plato.stanford.edu/entries/marx/) — panorama de su obra, con secciones sobre el materialismo histórico y la ideología (inglés).
- [Stanford Encyclopedia of Philosophy, "Ideology"](https://plato.stanford.edu/entries/ideology/) — los distintos conceptos de ideología, de Marx a la filosofía analítica (inglés).

**Para leer después**

- Paul Ricoeur, *Freud: una interpretación de la cultura* (Siglo XXI, 1970) — el libro donde aparecen los "maestros de la sospecha".
- Karl Popper, *Conjeturas y refutaciones* (Paidós) — el capítulo 1 tiene la crítica a Marx y a Freud discutida en la sección 13.
