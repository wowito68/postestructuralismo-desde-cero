---
title: "04 · Cómo se deconstruye una oposición"
layout: default
nav_order: 4
permalink: /deconstruccion/metodo/
parent: "03 · Derrida y la deconstrucción"
---
# 04 · Cómo se deconstruye una oposición

**Duración sugerida:** 3 horas, repartidas en dos sesiones.

**Requisitos previos:** las tres clases anteriores de este módulo. Para el código basta saber leer expresiones regulares sencillas y bucles de Python.

**Herramientas:** papel y lápiz; un texto propio para analizar en los ejercicios; Python recomendado.

## Cómo leer esta clase

Las tres clases anteriores mostraron deconstrucciones concretas: del *Fedro*, del *Curso* de Saussure y de Rousseau. Esta clase intenta extraer de ellas una manera de leer que se pueda aplicar a otros textos, y la pone a prueba en un terreno nuevo, el de los **actos de habla**, donde Derrida tuvo una polémica célebre con el filósofo estadounidense John Searle.

Hay que empezar con una advertencia del propio Derrida: la deconstrucción no es un método, si por método se entiende un procedimiento que se aplica mecánicamente a cualquier objeto. Es una manera de leer que depende siempre del texto que se lee. Lo que esta clase describe como "pasos" son regularidades de las lecturas de Derrida, no reglas. Para comprobar hasta dónde llega la regularidad, el código de la clase construye un detector automático de oposiciones jerárquicas y muestra lo que encuentra y lo que no puede encontrar.

La única lectura de dominio público es un pasaje breve de Aristóteles, traducido desde la versión inglesa de W. D. Ross (1908). Los textos de Derrida, de J. L. Austin y de Searle tienen derechos vigentes, y se explican con mis palabras.

## Qué aprenderás

- Describir los dos tiempos de una deconstrucción según Derrida: la **inversión** y el **desplazamiento**.
- Explicar qué es un **indecidible** y por qué no es una contradicción.
- Reconstruir la teoría de los actos de habla de Austin y su distinción entre usos serios y no serios del lenguaje.
- Explicar la noción de **iterabilidad** y por qué Derrida la usa contra Austin.
- Seguir los argumentos principales de la polémica entre Derrida y Searle.
- Aplicar la deconstrucción a un texto propio.
- Comprobar con un programa que la forma de un enunciado no decide su contexto, y que un detector automático de jerarquías encuentra algo pero no hace una lectura.

## 1. Intuición: "solo" y "mero"

Fíjate en cuántas veces usamos palabras como "solo", "mero", "simple" o "nada más que" para establecer una jerarquía sin argumentarla. "Es solo una copia." "Es un mero formalismo." "No es más que una teoría." "Es simple apariencia." Cada una de estas frases opone dos términos, original y copia, contenido y forma, hecho y teoría, realidad y apariencia, y pone uno por encima del otro. La jerarquía no se discute: se da por supuesta en un adverbio.

Las lecturas de Derrida empiezan casi siempre así: localizando una oposición de este tipo en un texto y preguntando qué hace falta suponer para que la jerarquía funcione. Después muestran que el texto, en algún lugar, necesita el término despreciado para definir el privilegiado. Esa es la forma general que esta clase intenta describir.

## 2. Los dos tiempos de la deconstrucción

En una entrevista de 1971, recogida en *Posiciones* (1972), Derrida describió lo que llamó la "estrategia general" de la deconstrucción. La resumo con mis palabras.

**El punto de partida.** En las oposiciones clásicas de la filosofía no hay una coexistencia pacífica entre dos términos iguales, sino una **jerarquía violenta**: uno de los términos domina al otro, axiológica o lógicamente, lo pone en un lugar más alto. Habla y escritura, presencia y ausencia, naturaleza y cultura, alma y cuerpo, literal y figurado, serio y no serio.

**Primer tiempo: la inversión.** Deconstruir la oposición es, primero, **invertir la jerarquía** en un momento dado. Es lo que hace Derrida cuando muestra que la escritura no es un derivado del habla, sino que el habla tiene ya la estructura de una escritura. Este tiempo es necesario: si uno se limita a declarar que los dos términos son iguales, deja intacta la jerarquía, porque la jerarquía no está en las declaraciones, sino en la estructura de los conceptos.

**Segundo tiempo: el desplazamiento.** Pero quedarse en la inversión sería reproducir la misma estructura con los términos cambiados de lugar: ahora la escritura dominaría al habla. El segundo tiempo es el **desplazamiento**: hacer aparecer un concepto nuevo, que ya no se deja comprender en el régimen anterior. Derrida llama a esos conceptos **indecidibles**: palabras que pertenecen a los dos lados de la oposición sin dejarse reducir a ninguno. *Phármakon*, que es remedio y veneno. Suplemento, que es añadido y sustituto. Archiescritura, que no es ni el habla ni la escritura. *Différance*, que es diferencia y aplazamiento.

**Preguntas guía.**

1. ¿Por qué Derrida llama "violenta" a la jerarquía de una oposición filosófica?
2. ¿Por qué no basta con declarar que los dos términos son iguales?
3. ¿Qué riesgo tiene quedarse en el primer tiempo?
4. Para cada indecidible de la lista, di cuál es la oposición que desplaza.

**Comentario.** La palabra "violenta" sorprende, pero apunta a algo preciso: la jerarquía no es neutral, porque el término dominante define al otro como su negación o su degradación. La escritura se define como "lo que no es la voz viva"; la cultura, como "lo que no es natural"; la copia, como "lo que no es el original". El término inferior no tiene identidad propia: es un menos. Por eso declarar la igualdad no alcanza: los conceptos mismos llevan la jerarquía dentro.

El riesgo de quedarse en la inversión es real, y muchas lecturas apresuradas de Derrida cayeron en él. Decir "la escritura es superior al habla" o "la cultura es superior a la naturaleza" es simplemente cambiar de bando. El desplazamiento es lo que distingue la deconstrucción de una inversión de valores. Y es, también, lo más difícil, porque exige encontrar en el texto una palabra que funcione en los dos lados a la vez.

## 3. Lectura: el principio de no contradicción

**Contexto.** Los indecidibles de Derrida, como el *phármakon*, que es a la vez remedio y veneno, parecen violar una de las leyes más básicas de la lógica, el **principio de no contradicción**. Aristóteles lo formuló en el libro IV de la *Metafísica*, y lo consideró el más firme de todos los principios.

> Es imposible que el mismo atributo pertenezca y no pertenezca a la vez al mismo sujeto y en el mismo respecto; y hay que suponer añadidas todas las demás precisiones que sea necesario añadir frente a las objeciones dialécticas.
>
> — Aristóteles, *Metafísica*, IV, 3, 1005b19-22 (traducción propia a partir de Ross)

**Preguntas guía.**

1. ¿Qué papel cumplen las cláusulas "a la vez" y "en el mismo respecto"?
2. ¿Es contradictorio decir que un medicamento es a la vez remedio y veneno?
3. ¿Viola el *phármakon* el principio de Aristóteles? ¿Y la *différance*?

**Comentario.** Las dos cláusulas son decisivas. Un medicamento puede ser remedio en una dosis y veneno en otra, o remedio para una enfermedad y veneno para un órgano: no es remedio y veneno "en el mismo respecto". Lo mismo pasaba con el estudiante de la clase 01: la escritura era remedio para el examen con notas y veneno para el examen sin notas. No hay contradicción.

Derrida no pretendía, en general, refutar el principio de no contradicción. Lo que señalaba es otra cosa: que en ciertos textos una palabra funciona de una manera que el texto no puede decidir, porque necesita los dos sentidos a la vez para sostener su argumento, y porque los "respectos" que permitirían separarlos no están dados de antemano. En el *Fedro*, el argumento de Thamus depende de que la escritura sea presentada como remedio y resulte veneno; si se fija un solo sentido desde el principio, el argumento desaparece. Un indecidible no es una contradicción lógica, sino un punto en el que la lectura no puede elegir sin traicionar el texto. Esta distinción es importante, porque una crítica frecuente a Derrida es que niega la lógica; en realidad, examina cómo ciertos textos dependen de lo que la lógica separa.

## 4. Los actos de habla: Austin

**La idea.** En un ciclo de conferencias dictado en Harvard en 1955 y publicado en 1962 con el título *Cómo hacer cosas con palabras*, el filósofo británico J. L. Austin observó que muchas oraciones no describen nada, sino que **hacen** algo. "Prometo venir mañana" no describe una promesa: la realiza. "Los declaro marido y mujer", dicho por la persona autorizada en la ceremonia adecuada, casa a dos personas. "Bautizo este barco con el nombre de *Queen Elizabeth*" le da nombre a un barco. Austin llamó **performativos** a estos enunciados, para distinguirlos de los **constatativos**, que describen algo y pueden ser verdaderos o falsos.

Un performativo no es verdadero ni falso, sino **afortunado** o **desafortunado**. Puede fallar de muchas maneras: si quien dice "los declaro marido y mujer" no está autorizado, si la promesa se hace sin intención de cumplirla, si el barco ya tenía nombre. Para que un performativo funcione, hacen falta un procedimiento convencional, personas y circunstancias apropiadas, y, en muchos casos, ciertas intenciones.

**Lo serio y lo no serio.** Austin hizo una exclusión que será el centro de la polémica. Dijo que un enunciado performativo es "hueco" o "vacío" si lo dice un actor en un escenario, si aparece en un poema o si se dice en un soliloquio. Esos usos, añadió, son **parasitarios** respecto del uso normal, y los dejó de lado: su teoría se ocuparía de los enunciados dichos en circunstancias ordinarias.

**Preguntas guía.**

1. Da tres ejemplos de performativos que no sean los de Austin.
2. ¿Por qué un performativo no puede ser verdadero o falso?
3. ¿Qué haría falta para que la promesa de un actor en escena fuera una promesa "real"?
4. ¿Por qué Austin llama "parasitarios" a esos usos? ¿Qué jerarquía establece?

**Comentario.** La teoría de Austin es una de las contribuciones más importantes de la filosofía del lenguaje del siglo XX, porque mostró que el lenguaje no sirve solo para representar el mundo, sino para actuar en él. Para este curso, lo interesante es la exclusión final. Austin establece una oposición entre lo **serio** y lo **no serio**, entre el uso ordinario y el uso "parasitario" de la cita, la ficción y el teatro. Y pone uno por encima del otro: lo serio es lo normal, lo no serio es una desviación que se puede dejar de lado. Es exactamente el tipo de jerarquía que Derrida busca.

## 5. Lectura guiada: "Firma, acontecimiento, contexto"

**El argumento.** En 1971, en un congreso de filosofía en Montreal sobre la comunicación, Derrida presentó una conferencia titulada "Firma, acontecimiento, contexto", recogida en *Márgenes de la filosofía* (1972). Su tesis se puede resumir en tres pasos.

**Primero, la escritura funciona en ausencia.** Una marca escrita tiene que poder funcionar aunque su autor esté ausente, aunque haya muerto, aunque el destinatario no sea el previsto. Si una carta solo pudiera leerla el destinatario en presencia del autor, no sería una carta. Esta posibilidad de funcionar en ausencia de quien la produjo es lo que define una marca.

**Segundo, la iterabilidad.** Para funcionar en ausencia, una marca tiene que ser **repetible**: tiene que poder reconocerse como la misma en contextos distintos. Derrida llama a esta propiedad **iterabilidad**, y señala que la palabra latina *iter*, "de nuevo", podría venir del sánscrito *itara*, "otro": repetir es siempre repetir en otro lugar, en otro contexto, con alguna alteración. Y la iterabilidad no es solo un rasgo de la escritura: es un rasgo de todo signo, incluido el hablado. Una palabra que solo pudiera pronunciarse una vez, en un solo contexto, no sería una palabra.

**Tercero, la cita no es un parásito.** Si todo signo es iterable, entonces todo signo puede ser citado, puesto entre comillas, separado de su contexto e injertado en otro. La posibilidad de la cita, del teatro, del ejemplo, no es una desviación accidental del uso normal, sino una condición del uso normal. Un performativo solo funciona porque repite una fórmula convencional, reconocible, iterable: "prometo", "sí, acepto", "declaro abierta la sesión". Si la fórmula no fuera citable, no sería convencional, y si no fuera convencional, no funcionaría como performativo. Lo que Austin excluía como parasitario es lo que hace posible lo que él quería estudiar.

**La firma.** La conferencia termina con un ejemplo: la firma. Una firma parece la marca de la presencia singular de una persona en un momento dado: firmo yo, aquí, ahora. Pero para que una firma funcione, tiene que ser reconocible, comparable con otras firmas mías, repetible. Una firma que fuera cada vez completamente distinta no serviría. La firma, que parecía lo más singular, depende de la repetición. Derrida termina la conferencia firmándola, en el texto impreso, con su propia firma reproducida.

**Preguntas guía.**

1. ¿Por qué una marca escrita tiene que poder funcionar en ausencia de su autor y de su destinatario?
2. Explica la iterabilidad con un ejemplo propio.
3. Reconstruye el argumento de que la cita no es un parásito del uso serio.
4. ¿Por qué el ejemplo de la firma es especialmente convincente?
5. ¿Qué indecidible produce esta lectura? ¿Qué oposición desplaza?

**Comentario.** El argumento tiene la estructura de las lecturas anteriores. Austin establece una jerarquía: lo serio sobre lo no serio. Derrida invierte la jerarquía: muestra que lo "no serio", la cita, la repetición en otro contexto, es la condición de lo serio. Y desplaza la oposición con un indecidible, la **iterabilidad**, que no es ni lo serio ni lo no serio, sino lo que hace posibles a los dos.

Conviene notar lo que Derrida no dice. No dice que no haya promesas serias, ni que sea imposible distinguir una promesa real de una promesa en el teatro. Dice que esa distinción no puede hacerse en la forma del enunciado, porque la forma es la misma, y que depende del contexto. Y que el contexto nunca está completamente determinado, porque siempre se puede citar, reinsertar, desplazar. Esta es la versión más precisa de lo que vimos con la frase "no hay fuera del contexto".

## 6. La polémica con Searle

**La respuesta.** En 1977, la revista *Glyph* publicó una traducción inglesa de "Firma, acontecimiento, contexto" y, junto con ella, una respuesta de John Searle, discípulo de Austin y autor de la teoría de los actos de habla más influyente después de él. La respuesta se titulaba "Reiterando las diferencias". Searle sostuvo que Derrida había malentendido a Austin. La exclusión de los usos no serios, dijo, no era una tesis metafísica, sino una decisión de orden en la investigación: primero hay que entender la promesa seria, y después se puede explicar la promesa en el teatro como un uso derivado. Además, Searle afirmó que la iterabilidad es un rasgo que nadie niega, que todos los filósofos del lenguaje conocen, y que de ella no se sigue ninguna de las consecuencias que Derrida le atribuía. Un enunciado iterable puede tener, en un contexto dado, un sentido perfectamente determinado.

**La contrarréplica.** Derrida respondió el mismo año con un texto largo, irónico y a veces burlón, titulado "Limited Inc a b c...", que juega con las iniciales de Searle y con el hecho de que Searle había agradecido en su respuesta los comentarios de otros colegas, convirtiendo su firma, decía Derrida, en la de una "sociedad de responsabilidad limitada". En lo sustancial, Derrida sostuvo que la decisión de "orden en la investigación" no es inocente: decidir que lo serio va primero es ya presuponer la jerarquía que se discute. Y que el contexto que según Searle determina el sentido nunca está saturado: siempre puede ampliarse o modificarse.

**El epílogo.** En 1988, los dos textos de Derrida se publicaron juntos en el libro *Limited Inc*, con un epílogo nuevo, "Hacia una ética de la discusión", en el que Derrida responde a la acusación de que la deconstrucción vuelve imposible la comunicación o permite cualquier interpretación. Allí escribe que, dentro de contextos estabilizados, hay lecturas más justas que otras, que la deconstrucción no es un relativismo, y que la frase "no hay fuera del texto" quería decir "no hay fuera del contexto".

**Preguntas guía.**

1. ¿Te convence la respuesta de Searle de que la exclusión de Austin es solo una cuestión de orden?
2. ¿Por qué Derrida dice que esa decisión de orden presupone la jerarquía?
3. ¿Qué quiere decir que un contexto "nunca está saturado"? Da un ejemplo.
4. ¿Hay algo de verdad en las dos posiciones? ¿Cuál sería una posición intermedia?

**Comentario.** La polémica es instructiva porque muestra dos maneras de hacer filosofía que se hablan sin entenderse del todo. Searle trabaja con distinciones claras y casos típicos: primero lo normal, después las excepciones. Derrida trabaja con las fronteras y los casos límite: lo que la distinción deja fuera dice algo sobre la distinción. Los dos tienen razón en algo. Searle tiene razón en que, en la práctica, la gente distingue sin problemas una promesa real de una en el teatro, y en que una teoría tiene que empezar por algún lado. Derrida tiene razón en que esa distinción depende del contexto y no de la forma, y en que la elección del punto de partida no es neutral.

Una posición intermedia, que muchos filósofos posteriores adoptaron, diría que el contexto determina el sentido lo suficiente para la comunicación ordinaria, pero que esa determinación es siempre revisable, y que los casos límite, como la ficción, la ironía o la cita, no son marginales, sino una parte central de lo que una teoría del lenguaje tiene que explicar.

## 7. Cómo deconstruir un texto: una guía práctica

Con todas las advertencias del principio, estas son las regularidades de las lecturas de Derrida que pueden servir de guía.

1. **Encuentra la oposición.** Busca los pares de términos que el texto opone, a menudo de manera implícita. Los adverbios como "solo", "mero" o "simple" son una buena pista.
2. **Identifica la jerarquía.** Determina cuál de los dos términos el texto valora, cuál considera originario, pleno o normal, y cuál derivado, secundario o desviado.
3. **Busca la dependencia.** Encuentra los lugares, a menudo en ejemplos, metáforas, notas o detalles, donde el texto necesita el término inferior para definir o describir el superior: la escritura en el alma, la *t* de Saussure, el suplemento que suple una falta.
4. **Invierte, provisionalmente.** Muestra que, según el propio texto, el término inferior es una condición del superior.
5. **Desplaza.** Busca, en el vocabulario del texto, una palabra que funcione en los dos lados a la vez, o formula un concepto que explique por qué la oposición no se sostiene en sus propios términos.
6. **No concluyas que todo vale.** El resultado de la lectura no es que el texto no signifique nada, sino que significa más, y de manera más inestable, de lo que su autor quería.

## 8. Ejemplo en Python sin dependencias

El programa tiene dos partes. La primera pone a prueba la tesis de la iterabilidad: un reconocedor de promesas basado solo en la forma del enunciado no distingue la promesa de una persona a su amiga de la de un actor, un ejemplo de gramática, una cita o una prueba de micrófono. Y una cita puede citarse, sin un último nivel.

La segunda parte construye un **detector ingenuo** de los pasos 2 y 3 de la guía. Toma seis frases que resumen pasajes de Platón, Rousseau y Thamus vistos en el módulo, asigna valoraciones a algunas palabras, calcula qué término de cada oposición es privilegiado, y busca frases sin juicio negativo en las que el término privilegiado se describe con el otro.

```python
"""Módulo 03, clase 04: iterabilidad y un "detector" ingenuo de oposiciones jerárquicas."""
import re

# 1. Iterabilidad: la misma fórmula funciona en contextos que la forma no distingue.
def reconoce_promesa(enunciado):
    return re.match(r"^prometo (.+)$", enunciado) is not None

usos = [
    ("una persona a su amiga", "prometo llegar a las ocho"),
    ("un actor en escena", "prometo llegar a las ocho"),
    ("un libro de gramática, como ejemplo", "prometo llegar a las ocho"),
    ("alguien que cita a otro", "prometo llegar a las ocho"),
    ("un técnico probando el micrófono", "prometo llegar a las ocho"),
]
for contexto, frase in usos:
    print(f"{contexto:38s} forma de promesa: {reconoce_promesa(frase)}")
print("¿La forma sola decide cuál es una promesa 'seria'?",
      len({reconoce_promesa(f) for _, f in usos}) > 1)

# Una cita puede citarse: el contexto no tiene un último nivel.
frase = "prometo llegar a las ocho"
for nivel in range(3):
    frase = f'dijo "{frase}"'
print("cita de cita de cita:", frase)

# 2. Un detector ingenuo de oposiciones jerárquicas, en dos pasos.
oposiciones = {                     # término, sus sinónimos en los textos, y la raíz del otro término
    ("habla", "escritura"): ({"habla", "palabra", "voz"}, "escri"),
    ("naturaleza", "cultura"): ({"naturaleza"}, "cultur"),
    ("memoria", "recordatorio"): ({"memoria"}, "recordatorio"),
}
valoracion = {"viva": 1, "verdadera": 1, "plena": 1, "buena": 1,
              "mero": -1, "peligroso": -1, "muerta": -1}
textos = [
    "el habla es viva y verdadera; la escritura es mero signo de signos y es muerta",
    "la buena palabra es la que se escribe en el alma",
    "la naturaleza es buena y plena; la cultura es un peligroso suplemento",
    "el niño nace débil y la cultura le da lo que la naturaleza no le dio",
    "el escrito es mero recordatorio y no memoria",
    "la memoria viva se forma con recordatorios repetidos",
]
clausulas = [c.strip() for t in textos for c in t.split(";")]

def puntaje(termino):
    """Paso 1: suma las valoraciones de las cláusulas donde aparece el término por su nombre."""
    return sum(sum(valoracion.get(w, 0) for w in re.findall(r"\w+", c))
               for c in clausulas if re.search(r"\b" + termino + r"\b", c))

for (a, b), (sinonimos, raiz_otro) in oposiciones.items():
    pa, pb = puntaje(a), puntaje(b)
    print(f"\n{a} / {b}: valoración {pa} / {pb} -> privilegiado: {a if pa > pb else b}")
    # Paso 2: cláusulas sin juicio negativo donde lo privilegiado se describe con lo otro.
    for c in clausulas:
        palabras = set(re.findall(r"\w+", c))
        if palabras & sinonimos and raiz_otro in c and not any(valoracion.get(w, 0) < 0 for w in palabras):
            print("   huella del otro término:", c)

# Salida:
# una persona a su amiga                 forma de promesa: True
# un actor en escena                     forma de promesa: True
# un libro de gramática, como ejemplo    forma de promesa: True
# alguien que cita a otro                forma de promesa: True
# un técnico probando el micrófono       forma de promesa: True
# ¿La forma sola decide cuál es una promesa 'seria'? False
# cita de cita de cita: dijo "dijo "dijo "prometo llegar a las ocho"""
#
# habla / escritura: valoración 2 / -2 -> privilegiado: habla
#    huella del otro término: la buena palabra es la que se escribe en el alma
#
# naturaleza / cultura: valoración 2 / -1 -> privilegiado: naturaleza
#    huella del otro término: el niño nace débil y la cultura le da lo que la naturaleza no le dio
#
# memoria / recordatorio: valoración 0 / -1 -> privilegiado: memoria
#    huella del otro término: la memoria viva se forma con recordatorios repetidos
```

**Cómo leer la salida.** En la primera parte, el reconocedor dice que hay una promesa en los cinco casos. Ninguna propiedad de la frase permite distinguir la promesa seria de las otras; lo que las distingue es el contexto, que el programa no tiene. Y la cita de una cita de una cita muestra que el contexto puede anidarse sin un último nivel: cada comilla abre otro contexto.

En la segunda parte, el detector encuentra las tres jerarquías: el habla sobre la escritura, la naturaleza sobre la cultura, la memoria sobre el recordatorio. Y encuentra en cada caso una frase donde lo privilegiado depende de lo otro: la buena palabra "se escribe" en el alma, la cultura da al niño lo que la naturaleza no le dio, la memoria viva se forma con recordatorios. Son los pasos 2 y 3 de la guía, ejecutados por una máquina.

**Lo que el ejemplo no muestra.** El detector funciona porque yo escribí las frases, elegí las valoraciones y le di la raíz del término que debía buscar. En un texto real, encontrar la oposición pertinente, darse cuenta de que "escribe" en "se escribe en el alma" es una huella de la escritura y no un uso trivial, y saber qué indecidible desplaza la oposición, requiere leer. El programa no puede hacer los pasos 1, 5 y 6. Esto confirma lo que Derrida decía: la deconstrucción no es un método mecánico. Pero también muestra algo que sus críticos decían: algunas partes de ella son lo bastante regulares como para describirse, enseñarse y, hasta cierto punto, automatizarse.

## 9. Objeciones y límites

**La deconstrucción como procedimiento repetitivo.** Una crítica frecuente, sobre todo a la deconstrucción practicada en los departamentos de literatura estadounidenses en los años ochenta, es que se volvió una receta: encontrar una oposición, invertirla, declarar el texto indecidible. Cualquier texto podía someterse al mismo tratamiento con resultados previsibles. Derrida mismo se quejó de esa versión escolar de su trabajo.

**El problema de la verdad.** Si toda lectura muestra que el texto dice más de lo que su autor quería, ¿cómo saber si una deconstrucción es correcta? Derrida insistía en que hay lecturas mejores y peores, y en que una deconstrucción debe apoyarse en el texto con rigor. Pero sus críticos señalaron que no ofreció criterios explícitos para decidir entre lecturas, y que la apelación al rigor puede ocultar una autoridad personal.

**Searle tenía razón en algo.** Muchos filósofos del lenguaje consideran que, en el debate técnico sobre los actos de habla, Searle tenía razón en lo esencial: la iterabilidad no impide la determinación del sentido en un contexto, y la estrategia de estudiar primero los casos típicos es razonable. Otros, en cambio, consideran que Derrida identificó un problema real que la teoría de Searle no resuelve: cómo se fija un contexto, y quién lo fija.

**La política de la deconstrucción.** Desde la izquierda, algunos críticos acusaron a la deconstrucción de ser políticamente inofensiva, un juego académico que deja el mundo como está. Desde la derecha, otros la acusaron de relativismo y de socavar los valores. En los años noventa, Derrida respondió con obras explícitamente políticas, como *Espectros de Marx* (1993) y *Fuerza de ley* (1994), donde sostuvo que la deconstrucción es inseparable de una exigencia de justicia: si las leyes y las instituciones son construcciones que podrían ser de otra manera, entonces siempre se las puede interrogar en nombre de una justicia que ninguna ley agota.

## 10. Ejercicios

1. Encuentra cinco oposiciones jerárquicas en un texto que hayas leído recientemente, como un artículo de opinión, un manual técnico o una publicidad.
2. Elige una de esas oposiciones y aplica los pasos 2 a 4 de la guía.
3. Explica por qué el *phármakon* no viola el principio de no contradicción, y en qué sentido es, sin embargo, un indecidible.
4. Da tres ejemplos de performativos y di qué condiciones harían falta para que cada uno fuera desafortunado.
5. Explica con un ejemplo de la vida digital, como un mensaje reenviado o una captura de pantalla, la tesis de la iterabilidad.
6. Modifica el programa: agrega una oposición "original / copia" con dos frases, una que establezca la jerarquía y otra donde el original dependa de la copia. ¿La encuentra el detector?
7. Modifica el programa: agrega al reconocedor de promesas una lista de contextos "serios" y haz que solo acepte la promesa en ellos. ¿Qué tienes que decidir para escribir esa lista?
8. **Sobre la polémica.** Escribe un diálogo breve entre Searle y Derrida sobre una promesa hecha en una obra de teatro.
9. **Sobre la guía práctica.** ¿Qué diferencia hay entre el paso 4, invertir, y el paso 5, desplazar? Da un ejemplo de una lectura que se quede en el paso 4.
10. **Para pensar con la computación.** Un contrato inteligente en una cadena de bloques ejecuta automáticamente una "promesa" cuando se cumplen ciertas condiciones. ¿Es un performativo en el sentido de Austin? ¿Escapa a la iterabilidad?

## 11. Respuestas razonadas

1. Respuesta abierta. En un manual técnico es frecuente encontrar "hardware / software", "usuario / administrador", "código / documentación", "producción / pruebas", "error / funcionamiento normal". En una publicidad, "natural / artificial", "auténtico / imitación", "nuevo / viejo".
2. Con "código / documentación": el texto suele valorar el código como lo que realmente hace algo y la documentación como un mero acompañamiento. Pero el código depende de la documentación para ser mantenido, entendido y usado por otros; muchos lenguajes incluso permiten que la documentación se ejecute como pruebas. La documentación resulta ser una condición del código como algo que funciona en un equipo, no un simple añadido.
3. Porque es remedio y veneno en respectos distintos, por ejemplo, para distintos fines o en distintas dosis, y el principio solo prohíbe que algo tenga y no tenga una propiedad en el mismo respecto. Es un indecidible porque, en el texto del *Fedro*, el argumento necesita mantener los dos sentidos juntos, y la lectura no puede fijar uno sin perder el argumento.
4. "Te pido perdón", desafortunado si no hay nada que perdonar. "Renuncio a mi puesto", si quien lo dice no tiene ese puesto. "Te apuesto cien pesos a que llueve", si el otro no acepta la apuesta. Cada uno necesita un procedimiento convencional y circunstancias apropiadas.
5. Una captura de pantalla de un mensaje privado puede circular en un grupo y ser leída por personas que no eran sus destinatarias, en un contexto que su autor no previó, como broma, como prueba o como escándalo. El mensaje funciona en ausencia de su autor y de su destinatario, y su sentido cambia con el contexto. Esa posibilidad no es un accidente: es lo que hace que un mensaje sea un mensaje y no un pensamiento.
6. Hace falta agregar la oposición al diccionario con sus sinónimos y la raíz del otro término, y agregar las valoraciones necesarias, por ejemplo "auténtico" positivo y "mera" negativo. Si las frases están bien escritas, el detector la encuentra. Pero si la frase de dependencia usa una palabra que no está en la lista, como "réplica" en lugar de "copia", no la encuentra: el detector solo ve lo que se le dijo que buscara.
7. Hay que decidir qué cuenta como contexto serio, y cualquier lista dejará casos dudosos: una promesa en un ensayo de teatro que el actor cumple fuera de escena, una promesa en broma que la otra persona toma en serio, una promesa grabada que se reproduce después. Escribir la lista es tomar decisiones que la forma del enunciado no toma, y esa es precisamente la tesis de Derrida.
8. Por ejemplo. Searle: "Cuando Hamlet promete vengarse, no promete nada: es un actor que finge prometer. Para explicar la ficción, primero tengo que explicar la promesa real". Derrida: "Pero el actor puede fingir prometer porque la promesa real es una fórmula repetible. Si no pudiera repetirse en el teatro, no podría repetirse en la vida". Searle: "Que se pueda repetir no impide que, en la vida, la promesa tenga un sentido determinado". Derrida: "Determinado por un contexto que nadie puede cerrar del todo".
9. Invertir es poner el término inferior por encima del superior; desplazar es formular un concepto que no pertenece a ninguno de los dos lados y que explica por qué la oposición no se sostiene. Una lectura que dijera "la cultura es más importante que la naturaleza, porque sin cultura no hay nada" se quedaría en el paso 4: cambia el orden, pero conserva la oposición tal como estaba.
10. En parte. Ejecuta una acción, como transferir dinero, cuando se cumplen condiciones, y en ese sentido "hace algo" con un código. Pero no es un performativo en el sentido de Austin, porque no hay nadie que prometa en ese momento: hay una regla escrita antes que se ejecuta mecánicamente. Y no escapa a la iterabilidad: el código es una marca repetible, que funciona en ausencia de quien lo escribió, que puede copiarse y desplegarse en otro contexto, y cuyo "sentido" para los tribunales o para los usuarios sigue dependiendo de un contexto que el código no fija.

## 12. Conexión con el resto del curso

Con esta clase termina el módulo dedicado a Derrida. Tenemos ahora las herramientas principales de la deconstrucción: la crítica de la presencia, la *différance*, la huella, el suplemento, la iterabilidad y una guía para leer oposiciones. El módulo 04 vuelve a Barthes y presenta a Julia Kristeva, para estudiar qué pasa con el **autor** y con el **texto** cuando el sentido ya no está fijado por una intención: la muerte del autor, la intertextualidad y la lectura como producción.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Aristóteles, *Metafísica*, libro IV, traducción de W. D. Ross, en el Internet Classics Archive del MIT](https://classics.mit.edu/Aristotle/metaphysics.4.iv.html) — el libro donde aparece el principio de no contradicción (inglés).

**Panoramas (gratuitos)**

- [Stanford Encyclopedia of Philosophy, "Jacques Derrida"](https://plato.stanford.edu/archives/sum2026/entries/derrida/) — con una sección sobre la iterabilidad y la polémica con Searle (inglés).

**Para leer después**

- Jacques Derrida, *Posiciones* (Pre-Textos) — las entrevistas de 1971 donde describe la estrategia general de la deconstrucción.
- Jacques Derrida, *Limited Inc* (Northwestern University Press; hay traducción al español) — "Firma, acontecimiento, contexto", "Limited Inc a b c..." y el epílogo de 1988.
- J. L. Austin, *Cómo hacer cosas con palabras* (Paidós) — las conferencias de 1955.
- John Searle, "Reiterating the Differences: A Reply to Derrida", *Glyph* 1 (1977) — la respuesta a Derrida (inglés).
