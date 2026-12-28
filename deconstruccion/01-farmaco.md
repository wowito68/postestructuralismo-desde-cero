---
title: "01 · Platón: la escritura como fármaco"
layout: default
nav_order: 1
permalink: /deconstruccion/farmaco/
parent: "03 · Derrida y la deconstrucción"
---
# 01 · Platón: la escritura como fármaco

**Duración sugerida:** 3 horas, repartidas en dos sesiones. La mitad del tiempo es lectura.

**Requisitos previos:** la clase 03 del módulo 02, sobre la conferencia de 1966. Para el código basta saber leer bucles y funciones de Python.

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

Esta clase lee el final del *Fedro* de Platón, donde Sócrates cuenta un mito egipcio sobre la invención de la escritura y la condena como un remedio engañoso para la memoria. Después presenta la lectura que Derrida hizo de ese pasaje en "La farmacia de Platón", un ensayo de 1968 recogido en *La diseminación* (1972).

El texto de Platón es de dominio público. Mi traducción al español parte de la versión inglesa de Benjamin Jowett (1892), también de dominio público, y conserva entre corchetes las palabras griegas que importan para el argumento. Al final están los enlaces al diálogo completo. El ensayo de Derrida tiene derechos vigentes, así que lo explico con mis palabras y cito solo frases breves.

## Qué aprenderás

- Leer el mito de Theuth y Thamus y la comparación de la escritura con la pintura.
- Explicar la distinción de Platón entre **memoria** (*mnḗmē*) y **recordatorio** (*hypómnēsis*), y por qué la escritura sería un remedio para lo segundo y no para lo primero.
- Entender por qué la palabra griega *phármakon* significa a la vez remedio y veneno, y qué consecuencias tiene eso para traducir y para leer el diálogo.
- Seguir el argumento de Derrida: la escritura es condenada en nombre del habla viva, pero el habla viva se describe como otra escritura.
- Relacionar el diálogo con debates actuales sobre la memoria y la tecnología, como la descarga cognitiva y la mente extendida.
- Comprobar con un programa que el mismo recurso puede ser remedio en una prueba y veneno en otra.

## 1. Intuición: ¿te acuerdas de los teléfonos de tus amigos?

Hace treinta años, la mayoría de la gente sabía de memoria una docena de números de teléfono. Hoy casi nadie recuerda más de dos o tres, porque el teléfono los guarda. Lo mismo ocurre con las rutas: quien siempre usa un navegador en el auto aprende menos el mapa de su ciudad. Y con los datos: para qué memorizar la fecha de una batalla si el buscador la da en un segundo.

¿Es eso una pérdida o una ganancia? Las dos cosas, probablemente. Ganamos espacio mental para otras tareas, y perdemos una forma de saber que estaba en nosotros. Lo curioso es que esta discusión tiene casi dos mil cuatrocientos años. Platón la planteó a propósito de la escritura, la primera gran tecnología para guardar la memoria fuera del cuerpo. Y la planteó con una palabra que dice exactamente esta ambigüedad: *phármakon*, que en griego quiere decir a la vez remedio y veneno.

## 2. El *Fedro* en pocas líneas

El *Fedro* es un diálogo de Platón escrito hacia el año 370 antes de nuestra era. Sócrates se encuentra con el joven Fedro, que viene de escuchar un discurso del orador Lisias sobre el amor y lo lleva escrito bajo el manto. Los dos salen de Atenas y se sientan junto al río Iliso, a la sombra de un plátano. Fedro lee el discurso de Lisias; Sócrates responde con otro discurso, y luego con un segundo, mucho más largo, sobre el amor, el alma y la belleza, donde aparece la famosa imagen del alma como un carro tirado por dos caballos alados.

La segunda mitad del diálogo pasa del amor a la retórica: qué distingue un buen discurso de uno malo. Y al final, casi como un apéndice, Sócrates se pregunta si es apropiado o no escribir discursos. Allí cuenta el mito de la invención de la escritura. El detalle importa, porque Derrida lo subrayará: todo el diálogo empezó con un texto escrito, el discurso de Lisias que Fedro llevaba escondido, y termina con una condena de la escritura.

## 3. Lectura 1: el mito de Theuth y Thamus

**Contexto.** Sócrates dice haber oído una tradición de los antiguos egipcios. La cuenta como un mito, sin garantizar su verdad.

> En la ciudad egipcia de Náucratis hubo un antiguo dios famoso, cuyo nombre era Theuth; el ave llamada ibis le está consagrada, y fue el inventor de muchas artes, como la aritmética, el cálculo, la geometría y la astronomía, las damas y los dados, pero su gran descubrimiento fue el uso de las letras. En aquel tiempo, el dios Thamus era el rey de todo Egipto, y vivía en la gran ciudad del Alto Egipto que los helenos llaman Tebas egipcia; al dios mismo lo llaman Amón. A él fue Theuth a mostrarle sus inventos, deseando que los demás egipcios pudieran aprovecharlos. Los enumeró, y Thamus preguntaba por la utilidad de cada uno, y alababa unos y censuraba otros, según los aprobaba o no. Sería largo repetir todo lo que Thamus le dijo a Theuth en alabanza o censura de cada arte. Pero cuando llegaron a las letras, Theuth dijo: "Este conocimiento hará a los egipcios más sabios y les dará mejor memoria; es un remedio [*phármakon*] para la memoria y para la sabiduría".
>
> Thamus respondió: "Ingeniosísimo Theuth, el padre o inventor de un arte no siempre es el mejor juez de la utilidad o inutilidad de sus inventos para quienes los usan. Y en este caso, tú, que eres el padre de las letras, por amor paternal a tus hijos les atribuyes un poder que no pueden tener; porque este descubrimiento tuyo producirá olvido en las almas de quienes lo aprendan, ya que dejarán de ejercitar la memoria: confiarán en los caracteres escritos, que son externos, y no recordarán por sí mismos. El remedio que has descubierto no es un remedio para la memoria [*mnḗmē*], sino para el recordatorio [*hypómnēsis*], y a tus discípulos no les das la verdad, sino solo la apariencia de la verdad; oirán muchas cosas y no habrán aprendido nada; parecerán saberlo todo y en general no sabrán nada; y serán compañía fastidiosa, porque tendrán la apariencia de la sabiduría sin la realidad".
>
> — Platón, *Fedro*, 274c a 275b (traducción propia a partir de Jowett)

**Preguntas guía.**

1. ¿Qué argumento da Theuth a favor de la escritura? ¿Qué argumento da Thamus en contra?
2. ¿Por qué Thamus dice que el inventor no es el mejor juez de su invento? ¿Con qué imagen lo explica?
3. Explica la diferencia entre memoria y recordatorio. Da un ejemplo de cada uno.
4. ¿Qué quiere decir que la escritura da "la apariencia de la sabiduría sin la realidad"?
5. ¿Quién tiene la última palabra en el mito, el inventor o el rey? ¿Qué relación hay entre los dos?

**Comentario.** El mito presenta dos juicios sobre la escritura, y los dos usan la misma palabra. Theuth la ofrece como un *phármakon*, un remedio, para la memoria. Thamus le devuelve la palabra corregida: es un *phármakon*, sí, pero no de la memoria, sino del recordatorio. La diferencia es precisa. La **memoria** (*mnḗmē*) es un saber que está en el alma, que uno tiene por sí mismo y puede usar sin ayuda. El **recordatorio** (*hypómnēsis*) es un apoyo exterior que permite traer a la mente algo que de otro modo se olvidaría: una nota, un nudo en el pañuelo. La escritura, dice Thamus, mejora el recordatorio y empeora la memoria, porque quien confía en las notas deja de ejercitar su propia capacidad de recordar.

La consecuencia es moral y política: la escritura produce sabios aparentes. Un lector que ha leído muchos libros puede repetir lo que dicen sin entenderlo, y parecer sabio a quien no lo examina. Es una queja que cualquier profesor reconoce, y que hoy se repite a propósito de los buscadores o de los modelos de lenguaje.

La imagen del padre es la que Derrida explotará. Theuth es el "padre de las letras", y su error, según Thamus, es el del padre que ama demasiado a sus hijos y no ve sus defectos. Thamus, por su parte, es el rey, el dios supremo, el padre de los padres, el que decide. En el mito, la escritura es un hijo presentado al juicio de un padre que no escribe. Thamus, como Sócrates, habla.

## 4. Lectura 2: la escritura como pintura y el huérfano

**Contexto.** Después del mito, Sócrates desarrolla la crítica con dos imágenes.

> No puedo dejar de pensar, Fedro, que la escritura se parece desgraciadamente a la pintura; porque las criaturas del pintor tienen la actitud de seres vivos, y sin embargo, si les preguntas algo, guardan un solemne silencio. Y lo mismo puede decirse de los discursos escritos. Uno creería que tienen inteligencia, pero si quieres saber algo y le preguntas a uno de ellos, siempre te da una única e invariable respuesta. Y una vez que han sido escritos, ruedan por todas partes, entre quienes pueden entenderlos y quienes no, y no saben a quién deben hablar y a quién no; y si son maltratados o injuriados, no tienen un padre que los proteja, y no pueden protegerse ni defenderse por sí mismos.
>
> FEDRO: También eso es muy cierto.
>
> SÓCRATES: ¿Y no hay otra clase de palabra, o de discurso, mucho mejor que esta y con mucho más poder, un hijo de la misma familia, pero legítimo?
>
> FEDRO: ¿A cuál te refieres, y cuál es su origen?
>
> SÓCRATES: Me refiero a la palabra inteligente que se escribe en el alma de quien aprende, que puede defenderse a sí misma y sabe cuándo hablar y cuándo callar.
>
> FEDRO: Te refieres a la palabra viva del que sabe, la que tiene alma, de la cual la palabra escrita no es más que una imagen.
>
> SÓCRATES: Sí, claro, eso es lo que quiero decir.
>
> — Platón, *Fedro*, 275d a 276a (traducción propia a partir de Jowett)

**Preguntas guía.**

1. ¿En qué se parecen un texto escrito y una pintura, según Sócrates?
2. ¿Por qué el texto escrito "siempre da la misma respuesta"? ¿Es eso un defecto?
3. ¿Qué quiere decir que el texto escrito no tiene un padre que lo proteja? ¿Quién es su padre?
4. ¿Cómo describe Sócrates la palabra buena, la "legítima"? Lee con atención el verbo que usa.
5. Fedro dice que la palabra escrita es solo una "imagen" de la palabra viva. ¿Qué otra teoría de Platón se parece a esta relación entre original e imagen?

**Comentario.** La primera imagen es la de la pintura: un texto escrito parece vivo, parece pensar, pero no responde. Si le preguntas a un libro qué quiso decir, el libro repite lo mismo. El diálogo vivo, en cambio, puede aclarar, corregir, adaptarse a quien escucha. Por eso Sócrates prefería conversar y nunca escribió nada; todo lo que sabemos de él lo sabemos por otros, sobre todo por Platón.

La segunda imagen es la del huérfano. Un discurso hablado está acompañado por su autor, que puede defenderlo si alguien lo malinterpreta. Un texto escrito se separa de su autor y circula solo, "rueda por todas partes", entre quienes lo entienden y quienes no. Si lo atacan, el padre no está para protegerlo. La escritura es, para Sócrates, un hijo abandonado. Y frente a él está el hijo legítimo: la palabra viva que el que sabe tiene en el alma.

Ahora mira el verbo de la definición del hijo legítimo: la palabra buena es la que **se escribe en el alma** de quien aprende. Jowett traduce *graven*, grabada, y el griego dice *gráphetai*, se escribe, de la misma raíz que *graphḗ*, escritura. Para describir lo que no es escritura, Sócrates usa la metáfora de la escritura. Este detalle es el que Derrida pondrá en el centro de su lectura.

La quinta pregunta apunta a la teoría de las formas. Para Platón, las cosas sensibles son imágenes de las formas inteligibles, y los artistas producen imágenes de las cosas sensibles, copias de copias. La escritura ocupa en el *Fedro* el mismo lugar que la pintura en la *República*: una imagen de una imagen, dos veces alejada de la verdad.

## 5. Lectura guiada: "La farmacia de Platón"

**El problema de la traducción.** Derrida empieza su ensayo con un problema de traductor. La palabra *phármakon* significa en griego, a la vez, **remedio** y **veneno**, y también **droga**, **filtro** o **tinte**. Los traductores del *Fedro* tienen que elegir: cuando Theuth ofrece la escritura, traducen "remedio"; en otros pasajes de Platón, donde la palabra tiene connotaciones negativas, traducen "veneno". Jowett, en nuestro pasaje, eligió *specific*, una palabra médica que en el inglés del siglo XIX quería decir remedio. Derrida sostiene que cualquier elección borra algo esencial: que en el texto griego la escritura es a la vez las dos cosas, y que el argumento de Thamus juega precisamente con esa ambigüedad. Al traducir *phármakon* por "remedio", el traductor decide lo que Platón dejó indeciso.

**La cadena de palabras.** *Phármakon* pertenece a una familia de palabras. El *pharmakeús* es el mago o el hechicero, el que prepara las drogas; Sócrates es llamado así en otros diálogos, porque su conversación encanta y paraliza a sus interlocutores. Y el *pharmakós* es el chivo expiatorio: en algunas ciudades griegas, durante ciertas fiestas o en tiempos de crisis, se expulsaba a una o dos personas para purificar la ciudad. Derrida observa que la palabra *pharmakós* no aparece en el texto de Platón, pero sí en la lengua griega que el texto habla, y que la escritura ocupa en el diálogo el lugar del chivo expiatorio: es lo que hay que expulsar para que la palabra viva quede pura. Pero un chivo expiatorio pertenece a la ciudad que lo expulsa; está dentro y fuera a la vez, como el centro de la clase anterior.

**El padre, el hijo y el huérfano.** El *lógos*, la palabra, está pensado en el *Fedro* como un hijo que necesita la presencia de su padre. Derrida muestra que esta imagen familiar no es un adorno: organiza toda la jerarquía. El habla viva tiene a su padre presente; la escritura es un hijo sin padre. Y el padre supremo, el rey Thamus, el dios Amón, el sol, la idea del Bien en otros diálogos, es el que no necesita escribir, el que está presente en su palabra. La escritura es condenada porque es la **ausencia del padre**, es decir, de la presencia del sentido en el que habla.

**La escritura en el alma.** El movimiento decisivo es el que señalamos en el comentario de la lectura 2. Platón condena la escritura en nombre de la palabra viva, pero para describir la palabra viva recurre a la escritura: un discurso "escrito en el alma". La memoria verdadera, la *mnḗmē*, es descrita como una inscripción. En el *Teeteto*, otro diálogo, Platón compara la memoria con una tablilla de cera en la que se imprimen las impresiones. Derrida concluye que la oposición entre la memoria viva y la escritura muerta no se sostiene: la memoria viva ya es una especie de escritura, y la "mala" escritura, la de los libros, es solo un caso particular de una escritura más general que habita la propia memoria.

**La ironía final.** Hay una última vuelta. Todo esto lo sabemos porque Platón lo **escribió**. Sócrates no escribía, y condenaba la escritura; Platón, que lo admiraba, escribió diálogos en los que Sócrates condena la escritura. El texto que critica la escritura es un texto escrito, un huérfano que rueda por todas partes, que nosotros leemos dos mil cuatrocientos años después sin que su padre esté presente para defenderlo. Derrida no ve en esto una contradicción que refute a Platón, sino un síntoma: la filosofía no puede prescindir de lo que excluye.

**Preguntas guía.**

1. ¿Por qué traducir *phármakon* por "remedio" es ya una interpretación? ¿Qué se pierde?
2. Explica la relación entre la escritura y el chivo expiatorio. ¿En qué sentido la escritura está dentro y fuera de la filosofía?
3. ¿Qué tiene que ver la imagen del padre con la presencia del sentido?
4. Reconstruye con tus palabras el argumento de la "escritura en el alma".
5. ¿Es la ironía final una refutación de Platón? ¿Por qué Derrida dice que no lo es?

**Comentario.** Este ensayo es un buen ejemplo de lo que se llama deconstrucción, aunque Derrida desconfiaba de que hubiera un método fijo. No se trata de contradecir a Platón, de decir "la escritura es buena y el habla es mala". Se trata de mostrar que la jerarquía entre habla y escritura, que el texto afirma explícitamente, está desmentida por el propio texto: por sus imágenes, por su vocabulario, por su forma escrita. El texto dice más de lo que su autor quería decir. Y lo dice a través de palabras como *phármakon*, que no se dejan fijar en un solo sentido.

Conviene notar el tipo de atención que esto exige. Derrida lee el griego, sigue las palabras de una familia, compara pasajes de distintos diálogos, presta atención a lo que parece un detalle. La deconstrucción, cuando está bien hecha, no es una lectura libre ni arbitraria; es una lectura muy lenta y muy literal, más literal que la de los comentaristas que buscan "las ideas" del autor y pasan por alto las palabras.

## 6. El argumento, paso a paso

Podemos reconstruir la lectura de Derrida como un argumento en tres tiempos.

**Primer tiempo: lo que el texto afirma.**

- P1. La memoria viva (*mnḗmē*) es interior, presente al alma y capaz de responder.
- P2. La escritura es exterior, separada de su autor e incapaz de responder.
- C1. Por lo tanto, la escritura es inferior a la memoria viva y a la palabra hablada, de la que es solo una imagen.

**Segundo tiempo: lo que el texto hace.**

- P3. Para describir la memoria viva, el texto la llama una palabra "escrita en el alma", y en otros diálogos, una impresión en cera.
- P4. Si la memoria viva se describe como una inscripción, entonces tiene los rasgos que el texto atribuía a la escritura: es una marca que se conserva en ausencia de lo que la produjo.
- C2. Por lo tanto, la oposición entre memoria viva y escritura no es entre dos cosas de naturaleza distinta, sino entre dos formas de inscripción.

**Tercer tiempo: la generalización.**

- C3. La escritura, en sentido amplio, la posibilidad de una marca que funciona en ausencia de quien la hizo, no es un accidente que le ocurre al habla desde fuera, sino una condición de toda memoria y de todo lenguaje.

El tercer tiempo es el más ambicioso y el más discutible. Lo veremos desarrollado en la clase siguiente, con el nombre de **archiescritura**.

## 7. Ejemplo en Python sin dependencias

El programa simula a dos estudiantes que aprenden cuarenta datos durante veinte días. El primero estudia con su **memoria**: cada día intenta recordar cada dato por sí mismo; si lo logra, la huella se refuerza mucho, y si falla, vuelve a estudiarlo y se refuerza menos. El segundo estudia con la **escritura**: consulta sus notas cada día, así que siempre acierta, pero leer refuerza poco la huella en su memoria. Las dos memorias se debilitan un poco cada día. Al final, los dos rinden dos exámenes: uno con notas y otro sin notas. Los números del modelo son inventados, pero la diferencia entre recordar y releer se apoya en la investigación sobre el llamado efecto de la práctica de recuperación, que veremos en las objeciones.

```python
"""Módulo 03, clase 01: la escritura como fármaco. ¿Remedio o veneno para la memoria?"""
import math
import random

random.seed(274)   # Fedro, 274c
DATOS = 40         # cosas que hay que aprender
DIAS = 20

def recuerda(fuerza):
    """Probabilidad de recordar de memoria, según la fuerza de la huella."""
    return 1 - math.exp(-fuerza)

def estudiar(estrategia):
    fuerza = [0.0] * DATOS
    aciertos_diarios = []
    for _ in range(DIAS):
        aciertos = 0
        for i in range(DATOS):
            fuerza[i] *= 0.85                         # cada día se olvida un poco
            if estrategia == "memoria":               # intenta recordar por sí mismo
                if random.random() < recuerda(fuerza[i]):
                    aciertos += 1
                    fuerza[i] += 0.6                  # recordar refuerza mucho la huella
                else:
                    fuerza[i] += 0.3                  # fallar y volver a estudiar refuerza menos
            else:                                     # consulta sus notas escritas
                aciertos += 1                         # con las notas, siempre acierta
                fuerza[i] += 0.1                      # leer refuerza poco la huella
        aciertos_diarios.append(aciertos / DATOS)
    return fuerza, aciertos_diarios

for estrategia in ("memoria", "escritura"):
    fuerza, diario = estudiar(estrategia)
    examen_sin_notas = sum(recuerda(f) for f in fuerza) / DATOS
    examen_con_notas = 1.0 if estrategia == "escritura" else examen_sin_notas
    print(f"{estrategia:10s} aciertos día 1: {diario[0]:.0%}  día {DIAS}: {diario[-1]:.0%}  "
          f"examen con notas: {examen_con_notas:.0%}  sin notas: {examen_sin_notas:.0%}")

# Salida:
# memoria    aciertos día 1: 0%  día 20: 95%  examen con notas: 97%  sin notas: 97%
# escritura  aciertos día 1: 100%  día 20: 100%  examen con notas: 100%  sin notas: 47%
```

**Cómo leer la salida.** El estudiante de la escritura tiene un rendimiento perfecto todos los días: con sus notas, siempre acierta. Es "la apariencia de la sabiduría" de Thamus. El estudiante de la memoria empieza sin saber nada, pero va mejorando hasta acertar casi todo. En el examen con notas, el de la escritura sigue siendo perfecto: ahí la escritura es un **remedio**. En el examen sin notas, en cambio, el de la escritura recuerda menos de la mitad, y el de la memoria casi todo: ahí la escritura fue un **veneno**. El mismo recurso es remedio o veneno según la prueba. Esa es la ambivalencia del *phármakon*.

**Lo que el ejemplo no muestra.** El modelo separa las dos estrategias de manera artificial, y la diferencia depende de los números que elegí. En la vida real, la mayoría de la gente combina las dos: toma notas y luego intenta recordar sin ellas. Además, el modelo supone que la memoria "verdadera" es la interna, que es justamente la tesis de Platón que Derrida discute. Si la mente incluye sus notas, como sostienen los partidarios de la mente extendida, el examen sin notas no mide lo que sabe el estudiante, sino lo que sabe una parte de él.

## 8. Objeciones y límites

**Platón no es tan simple.** Muchos comentaristas responden a Derrida que Platón sabía perfectamente que escribía, y que la crítica de la escritura en el *Fedro* es irónica o, al menos, matizada. Sócrates no prohíbe escribir; dice que no hay que tomar en serio lo escrito, y que quien sabe puede escribir como un juego, para tener recordatorios en la vejez. En la *Carta VII*, de autoría discutida, Platón dice que lo más importante de su filosofía nunca lo puso por escrito. Desde este punto de vista, Derrida no descubre una contradicción oculta, sino que repite algo que Platón ya sabía. La respuesta derridiana es que justamente eso muestra que la filosofía no puede prescindir de lo que excluye, y que Platón lo sabía sin poder dejar de excluirlo.

**La práctica de recuperación.** En el lado empírico, la psicología cognitiva le da en parte la razón a Thamus. Henry Roediger y Jeffrey Karpicke publicaron en 2006 experimentos en los que estudiantes que intentaban recordar un texto lo retenían mejor una semana después que estudiantes que lo releían, aunque estos últimos se sentían más seguros. El efecto se ha replicado muchas veces: releer da sensación de saber; recordar construye el saber.

**La descarga cognitiva.** Por otro lado, la investigación sobre la **descarga cognitiva** (*cognitive offloading*) muestra que usar apoyos externos, como notas, calendarios o búsquedas, libera recursos mentales para otras tareas, y que la gente decide con bastante racionalidad cuándo conviene recordar y cuándo anotar. Un estudio muy citado de Betsy Sparrow y colaboradores, publicado en *Science* en 2011, sugirió que, cuando la gente espera poder encontrar una información en internet, la recuerda menos, pero recuerda mejor dónde encontrarla. Algunos de sus resultados no se han replicado bien, y conviene tomarlo con cautela.

**La mente extendida.** Los filósofos Andy Clark y David Chalmers propusieron en 1998 la tesis de la **mente extendida**: si un apoyo externo está siempre disponible, se consulta automáticamente y se confía en él como en la propia memoria, forma parte de la mente. Su ejemplo es Otto, un hombre con alzhéimer que usa una libreta para recordar direcciones: para Clark y Chalmers, la libreta de Otto cumple la misma función que la memoria biológica de otra persona, y es tan parte de su mente como ella. Es la inversión exacta del juicio de Thamus, y, curiosamente, una tesis cercana a la de Derrida: la memoria siempre fue, en parte, inscripción.

**¿Exageración de un detalle?** Una objeción frecuente a Derrida es que construye un argumento enorme sobre detalles: una palabra que significa dos cosas, una metáfora de la escritura en el alma. Los defensores responden que los detalles son lo que el texto efectivamente dice, y que una lectura que los pasa por alto para quedarse con "las ideas" es menos fiel, no más.

## 9. Ejercicios

1. Resume el mito de Theuth y Thamus en cinco oraciones, sin usar las palabras "memoria" ni "escritura".
2. Da dos ejemplos actuales de *hypómnēsis*, recordatorios exteriores, y explica si refuerzan o debilitan la memoria propia.
3. Busca otra palabra, en español o en otra lengua, que signifique a la vez una cosa y su contraria, como *phármakon*. Pistas: "huésped", "alquilar", "sancionar".
4. Explica por qué Derrida dice que traducir *phármakon* por "remedio" ya es una interpretación.
5. ¿Por qué un texto escrito "siempre da la misma respuesta"? ¿Es esto cierto de un sitio web interactivo o de un modelo de lenguaje?
6. Modifica el programa: haz que el estudiante de la escritura, además de leer sus notas, intente recordar una vez cada tres días. ¿Cuánto mejora en el examen sin notas?
7. Modifica el programa: cambia el olvido diario de 0.85 a 0.95, una memoria que se debilita más despacio. ¿Cambia la conclusión?
8. **Sobre la lectura 2.** Escribe una defensa de la escritura que responda a las dos imágenes de Sócrates, la pintura y el huérfano.
9. **Sobre la lectura guiada.** Reconstruye el argumento de la "escritura en el alma" y señala la premisa que un defensor de Platón atacaría.
10. **Para pensar con la computación.** Un modelo de lenguaje "responde" cuando se le pregunta. ¿Escapa a la crítica de Sócrates? ¿Qué diría Thamus de un estudiante que aprende con un asistente de inteligencia artificial?

## 10. Respuestas razonadas

1. Un dios egipcio inventó muchas artes y fue a mostrárselas a su rey. El rey examinaba la utilidad de cada una. Cuando llegó a las letras, el inventor dijo que harían a los egipcios más sabios. El rey respondió que el inventor no es buen juez de su invento, y que las letras producirían gente que parece saber sin saber. Les daría un apoyo para traer cosas a la mente, pero debilitaría lo que tienen dentro.
2. El calendario del teléfono, que avisa de las citas, probablemente debilita la memoria de las fechas, pero refuerza la puntualidad. Las tarjetas de estudio con preguntas por un lado y respuestas por el otro son un recordatorio que, usado para intentar recordar antes de ver la respuesta, refuerza la memoria. Lo que importa no es el soporte, sino si sustituye el esfuerzo de recordar o lo provoca.
3. "Huésped" designa al que hospeda y al hospedado. "Alquilar" puede ser dar o tomar en alquiler. "Sancionar" es aprobar una ley o castigar. En inglés, *to cleave* es unir y separar. Freud escribió en 1910 un artículo sobre "el sentido antitético de las palabras primitivas", que interesó mucho a los lectores de Derrida.
4. Porque el texto griego usa una palabra que mantiene juntos el remedio y el veneno, y el argumento de Thamus depende de esa doble valencia: lo que Theuth presenta como remedio resulta ser veneno. Al elegir "remedio", el traductor fija un sentido y oculta el juego que el texto hace con la palabra. No traducir también es imposible; por eso Derrida dice que el problema no es de mala traducción, sino de la estructura misma de la palabra.
5. Porque su contenido está fijado: el lector puede interpretarlo de muchas maneras, pero el texto no cambia para responder a una pregunta nueva. Un sitio interactivo o un modelo de lenguaje sí producen respuestas distintas a preguntas distintas, pero sus respuestas también están "escritas" de antemano en su programa o en sus parámetros, y no pueden responder como respondería su autor. Se podría decir que son una escritura que imita el diálogo.
6. Basta agregar un contador de días y, cada tres, aplicar la rama de la memoria en lugar de la de la escritura. Con estos números, el examen sin notas sube de 47 % a 72 %, porque los intentos de recordar refuerzan la huella mucho más que la lectura. La lección práctica coincide con la investigación: las notas no dañan si se combinan con la práctica de recordar.
7. Con un olvido más lento, las dos huellas son más fuertes: en el examen sin notas, el de la escritura sube a 72 % y el de la memoria llega a 100 %. La diferencia baja de unos cincuenta puntos a menos de treinta, pero el de la memoria sigue ganando. La conclusión cualitativa se mantiene; su tamaño depende de los parámetros, que es lo que hay que recordar de cualquier modelo de juguete.
8. Contra la pintura: un texto no responde, pero puede releerse, y cada relectura en un momento distinto de la vida le hace decir cosas nuevas; además, un buen texto anticipa las preguntas de sus lectores, como hacen los propios diálogos de Platón. Contra el huérfano: la separación del autor es lo que permite que un texto llegue a lectores que el autor nunca conocería, en otros lugares y siglos; sin ella, no sabríamos nada de Sócrates.
9. P1: la buena palabra es la que se escribe en el alma. P2: escribir en el alma es una forma de escribir. C: la buena palabra es una forma de escritura, y la oposición entre palabra viva y escritura no es tajante. Un defensor de Platón atacaría P2: diría que "escribir en el alma" es una metáfora, y que de una metáfora no se sigue nada sobre la naturaleza de lo que describe. Derrida respondería que la filosofía no puede dejar de usar esa metáfora, y que eso ya dice algo.
10. En parte escapa, porque responde a preguntas nuevas y adapta su respuesta. Pero Sócrates diría que responde sin saber, que tiene "la apariencia de la sabiduría sin la realidad", y Thamus diría que un estudiante que aprende con un asistente sin intentar recordar ni razonar por sí mismo tendrá un recordatorio excelente y una memoria pobre. La discusión actual sobre la inteligencia artificial en la educación repite, casi con las mismas palabras, el juicio de Thamus.

## 11. Conexión con el resto del curso

Esta clase mostró cómo Platón condena la escritura en nombre de la presencia viva del sentido, y cómo Derrida encuentra en el propio texto de Platón una escritura que no se deja excluir. La siguiente clase da el paso teórico: si la escritura no es una copia de la voz, sino una condición de todo lenguaje, entonces hay que repensar la teoría del signo de Saussure, que también subordinaba la escritura a la voz. Ahí aparecen la *différance* y la huella.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Platón, *Fedro*, traducción de Benjamin Jowett, en Project Gutenberg](https://gutenberg.org/ebooks/1636) — el diálogo completo; el mito de Theuth está casi al final (inglés).
- [Platón, *Fedro*, traducción de Jowett, en el Internet Classics Archive del MIT](https://classics.mit.edu/Plato/phaedrus.html) — la misma traducción, en una página (inglés).

**Panoramas (gratuitos)**

- [Stanford Encyclopedia of Philosophy, "Jacques Derrida"](https://plato.stanford.edu/archives/sum2026/entries/derrida/) — incluye una presentación de "La farmacia de Platón" (inglés).

**Para leer después**

- Jacques Derrida, "La farmacia de Platón", en *La diseminación* (Fundamentos) — el ensayo completo.
- Andy Clark y David Chalmers, "The Extended Mind", *Analysis* 58 (1998) — el artículo de la libreta de Otto (inglés).
- Henry Roediger y Jeffrey Karpicke, "Test-Enhanced Learning", *Psychological Science* 17 (2006) — los experimentos sobre la práctica de recuperación (inglés).
