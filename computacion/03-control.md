---
title: "03 · Sociedades de control"
layout: default
nav_order: 3
permalink: /computacion/control/
parent: "10 · Postestructuralismo y computación"
---
# 03 · Sociedades de control: el puntaje, la puerta y el algoritmo

**Duración sugerida:** 3 horas, repartidas en dos sesiones.

**Requisitos previos:** el módulo 06, sobre Foucault, la disciplina y el panóptico, y el módulo 08, sobre Deleuze y Guattari.

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

Esta clase, la última del curso, estudia un texto breve de Gilles Deleuze, la "Posdata sobre las sociedades de control" (1990), y lo pone frente a los algoritmos que hoy puntúan, clasifican y deciden sobre las personas. Deleuze tiene derechos vigentes y se explica con mis palabras. La lectura de dominio público es la parábola "Ante la ley" (1915), de Franz Kafka, que Deleuze cita indirectamente y que Derrida comentó en un ensayo célebre. Se lee en el alemán original con traducción propia.

## Qué aprenderás

- Explicar la diferencia que propone Deleuze entre las **sociedades disciplinarias** y las **sociedades de control**.
- Usar los conceptos de **molde** y **modulación**, de **firma** y **contraseña**, y de **individuo** y **dividuo**.
- Leer la parábola de Kafka como una figura del acceso que siempre se aplaza.
- Relacionar las ideas de Deleuze con los algoritmos de puntuación, las bases de datos y los **efectos de bucle** de Ian Hacking.
- Comprobar con un programa que un puntaje que nunca se reinicia perpetúa una desventaja inicial, mientras que uno que se reinicia la borra.
- Hacer un balance final del curso.

## 1. Intuición: el examen que nunca termina

En la escuela, el año termina con un examen. Lo apruebas o no, y al año siguiente empiezas otra vez, en otro curso, con otros compañeros. Cuando terminas la escuela, entras en otro lugar, la universidad o el trabajo, con sus propias reglas, y lo que hiciste antes cuenta poco. Tu vida se divide en etapas, cada una con su institución, su encierro y su salida.

Ahora piensa en un puntaje de crédito, en la calificación de un conductor de una aplicación de transporte o en el historial de una cuenta en una red social. No hay un examen final, ni un año escolar que se cierra. El puntaje se actualiza sin pausa, con cada pago, cada viaje y cada publicación. Te sigue a todas partes, de una institución a otra, y decide qué puertas se abren: un préstamo, un empleo, un departamento, la visibilidad de lo que escribes. Nunca terminas de ser evaluado. Esa es, en pocas palabras, la diferencia que Deleuze anunció en 1990.

## 2. Lectura: ante la ley

**Contexto.** Franz Kafka (1883 a 1924) escribió "Ante la ley" como parte de su novela *El proceso*, en la que un hombre, Josef K., es arrestado una mañana sin saber de qué se le acusa, y pasa el resto del libro intentando enfrentar a un tribunal al que nunca llega a ver. La parábola se publicó por separado en 1915, en una revista de Praga, y luego en el libro de relatos *Un médico rural* (1919). En la novela, un sacerdote se la cuenta a K. en la catedral. Estos son su comienzo y su final.

> Ante la ley hay un guardián. A ese guardián llega un hombre del campo y le pide entrar en la ley. Pero el guardián le dice que ahora no puede concederle la entrada. El hombre lo piensa y luego pregunta si podrá entrar más tarde. "Es posible", dice el guardián, "pero ahora no". Como la puerta de la ley está abierta, como siempre, y el guardián se hace a un lado, el hombre se agacha para mirar el interior a través de la puerta. Cuando el guardián lo nota, se ríe y dice: "Si tanto te atrae, intenta entrar a pesar de mi prohibición. Pero ten en cuenta: soy poderoso. Y soy solo el guardián más bajo. De sala en sala hay guardianes, cada uno más poderoso que el anterior. Ni siquiera yo puedo soportar la mirada del tercero".
>
> [...]
>
> "Todos aspiran a la ley", dice el hombre, "¿cómo es que en tantos años nadie más que yo ha pedido entrar?". El guardián se da cuenta de que el hombre está ya en su fin y, para alcanzar todavía su oído que se apaga, le grita: "Aquí nadie más podía obtener la entrada, porque esta entrada estaba destinada solo a ti. Ahora me voy y la cierro".
>
> — Kafka, "Ante la ley" (1915) (traducción propia)

Entre el comienzo y el final, el hombre espera días y años sentado junto a la puerta. Intenta muchas veces que lo dejen pasar, soborna al guardián con todo lo que tiene, y el guardián acepta los regalos diciendo que solo los toma para que el hombre no crea que dejó de intentar algo. El hombre envejece y, ya casi ciego, ve un resplandor que sale de la puerta de la ley.

**Preguntas guía.**

1. ¿Por qué el hombre no entra, si la puerta está abierta?
2. ¿Qué significa que haya guardianes cada vez más poderosos, a los que el hombre nunca ve?
3. ¿Qué quiere decir que la entrada estaba destinada solo a él?
4. ¿La ley de la parábola encierra al hombre, o lo mantiene afuera?

**Comentario.** La parábola de Kafka se ha leído de cien maneras: como una alegoría religiosa, como una crítica de la burocracia, como una reflexión sobre la culpa. Derrida le dedicó en 1985 un ensayo, "Prejuicios: ante la ley", en el que sostiene que la ley de la parábola es inaccesible por estructura: su poder consiste en aplazar la entrada, en hacer esperar, en estar siempre más adentro. Para esta clase, lo que importa es otra cosa. El hombre no está encerrado, sino detenido ante una puerta abierta. Ningún muro lo retiene, solo una prohibición que se renueva cada día, un "ahora no" que dura toda la vida. Y la puerta era solo para él: una entrada personalizada, que se cierra cuando él muere. Es una imagen precisa de un poder que no encierra, sino que filtra el acceso, persona por persona, y lo aplaza sin fin.

## 3. Lectura guiada: la posdata de Deleuze

**El texto.** En mayo de 1990, Deleuze publicó en una revista francesa, *L'Autre journal*, un texto de pocas páginas titulado "Posdata sobre las sociedades de control". Es uno de los últimos que escribió, y uno de los más leídos hoy. Su punto de partida es Foucault, que había muerto seis años antes.

**Las sociedades disciplinarias.** Deleuze recuerda que Foucault había descrito las sociedades disciplinarias de los siglos XVIII y XIX, que alcanzaron su apogeo a comienzos del XX. Su técnica es el **encierro**: el individuo pasa de un espacio cerrado a otro, la familia, la escuela, el cuartel, la fábrica, a veces el hospital y la prisión, y cada uno tiene sus reglas. Cada encierro es un **molde**, que da forma a las personas. Y el individuo se identifica por dos marcas: una **firma**, que lo distingue como persona, y un **número de matrícula**, que lo ubica en una masa.

**La crisis de los encierros.** Deleuze sostiene que, después de la Segunda Guerra Mundial, todos esos encierros entraron en crisis. Las reformas de la escuela, de la prisión, del hospital y de la fábrica que se anuncian sin cesar no son, para él, intentos de salvar esas instituciones, sino la señal de que están muriendo. Y lo que viene a reemplazarlas son las **sociedades de control**.

**Molde y modulación.** La diferencia central es esta: los encierros son moldes, formas fijas en las que se vacía a las personas; los controles son **modulaciones**, como un molde que se deformara sin cesar de un instante a otro, o como un tamiz cuya malla cambia de un punto a otro. Deleuze da un ejemplo: en la fábrica, el salario se fijaba de una vez; en la empresa, se modula con primas, objetivos y evaluaciones permanentes que ponen a los empleados en competencia. En la escuela, había exámenes al final de cada etapa; en las sociedades de control, la **formación permanente** reemplaza a la escuela y el control continuo reemplaza al examen. En la disciplina, uno nunca dejaba de empezar de nuevo; en el control, uno nunca termina nada.

**Kafka y el aplazamiento.** Deleuze usa *El proceso* de Kafka para marcar la diferencia. En la novela, un pintor le explica a K. que hay varias maneras de salir de un juicio. Una es la absolución aparente, que libera al acusado por un tiempo, hasta que lo vuelven a detener: es la lógica de la disciplina, que pasa de un encierro a otro. Otra es el aplazamiento ilimitado, que mantiene el juicio abierto para siempre sin llegar a una sentencia: es la lógica del control.

**De la firma a la contraseña.** En las sociedades de control, dice Deleuze, lo esencial ya no es una firma ni un número, sino una **cifra**, un código, una **contraseña**, que da o niega el acceso a la información. Y las personas dejan de ser **individuos**, unidades indivisibles, para convertirse en **dividuos**: personas divididas en datos, muestras, perfiles y mercados. Deleuze cuenta una imagen que había imaginado Guattari: una ciudad en la que cada uno puede salir de su departamento, de su calle o de su barrio gracias a una tarjeta electrónica, que abre las barreras; pero la tarjeta puede ser rechazada un día determinado, o a ciertas horas. Lo que cuenta no es la barrera, sino la computadora que registra la posición de cada uno y decide si la tarjeta vale.

**El hombre endeudado.** Deleuze agrega que el hombre de la disciplina era un productor discontinuo de energía, y el hombre del control es un hombre **endeudado**, ondulatorio, en órbita, en un haz continuo. Y termina con una advertencia: no se trata de preguntar qué régimen es más duro o más tolerable, porque en cada uno se enfrentan liberaciones y sometimientos; no hay que temer ni esperar, sino buscar nuevas armas.

**Preguntas guía.**

1. ¿Qué es un encierro, y qué instituciones nombra Deleuze como encierros?
2. Explica con un ejemplo la diferencia entre un molde y una modulación.
3. ¿Qué diferencia hay entre la absolución aparente y el aplazamiento ilimitado?
4. ¿Qué es un dividuo? Da un ejemplo de cómo una persona se divide en datos.
5. ¿Qué decide, en la ciudad que imaginó Guattari, si una tarjeta abre o no una barrera?

## 4. Lectura guiada: los algoritmos que deciden

**Treinta años después.** Cuando Deleuze escribió la posdata, no había teléfonos inteligentes, redes sociales ni buscadores. Hoy, sus ideas se leen como una descripción anticipada de cosas cotidianas: el puntaje de crédito que decide un préstamo, el sistema que filtra los currículos antes de que un humano los vea, la calificación de las aplicaciones de reparto, la publicidad personalizada que nos sigue de un sitio a otro, el control de acceso por reconocimiento facial.

**El caso COMPAS.** En 2016, el medio de periodismo de investigación ProPublica publicó un análisis del sistema COMPAS, usado en tribunales de Estados Unidos para estimar el riesgo de que una persona acusada vuelva a cometer un delito. Su conclusión era que el sistema se equivocaba de maneras distintas según el grupo: entre las personas que no volvieron a delinquir, las personas negras habían sido calificadas de alto riesgo con mucha más frecuencia que las blancas. La empresa que lo vendía respondió que el sistema estaba igual de bien calibrado para los dos grupos. Investigadores en informática mostraron después que, cuando los grupos tienen tasas de base distintas, es matemáticamente imposible cumplir a la vez las dos nociones de equidad. El caso mostró que un algoritmo puede ser justo según una definición e injusto según otra, y que la elección de la definición es política, no técnica.

**Los bucles.** El filósofo Ian Hacking, que vimos en el módulo 09, llamó **efecto de bucle** a lo que pasa cuando una clasificación cambia a las personas clasificadas, y esos cambios alteran a su vez la clasificación. Con los algoritmos, el bucle se cierra solo. Si un sistema niega créditos a quienes tienen un historial corto, esas personas nunca construyen un historial, y el sistema las seguirá rechazando. Si un sistema de patrullaje envía más policías a los barrios donde se registraron más delitos, se registrarán más delitos en esos barrios, y el sistema enviará más policías. La matemática Cathy O'Neil describió estos casos en *Armas de destrucción matemática* (2016): algoritmos opacos, aplicados a gran escala, que dañan a las personas y se refuerzan con su propio daño.

**Preguntas guía.**

1. Da tres ejemplos actuales de modulación en el sentido de Deleuze.
2. ¿Por qué, en el caso COMPAS, la empresa y los periodistas podían tener razón a la vez?
3. Explica con tus palabras un efecto de bucle en un algoritmo.

## 5. El argumento, paso a paso

- P1 (Foucault). Las sociedades disciplinarias forman a las personas mediante encierros sucesivos, cada uno con sus moldes y sus exámenes.
- P2 (Deleuze). Los encierros están en crisis y son reemplazados por controles continuos, que modulan a las personas sin cerrar nunca una etapa, mediante códigos y bases de datos.
- P3. Los algoritmos de puntuación actuales funcionan como controles: evalúan sin pausa, siguen a la persona de una institución a otra y deciden el acceso.
- P4 (Hacking). Las clasificaciones cambian a los clasificados, y los algoritmos cierran ese bucle de manera automática.
- C1. Por lo tanto, en las sociedades de control, una desventaja registrada puede perpetuarse sola, porque nunca hay un momento en que el registro se borra y se empieza de nuevo.
- C2. Por lo tanto, la crítica del poder que hicieron Foucault y Deleuze sigue siendo necesaria, pero tiene que dirigirse ahora a objetos nuevos: los datos, los modelos y los criterios con que se decide quién entra.

## 6. Ejemplo en Python sin dependencias

El programa simula dos grupos de dos mil personas cada uno, A y B, con exactamente la misma distribución de **capacidad**. La única diferencia es que el grupo B empieza con un historial peor: su puntaje inicial es medio punto más bajo, por ejemplo porque sus miembros tuvieron menos acceso al crédito en el pasado. En cada periodo, quien tiene un puntaje positivo obtiene **acceso**, como un crédito, un empleo o una beca, y eso le permite mejorar su puntaje; quien no lo tiene, empeora. El puntaje también tiende lentamente hacia la capacidad real de cada uno.

El programa compara dos regímenes. En la **disciplina**, cada doce periodos la persona cambia de encierro, como quien pasa de la escuela a la universidad o al trabajo, y allí se la vuelve a medir desde cero, según su capacidad. En el **control**, el puntaje no se reinicia nunca, y sigue a la persona toda la vida. El programa muestra la proporción de cada grupo que tiene acceso, la **brecha** entre los dos grupos, la proporción de personas cuyo acceso cambió entre el comienzo y el final, y la proporción de personas del grupo B con capacidad alta que se quedaron sin acceso.

```python
"""Módulo 10, clase 03: disciplina y control. Un puntaje que se reinicia frente a uno que modula sin fin."""
import random
import statistics as st

def simular(regimen, semilla=1990, n=2000, periodos=60, encierro=12, desventaja=0.5):
    """Dos grupos con la misma capacidad. El grupo B empieza con un historial peor (desventaja).
    Cada periodo, quien supera el umbral obtiene acceso (crédito, empleo, beca) y eso mejora su puntaje;
    quien no lo supera, lo empeora. En la disciplina, al cambiar de encierro (escuela, fábrica)
    se vuelve a medir a todos desde cero. En el control, el puntaje no se reinicia nunca."""
    rnd = random.Random(semilla)
    gente = []
    for g in ("A", "B"):
        for _ in range(n):
            a = rnd.gauss(0, 1)
            gente.append({"g": g, "a": a, "s": a + rnd.gauss(0, 0.5) - (desventaja if g == "B" else 0)})
    historia = []
    for p in gente:
        p["inicio"] = p["s"] > 0
    for t in range(1, periodos + 1):
        if regimen == "disciplina" and t % encierro == 1 and t > 1:
            for p in gente:
                p["s"] = p["a"] + rnd.gauss(0, 0.5)
        tasas = {}
        for g in ("A", "B"):
            grupo = [p for p in gente if p["g"] == g]
            tasas[g] = sum(p["s"] > 0 for p in grupo) / len(grupo)
        for p in gente:
            acceso = p["s"] > 0
            p["s"] += 0.1 * (p["a"] - p["s"]) + (0.15 if acceso else -0.15) + rnd.gauss(0, 0.1)
        historia.append(tasas)
    return gente, historia

for regimen in ("disciplina", "control"):
    gente, h = simular(regimen)
    print(f"{regimen.upper()}")
    print("   periodo  acceso A  acceso B  brecha")
    for t in (1, 12, 13, 24, 36, 60):
        a, b = h[t - 1]["A"], h[t - 1]["B"]
        print(f"   {t:7d}  {a:7.1%}  {b:7.1%}  {a - b:+6.1%}")
    # ¿Cuánto pesa el pasado? Correlación entre el puntaje final y la capacidad.
    s = [p["s"] for p in gente]
    a = [p["a"] for p in gente]
    print(f"   correlación entre puntaje final y capacidad: {st.correlation(s, a):.2f}")
    cambiaron = sum((p["s"] > 0) != p["inicio"] for p in gente) / len(gente)
    print(f"   personas cuyo acceso al final es distinto del inicial: {cambiaron:.1%}")
    altos_b = [p for p in gente if p["g"] == "B" and p["a"] > 0.5]
    print(f"   del grupo B con capacidad alta, sin acceso al final: {sum(p['s'] <= 0 for p in altos_b) / len(altos_b):.1%}\n")

# Sin desventaja inicial, la brecha final es solo ruido, en un régimen y en el otro.
print("Sin desventaja inicial, brecha en el periodo 60 con cinco semillas:")
for regimen in ("disciplina", "control"):
    brechas = [simular(regimen, semilla=s, desventaja=0)[1][-1] for s in range(1, 6)]
    print(f"   {regimen:10s} " + "  ".join(f"{b['A'] - b['B']:+.1%}" for b in brechas))

# Salida:
# DISCIPLINA
#    periodo  acceso A  acceso B  brecha
#          1    52.5%    31.9%  +20.6%
#         12    52.5%    32.5%  +20.0%
#         13    51.8%    48.4%   +3.5%
#         24    51.9%    48.2%   +3.7%
#         36    52.4%    50.5%   +1.9%
#         60    51.1%    49.9%   +1.3%
#    correlación entre puntaje final y capacidad: 0.90
#    personas cuyo acceso al final es distinto del inicial: 22.5%
#    del grupo B con capacidad alta, sin acceso al final: 4.6%
#
# CONTROL
#    periodo  acceso A  acceso B  brecha
#          1    52.5%    31.9%  +20.6%
#         12    52.5%    32.5%  +20.0%
#         13    52.5%    32.6%  +20.0%
#         24    52.5%    32.8%  +19.8%
#         36    52.5%    32.9%  +19.6%
#         60    52.5%    33.1%  +19.4%
#    correlación entre puntaje final y capacidad: 0.88
#    personas cuyo acceso al final es distinto del inicial: 0.9%
#    del grupo B con capacidad alta, sin acceso al final: 16.7%
#
# Sin desventaja inicial, brecha en el periodo 60 con cinco semillas:
#    disciplina +1.9%  +0.3%  +0.9%  -2.1%  +0.5%
#    control    +2.8%  -1.5%  +1.3%  -1.4%  +0.2%
```

**Cómo leer la salida.** Al principio, los dos regímenes son iguales: el grupo B tiene veinte puntos menos de acceso que el A, por su historial. En la disciplina, en cuanto se cambia de encierro, en el periodo 13, la brecha cae a 3,5 puntos, y al final queda en poco más de uno, que es lo que se espera por puro azar. El nuevo encierro mide de nuevo, y el pasado deja de contar. En el control, la brecha no se mueve: veinte puntos en el periodo 1, más de diecinueve en el periodo 60. Una desventaja que no tenía nada que ver con la capacidad se perpetúa sola, porque quien no tuvo acceso no pudo mejorar su puntaje, y quien no mejoró su puntaje no tuvo acceso.

La línea de la movilidad lo muestra de otra manera. En la disciplina, casi una de cada cuatro personas terminó con un acceso distinto del que tenía al empezar. En el control, menos de una de cada cien. El control no encierra a nadie, pero inmoviliza a todos en su posición. Y entre las personas del grupo B con capacidad alta, el control dejó sin acceso a una de cada seis, frente a menos de una de cada veinte en la disciplina.

El último resultado es un control de la simulación: si los dos grupos empiezan iguales, la brecha final es de uno o dos puntos, a veces a favor de A y a veces de B, en los dos regímenes. La brecha no viene del algoritmo, que trata a todos igual, sino del pasado que el algoritmo registra y no olvida.

**Lo que el ejemplo no muestra.** La simulación es deliberadamente simple. Los reinicios de la disciplina no son tan limpios: los encierros también transmiten desventajas, como las notas que pasan de la escuela a la universidad o los antecedentes penales que siguen a una persona al salir de la prisión. Y los sistemas reales de control no siempre son peores: un historial continuo también puede registrar las mejoras de una persona y abrirle puertas que un examen único le habría cerrado. El ejemplo aísla un mecanismo, el bucle entre el acceso y el registro, para mostrar por qué Deleuze insistía en que el control no es una disciplina más suave, sino otra cosa.

## 7. Objeciones y límites

**Deleuze no era un profeta.** Es fácil leer la posdata como una profecía cumplida, pero Deleuze escribió un texto breve y especulativo, y muchas de sus imágenes son vagas. La comparación con los algoritmos actuales la hacen sus lectores, no él. Además, las instituciones de encierro no desaparecieron: las escuelas, las fábricas y sobre todo las prisiones siguen existiendo, y en muchos países la población carcelaria creció después de 1990. El control se superpuso a la disciplina, más que reemplazarla.

**Los algoritmos pueden corregir sesgos.** Los defensores de los algoritmos de decisión sostienen que los jueces, los gerentes y los funcionarios humanos también tienen sesgos, a menudo peores y menos visibles. Un algoritmo, a diferencia de una persona, se puede auditar, medir y corregir. El problema, entonces, no sería usar algoritmos, sino usarlos sin transparencia ni control democrático. Es una objeción seria, y muestra que la crítica de Deleuze no basta: hacen falta también las herramientas de la estadística, el derecho y la informática.

**¿Nuevas armas?** Deleuze termina diciendo que hay que buscar nuevas armas, pero no dice cuáles. Algunas respuestas actuales son el derecho a la explicación de las decisiones automatizadas, el derecho al olvido, que permite pedir que se borren datos antiguos, las auditorías de los algoritmos y la protección de los datos personales. El derecho al olvido es, en cierto sentido, una manera de reintroducir el reinicio de la disciplina en las sociedades de control, como en la simulación.

## 8. Ejercicios

1. Haz una lista de todos los puntajes, calificaciones e historiales que registran algo sobre ti. ¿Cuáles se reinician alguna vez?
2. Explica con tus palabras la diferencia entre un individuo y un dividuo.
3. Relaciona la puerta de la parábola de Kafka con un sistema de acceso actual, como una contraseña, una tarjeta o un reconocimiento facial.
4. ¿Por qué Deleuze dice que no hay que preguntar qué régimen es más duro? ¿Estás de acuerdo?
5. Busca un ejemplo de efecto de bucle en una plataforma que uses, como una red social o un servicio de música.
6. Modifica el programa: haz que cada encierro de la disciplina dure treinta periodos en lugar de doce. ¿Cuál es la brecha en los periodos 24 y 31?
7. Modifica el programa: reduce el efecto del acceso sobre el puntaje de 0,15 a 0,05. ¿Qué le pasa a la brecha final y a la movilidad en el control?
8. **Sobre Deleuze y Foucault.** ¿Las sociedades de control reemplazaron a las disciplinarias, o se superpusieron a ellas? Argumenta con ejemplos.
9. **Sobre los algoritmos.** ¿Es preferible que una decisión importante, como un crédito o una libertad condicional, la tome un algoritmo o una persona? Argumenta a favor de una posición y presenta la mejor objeción.
10. **Para cerrar el curso.** Elige una idea del curso que te parezca útil para entender la tecnología actual, y una que te parezca equivocada. Explica por qué.

## 9. Respuestas razonadas

1. Respuesta abierta. Ejemplos: el historial crediticio, el promedio de calificaciones, las calificaciones en aplicaciones de transporte o de alquiler, el historial de compras, el historial médico, el historial laboral, los seguidores en redes. Casi ninguno se reinicia: algunos datos crediticios se borran después de varios años por ley, y el promedio escolar se reinicia en parte al pasar de un nivel a otro.
2. Un individuo es una persona entendida como una unidad, con una identidad propia que la distingue de las demás. Un dividuo es una persona dividida en datos que se tratan por separado: su historial de compras, su ubicación, su puntaje de crédito, sus gustos musicales, cada uno vendido, analizado y usado en un mercado distinto. El sistema no necesita saber quién eres, sino qué perfiles encajan contigo.
3. Respuesta abierta. Por ejemplo, el reconocimiento facial en un aeropuerto: no hay un guardián humano, pero hay una puerta que se abre o no según lo que un sistema registra de ti, con criterios que no ves y ante los que no puedes argumentar. Como en Kafka, la entrada es personal, y el rechazo se presenta como un "ahora no" sin explicación.
4. Respuesta abierta. Deleuze dice que en cada régimen se enfrentan liberaciones y sometimientos: el control libera de los encierros, pero somete de otra manera. Preguntar cuál es más duro supone que hay una escala común, y Deleuze sostiene que son formas distintas de poder que requieren respuestas distintas. Se puede objetar que, para quien está en una prisión, la diferencia es concreta.
5. Respuesta abierta. Ejemplo: un servicio de música recomienda canciones parecidas a las que escuchaste, las escuchas porque te las recomendó, y el servicio interpreta eso como una confirmación de tus gustos y te recomienda más de lo mismo. Tu gusto y la recomendación se refuerzan mutuamente, y otras músicas desaparecen de tu horizonte.
6. Con encierros de treinta periodos, la brecha en el periodo 24 sigue siendo de casi veinte puntos, 19,8, porque todavía no hubo ningún reinicio. En el periodo 31, después del primer reinicio, cae a 2,8. Cuanto más largo es el encierro, más tiempo dura la desventaja; la disciplina no la evita, pero le pone un límite.
7. La brecha final del control baja de 19,4 a 6,4 puntos, y la movilidad sube de menos del 1% al 13%. Con un efecto más débil del acceso sobre el puntaje, la tendencia hacia la capacidad real pesa más, y el bucle se debilita. Es una lección práctica: la fuerza del bucle depende de cuánto pesa el acceso pasado en el puntaje futuro, y eso es una decisión de diseño.
8. Respuesta abierta. A favor de la superposición: las escuelas, las fábricas y las prisiones siguen existiendo, y ahora además incorporan controles continuos, como plataformas de seguimiento escolar o vigilancia electrónica de presos en libertad. A favor del reemplazo: el trabajo por plataformas, la formación permanente y la deuda como forma de vida muestran que el centro de gravedad del poder se desplazó.
9. Respuesta abierta. A favor del algoritmo: es más consistente, se puede auditar y no tiene los prejuicios ocultos de una persona. La mejor objeción: reproduce los sesgos de los datos con que fue entrenado, es opaco para quien es evaluado, y nadie se hace responsable de sus errores. A favor de la persona: puede considerar circunstancias únicas y responder por su decisión. La mejor objeción: los humanos son inconsistentes y sus sesgos son difíciles de detectar. Una posición intermedia es que el algoritmo asista y la persona decida, con la obligación de explicar.
10. Respuesta abierta. Ejemplos de ideas útiles: el valor como diferencia, para entender los modelos de lenguaje; el poder que clasifica y vigila en los detalles, para entender los algoritmos; la intertextualidad, para entender cómo circulan los textos en la red. Ejemplos de ideas discutibles: que no haya nada fuera del texto, que la verdad sea solo un efecto del poder, o el uso de conceptos científicos sin rigor. Un buen ensayo explica por qué una idea es útil, y no solo que lo es.

## 10. Cierre del curso

El curso empezó con Saussure, que en Ginebra, a comienzos del siglo XX, explicaba a sus alumnos que en la lengua solo hay diferencias. Terminó con máquinas que producen textos a partir de diferencias entre palabras, con redes que fabrican autoridad a partir de enlaces y con algoritmos que deciden quién entra por una puerta. En el camino, los autores de este curso hicieron preguntas que hoy son urgentes: de dónde viene el sentido, quién es el autor de un texto, cómo el saber se enreda con el poder, qué pasa con la verdad cuando se la ve como una construcción.

Sus respuestas fueron a menudo excesivas, oscuras o contradictorias, como mostraron sus críticos. Pero sus preguntas siguen abiertas, y la mejor manera de honrarlas es la que el curso intentó: leerlos con atención, reconstruir sus argumentos con claridad, ponerlos a prueba, y quedarse con lo que resiste.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Kafka, "Vor dem Gesetz", en Projekt Gutenberg](https://projekt-gutenberg.org/authors/franz-kafka/books/franz-kafka-erzaehlungen-i/chapter/16) — la parábola completa (alemán).

**Para leer después**

- Gilles Deleuze, "Post-scriptum sobre las sociedades de control", en *Conversaciones* (Pre-Textos) — el texto de 1990.
- Franz Kafka, *El proceso* — la novela completa, con la parábola en el capítulo de la catedral.
- Cathy O'Neil, *Armas de destrucción matemática* (Capitán Swing) — el libro de 2016 sobre algoritmos que perpetúan desigualdades.
- Ian Hacking, *¿La construcción social de qué?* (Paidós) — los efectos de bucle de las clasificaciones.
