---
title: "01 · Saussure: el signo, la lengua y el valor"
layout: default
nav_order: 1
permalink: /signo-y-sospecha/saussure/
parent: "01 · El signo y la sospecha"
---
# 01 · Saussure: el signo, la lengua y el valor

**Duración sugerida:** 3 a 4 horas, repartidas en dos o tres sesiones. Casi la mitad del tiempo es lectura de fuentes.

**Requisitos previos:** ninguno. Para el código basta saber leer diccionarios y bucles de Python.

**Herramientas:** papel y lápiz para anotar las lecturas; Python recomendado.

## Cómo leer esta clase

Esta clase alterna explicación y lectura de fuentes. Las lecturas son fragmentos del *Curso de lingüística general* de Ferdinand de Saussure, publicado en 1916 a partir de los apuntes de sus estudiantes. El texto francés es de dominio público y las traducciones al español son propias. Al final de la clase está el enlace al texto completo.

Cada lectura va precedida de una nota de contexto y seguida de **preguntas guía** y de un **comentario**. Lo más útil es leer el fragmento, intentar responder las preguntas por escrito, y solo después leer el comentario. Los corchetes dentro de una cita marcan aclaraciones mías; los puntos suspensivos entre corchetes, texto omitido.

Esta es la clase más técnica del módulo, y también la más importante para el resto del curso. Casi todas las palabras que usarán Derrida, Barthes, Lacan o Foucault (significante, significado, diferencia, sistema, valor) se definen aquí. Vale la pena leerla despacio.

## Qué aprenderás

- Explicar por qué Saussure separa la **lengua**, un sistema social, del **habla**, el uso individual, y qué gana con esa separación.
- Definir el **signo** como la unión de un **significante** y un **significado**, y explicar por qué no une una palabra con una cosa.
- Formular el principio de la **arbitrariedad del signo** y distinguir lo arbitrario de lo convencional y de lo libre.
- Distinguir **significación** y **valor**, y entender la tesis de que en la lengua "solo hay diferencias, sin términos positivos".
- Usar los ejemplos de Saussure (el ajedrez, el tren de las 8:45, *mouton* y *sheep*) para pensar la identidad dentro de un sistema.
- Distinguir las relaciones **sintagmáticas** de las **asociativas** o paradigmáticas, y la mirada **sincrónica** de la **diacrónica**.
- Comprobar con un programa que, en un modelo distribucional de palabras, el significado depende de las relaciones y no de los sonidos.
- Reconocer qué tomará el postestructuralismo de Saussure y en qué punto lo criticará.

## 1. Intuición: qué significa "pez"

Piensa en la palabra "pez". Si te pidieran explicar qué significa, probablemente dirías algo como "un animal que vive en el agua, respira por branquias y nada". Esa explicación parece describir algo que la palabra contiene, como una caja contiene un objeto.

Ahora piensa en la palabra "pescado". En español distinguimos el animal vivo que nada en el río del animal muerto que se come en un plato. En inglés, en cambio, *fish* sirve para los dos. En francés, *poisson* también. Una persona de habla inglesa que aprende español tiene que aprender no solo una palabra nueva, sino un corte nuevo en el mundo: el mismo animal cambia de nombre cuando sale del agua y llega a la cocina.

Hagamos la pregunta de otro modo. ¿Qué significa *fish*? Ya no coincide con "pez", porque cubre también lo que en español sería "pescado". ¿Y qué significa "pez"? Coincide con *fish* en el río, pero no en el plato. Lo que una palabra significa depende de qué otras palabras hay a su lado en la misma lengua. Si el español perdiera la palabra "pescado", "pez" ocuparía su lugar, y su significado se ampliaría sin que cambiara un solo sonido.

Esta observación, que parece pequeña, es el punto de partida de una revolución intelectual. Saussure la llevó hasta el final: si el contenido de cada palabra depende de las demás, entonces el significado no está "dentro" de las palabras, sino en las relaciones entre ellas. La lengua no es una lista de nombres para cosas que ya estaban separadas antes de nombrarlas, sino un sistema que recorta el mundo y el pensamiento de una manera particular.

## 2. Quién fue Saussure y qué es el *Curso*

Ferdinand de Saussure (Ginebra, 1857 a 1913) fue un lingüista suizo. A los veintiún años publicó un estudio sobre el sistema de las vocales en las lenguas indoeuropeas que lo hizo famoso entre los especialistas, porque dedujo la existencia de unos sonidos desaparecidos a partir de las regularidades del sistema; décadas después, el desciframiento del hitita confirmó parte de su hipótesis. Enseñó en París y luego en Ginebra, donde entre 1907 y 1911 dio tres cursos de lingüística general.

Saussure publicó muy poco en vida y no escribió el libro que lo hizo célebre. Tras su muerte, dos colegas, Charles Bally y Albert Sechehaye, reconstruyeron sus ideas a partir de los cuadernos de los estudiantes y de algunas notas suyas, y publicaron en 1916 el *Cours de linguistique générale*. Es importante saberlo por dos razones. La primera es que el texto tiene la claridad, y a veces la rigidez, de un manual armado por otros. La segunda es que los especialistas han discutido mucho cuánto se parece al pensamiento de Saussure: en 1996 se encontraron en Ginebra manuscritos suyos que muestran a un autor más dubitativo y radical que el del libro. En este curso leemos el *Curso* tal como se publicó, porque ese es el texto que leyeron los estructuralistas y los postestructuralistas.

La lingüística de su época era sobre todo histórica: estudiaba cómo una palabra del latín se convertía en una del francés, o qué raíz común tenían el sánscrito y el griego. Saussure no despreciaba ese trabajo, al que dedicó buena parte de su vida, pero sostuvo que antes de estudiar cómo cambia una lengua hay que entender qué es una lengua en un momento dado. Esa pregunta es la que da origen al *Curso*.

## 3. Lectura 1: la lengua y el habla

**Contexto.** En la introducción del *Curso*, Saussure se pregunta cuál es el objeto de la lingüística. El lenguaje en general le parece demasiado heterogéneo: tiene un lado físico (los sonidos), uno fisiológico (los órganos de la voz), uno psicológico (las ideas), uno individual y uno social. Propone entonces aislar una parte, la **lengua** (*langue*), y separarla del **habla** (*parole*).

> La lengua no es una función del sujeto que habla: es el producto que el individuo registra pasivamente. Nunca supone premeditación, y la reflexión solo interviene en ella para la actividad de clasificación de la que hablaremos más adelante.
>
> — Saussure, *Curso de lingüística general*, introducción, cap. III, §2 (traducción propia)

> Al separar la lengua del habla, se separa al mismo tiempo: 1.º lo que es social de lo que es individual; 2.º lo que es esencial de lo que es accesorio y más o menos accidental.
>
> — *Curso*, introducción, cap. III, §2

Poco después, Saussure da un paso que tendrá consecuencias enormes. Si la lengua es un sistema de signos, entonces es un caso de algo más general:

> La lengua es un sistema de signos que expresan ideas, y por eso es comparable a la escritura, al alfabeto de los sordomudos, a los ritos simbólicos, a las formas de cortesía, a las señales militares, etc. Solo que es el más importante de esos sistemas. Se puede concebir, entonces, una ciencia que estudie la vida de los signos en el seno de la vida social; formaría parte de la psicología social y, por lo tanto, de la psicología general. La llamaremos **semiología** (del griego *sēmeîon*, "signo"). Nos enseñaría en qué consisten los signos y qué leyes los rigen.
>
> — *Curso*, introducción, cap. III, §3

**Preguntas guía.**

1. ¿Qué quiere decir que el individuo "registra pasivamente" la lengua? Piensa en cómo aprendiste tu lengua materna.
2. Saussure dice que la lengua es "social" y el habla "individual". ¿Dónde está, entonces, la lengua? ¿En la cabeza de cada hablante, en un diccionario, en ningún lugar en particular?
3. ¿Por qué el habla sería "accesoria y más o menos accidental"? ¿Es accidental que alguien diga "te quiero" en un momento dado?
4. La lista de sistemas de signos incluye las formas de cortesía y los ritos. ¿Qué tienen en común con una lengua?
5. Si la semiología estudia "la vida de los signos en el seno de la vida social", ¿qué cosas que normalmente no llamamos signos podría estudiar?

**Comentario.** La distinción entre lengua y habla se parece a una que cualquier programador conoce: la diferencia entre una gramática y las frases que se escriben con ella, o entre un juego de reglas y las partidas que se juegan. La lengua es el código compartido; el habla, cada uso concreto. Saussure decide que la lingüística estudiará la lengua, no porque el habla no importe, sino porque solo la lengua forma un sistema con leyes estables. El habla es infinita y variada; la lengua es lo que hace posible esa variedad.

La lengua no está en ningún hablante en particular. Saussure la describe en otro lugar como un depósito que existe completo solo en la masa de los hablantes, como un diccionario del que cada uno tuviera un ejemplar, todos casi idénticos. Esa idea de un sistema que no pertenece a nadie y que todos usan es la que el estructuralismo extenderá después a los mitos, el parentesco, la moda o la literatura. Y es también la que los postestructuralistas pondrán en duda, cuando pregunten si un sistema así puede cerrarse alguna vez.

La palabra "pasivamente" es fuerte, y conviene marcarla. Saussure no dice que hablemos como autómatas: al hablar elegimos, combinamos, inventamos frases que nunca nadie dijo. Lo que dice es que el **código** con el que hacemos todo eso no lo elegimos. Nadie decide que "perro" designe al perro. Esta es la primera forma de una tesis que recorrerá todo el curso: el sujeto que habla no es el dueño de la lengua que habla.

Por último, la semiología. Saussure la anuncia y no la desarrolla. Medio siglo después, Roland Barthes la convertirá en un programa para leer la publicidad, la comida, la ropa o la lucha libre como sistemas de signos. Lo veremos en el módulo 02.

## 4. Lectura 2: la naturaleza del signo

**Contexto.** Al comienzo de la primera parte del *Curso*, Saussure ataca una idea muy antigua: que una lengua es una nomenclatura, una lista de nombres que corresponden a cosas. Esa idea está ya en el Génesis, cuando Adán nombra a los animales que Dios le presenta, y en la filosofía clásica, cuando se supone que primero están las ideas y luego las palabras que las etiquetan.

> Para ciertas personas, la lengua, reducida a su principio esencial, es una nomenclatura, es decir, una lista de términos que corresponden a otras tantas cosas. [...] Esta concepción es criticable en muchos aspectos. Supone ideas ya hechas que preexisten a las palabras. [...] El signo lingüístico no une una cosa y un nombre, sino un concepto y una imagen acústica. La imagen acústica no es el sonido material, cosa puramente física, sino la huella psíquica de ese sonido, la representación que nos dan de él nuestros sentidos.
>
> — *Curso*, primera parte, cap. I, §1 (traducción propia)

Saussure observa que podemos hablarnos a nosotros mismos o recitar mentalmente un poema sin mover los labios. Lo que tenemos en la mente, entonces, no son sonidos físicos, sino imágenes de sonidos. El signo es una entidad psíquica de dos caras, y para nombrar esas caras propone un vocabulario nuevo:

> Proponemos conservar la palabra **signo** para designar el total, y reemplazar *concepto* e *imagen acústica* respectivamente por **significado** y **significante**; estos dos últimos términos tienen la ventaja de marcar la oposición que los separa entre sí y del total del que forman parte.
>
> — *Curso*, primera parte, cap. I, §1

Con ese vocabulario formula el primer principio:

> El lazo que une el significante con el significado es arbitrario, o también, puesto que entendemos por signo el total que resulta de la asociación de un significante con un significado, podemos decir más sencillamente: **el signo lingüístico es arbitrario**.
>
> Así, la idea de "hermana" no está ligada por ninguna relación interior con la sucesión de sonidos *s-ö-r* [el francés *sœur*] que le sirve de significante; podría estar representada igualmente por cualquier otra: lo prueban las diferencias entre las lenguas y la existencia misma de lenguas diferentes. El significado "buey" tiene por significante *b-ö-f* [*bœuf*] de un lado de la frontera, y *o-k-s* [*Ochs*] del otro.
>
> — *Curso*, primera parte, cap. I, §2

Y enseguida precisa qué no quiere decir "arbitrario":

> La palabra *arbitrario* también requiere una observación. No debe dar la idea de que el significante depende de la libre elección del hablante [...]; queremos decir que es **inmotivado**, es decir, arbitrario en relación con el significado, con el cual no tiene en la realidad ningún vínculo natural.
>
> — *Curso*, primera parte, cap. I, §2

**Preguntas guía.**

1. ¿Por qué Saussure insiste en que la imagen acústica "no es el sonido material"? ¿Qué problema evita con eso?
2. Según la primera cita, el signo no une "una cosa y un nombre". ¿Dónde queda, entonces, la cosa, el buey real que pasta en un campo?
3. ¿Qué prueba ofrece Saussure de que el signo es arbitrario? ¿Te parece una prueba suficiente?
4. Si el signo es arbitrario, ¿por qué no puedo decidir mañana llamar "silla" a las mesas?
5. Piensa en las onomatopeyas, como "guau" o "tictac". ¿Son un contraejemplo a la arbitrariedad?

**Comentario.** El primer movimiento es negar que el signo una una palabra con una cosa. Para Saussure, los dos lados del signo son mentales: un concepto y la imagen de un sonido. La cosa queda fuera del signo. Esto no quiere decir que Saussure niegue que existan bueyes; quiere decir que la lingüística no necesita hablar de ellos para explicar cómo funciona la palabra "buey". La relación con el mundo, que los filósofos llaman **referencia**, se pone entre paréntesis. Esa decisión metodológica será leída después, sobre todo por los críticos del postestructuralismo, como si fuera una tesis metafísica: que no hay mundo fuera del lenguaje. Saussure no dice eso, y conviene no atribuírselo.

La prueba de la arbitrariedad es sencilla: la misma idea tiene significantes distintos en lenguas distintas. Si hubiera un vínculo natural entre "buey" y su sonido, todas las lenguas tendrían que usar sonidos parecidos. Es un buen argumento, aunque, como veremos en las objeciones, prueba algo más modesto de lo que parece.

La precisión sobre lo inmotivado es esencial. Arbitrario no quiere decir caprichoso ni libre. Ningún hablante puede cambiar el signo por su cuenta, porque la lengua es social: si mañana llamo "silla" a las mesas, nadie me entenderá. Lo arbitrario es la relación entre el sonido y la idea, no la relación entre el hablante y el signo. De hecho, Saussure dedica el capítulo siguiente a explicar por qué la lengua es a la vez arbitraria e **inmutable**: precisamente porque no hay ninguna razón natural para preferir un signo a otro, no hay tampoco ninguna razón que alguien pueda dar para cambiarlo. Una convención sin motivo es más difícil de discutir que una con motivo.

Sobre las onomatopeyas, el propio Saussure responde que son pocas, que son en parte convencionales (un perro dice "guau" en español y *woof* en inglés) y que, una vez en la lengua, evolucionan como cualquier otra palabra. No anulan el principio.

## 5. El signo como hoja de papel

Antes de la siguiente lectura conviene fijar una imagen que Saussure propone y que ayuda mucho. El signo es como una hoja de papel: de un lado está el significado, del otro el significante, y no se puede cortar uno sin cortar el otro. No existen primero los conceptos, ya recortados, y después unos sonidos que les ponemos encima como etiquetas. El corte se hace a la vez en los dos lados.

Para verlo, imagina dos masas sin forma: de un lado, todo lo que se puede pensar; del otro, todos los sonidos que se pueden pronunciar. Una lengua es una manera de recortar a la vez las dos masas, de modo que a cada recorte de sonido le corresponda un recorte de pensamiento. El español recorta "pez" y "pescado"; el inglés recorta solo *fish*. Los sonidos son distintos, pero lo decisivo es que los recortes del pensamiento también lo son.

Esta tesis es más fuerte de lo que parece. Dice que, antes de la lengua, el pensamiento no está dividido en ideas claras. La siguiente lectura la formula con todas sus letras.

## 6. Lectura 3: el valor lingüístico

**Contexto.** En la segunda parte del *Curso*, dedicada a la lingüística sincrónica, Saussure introduce el concepto de **valor**. Es el centro de su teoría y el texto más citado por los postestructuralistas.

> Psicológicamente, haciendo abstracción de su expresión por las palabras, nuestro pensamiento no es más que una masa amorfa e indistinta. Filósofos y lingüistas han coincidido siempre en reconocer que, sin la ayuda de los signos, seríamos incapaces de distinguir dos ideas de manera clara y constante. Tomado en sí mismo, el pensamiento es como una nebulosa donde nada está necesariamente delimitado. No hay ideas preestablecidas, y nada es distinto antes de la aparición de la lengua.
>
> — *Curso*, segunda parte, cap. IV, §1 (traducción propia)

> La lengua es también comparable a una hoja de papel: el pensamiento es el anverso y el sonido el reverso; no se puede cortar el anverso sin cortar al mismo tiempo el reverso.
>
> — *Curso*, segunda parte, cap. IV, §1

Luego distingue la **significación** de una palabra, su relación con un concepto, de su **valor**, su posición frente a las demás palabras del sistema:

> El francés *mouton* puede tener la misma significación que el inglés *sheep*, pero no el mismo valor, y esto por varias razones, en particular porque, al hablar de una pieza de carne preparada y servida en la mesa, el inglés dice *mutton* y no *sheep*. La diferencia de valor entre *sheep* y *mouton* se debe a que el primero tiene a su lado un segundo término, mientras que no ocurre lo mismo con la palabra francesa.
>
> Dentro de una misma lengua, todas las palabras que expresan ideas cercanas se limitan recíprocamente: sinónimos como *redouter*, *craindre* y *avoir peur* [temer, recelar y tener miedo] solo tienen valor propio por su oposición; si *redouter* no existiera, todo su contenido pasaría a sus competidores.
>
> — *Curso*, segunda parte, cap. IV, §2

Y llega a la fórmula más famosa del libro:

> Todo lo anterior equivale a decir que **en la lengua no hay más que diferencias**. Más aún: una diferencia supone en general términos positivos entre los cuales se establece; pero en la lengua solo hay diferencias **sin términos positivos**. Ya se tome el significado o el significante, la lengua no comporta ni ideas ni sonidos que preexistan al sistema lingüístico, sino solo diferencias conceptuales y diferencias fónicas surgidas de ese sistema.
>
> — *Curso*, segunda parte, cap. IV, §4

**Preguntas guía.**

1. ¿Estás de acuerdo con que, sin signos, el pensamiento sería una "nebulosa"? ¿Qué pasa con los animales, con los bebés o con un pensamiento visual?
2. Explica con el ejemplo de *mouton* y *sheep* la diferencia entre significación y valor.
3. Reformula el ejemplo con "pez" y "pescado", y con *fish*.
4. ¿Qué quiere decir "si *redouter* no existiera, todo su contenido pasaría a sus competidores"? ¿El contenido de una palabra es una cantidad fija que se reparte?
5. ¿Qué sería un "término positivo"? ¿Por qué Saussure dice que la lengua no los tiene?
6. La última cita habla de diferencias "conceptuales" y "fónicas". ¿Qué sería una diferencia fónica sin términos positivos?

**Comentario.** Empecemos por la distinción entre significación y valor, porque aclara todo lo demás. La significación es la relación vertical entre un significante y su significado: *sheep* significa "oveja". El valor es la relación horizontal de un signo con los otros signos del sistema: *sheep* vale lo que vale porque al lado está *mutton*, que se lleva todos los usos culinarios. Saussure sostiene que la significación depende del valor. Lo que *sheep* significa no se puede determinar mirando solo a *sheep*, sino mirando qué otras palabras le disputan el terreno.

La analogía económica que usa en el mismo capítulo ayuda. Una moneda de cinco francos vale lo que vale por dos cosas: se puede cambiar por una cantidad de algo distinto, como pan, y se puede comparar con algo semejante, como otras monedas. Una palabra, igual, se puede cambiar por una idea y se puede comparar con otras palabras. Para saber cuánto vale, no basta saber por qué se cambia; hay que saber con qué se compara.

La fórmula de las "diferencias sin términos positivos" es la más radical. Normalmente pensamos que, para que haya una diferencia, primero tiene que haber dos cosas: la diferencia entre el rojo y el azul supone que hay un rojo y un azul. Saussure dice que en la lengua no es así: no hay primero un significado "rojo" y luego su diferencia con "azul", sino que "rojo" es simplemente lo que no es "azul", ni "naranja", ni "morado", ni ninguna otra palabra de color de la lengua. Una lengua con solo dos palabras de color, una para lo claro y otra para lo oscuro, no tendría un "rojo" impreciso, sino otro sistema, con otras posiciones.

Lo mismo pasa con los sonidos. El español distingue la *r* simple de la *rr* ("pero" y "perro"), y esa diferencia cambia el significado. En japonés, en cambio, no se distingue la *r* de la *l*: los dos sonidos son variantes del mismo fonema. Lo que cuenta en una lengua no es cómo suena un sonido en sí, sino si se opone o no a otro. Esta idea será desarrollada por la fonología del siglo XX, con Trubetzkoy y Jakobson, y la veremos en el módulo 02.

¿Y la nebulosa del pensamiento? Aquí Saussure exagera, o al menos dice más de lo que su argumento necesita. Que la lengua organice el pensamiento no implica que sin lengua no haya ninguna distinción: los animales y los bebés distinguen formas, colores y caras. Pero puede defenderse una versión más moderada: las distinciones que una lengua fija, y que sus hablantes usan de manera "clara y constante", dependen en parte del sistema. Esa versión moderada es la que la psicología ha discutido bajo el nombre de **relatividad lingüística**, con resultados mixtos que veremos en las objeciones.

## 7. Lectura 4: la identidad en un sistema

**Contexto.** Si las palabras no tienen contenido propio, ¿qué hace que una palabra sea la misma palabra cuando la pronuncian dos personas distintas, con voces y acentos distintos? Saussure responde con dos analogías que conviene tener muy presentes. La primera viene del capítulo sobre las identidades sincrónicas; la segunda, de la comparación entre la lengua y el ajedrez.

> Hablamos de identidad a propósito de dos expresos Ginebra–París de las 8:45 de la noche que salen con veinticuatro horas de intervalo. A nuestros ojos, es el mismo expreso, y sin embargo, probablemente, la locomotora, los vagones, el personal, todo es diferente. [...] ¿Qué hace la identidad del expreso? Su hora de salida, su itinerario y, en general, todas las circunstancias que lo distinguen de los otros expresos.
>
> — *Curso*, segunda parte, cap. III (traducción propia)

> Si reemplazo unas piezas de madera por unas de marfil, el cambio es indiferente para el sistema; pero si disminuyo o aumento el número de las piezas, ese cambio afecta profundamente la "gramática" del juego. [...] Tomemos un caballo; ¿es por sí solo un elemento del juego? Ciertamente no, porque en su materialidad pura, fuera de su casilla y de las demás condiciones del juego, no representa nada para el jugador, y solo se vuelve un elemento real y concreto una vez que está revestido de su valor y se hace uno con él. Supongamos que, durante una partida, esta pieza se rompe o se pierde: ¿se la puede reemplazar por otra equivalente? Ciertamente: no solo otro caballo, sino incluso una figura que no tenga ningún parecido con él será declarada idéntica, con tal de que se le atribuya el mismo valor.
>
> — *Curso*, introducción, cap. V, y segunda parte, cap. III (traducción propia)

**Preguntas guía.**

1. ¿Qué tienen en común el expreso de las 8:45 y la palabra "perro" pronunciada por dos personas?
2. En el ajedrez, ¿qué cambios afectan el sistema y cuáles no? Clasifica: cambiar el material de las piezas, quitar los alfiles, permitir que el peón retroceda, pintar el tablero de verde.
3. Si un botón puede reemplazar al caballo, ¿qué es, exactamente, el caballo?
4. ¿Se te ocurre algún objeto técnico cuya identidad funcione como la del expreso?

**Comentario.** Las dos analogías dicen lo mismo de dos maneras. La identidad de un elemento de un sistema no depende de su materia, sino de su posición. El expreso de las 8:45 puede cambiar de vagones y de conductor; mientras salga a esa hora, por esa vía, distinto del expreso de las 9:15, es el mismo tren. El caballo del ajedrez puede ser de madera, de marfil o un botón; mientras se mueva en L y ocupe su lugar en el juego, es el caballo.

Esta idea es muy familiar en computación. Un byte vale lo que vale por su posición en un formato, no por el material del chip; el mismo programa corre en máquinas físicamente distintas; una variable es la misma aunque en cada ejecución ocupe otra dirección de memoria. En la clase de funcionalismo del curso de filosofía de la mente vimos que esta clase de identidad, la que depende del papel y no del material, es la que permite pensar que una mente podría realizarse en otro soporte. Saussure la descubre en la lengua medio siglo antes.

También es importante lo que Saussure dice del número de piezas. Si agrego una pieza nueva al ajedrez, no solo agrego un elemento: cambio el valor de todos los demás. Igual en la lengua: si el español adopta una palabra nueva para un matiz que antes cubría otra, las dos cambian de valor. El sistema es un todo en el que cada parte depende de las demás. Esta es la idea que el estructuralismo convertirá en método, y la que el postestructuralismo intentará llevar a sus consecuencias: si cada elemento depende de todos los otros, ¿dónde termina el sistema? ¿Hay un elemento que lo cierre?

## 8. Sincronía y diacronía; sintagma y asociación

Dos pares de conceptos completan el cuadro.

**Sincronía y diacronía.** La lingüística **sincrónica** estudia una lengua como sistema en un momento dado; la **diacrónica**, cómo cambia a lo largo del tiempo. Saussure insiste en que son dos ciencias distintas y que la primera tiene prioridad, porque el hablante no conoce la historia de su lengua: para usar la palabra "pescado" no hace falta saber que viene del latín *piscatus*. Lo que el hablante tiene es un estado del sistema, como un jugador de ajedrez tiene una posición en el tablero. Para decidir la siguiente jugada no importa cómo se llegó a esa posición.

La imagen que usa es la de un tronco cortado. Si lo cortas a lo largo, ves las fibras en su crecimiento, que es la diacronía. Si lo cortas de través, ves un dibujo que resulta de las relaciones entre las fibras en ese plano, que es la sincronía. Las dos miradas son legítimas, pero no se puede hacer las dos a la vez.

**Relaciones sintagmáticas y asociativas.** Dentro de un estado de lengua, los signos se relacionan de dos maneras. En el habla, se ordenan uno tras otro en la cadena: "el pez nada en el río". Saussure llama **sintagma** a esa combinación y **relaciones sintagmáticas** a las que unen un elemento con los que tiene antes y después. Pero cada palabra de la frase evoca, además, otras que podrían ocupar su lugar: en vez de "pez" podría decir "pato", "niño" o "barco"; en vez de "nada", "flota" o "salta". Saussure llama **relaciones asociativas** a estas otras, que no están en la frase sino en la memoria; la lingüística posterior las llamó **paradigmáticas**.

Las relaciones sintagmáticas están **presentes**, porque se dan en la cadena que efectivamente se pronuncia. Las asociativas están **ausentes**, porque son las alternativas que no se eligieron. El valor de una palabra depende de las dos: "nada" vale por lo que viene antes y después, y por todo lo que podría haber ocupado su sitio. Los modelos de lenguaje actuales, que predicen una palabra a partir de su contexto, trabajan sobre algo muy parecido a estos dos ejes: la secuencia, que es el eje sintagmático, y la distribución de palabras posibles en cada posición, que es el eje paradigmático.

La idea de que el sentido de lo presente depende de lo ausente es otra de las que Derrida tomará y radicalizará. Si "nada" significa por todo lo que no es, entonces en cada palabra está presente, de algún modo, la huella de todas las que no se dijeron.

## 9. El argumento, paso a paso

Podemos reconstruir el núcleo de la teoría de Saussure como un argumento.

- P1. El lazo entre significante y significado es arbitrario: ningún rasgo del sonido determina la idea, ni al revés.
- P2. Si el lazo es arbitrario, nada exterior al sistema fija dónde termina un significado y empieza otro.
- P3. Si nada exterior lo fija, lo único que delimita un signo son sus relaciones con los demás signos del sistema.
- C. Por lo tanto, el valor de cada signo es puramente diferencial: está dado por lo que no es.

P1 es la tesis de la lectura 2. P2 es el paso más interesante y menos evidente. Dice que, si la relación entre sonido e idea no está motivada, tampoco puede haber ideas ya recortadas esperando un nombre, porque entonces la relación sí tendría un apoyo exterior: la idea preexistente. Para aceptar P2, hay que aceptar la tesis de la nebulosa, o al menos una versión de ella. P3 se sigue casi por definición: si no hay nada fuera, solo queda el sistema. Y C es la conclusión de la lectura 3.

Notemos que el argumento podría atacarse en P2 sin tocar P1. Alguien podría decir: el sonido "buey" es arbitrario, pero la idea de buey no lo es, porque los bueyes existen y se distinguen de las vacas antes de que alguien los nombre. Esa es la línea de muchas críticas, y es una buena línea. La respuesta de Saussure sería que, aunque haya bueyes en el mundo, lo que una lengua recorta como "buey" no coincide necesariamente con lo que recorta otra, como pasa con *mouton* y *sheep*. Pero esa respuesta solo muestra que algunos recortes dependen de la lengua, no que todos dependan de ella.

## 10. Ejemplo a mano: colores y parentesco

Dos dominios muestran muy bien el valor diferencial.

**Colores.** El ruso tiene dos palabras básicas para lo que en español llamamos "azul": *goluboy*, para el azul claro, y *siniy*, para el oscuro. Para un hablante de ruso no son dos tonos de un mismo color, como para nosotros "azul claro" y "azul oscuro", sino dos colores distintos, como para nosotros el rojo y el rosa. Un experimento publicado en 2007 por Winawer y colaboradores encontró que los hablantes de ruso distinguen más rápido dos azules cuando caen a distintos lados de esa frontera. El efecto es pequeño, y desaparece si se les pide a la vez una tarea verbal, lo que sugiere que la lengua interviene en la percepción, pero no la crea.

**Parentesco.** En español, "primo" cubre a los hijos de cualquier hermano de mis padres. Otras lenguas distinguen a los primos por el lado del padre o de la madre, o según el sexo del hermano a través del cual se emparentan, y esas distinciones a veces tienen consecuencias sociales, por ejemplo sobre con quién se puede uno casar. La antropología estructural de Lévi-Strauss, que veremos en el módulo 02, partió justamente de tratar los términos de parentesco como un sistema de diferencias al modo de Saussure.

En los dos casos, el ejercicio es el mismo: preguntar no qué designa una palabra, sino qué otras palabras hay a su lado y dónde pasan las fronteras.

## 11. Ejemplo en Python sin dependencias

Los modelos de palabras que usa hoy el procesamiento de lenguaje natural se apoyan en la llamada **hipótesis distribucional**: el significado de una palabra se puede aproximar por los contextos en que aparece. El lingüista John Firth la resumió en 1957 con una frase célebre: conocerás una palabra por la compañía que tiene. Es una idea muy cercana al valor de Saussure, porque define cada palabra por sus relaciones con las demás.

El programa construye, a partir de un corpus mínimo, un vector para cada palabra que cuenta con qué otras palabras aparece cerca. Después hace tres experimentos. Primero, muestra los contextos de "pez" y de "pescado". Segundo, reemplaza todos los significantes por cadenas al azar y comprueba que todas las similitudes entre palabras se conservan: cambiar los sonidos no cambia el sistema. Tercero, construye una lengua donde "pescado" no existe y "pez" ocupa su lugar, y mide cómo cambia el valor de "pez".

```python
"""Clase 01: el valor como diferencia (Saussure), con vectores de coocurrencia."""
import math
import re
import random
from collections import Counter, defaultdict

ES = """el pez nada en el río
un pez pequeño nada en el agua
el pescador vio un pez en el río
comimos pescado frito en el plato
el pescado frito llegó al plato con limón
compramos pescado en el mercado para la cena
el gato duerme en la casa
el gato come en el plato
el perro duerme en la casa
el perro corre en el río"""

VACIAS = {"el", "la", "un", "en", "al", "con", "para"}

def contextos(texto, ventana=2):
    """Para cada palabra, cuenta con qué palabras aparece a distancia <= ventana.
    Quitamos artículos y preposiciones para que no dominen los vectores."""
    vec = defaultdict(Counter)
    for linea in texto.splitlines():
        p = [w for w in linea.split() if w not in VACIAS]
        for i, w in enumerate(p):
            for j in range(max(0, i - ventana), min(len(p), i + ventana + 1)):
                if j != i:
                    vec[w][p[j]] += 1
    return vec

def coseno(a, b):
    num = sum(a[k] * b[k] for k in a if k in b)
    den = math.sqrt(sum(v * v for v in a.values())) * math.sqrt(sum(v * v for v in b.values()))
    return num / den if den else 0.0

def vecinos(vec, w, n=3):
    otros = [(round(coseno(vec[w], vec[u]), 3), u) for u in vec if u != w]
    return sorted(otros, reverse=True)[:n]

# 1. El valor de una palabra: con qué otras comparte contextos.
v = contextos(ES)
print("contextos de pez:    ", dict(v["pez"]))
print("contextos de pescado:", dict(v["pescado"]))
print("vecinos de gato:", vecinos(v, "gato"))

# 2. Arbitrariedad: cambiamos todos los significantes por cadenas al azar.
random.seed(8)
vocab = sorted(v)
nuevos = ["".join(random.choice("bdfgkmpstvz") + random.choice("aeiou") for _ in range(2)) + "x" for _ in vocab]
renombrar = dict(zip(vocab, nuevos))
OTRA = "\n".join(" ".join(renombrar.get(w, w) for w in l.split()) for l in ES.splitlines())
v2 = contextos(OTRA)
iguales = all(
    abs(coseno(v[a], v[b]) - coseno(v2[renombrar[a]], v2[renombrar[b]])) < 1e-12
    for a in vocab for b in vocab
)
print("'pez' ahora se escribe", repr(renombrar["pez"]), "y 'pescado'", repr(renombrar["pescado"]))
print("todas las similitudes se conservan:", iguales)

# 3. Una lengua sin la distinción pez/pescado (como 'fish' o 'poisson').
UNA = re.sub(r"\bpescado\b", "pez", ES)
v3 = contextos(UNA)
print("solo pez, contextos:", dict(v3["pez"]))
for nombre, vv in [("con pez/pescado", v), ("solo pez", v3)]:
    print(f"{nombre:16s} sim(pez, pescador) = {coseno(vv['pez'], vv['pescador']):.3f}"
          f"  sim(pez, limón) = {coseno(vv['pez'], vv['limón']):.3f}")

# Salida:
# contextos de pez:     {'nada': 2, 'río': 2, 'pequeño': 1, 'pescador': 1, 'vio': 1}
# contextos de pescado: {'comimos': 1, 'frito': 2, 'plato': 1, 'llegó': 1, 'compramos': 1, 'mercado': 1, 'cena': 1}
# vecinos de gato: [(0.5, 'perro'), (0.408, 'duerme'), (0.408, 'casa')]
# 'pez' ahora se escribe 'motux' y 'pescado' 'mofex'
# todas las similitudes se conservan: True
# solo pez, contextos: {'nada': 2, 'río': 2, 'pequeño': 1, 'pescador': 1, 'vio': 1, 'comimos': 1, 'frito': 2, 'plato': 1, 'llegó': 1, 'compramos': 1, 'mercado': 1, 'cena': 1}
# con pez/pescado  sim(pez, pescador) = 0.213  sim(pez, limón) = 0.000
# solo pez         sim(pez, pescador) = 0.154  sim(pez, limón) = 0.309
```

**Cómo leer la salida.** El primer bloque muestra que "pez" y "pescado" no comparten ningún contexto en este corpus: uno vive con "nada" y "río", el otro con "frito" y "plato". El segundo muestra la arbitrariedad en estado puro. Las palabras se convirtieron en cadenas sin sentido, como *motux* y *mofex*, y sin embargo todas las similitudes entre ellas son idénticas a las de antes, hasta el último decimal. El sistema de relaciones no depende del material de los signos, igual que el ajedrez no depende de la madera de las piezas.

El tercer bloque es el ejemplo de *mouton* y *sheep*. En la lengua que solo tiene "pez", la palabra hereda todos los contextos de "pescado", y su valor se desplaza: se aleja un poco de "pescador" y se acerca a "limón", con el que antes no tenía nada en común. Es exactamente lo que Saussure dice de *redouter*: si una palabra desaparece, su contenido pasa a sus competidoras.

**Lo que el ejemplo no muestra.** Este modelo es una caricatura muy útil, pero tiene un límite que conviene marcar. Los vectores se construyen a partir del habla, de frases concretas, y no a partir de un sistema abstracto de oposiciones. En términos de Saussure, mezcla lengua y habla. Además, sus dimensiones son palabras de contexto, que a su vez son signos. El significado de cada signo se define por otros signos, que se definen por otros signos. No hay ningún punto en el que el modelo toque algo que no sea un signo. Saussure se detenía antes de esa conclusión; Derrida, como veremos, la convertirá en tesis.

## 12. Objeciones y límites

**La objeción de Benveniste.** En un artículo de 1939, el lingüista Émile Benveniste sostuvo que Saussure se había contradicho. Si el significante y el significado son las dos caras de una hoja, no pueden estar unidos arbitrariamente: para el hablante, el lazo entre el sonido "buey" y la idea de buey es **necesario**, porque no puede pensar la idea sin el sonido ni el sonido sin la idea. Lo arbitrario, según Benveniste, es la relación entre el signo completo y la cosa del mundo, que es justo lo que Saussure había querido dejar fuera. La objeción es aguda, y muestra que la palabra "arbitrario" cubre dos ideas distintas: que no hay motivo natural, cierto, y que la unión es floja, falso.

**Iconicidad y sonido.** La lingüística reciente ha encontrado más relaciones no arbitrarias entre sonido y sentido de lo que Saussure creía. En el experimento clásico de *kiki* y *bouba*, personas de lenguas muy distintas asocian la palabra inventada *kiki* con una figura puntiaguda y *bouba* con una redondeada. En muchas lenguas, las palabras para lo pequeño tienden a llevar vocales como la *i*. Estos efectos son reales, aunque pequeños y estadísticos: no permiten adivinar el significado de una palabra desconocida, pero muestran que la arbitrariedad no es absoluta.

**Universales.** Si el pensamiento fuera una nebulosa recortada por cada lengua, los recortes podrían ser cualquiera. Pero no lo son. El estudio de Berlin y Kay de 1969 sobre los términos básicos de color encontró que las lenguas agregan colores en un orden bastante regular: si una lengua tiene tres términos, casi siempre son claro, oscuro y rojo. La investigación posterior matizó mucho ese orden, pero mantuvo la idea de que la percepción humana pone límites a los recortes posibles. La relatividad lingüística existe, pero en una versión moderada.

**La referencia.** Al poner la cosa entre paréntesis, Saussure deja sin explicar cómo una palabra llega a hablar del mundo. Para la lingüística de su tiempo era una decisión razonable. Para una teoría general del sentido, que es en lo que el estructuralismo y el postestructuralismo convirtieron sus ideas, es un hueco serio. Filósofos como Frege, Russell o, más tarde, Kripke hicieron de la referencia el centro de su teoría del significado, y una parte de la distancia entre la filosofía analítica y la francesa del siglo XX se explica por esa diferencia de punto de partida.

**El sistema y el cambio.** La prioridad de la sincronía tiene un costo: si la lengua es un sistema en equilibrio, cuesta explicar cómo cambia. Saussure responde que los cambios se producen en el habla, uno por uno, y que el sistema se reordena después. Pero entonces el habla no es tan accesoria como decía la lectura 1. Esta tensión, entre un sistema que parece cerrado y unos usos que lo abren, es precisamente la que explotará el postestructuralismo.

## 13. Qué hará el postestructuralismo con Saussure

Saussure es el punto de partida de todo el curso, y conviene anticipar, en pocas líneas, cómo lo usarán sus herederos.

- **Derrida** tomará la tesis de las diferencias sin términos positivos y la llevará más lejos que Saussure: si un significado solo es la diferencia con otros, ninguno está nunca plenamente presente en sí mismo. Inventará la palabra *différance*, con *a*, para nombrar ese diferir. Pero también acusará a Saussure de **fonocentrismo**, porque el *Curso* subordina la escritura a la voz: "Lengua y escritura son dos sistemas de signos distintos; la única razón de ser del segundo es representar al primero", dice el capítulo VI de la introducción. Derrida mostrará que la teoría de Saussure, llevada hasta el final, contradice esa jerarquía.
- **Barthes** convertirá la semiología en una crítica de la cultura de masas, leyendo como signos la publicidad, la comida o el deporte, y mostrando que un signo completo puede convertirse en significante de otro, que es lo que él llama mito.
- **Lacan** invertirá el signo saussureano, pondrá el significante por encima del significado y sostendrá que el inconsciente está estructurado como un lenguaje.
- **Foucault** hablará menos de signos y más de discursos, pero conservará la idea de que los objetos de un saber no preexisten a las prácticas que los recortan.

La idea que atraviesa a todos es esta: si el sentido es un efecto del sistema y no algo que el sujeto pone en las palabras, entonces el sujeto deja de ser el origen del sentido. Esa es la idea que hace "post" al postestructuralismo, como veremos en el módulo 02.

## 14. Ejercicios

1. Explica con tus palabras la diferencia entre lengua y habla usando una analogía que no sea el ajedrez.
2. ¿Por qué el hecho de que existan lenguas distintas prueba la arbitrariedad del signo? ¿Qué prueba exactamente, y qué no prueba?
3. Da un ejemplo de dos palabras del español con la misma significación aproximada y distinto valor, al modo de *mouton* y *sheep*, comparando con otra lengua que conozcas.
4. Clasifica estos cambios en el ajedrez según afecten o no el sistema: (a) piezas de plástico en vez de madera; (b) tablero de diez por diez; (c) llamar "jinete" al caballo; (d) permitir que el rey se mueva dos casillas en cualquier dirección.
5. En la frase "el gato duerme en la casa", escribe tres alternativas paradigmáticas para "gato" y tres para "duerme". ¿Qué cambia en el valor de "duerme" si la lengua no tuviera la palabra "dormita"?
6. Modifica el programa: agrega al corpus dos frases con "atún", una en el mar y otra en una lata. ¿A cuál de las dos palabras, "pez" o "pescado", se parece más "atún"? ¿Qué te dice eso de las palabras que cruzan la frontera?
7. Reconstruye la objeción de Benveniste como un argumento con premisas. ¿Qué premisa del argumento de la sección 9 ataca?
8. **Sobre la lectura 3.** ¿Es compatible la tesis de la nebulosa con el experimento de los azules en ruso? Distingue una versión fuerte y una moderada de la tesis.
9. **Sobre la lectura 4.** El expreso de las 8:45 de hoy puede llegar tarde y salir a las 9:00. ¿Sigue siendo el expreso de las 8:45? ¿Qué te dice eso sobre la identidad de un signo que se pronuncia mal?
10. **Para pensar con la computación.** Un modelo de lenguaje aprende vectores de palabras solo a partir de textos. ¿Su "significado" es valor, significación, o ninguna de las dos cosas en el sentido de Saussure?

## 15. Respuestas razonadas

1. Una partitura y sus interpretaciones: la partitura fija qué notas, en qué orden y con qué duraciones; cada interpretación es distinta, con otro tempo, otro instrumento, otros errores. La partitura es como la lengua, social y estable; cada interpretación, como el habla, individual y variable. La analogía tiene un límite: la partitura está escrita en un papel, y la lengua no está en ningún lugar fuera de los hablantes.
2. Si el lazo entre sonido e idea fuera natural, todas las lenguas tendrían que usar sonidos parecidos para las mismas ideas. Como no es así, el lazo no es natural. Lo que prueba es que no hay un motivo **necesario** en el sonido. No prueba que no haya ninguna tendencia, como muestran los efectos de iconicidad, ni que las ideas mismas sean arbitrarias, que es otra tesis.
3. Hay muchos. El español "esposa" y el inglés *wife* tienen casi la misma significación, pero el español tiene además "mujer", que se usa como sinónimo en muchos contextos ("mi mujer"), y "esposas", que también son las de los policías. Otro: "reloj" cubre en español lo que el inglés separa en *watch* y *clock*, así que "reloj" y *watch* tienen distinto valor aunque a veces signifiquen lo mismo.
4. (a) No afecta el sistema: es un cambio de materia. (b) Sí: cambia el número de casillas y, con eso, el valor de todas las piezas. (c) No afecta el sistema del juego, aunque sí el sistema de la lengua del ajedrez; la pieza sigue siendo la misma. (d) Sí: cambia el valor del rey y, por lo tanto, el de las demás piezas, que ya no dan jaque de la misma manera.
5. Alternativas para "gato": perro, niño, abuelo. Para "duerme": come, juega, descansa. Si no existiera "dormita", "duerme" cubriría también los sueños breves y ligeros, y su valor se ampliaría; el hablante tendría que agregar "un poco" o "a ratos" para marcar la diferencia, como hace el inglés con *takes a nap*.
6. Con una frase de mar y una de lata, "atún" queda a medio camino: comparte contextos con "pez" por "nada" o "mar", y con "pescado" por "lata" o "comimos", según cómo escribas las frases. La conclusión es que hay palabras que cruzan la frontera del sistema; en español real, "atún" se usa para el vivo y para el muerto, y eso muestra que las fronteras de valor no son tan nítidas como sugiere el modelo de la hoja de papel.
7. P1: el significante y el significado son inseparables para el hablante. P2: lo que es inseparable para el hablante está unido de manera necesaria, no arbitraria. C: el lazo entre significante y significado no es arbitrario; lo arbitrario es el lazo entre el signo y la cosa. Ataca P1 del argumento de la sección 9, o al menos obliga a precisarla: el lazo es inmotivado, pero no es contingente para quien habla.
8. La versión fuerte dice que sin lengua no hay ninguna distinción, y el experimento la contradice: los hablantes de inglés también distinguen los dos azules, solo que un poco más despacio. La versión moderada dice que la lengua refuerza ciertas distinciones y las vuelve "claras y constantes", y el experimento la apoya: la ventaja desaparece si se ocupa la memoria verbal con otra tarea. La frase de Saussure, que habla de distinguir ideas "de manera clara y constante", admite la lectura moderada.
9. Sí, sigue siendo el expreso de las 8:45, porque su identidad está dada por su lugar en el sistema de horarios, no por la hora real de salida. Del mismo modo, una palabra mal pronunciada sigue siendo la misma palabra mientras se la reconozca en su lugar del sistema y no se confunda con otra. Si el error la confunde con otra, como "pero" por "perro", ya no es la misma.
10. Se parece mucho al valor, porque el vector de cada palabra está definido solo por sus relaciones con las demás, y un cambio de vocabulario cambia los vectores de todas. Pero se aparta de Saussure en dos puntos. Mezcla lengua y habla, porque aprende de usos concretos. Y no tiene significación en su sentido, porque no hay un concepto mental separado del que el vector sea la otra cara. Para algunos, eso muestra que el modelo solo manipula significantes; para otros, que el significado nunca fue otra cosa que valor. Volveremos a esta discusión en el módulo 10.

## 16. Conexión con el resto del curso

Lo que esta clase deja instalado es una manera de mirar: preguntar por el sistema antes que por el elemento, por la diferencia antes que por la identidad, por la posición antes que por el contenido. La siguiente clase añade otra pieza, desde un lugar muy distinto. Nietzsche no habla de sistemas, sino del origen de las palabras y de la verdad, y llega por otro camino a una conclusión parecida: que los conceptos no copian el mundo, sino que lo recortan, y que olvidamos que lo hicimos.

## Recursos para profundizar

**Texto completo de las lecturas (gratuito, dominio público)**

- [Saussure, *Cours de linguistique générale*, en Wikisource](https://fr.wikisource.org/wiki/Cours_de_linguistique_g%C3%A9n%C3%A9rale) — el texto de 1916, con la introducción y las cinco partes (francés).

**Panoramas (gratuitos)**

- [*Course in General Linguistics*, en Wikipedia](https://en.wikipedia.org/wiki/Course_in_General_Linguistics) — historia del libro, sus conceptos principales y su recepción (inglés).
- [*Structural linguistics*, en Wikipedia](https://en.wikipedia.org/wiki/Structural_linguistics) — cómo siguió la lingüística después de Saussure, de Praga a Copenhague y Estados Unidos (inglés).

**Para leer después**

- Émile Benveniste, "Naturaleza del signo lingüístico" (1939), en *Problemas de lingüística general I* — el artículo de la objeción de la sección 12; está en cualquier biblioteca universitaria.
- Jonathan Culler, *Saussure* (Fontana, 1976) — una introducción breve y clara, muy usada en cursos de teoría literaria.
