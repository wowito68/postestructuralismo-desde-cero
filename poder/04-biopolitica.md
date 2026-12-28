---
title: "04 · Biopolítica"
layout: default
nav_order: 4
permalink: /poder/biopolitica/
parent: "06 · Foucault II: poder y cuerpo"
---
# 04 · Biopolítica: hacer vivir y dejar morir

**Duración sugerida:** 3 horas, repartidas en dos sesiones.

**Requisitos previos:** las tres clases anteriores de este módulo. Para el código basta saber sumar y restar en una tabla.

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

Foucault presentó la idea de **biopoder** en el último capítulo de *La voluntad de saber* (1976) y la desarrolló en tres cursos del Collège de France: *Hay que defender la sociedad* (1976), *Seguridad, territorio, población* (1978) y *Nacimiento de la biopolítica* (1979), publicados después de su muerte. Todos tienen derechos vigentes y se explican con mis palabras. La lectura de dominio público es un libro de 1662, *Observaciones naturales y políticas sobre las listas de mortalidad*, del comerciante londinense John Graunt, que se considera el comienzo de la estadística de poblaciones. Se lee en una cita breve y en su tabla, a partir de un escaneo digitalizado de la edición original, que tiene algunos errores de lectura que señalo.

## Qué aprenderás

- Distinguir el **poder de soberanía**, que hace morir y deja vivir, del **biopoder**, que hace vivir y deja morir.
- Distinguir los dos polos del biopoder: la **anatomopolítica** del cuerpo y la **biopolítica** de la población.
- Explicar qué es una **población** como objeto de gobierno, y el papel de la estadística.
- Leer la tabla de mortalidad de Graunt y calcular con ella.
- Explicar la diferencia entre **normación** disciplinaria y **normalización** por los dispositivos de seguridad.
- Conocer la idea de **gubernamentalidad** y la lectura de Foucault del liberalismo y del neoliberalismo.
- Conocer las objeciones y desarrollos posteriores: Agamben, el racismo de Estado y los debates recientes sobre la salud pública.
- Comprobar con un programa cómo una intervención sobre la mortalidad infantil cambia la esperanza de vida de una población, sin que se sepa quién sobrevivirá.

## 1. Intuición: la estadística de la que formas parte

Cuando un gobierno anuncia que la esperanza de vida aumentó, o que bajó la mortalidad infantil, o que hay que vacunar al 70 por ciento de la población, no está hablando de ti. No sabe si tú vivirás más, ni si tu hijo sobrevivirá, ni si la vacuna te protegerá a ti. Habla de una **población**: de tasas, de promedios, de curvas. Y sin embargo, esas cifras deciden políticas que te afectan: dónde se construyen hospitales, qué alimentos se subsidian, a qué edad se jubila la gente, qué campañas de salud se hacen.

Foucault llama **biopolítica** a esa forma de poder que tiene por objeto la vida de las poblaciones. No se ocupa de disciplinar a cada individuo, como el panóptico, sino de regular fenómenos colectivos que solo aparecen a escala de masas: la natalidad, la mortalidad, las epidemias, la longevidad. Su instrumento no es el examen, sino la estadística. Y su objetivo no es castigar ni corregir, sino hacer vivir: aumentar la salud, la duración y la productividad de la vida.

## 2. Lectura guiada: el derecho de muerte y el poder sobre la vida

**La soberanía.** En el último capítulo de *La voluntad de saber*, Foucault recuerda que durante mucho tiempo uno de los privilegios del poder soberano fue el **derecho de vida y muerte**. Pero ese derecho era asimétrico: el soberano ejercía su poder sobre la vida al poder matar. Podía condenar a muerte o mandar a la guerra; la vida de los súbditos era lo que quedaba cuando el soberano no ejercía su derecho. Foucault resume ese poder con una fórmula: **hacer morir o dejar vivir**. El suplicio de Damiens, de la primera clase, es su expresión extrema.

**El biopoder.** Desde el siglo XVII, dice Foucault, ese derecho fue reemplazado poco a poco por un poder de otro tipo, que se propone gestionar la vida, administrarla, multiplicarla, controlarla. Su fórmula se invierte: **hacer vivir y dejar morir**. La muerte deja de ser el momento en que brilla el poder del soberano y se vuelve el límite del poder, lo que se le escapa. Por eso, observa Foucault, la muerte se volvió en la modernidad algo privado, escondido, del que no se habla.

Foucault resume el cambio en una frase célebre, que parafraseo: durante milenios, el hombre fue para Aristóteles un animal viviente capaz además de una existencia política; el hombre moderno es un animal en cuya política está en juego su vida de ser viviente.

**Los dos polos.** El biopoder se desarrolló en dos formas que Foucault distingue.

- La **anatomopolítica del cuerpo humano**, que es la disciplina de las clases anteriores: el cuerpo como máquina que hay que adiestrar, cuyas fuerzas hay que aumentar y cuya docilidad hay que asegurar.
- La **biopolítica de la población**, que se formó un poco más tarde, a mediados del siglo XVIII: el cuerpo como especie, atravesado por los procesos biológicos de la natalidad, la mortalidad, la salud, la longevidad, que hay que regular con controles y medidas de conjunto.

**La paradoja.** Foucault señala una paradoja terrible. Las guerras modernas no son menos sangrientas que las antiguas, sino más. Pero ya no se hacen en nombre del soberano, sino en nombre de la supervivencia de la población. Las matanzas se vuelven vitales: se mata para que la población viva. En el curso de 1976, Foucault propone que el **racismo** cumple esa función en el Estado moderno: introduce un corte en la población entre los que deben vivir y los que pueden morir, y presenta la muerte de los otros como una condición de la salud de la propia raza. Por eso, dice, los Estados más asesinos del siglo XX fueron a la vez los más preocupados por la salud de su población.

**Preguntas guía.**

1. Explica con un ejemplo la diferencia entre hacer morir o dejar vivir, y hacer vivir y dejar morir.
2. ¿Por qué la muerte se vuelve algo privado en la modernidad, según Foucault?
3. ¿Qué diferencia hay entre disciplinar un cuerpo y regular una población?
4. ¿Por qué la biopolítica puede volverse asesina? ¿Qué papel tiene el racismo?

## 3. Lectura: Graunt y las listas de mortalidad

**Contexto.** Desde el siglo XVI, las parroquias de Londres publicaban semanalmente las **listas de mortalidad**, *bills of mortality*: el número de muertos y, desde comienzos del siglo XVII, sus causas, como la peste, la viruela o la "consunción". Servían sobre todo para saber si había una epidemia de peste. En 1662, John Graunt, un comerciante de telas, publicó un libro en el que analizaba esas listas para encontrar regularidades: cuántos niños nacían, cuántos morían, de qué, a qué edades, cuántos habitantes tenía Londres. Es uno de los primeros libros de lo que el inglés William Petty, amigo de Graunt, llamó **aritmética política**. En el capítulo tercero, Graunt concluye:

> [...] alrededor del treinta y seis por ciento de todas las concepciones vivas murieron antes de los seis años de edad.
>
> — Graunt, *Observaciones naturales y políticas sobre las listas de mortalidad* (1662), capítulo III (traducción propia)

Las listas no registraban la edad de los muertos. A partir de las causas de muerte propias de la infancia y de algunas suposiciones, Graunt estimó cuántos de cada 100 concebidos morían en cada periodo de la vida. En la versión digitalizada que consulté, la tabla de muertes dice: de 100, mueren en los primeros seis años 36; en la década siguiente, 24; en la segunda, 15; en la tercera, 9; en la cuarta, 6; y en las siguientes, 4, 3, 2 y 1. Algunos de esos números están mal leídos por el escáner, y los reconstruí porque la suma debe dar 100. Graunt deduce de ahí cuántos quedan vivos a cada edad: 64 a los seis años, 40 a los dieciséis, y así sucesivamente, hasta ninguno a los ochenta y seis.

**Preguntas guía.**

1. ¿Para qué se publicaban originalmente las listas de mortalidad? ¿Para qué las usó Graunt?
2. ¿Qué significa estimar una tabla de edades a partir de datos que no registraban la edad?
3. ¿Qué tipo de objeto es "100 concebidos"? ¿Existe en algún lugar?
4. ¿Por qué un libro sobre cifras de muertos sería un acontecimiento político?

**Comentario.** Graunt hizo algo nuevo: miró las muertes no como acontecimientos individuales, sino como regularidades de un conjunto. Ninguno de los 100 concebidos de su tabla existe; son una ficción estadística. Pero esa ficción permite ver algo que ningún individuo ve: que un tercio de los niños muere antes de los seis años, que esa proporción es estable de un año a otro, que se puede comparar entre ciudades. La población aparece como un objeto con sus propias leyes, que no son las leyes de los individuos ni las del soberano. Es el objeto de la biopolítica. Y la palabra **estadística**, que se formó en el siglo XVIII a partir del alemán *Statistik*, significaba al principio la ciencia de los datos del Estado.

## 4. Lectura guiada: seguridad, territorio, población

En el curso de 1978, Foucault distingue tres maneras de responder a un mismo problema, y su ejemplo es la enfermedad. Contra la lepra, en la Edad Media, se **excluye**: se separa a los enfermos. Contra la peste, en el siglo XVII, se **disciplina**: se cuadricula la ciudad y se vigila a cada habitante, como vimos en la clase del panóptico. Contra la viruela, en el siglo XVIII, se hace algo distinto: se calcula. Se mide cuántos se enferman, cuántos mueren, qué riesgo tiene cada edad, cuánto reduce la inoculación ese riesgo, y se interviene sobre la población para bajar la tasa. A esa tercera forma la llama **dispositivo de seguridad**.

**Normación y normalización.** La diferencia se ve en la relación con la norma. La disciplina parte de una norma fijada de antemano, el gesto correcto, la conducta debida, y trata de que los individuos se ajusten a ella; Foucault llama a esto **normación**. El dispositivo de seguridad parte de lo que efectivamente ocurre, de las curvas de distribución de un fenómeno, y busca llevar las curvas más desfavorables hacia las más favorables; a esto lo llama **normalización**. En la disciplina, lo normal es lo que se ajusta a la norma; en la seguridad, la norma sale de lo normal, de la distribución observada. La clase anterior, con su norma calculada como promedio del grupo, estaba a mitad de camino entre las dos.

**La gubernamentalidad.** Del curso de 1978 sale también un concepto que tuvo gran influencia: la **gubernamentalidad**. Foucault lo usa para designar el conjunto de instituciones, procedimientos, cálculos y tácticas que permiten ejercer un poder que tiene por objeto la población, por forma de saber la economía política y por instrumento los dispositivos de seguridad. Gobernar, en este sentido, no es mandar, sino conducir conductas: disponer las cosas para que las personas hagan por sí mismas lo que conviene.

**El liberalismo.** En el curso de 1979, *Nacimiento de la biopolítica*, Foucault sorprendió a su auditorio dedicándolo casi entero al liberalismo y al neoliberalismo. Lee el liberalismo del siglo XVIII no como una teoría de la libertad contra el Estado, sino como una manera de gobernar: el gobierno debe gobernar menos, porque el mercado y la población tienen sus propias leyes, que hay que respetar y aprovechar. Y lee el neoliberalismo alemán y estadounidense del siglo XX como una forma de gobierno que extiende la lógica del mercado a todos los ámbitos de la vida, y que hace del individuo un **empresario de sí mismo**, que invierte en su educación, su salud y sus relaciones como en un capital. Esta lectura, de 1979, es una de las más citadas hoy.

**Preguntas guía.**

1. Compara las tres respuestas a la enfermedad: lepra, peste y viruela. ¿Qué técnica usa cada una?
2. Explica la diferencia entre normación y normalización con un ejemplo escolar o sanitario.
3. ¿Qué quiere decir que gobernar es conducir conductas?
4. ¿En qué sentido una persona puede ser "empresaria de sí misma"? ¿Te reconoces en esa descripción?

## 5. El argumento, paso a paso

- P1. El poder de soberanía se ejercía sobre la vida a través del derecho de matar: hacer morir o dejar vivir.
- P2. Desde los siglos XVII y XVIII, se formó un poder que tiene por objeto aumentar y administrar la vida: el cuerpo individual, por la disciplina, y la población, por la regulación.
- P3. La población es un objeto nuevo, con sus propias regularidades, que solo se hace visible por la estadística.
- C1. Por lo tanto, el poder moderno es un biopoder: hacer vivir y dejar morir.
- P4. Cuando el poder se ejerce en nombre de la vida de la población, la muerte de otros puede justificarse como condición de esa vida.
- C2. Por lo tanto, el biopoder no es necesariamente más benigno que el poder de soberanía: puede producir las matanzas más grandes, en nombre de la vida.

## 6. Ejemplo en Python sin dependencias

El programa toma la tabla de muertes de Graunt y construye con ella una **tabla de vida**: cuántos de los 100 concebidos llegan vivos al comienzo de cada intervalo de edad y cuántos mueren en él. Después calcula una esperanza de vida al nacer aproximada, contando cada muerte en el punto medio de su intervalo, y la probabilidad de llegar a los dieciséis años. Finalmente simula una **intervención biopolítica**: reduce a la mitad el riesgo de morir en los primeros seis años, por ejemplo por la inoculación, la higiene o la lactancia, sin cambiar el riesgo de morir en las edades siguientes, y recalcula la tabla.

```python
"""Módulo 06, clase 04: biopolítica. La tabla de Graunt (1662) y una intervención sobre la población."""

# Muertes de cada 100 concebidos, por intervalo de edad, según Graunt.
intervalos = [(0, 6), (6, 16), (16, 26), (26, 36), (36, 46), (46, 56), (56, 66), (66, 76), (76, 86)]
muertes = [36, 24, 15, 9, 6, 4, 3, 2, 1]

def tabla(muertes):
    vivos, filas = sum(muertes), []
    for (a, b), d in zip(intervalos, muertes):
        filas.append((a, b, vivos, d))
        vivos -= d
    return filas

def esperanza_de_vida(muertes):
    # Cada muerte se cuenta en el punto medio de su intervalo: una aproximación gruesa.
    return sum(d * (a + b) / 2 for (a, b), d in zip(intervalos, muertes)) / sum(muertes)

print("edad    vivos al comenzar   mueren")
for a, b, vivos, d in tabla(muertes):
    print(f"{a:2} a {b:2}   {vivos:6.1f}            {d:5.1f}")
print(f"esperanza de vida al nacer, aproximada: {esperanza_de_vida(muertes):.1f} años")
print(f"probabilidad de llegar a los 16 años: {tabla(muertes)[2][2]:.0f}%")

# Intervención biopolítica: reducir a la mitad la mortalidad de los primeros seis años
# (por vacunación, higiene o lactancia), sin cambiar el riesgo de las edades siguientes.
riesgo = [d / v for (_, _, v, d) in tabla(muertes)]          # probabilidad de morir en cada intervalo
riesgo[0] /= 2
nuevas, vivos = [], 100.0
for r in riesgo:
    nuevas.append(vivos * r)
    vivos -= vivos * r
print("\ncon la mortalidad infantil reducida a la mitad:")
print(f"esperanza de vida al nacer: {esperanza_de_vida(nuevas):.1f} años")
print(f"probabilidad de llegar a los 16 años: {tabla(nuevas)[2][2]:.0f}%")
print("muertes por intervalo:", [round(x, 1) for x in nuevas])

# Salida:
# edad    vivos al comenzar   mueren
#  0 a  6    100.0             36.0
#  6 a 16     64.0             24.0
# 16 a 26     40.0             15.0
# 26 a 36     25.0              9.0
# 36 a 46     16.0              6.0
# 46 a 56     10.0              4.0
# 56 a 66      6.0              3.0
# 66 a 76      3.0              2.0
# 76 a 86      1.0              1.0
# esperanza de vida al nacer, aproximada: 18.2 años
# probabilidad de llegar a los 16 años: 40%
#
# con la mortalidad infantil reducida a la mitad:
# esperanza de vida al nacer: 22.5 años
# probabilidad de llegar a los 16 años: 51%
# muertes por intervalo: [18.0, 30.8, 19.2, 11.5, 7.7, 5.1, 3.8, 2.6, 1.3]
```

**Cómo leer la salida.** La tabla reproduce la de Graunt: de cada 100 concebidos, 64 llegan a los seis años, 40 a los dieciséis, 25 a los veintiséis, y así hasta 1 a los setenta y seis. La esperanza de vida al nacer que resulta es de unos 18 años, con la aproximación del punto medio. Esa cifra no significa que la gente muriera a los 18 años: significa que muchísimos niños morían muy pequeños, y que eso baja el promedio, aunque los que sobrevivían a la infancia podían vivir hasta la vejez.

La intervención cambia la población entera. Si el riesgo de morir antes de los seis años se reduce a la mitad, la esperanza de vida sube de 18,2 a 22,5 años, y la probabilidad de llegar a los dieciséis sube del 40 al 51 por ciento. Mueren menos niños, pero hay más muertes en las edades siguientes, porque hay más gente viva para morir en ellas: en la segunda década mueren 30,8 en lugar de 24. La intervención no salva a nadie de morir; cambia la edad a la que se muere.

Y lo más importante: el programa no sabe quién sobrevivirá. No hay individuos en él, solo proporciones. Eso es exactamente lo que Foucault describe. La biopolítica no actúa sobre cada niño, como la disciplina actúa sobre cada preso, sino sobre una tasa. Y una política que reduce la mortalidad infantil a la mitad es un éxito para la población, aunque para cada familia que pierde un hijo nada haya cambiado.

**Lo que el ejemplo no muestra.** La tabla de Graunt es una estimación muy gruesa, con supuestos fuertes, y los demógrafos posteriores, empezando por Edmond Halley en 1693 con los registros de la ciudad de Breslavia, construyeron tablas más precisas. El programa tampoco muestra las relaciones de poder que acompañan a la estadística: quién cuenta, qué se cuenta, qué categorías se usan, qué poblaciones se comparan y con qué fines. Esas decisiones son las que la genealogía estudia.

## 7. Objeciones y desarrollos

**Agamben.** El filósofo italiano Giorgio Agamben, en *Homo sacer* (1995), retomó la idea de biopolítica y la llevó en otra dirección. Para Agamben, la biopolítica no es moderna, sino que está en el origen mismo de la política occidental: el poder soberano se funda en la capacidad de decidir sobre la **nuda vida**, la vida biológica separada de la vida política, como la del *homo sacer* del derecho romano, que cualquiera podía matar sin cometer homicidio. Y el modelo de la política moderna no sería la ciudad, sino el **campo de concentración**, donde esa decisión se vuelve permanente. La lectura de Agamben es mucho más sombría que la de Foucault, y muy discutida.

**La salud pública.** La idea de biopolítica plantea una pregunta difícil: si toda política de salud es una forma de poder sobre la vida, ¿hay que desconfiar de las vacunas, de las campañas contra el tabaco, de los programas de nutrición? Durante la pandemia de covid-19, en 2020, Agamben publicó artículos en los que comparaba las medidas sanitarias con un estado de excepción, y recibió críticas muy duras, también de otros filósofos que usan a Foucault. La mayoría de los lectores de Foucault sostiene que su análisis no obliga a rechazar la salud pública, sino a examinar cómo se ejerce, a quién beneficia y a quién excluye, y qué formas de participación tienen las poblaciones afectadas.

**Demasiado amplio.** Como el concepto de poder, el de biopolítica puede aplicarse a casi todo: la medicina, la economía, la educación, el urbanismo, la guerra. Sus críticos señalan que un concepto tan amplio pierde capacidad de explicar. Sus defensores responden que su función no es explicar todo, sino mostrar una racionalidad común a prácticas que parecen separadas.

**¿Y el Estado de bienestar?** La lectura de Foucault del liberalismo y del neoliberalismo dejó de lado, en buena medida, el Estado de bienestar y los derechos sociales, que también son políticas sobre la vida de la población, conquistadas a menudo por los movimientos obreros. Algunos críticos sostienen que esa omisión es significativa, y que la biopolítica también puede ser un campo de derechos.

## 8. Ejercicios

1. Da un ejemplo actual de una política que actúe sobre una población y no sobre individuos.
2. ¿Qué diferencia hay entre la pena de muerte y una campaña de vacunación, en términos de soberanía y biopoder?
3. Lee una noticia reciente sobre salud pública e identifica qué tasa o promedio se usa y qué decisión justifica.
4. Explica con tus palabras por qué la esperanza de vida de 18 años de la tabla de Graunt no significa que la gente muriera a esa edad.
5. Explica la diferencia entre normación y normalización con un ejemplo propio.
6. Modifica el programa: calcula la esperanza de vida de quienes ya llegaron a los seis años. ¿Por qué es mucho mayor que la esperanza al nacer?
7. Modifica el programa: en lugar de la mortalidad infantil, reduce a la mitad la mortalidad entre los 46 y los 66 años. ¿Cuánto sube la esperanza de vida al nacer? ¿Por qué tan poco?
8. **Sobre el racismo de Estado.** ¿Por qué un poder que se propone hacer vivir puede justificar la muerte de otros? Da un ejemplo histórico.
9. **Sobre las objeciones.** ¿Es compatible el análisis de Foucault con defender una política de salud pública? Argumenta.
10. **Para pensar con la computación.** Las aplicaciones de seguimiento de contactos, los registros de salud digitales y los modelos de predicción de epidemias son instrumentos biopolíticos. ¿Qué preguntas te haría hacer Foucault sobre ellos?

## 9. Respuestas razonadas

1. Respuesta abierta. Un ejemplo: agregar flúor al agua potable para reducir las caries, o yodo a la sal para reducir el bocio. La política no se dirige a nadie en particular y no sabe quién se beneficiará; actúa sobre una tasa en la población. Otros ejemplos: los límites de velocidad, que reducen la tasa de muertes en accidentes, o los impuestos al tabaco.
2. La pena de muerte es una expresión del poder de soberanía: el poder se muestra en su capacidad de matar a un individuo. La campaña de vacunación es una expresión del biopoder: actúa sobre la población para aumentar su vida, sin saber a quién salvará. Que la pena de muerte haya desaparecido en muchos países y las campañas de vacunación se hayan multiplicado es un síntoma del cambio que describe Foucault.
3. Respuesta abierta. Un buen análisis identifica la cifra, por ejemplo una tasa de obesidad infantil o una tasa de vacunación; la población a la que se refiere, por ejemplo los niños de una región; la comparación que la hace preocupante, por ejemplo con otro país o con años anteriores; y la decisión que justifica, por ejemplo un impuesto a las bebidas azucaradas o una campaña escolar.
4. Porque es un promedio de una distribución muy desigual. Más de un tercio moría antes de los seis años, lo que baja mucho el promedio, mientras que los que superaban la infancia podían vivir hasta los sesenta, setenta u ochenta años. Una esperanza de vida baja al nacer refleja sobre todo una mortalidad infantil alta, no una vida adulta corta.
5. Respuesta abierta. En una escuela, la normación consiste en fijar lo que todos deben saber al final del año y corregir a quienes no lo alcanzan. La normalización consiste en medir los resultados de toda la población escolar, observar su distribución y diseñar políticas para que la curva de las escuelas con peores resultados se acerque a la de las mejores. La primera parte de una norma y busca individuos que la cumplan; la segunda parte de una distribución y busca mover curvas.
6. Para quienes llegaron a los seis años, hay que usar solo las muertes desde ese intervalo en adelante, divididas por los 64 sobrevivientes, y contar la edad en el punto medio de cada intervalo. El resultado es una edad media al morir de 26,8 años para esa población, es decir, unos 21 años más de vida desde los seis. Es mayor que la esperanza al nacer porque ya se descontaron las muertes de la infancia, que eran las más numerosas.
7. Reducir a la mitad la mortalidad entre los 46 y los 66 años sube muy poco la esperanza de vida al nacer, de 18,2 a 18,8 años, porque a esas edades llegaban muy pocas personas: 10 de cada 100. Una intervención que afecta a pocos individuos cambia poco el promedio de la población. Por eso, históricamente, las mayores subidas de la esperanza de vida vinieron de la reducción de la mortalidad infantil.
8. Porque si el objetivo es la salud y la vida de la población, cualquier grupo que se presente como una amenaza para esa vida, como un peligro biológico, puede ser eliminado en nombre de la vida. El ejemplo más extremo es el nazismo, que combinó políticas de salud pública, como campañas contra el cáncer y el tabaco, con el exterminio de los judíos, los gitanos, las personas con discapacidad y otros grupos presentados como amenazas para la salud de la "raza". Foucault analiza este caso en el curso de 1976.
9. Sí. El análisis de Foucault describe cómo funciona un tipo de poder, no dice que todo ejercicio de ese poder sea malo. Se puede defender una campaña de vacunación porque salva vidas, y a la vez examinar quién decide, qué datos se recogen, qué grupos quedan fuera, cómo se trata a quienes no se vacunan, qué derechos se limitan y por cuánto tiempo. La crítica foucaultiana es un instrumento para hacer mejor la salud pública, no para rechazarla.
10. Preguntaría qué datos se recogen y sobre quiénes; quién tiene acceso a ellos y por cuánto tiempo; qué categorías de población se construyen, por ejemplo grupos de riesgo, y qué consecuencias tiene pertenecer a ellas; qué decisiones permiten y quién las toma; si esos instrumentos se usan después para otros fines; y qué formas de resistencia o de participación tienen las personas registradas. Son las preguntas de la genealogía aplicadas a una tecnología actual.

## 10. Conexión con el resto del curso

Con esta clase terminan los dos módulos dedicados a Foucault. Hemos pasado de la locura y el discurso al cuerpo y la población, y hemos visto que el poder, para Foucault, no es solo lo que prohíbe, sino lo que produce sujetos, saberes y formas de vida. El módulo 07 vuelve al psicoanálisis, que Foucault criticó como heredero de la confesión, con el autor que lo leyó con los instrumentos de la lingüística de Saussure: Jacques Lacan.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Graunt, *Natural and Political Observations*, en la Biblioteca Nacional de Medicina de los Estados Unidos](https://collections.nlm.nih.gov/ocr/nlm:nlmuid-2356015R-bk) — el texto escaneado de la edición original, con errores de lectura del escáner (inglés).

**Para leer después**

- Michel Foucault, *Historia de la sexualidad 1. La voluntad de saber* (Siglo XXI) — el capítulo final, "Derecho de muerte y poder sobre la vida".
- Michel Foucault, *Hay que defender la sociedad* (Fondo de Cultura Económica) — el curso de 1976; la última clase trata del biopoder y el racismo.
- Michel Foucault, *Seguridad, territorio, población* (Fondo de Cultura Económica) — el curso de 1978, con la lección sobre la gubernamentalidad.
- Giorgio Agamben, *Homo sacer. El poder soberano y la nuda vida* (Pre-Textos) — el desarrollo más influyente y discutido.
