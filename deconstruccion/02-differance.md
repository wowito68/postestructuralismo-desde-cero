---
title: "02 · La différance y la huella"
layout: default
nav_order: 2
permalink: /deconstruccion/differance/
parent: "03 · Derrida y la deconstrucción"
---
# 02 · La *différance* y la huella

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones.

**Requisitos previos:** la clase 01 del módulo 01, sobre Saussure, y la clase anterior, sobre el *Fedro*. Para el código basta saber leer expresiones regulares sencillas y diccionarios de Python.

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

Esta clase presenta las dos nociones más conocidas de Derrida, la ***différance*** y la **huella**, a partir de su lectura de Saussure. La primera lectura es de dominio público: el capítulo de la introducción del *Curso de lingüística general* (1916) donde Saussure explica por qué la escritura no es objeto de la lingüística. Las traducciones son propias, desde el francés. Las lecturas guiadas resumen dos textos de Derrida con derechos vigentes: el capítulo "Lingüística y gramatología" de *De la gramatología* (1967) y la conferencia "La *différance*" (1968), recogida en *Márgenes de la filosofía* (1972).

Esta es, probablemente, la clase más abstracta del curso. Para que no se vuelva un juego de palabras, cada noción se ata a un ejemplo concreto: la ortografía del español, una melodía, una frase que no se entiende hasta el final.

## Qué aprenderás

- Leer el capítulo de Saussure sobre la escritura y reconocer en él el **fonocentrismo**: la tesis de que la escritura es solo una imagen de la voz.
- Seguir la lectura de Derrida: la teoría del signo de Saussure, llevada hasta el final, contradice esa jerarquía.
- Explicar qué entiende Derrida por **archiescritura** y por qué no es la escritura en sentido común.
- Definir la ***différance*** con sus dos sentidos, diferir como distinguir y diferir como aplazar, y explicar por qué se escribe con *a*.
- Explicar la noción de **huella** con el ejemplo de la melodía y el presente que retiene el pasado.
- Comprobar con un programa que la escritura del español marca diferencias que la voz no marca, y que el sentido de una palabra puede quedar en suspenso hasta el final de la frase.
- Discutir las objeciones: la prioridad histórica del habla, el uso ampliado de la palabra "escritura" y el carácter no falsable de la *différance*.

## 1. Intuición: el dictado

Si fuiste a la escuela en un país de habla hispana, recuerdas los dictados. La maestra decía "haya" y había que adivinar si se escribía *haya*, *halla* o *aya*. Decía "tubo" y había que saber si era *tubo*, de cañería, o *tuvo*, del verbo tener. En gran parte de América y en partes de España, "casa" y "caza" suenan igual, y "ciervo" y "siervo" también.

Esto parece un fastidio ortográfico, pero dice algo interesante. La escritura del español no es una copia exacta de la voz. Marca diferencias que la voz no marca: entre *haya* y *halla*, entre *vaca* y *baca*. Y no marca otras que la voz sí tiene, como la entonación de una pregunta irónica. Si la escritura fuera solo una imagen de la voz, como decía Saussure, no podría distinguir lo que la voz confunde. Pero lo distingue.

Derrida llevó esta observación hasta el final, y la ilustró con una palabra que inventó. En francés, *différence*, diferencia, y *différance*, con *a*, se pronuncian exactamente igual. La diferencia entre las dos palabras existe solo por escrito. No se puede oír. Con esa *a* silenciosa, Derrida quiso mostrar que hay diferencias que la voz no puede presentar, y que el sentido depende de ellas.

## 2. Lectura 1: Saussure sobre la escritura

**Contexto.** En el capítulo VI de la introducción del *Curso*, titulado "Representación de la lengua por la escritura", Saussure explica por qué la lingüística debe estudiar la lengua hablada y no la escrita. Lo hace con un tono inusualmente enérgico para un manual.

> Lengua y escritura son dos sistemas de signos distintos; la única razón de ser del segundo es representar al primero; el objeto lingüístico no está definido por la combinación de la palabra escrita y la palabra hablada; esta última constituye por sí sola ese objeto. Pero la palabra escrita se mezcla tan íntimamente con la palabra hablada, de la que es la imagen, que acaba por usurpar el papel principal; se llega a dar tanta o más importancia a la representación del signo vocal que a ese signo mismo. Es como si se creyera que, para conocer a alguien, es mejor mirar su fotografía que su cara.
>
> — Saussure, *Curso de lingüística general*, introducción, cap. VI, §2 (traducción propia)

> El resultado evidente de todo esto es que la escritura vela la vista de la lengua: no es un vestido, sino un disfraz.
>
> — *Curso*, introducción, cap. VI, §6

> Pero la tiranía de la letra va todavía más lejos: a fuerza de imponerse a la masa, influye sobre la lengua y la modifica.
>
> — *Curso*, introducción, cap. VI, §6

**Preguntas guía.**

1. ¿Qué jerarquía establece la primera frase entre la lengua y la escritura?
2. ¿Qué quiere decir que la escritura "usurpa" el papel principal? ¿Qué imagen política hay en esa palabra?
3. Explica la comparación con la fotografía. ¿Es una buena analogía?
4. ¿Por qué la escritura sería un "disfraz" y no un "vestido"? ¿Qué diferencia hay?
5. Si la escritura "influye sobre la lengua y la modifica", ¿sigue siendo solo una representación de ella?

**Comentario.** El capítulo es metodológicamente razonable y retóricamente extraño. Razonable, porque la lingüística moderna estudia sobre todo la lengua hablada: la mayoría de las lenguas del mundo nunca se escribieron, todos los niños aprenden a hablar antes que a leer, y la ortografía cambia más despacio que la pronunciación, así que puede engañar sobre cómo se habla realmente una lengua. Extraño, porque Saussure usa un vocabulario moral y político para describir lo que debería ser una simple relación de representación: la escritura **usurpa**, es un **disfraz**, ejerce una **tiranía**. Uno no acusa de usurpación a una fotografía.

Derrida se fija precisamente en este tono. Si la escritura fuera solo una imagen exterior de la lengua, no haría falta denunciarla con tanta vehemencia. La vehemencia indica, sugiere, que la escritura amenaza algo, que no es tan exterior como Saussure quiere. Y la última cita lo confirma: si la escritura modifica la lengua, entonces no está fuera de ella, sino que actúa en ella. Es el mismo movimiento que vimos en el *Fedro*: lo que se expulsa por inferior resulta estar dentro de lo que debía protegerse de él.

## 3. Lectura guiada 1: "Lingüística y gramatología"

**El fonocentrismo.** En la primera parte de *De la gramatología* (1967), Derrida llama **fonocentrismo** a la tesis de que la voz tiene un privilegio sobre la escritura: está más cerca del pensamiento, del sentido, de la presencia del que habla. Cuando hablo, mi voz parece desaparecer en el momento mismo en que sale, para dejar paso al sentido; me oigo hablar, y en ese oírme a mí mismo el sentido parece estar presente sin mediación. La escritura, en cambio, es una marca exterior, que permanece cuando yo ya no estoy, que otros pueden leer sin mí. Derrida sostiene que el fonocentrismo es solidario de lo que llama la **metafísica de la presencia**, la tradición que piensa el ser y el sentido como lo que está presente, y que vimos en la clase de 1966.

**Saussure contra Saussure.** El capítulo "Lingüística y gramatología" lee el *Curso* con atención y encuentra una tensión. Por un lado, Saussure subordina la escritura a la voz. Por otro, su tesis principal, la **arbitrariedad del signo**, encaja mejor con la escritura que con la voz. Si el signo es inmotivado, si no hay ningún vínculo natural entre el sonido "buey" y la idea de buey, entonces el sonido no tiene ningún privilegio natural sobre una marca escrita: los dos son signos arbitrarios. La tesis de la arbitrariedad, dice Derrida, prohíbe en principio distinguir de manera radical entre el signo lingüístico y el signo gráfico.

Y hay algo más. En la segunda parte del *Curso*, cuando Saussure quiere explicar que el valor de un signo es puramente diferencial, recurre a un ejemplo tomado de la escritura: una misma persona puede escribir la letra *t* de maneras muy distintas, y lo único que importa es que no se confunda con la *l* o con la *d*. Los valores de la escritura, dice, solo actúan por su oposición recíproca. Para explicar cómo funciona la lengua hablada, Saussure usa la escritura como modelo. Derrida concluye que la escritura no es un ejemplo entre otros, sino el mejor ejemplo de la estructura que Saussure descubrió.

**La archiescritura.** De ahí sale la noción más ambiciosa del libro. Derrida no dice que la escritura, en el sentido común de letras sobre papel, sea anterior al habla; sabe perfectamente que la gente habló mucho antes de escribir. Dice que hay una estructura más general, que comparten el habla y la escritura, y que la escritura muestra mejor que el habla. La llama **archiescritura**: el sistema de diferencias, de marcas que remiten a otras marcas, de huellas que funcionan en ausencia de quien las hizo. El habla también es una archiescritura, porque también está hecha de diferencias que el hablante no inventa ni controla. La escritura en sentido común es solo el lugar donde esa estructura se vuelve visible.

**Preguntas guía.**

1. ¿Por qué la voz parece estar más cerca del sentido que la escritura? ¿Qué pasa cuando te oyes hablar?
2. Reconstruye el argumento de que la arbitrariedad del signo prohíbe privilegiar la voz.
3. ¿Qué tiene de significativo que Saussure use la letra *t* como ejemplo del valor diferencial?
4. Distingue escritura en sentido común y archiescritura. ¿Por qué Derrida necesita la segunda?
5. ¿Te parece legítimo llamar "escritura" a algo que incluye el habla? ¿Qué se gana y qué se arriesga?

**Comentario.** El argumento sobre la arbitrariedad es elegante y difícil de rebatir en su forma lógica. Si lo que hace que un sonido sea un signo no es ninguna propiedad del sonido, sino su lugar en un sistema de diferencias, entonces lo mismo vale para cualquier marca, sonora o gráfica. La materia del signo es indiferente; lo que importa es la diferencia. Y si la materia es indiferente, la voz pierde el privilegio que le daba su cercanía al cuerpo y al pensamiento.

El ejemplo de la *t* es uno de esos detalles que Derrida sabe aprovechar. Saussure lo usa casi de pasada, para ilustrar algo sobre la lengua hablada, pero al usarlo muestra que la escritura es el ejemplo más claro de lo que quiere decir. Es el mismo tipo de lectura que vimos con la "escritura en el alma" del *Fedro*: un texto que dice una cosa y, en sus ejemplos, muestra otra.

La archiescritura es la parte del argumento que más críticas ha recibido, y con razón. Al llamar "escritura" a una estructura que incluye el habla, Derrida usa una palabra conocida en un sentido nuevo, y eso puede producir confusión: los lectores apresurados entienden que Derrida cree que la escritura vino antes que el habla, lo cual sería absurdo. Lo que él quiere decir es que la estructura de la escritura, la marca que funciona en ausencia, la repetición, la diferencia, ya está en el habla. La elección de la palabra es deliberadamente provocadora: quiere invertir la jerarquía usando el nombre del término despreciado.

## 4. Lectura guiada 2: "La *différance*"

**La letra silenciosa.** En enero de 1968, Derrida dio una conferencia ante la Sociedad Francesa de Filosofía titulada "La *différance*". Empieza señalando que va a hablar de una letra, la *a*, que introduce en la palabra *différence*. La diferencia entre *différence* y *différance* es puramente gráfica: se lee, se escribe, pero no se oye. Si Derrida dice "la diferencia" en voz alta, nadie sabe qué palabra usó; tiene que aclarar "con *a*". La conferencia es, entonces, una demostración práctica de su tesis: hay diferencias que la voz no puede presentar, y que solo existen en la escritura.

**Los dos sentidos de diferir.** El verbo francés *différer*, como el español "diferir", tiene dos sentidos. El primero es **distinguirse**, no ser idéntico: una cosa difiere de otra. Es el sentido de Saussure: un signo vale por su diferencia con los demás. El segundo es **aplazar**, posponer: diferir una reunión, diferir un pago. Derrida dice que la palabra *différence* había perdido el segundo sentido, y que la *a* de *différance* quiere recuperarlo, para nombrar a la vez las dos cosas: el sentido se produce por diferencias con otros signos y, al mismo tiempo, nunca está plenamente presente, siempre está aplazado, remitido a otros signos que vendrán.

**Ni palabra ni concepto.** Derrida insiste en que la *différance* no es una palabra ni un concepto en el sentido habitual, porque no designa ninguna cosa presente ni ningún sentido fijo. Tampoco es un origen, una causa primera de la que salgan las diferencias. Es el movimiento mismo por el que se producen las diferencias, y por el que cada elemento de un sistema remite a los demás. Por eso la llama a veces un "cuasi concepto".

**Una genealogía.** En la conferencia, Derrida reconoce que la *différance* reúne motivos de otros autores. De Saussure, la diferencia sin términos positivos. De Nietzsche, la idea de que lo que llamamos sujeto o conciencia es un efecto de diferencias de fuerza. De Freud, la idea de que la memoria se forma por diferencias entre caminos más o menos abiertos en el sistema nervioso, y de que el aparato psíquico funciona por aplazamientos, por rodeos que difieren la satisfacción. De Heidegger, la diferencia entre el ser y los entes, que la metafísica habría olvidado. La *différance* es el nombre que Derrida da a lo que todos esos autores, cada uno a su manera, señalaron.

**Preguntas guía.**

1. ¿Por qué una conferencia sobre la *différance* es, en sí misma, un argumento sobre la escritura?
2. Da un ejemplo del sentido "distinguir" y otro del sentido "aplazar" en el español cotidiano.
3. ¿Qué tiene que ver el aplazamiento con el sentido? Piensa en una frase que no entiendes hasta que termina.
4. ¿Por qué la *différance* no puede ser un origen?
5. Relaciona el motivo freudiano de la genealogía con lo que vimos en la clase 03 del módulo 01.

**Comentario.** La palabra es ingeniosa, y conviene no quedarse en el ingenio. Lo que Derrida añade a Saussure con el segundo sentido, el aplazamiento, es **el tiempo**. Saussure estudiaba la lengua en sincronía, como un sistema inmóvil de diferencias. Derrida dice que las diferencias no están dadas de una vez: se producen en un movimiento en el que cada signo remite a otros que no están presentes, y el sentido se va constituyendo sin cerrarse nunca del todo.

Un ejemplo ayuda. Lee la frase "el banco estaba lleno". ¿Qué banco, el de la plaza o el de dinero? No se sabe todavía. Si sigue "de palomas", el sentido se decide en una dirección; si sigue "de clientes que querían retirar sus ahorros", en otra. El sentido de "banco" quedó **diferido** hasta que llegaron las palabras siguientes. Y lo que decide su sentido es su **diferencia** con otras posibilidades. Los dos sentidos de diferir trabajan juntos en cada frase.

El rechazo del origen es coherente con lo que vimos en la clase de 1966. Si la *différance* fuera un origen, sería un nuevo centro, una presencia primera de la que derivan las diferencias, y Derrida volvería a la metafísica que critica. Por eso insiste en que no es nada presente, y por eso, también, es tan difícil de definir. Sus críticos ven en esto una evasión; sus defensores, la consecuencia rigurosa de su punto de partida.

## 5. La huella: el presente que no es puro

La noción de **huella** (*trace*) completa la de *différance*. Si cada elemento de un sistema vale por su diferencia con los demás, entonces en cada elemento está, de algún modo, la marca de los otros, de los que no son él. Esa marca es la huella: lo que queda de lo ausente en lo presente.

El ejemplo más claro viene del análisis del tiempo, que Derrida estudió en *La voz y el fenómeno* (1967) a partir del filósofo Edmund Husserl. Escucha una melodía. Cuando suena la tercera nota, no oyes solo esa nota aislada: la oyes como la tercera nota de una melodía, es decir, todavía resonando con las dos anteriores, que ya pasaron pero que retienes, y esperando las siguientes, que todavía no llegan. Husserl llamó **retención** a esa conservación del pasado inmediato en el presente, y **protención** a la anticipación del futuro inmediato. Sin retención, no oirías una melodía, sino una serie de sonidos sueltos.

Derrida saca de aquí una consecuencia que Husserl no quería sacar. Si el presente vivo incluye la retención del pasado, entonces el presente nunca es puro: está hecho de lo que ya no está. Lo que llamamos "ahora" está constituido por huellas de lo que no es ahora. La presencia, que la metafísica tomaba como lo más simple y lo más seguro, resulta ser un efecto compuesto de ausencias. Es la tesis de Saussure, que el valor de un signo depende de los que no son él, trasladada a la experiencia misma del tiempo.

## 6. El argumento, paso a paso

- P1. Un signo vale por sus diferencias con otros signos, no por su materia (Saussure).
- P2. Si la materia es indiferente, la voz no tiene un privilegio natural sobre la escritura como soporte del signo.
- P3. La escritura muestra con especial claridad que un signo funciona en ausencia de quien lo produjo y que remite a otros signos ausentes.
- P4. La voz también funciona así: el hablante no inventa las diferencias que usa, y el sentido de lo que dice depende de signos que no están presentes.
- C1. Por lo tanto, el habla y la escritura comparten una estructura, la archiescritura, que la escritura en sentido común hace más visible.
- P5. En esa estructura, el sentido de cada signo depende de su diferencia con otros y se completa solo con signos que vienen después.
- C2. Por lo tanto, el sentido nunca está plenamente presente en un signo: está diferido, en los dos sentidos de la palabra. Eso es la *différance*.

El argumento hasta C1 es sólido si se acepta P1. El paso a C2 es el más discutible: que el sentido dependa de otros signos no implica necesariamente que nunca esté presente, como veremos en las objeciones.

## 7. Ejemplo en Python sin dependencias

El programa tiene dos partes. La primera transcribe palabras del español a una pronunciación aproximada del español de América, con seseo, sin distinción entre *b* y *v*, sin *h* y con yeísmo, y agrupa las palabras que suenan igual pero se escriben distinto. Es una versión en español de la *a* de *différance*: diferencias que solo existen por escrito. La transcripción es muy simplificada y no pretende ser fonética científica.

La segunda parte lee una frase palabra por palabra y actualiza la probabilidad de que "banco" signifique un asiento o una institución. Las pistas que da cada palabra las inventé; el mecanismo es una actualización bayesiana sencilla, como la que usan muchos modelos de comprensión del lenguaje.

```python
"""Módulo 03, clase 02: la différance. Diferencias que no se oyen y sentidos que se difieren."""
import re
from collections import defaultdict

# 1. Diferencias que la escritura marca y la voz no (español de América: seseo y yeísmo).
def pronunciar(palabra):
    """Transcripción aproximada al sonido, muy simplificada."""
    p = palabra.lower()
    p = re.sub(r"h", "", p)                       # la h no suena (salvo en "ch")
    p = p.replace("qu", "k").replace("cc", "ks")
    p = re.sub(r"c(?=[ei])", "s", p)              # seseo: ce, ci como se, si
    p = re.sub(r"z", "s", p)
    p = re.sub(r"c", "k", p)
    p = p.replace("v", "b")                       # b y v suenan igual
    p = p.replace("ll", "y")                      # yeísmo
    p = re.sub(r"g(?=[ei])", "j", p)
    return p

palabras = ["hola", "ola", "vaca", "baca", "tubo", "tuvo", "hecho", "echo", "casa", "caza",
            "ciervo", "siervo", "halla", "haya", "aya", "bello", "vello", "cocer", "coser",
            "rallar", "rayar", "perro", "pero", "gira", "jira", "mesa", "masa"]
# "ch" debe sobrevivir a la regla de la h: la protegemos antes de transcribir.
def sonido(p):
    return pronunciar(p.replace("ch", "\x00")).replace("\x00", "ch")

grupos = defaultdict(list)
for p in palabras:
    grupos[sonido(p)].append(p)
homofonas = {s: ps for s, ps in grupos.items() if len(ps) > 1}
print(f"{len(palabras)} palabras escritas, {len(grupos)} formas sonoras distintas")
for s, ps in sorted(homofonas.items()):
    print(f"  [{s}] <- {' / '.join(ps)}")

# En francés, Derrida escribe "différance" con a: se escribe distinto y suena igual.
print("différence y différance suenan igual en francés: [difeʁɑ̃s] y [difeʁɑ̃s]")

# 2. El sentido se difiere: "banco" no se decide hasta que llegan otras palabras.
pistas = {   # cuánto favorece cada palabra a cada sentido (asiento, institución)
    "senté": (3.0, 1.0), "parque": (4.0, 0.5), "esperar": (1.0, 1.0),
    "abrieran": (0.5, 3.0), "cuenta": (0.3, 5.0), "madera": (5.0, 0.3),
}
def leer(frase):
    a, i = 1.0, 1.0                                # al principio, los dos sentidos valen igual
    for w in frase.split():
        fa, fi = pistas.get(w, (1.0, 1.0))
        a, i = a * fa, i * fi
        print(f"  {w:10s} asiento {a / (a + i):.0%}  institución {i / (a + i):.0%}")

print("\nfrase: me senté en el banco a esperar que abrieran para abrir una cuenta")
leer("me senté en el banco a esperar que abrieran para abrir una cuenta")

# Salida:
# 27 palabras escritas, 15 formas sonoras distintas
#   [aya] <- halla / haya / aya
#   [baka] <- vaca / baca
#   [beyo] <- bello / vello
#   [echo] <- hecho / echo
#   [jira] <- gira / jira
#   [kasa] <- casa / caza
#   [koser] <- cocer / coser
#   [ola] <- hola / ola
#   [rayar] <- rallar / rayar
#   [sierbo] <- ciervo / siervo
#   [tubo] <- tubo / tuvo
# différence y différance suenan igual en francés: [difeʁɑ̃s] y [difeʁɑ̃s]
#
# frase: me senté en el banco a esperar que abrieran para abrir una cuenta
#   me         asiento 50%  institución 50%
#   senté      asiento 75%  institución 25%
#   en         asiento 75%  institución 25%
#   el         asiento 75%  institución 25%
#   banco      asiento 75%  institución 25%
#   a          asiento 75%  institución 25%
#   esperar    asiento 75%  institución 25%
#   que        asiento 75%  institución 25%
#   abrieran   asiento 33%  institución 67%
#   para       asiento 33%  institución 67%
#   abrir      asiento 33%  institución 67%
#   una        asiento 33%  institución 67%
#   cuenta     asiento 3%  institución 97%
```

**Cómo leer la salida.** De veintisiete palabras escritas, solo quedan quince formas sonoras. Once grupos de palabras se escriben distinto y suenan igual: *halla*, *haya* y *aya*; *casa* y *caza*; *ciervo* y *siervo*. Para un hablante de este dialecto, la diferencia entre esas palabras no se oye; solo la escritura la marca. La escritura no copia la voz: la supera en ciertas distinciones. Dos pares no se confunden, *perro* y *pero*, *mesa* y *masa*, porque la voz sí distingue esas diferencias. El programa muestra exactamente qué diferencias son propias de cada sistema.

La lectura de la frase muestra el aplazamiento. Al principio, los dos sentidos de "banco" valen lo mismo. "Senté" inclina hacia el asiento, y la palabra "banco" llega con una interpretación ya favorecida. Pero el sentido no se cierra: "abrieran" lo vuelve hacia la institución, y "cuenta" lo decide casi del todo. Durante buena parte de la frase, el sentido de "banco" estuvo **diferido**, pendiente de signos que todavía no habían llegado, y se decidió por su **diferencia** con la otra posibilidad.

**Lo que el ejemplo no muestra.** En la segunda parte, el sentido sí termina por decidirse, con 97 % de probabilidad. Derrida diría que esa decisión depende de un contexto que el programa cerró artificialmente al terminar la frase, y que la frase siguiente podría reabrirla. Sus críticos dirían que eso es exactamente lo que pasa en la comprensión real: el sentido se decide, rápido y casi siempre bien, aunque en principio se pueda reabrir. El programa es compatible con las dos lecturas, que es lo que hace interesante la discusión.

## 8. Objeciones y límites

**La prioridad del habla es un hecho.** Los lingüistas tienen buenas razones para privilegiar el habla, y no son metafísicas. Los seres humanos hablan desde hace al menos decenas de miles de años y escriben desde hace unos cinco mil. Todas las comunidades humanas tienen lengua hablada o de señas; muchas nunca tuvieron escritura. Los niños aprenden a hablar sin instrucción explícita, y a escribir solo con enseñanza. Desde este punto de vista, la jerarquía de Saussure no es un prejuicio, sino una observación. La respuesta de Derrida es que su archiescritura no es la escritura histórica, sino una estructura que el habla comparte; pero entonces sus críticos preguntan qué se gana llamándola "escritura".

**El abuso de las palabras.** Esta es la objeción de fondo. Cuando Derrida amplía el sentido de "escritura" hasta incluir el habla, la memoria y toda forma de marca, la tesis "todo es escritura" se vuelve verdadera, pero trivial, porque ya no excluye nada. Una palabra que se aplica a todo no distingue nada. El filósofo John Searle hizo esta crítica con dureza en los años setenta. Los defensores responden que la ampliación no es arbitraria, sino que señala rasgos comunes reales, la repetición, la ausencia, la diferencia, que la palabra "escritura" hace visibles de una manera que otra palabra no haría.

**¿Es falsable la *différance*?** Si la *différance* no es una palabra, ni un concepto, ni un origen, ni nada presente, ¿qué observación podría mostrar que no existe? Los críticos de inclinación analítica señalan que una noción que no puede ser refutada por nada tampoco explica nada. Los defensores responden que la *différance* no es una hipótesis empírica, sino una descripción de las condiciones de posibilidad del sentido, como lo son, en otro registro, las categorías de Kant; y que a esas descripciones no se les pide la misma falsabilidad que a una teoría científica.

**El sentido se decide.** La psicolingüística muestra que los hablantes resuelven la ambigüedad muy rápido, a menudo antes de que termine la palabra, apoyándose en el contexto y en predicciones. Las frases que obligan a reinterpretar, como el ejemplo inglés *the old man the boats*, "los viejos tripulan los barcos", donde el lector toma *man* por un sustantivo y resulta ser un verbo, son raras y molestas precisamente porque rompen la expectativa de que el sentido se fija. Derrida podría responder que la rapidez de la decisión no prueba que el sentido esté presente antes de ella, sino que la decisión es una operación eficaz sobre un fondo que sigue abierto.

## 9. Ejercicios

1. Haz una lista de diez pares de palabras del español que suenen igual en tu dialecto y se escriban distinto.
2. Explica con tus palabras por qué Saussure usa un tono moral, con palabras como "usurpar", "disfraz" y "tiranía", para hablar de la escritura, y qué ve Derrida en ese tono.
3. Reconstruye el argumento de que la arbitrariedad del signo prohíbe privilegiar la voz. ¿Qué premisa atacaría un lingüista?
4. Explica la diferencia entre escritura y archiescritura con un ejemplo que no sea la ortografía.
5. Escribe tres frases en las que el sentido de una palabra ambigua quede diferido hasta el final.
6. Modifica el programa: agrega las reglas de pronunciación de un dialecto que distingue *s* y *z*, como el del centro de España. ¿Qué grupos de homófonas desaparecen?
7. Modifica el programa: cambia el orden de la frase para que "cuenta" aparezca al principio. ¿Cuánto tiempo queda diferido el sentido de "banco"?
8. **Sobre la sección 5.** Describe otra experiencia, además de la melodía, en la que el presente esté hecho de lo que ya pasó.
9. **Sobre las objeciones.** ¿Te convence la respuesta de que la *différance* no necesita ser falsable? Argumenta a favor o en contra.
10. **Para pensar con la computación.** Un modelo de lenguaje genera texto palabra por palabra, y la palabra siguiente depende de las anteriores. ¿Es un ejemplo de *différance*, en alguno de los dos sentidos? ¿Qué diría Derrida de un sistema que solo trabaja con escritura?

## 10. Respuestas razonadas

1. Por ejemplo, en el español de América: *as* y *has*; *botar* y *votar*; *cima* y *sima*; *concejo* y *consejo*; *errar* y *herrar*; *grabar* y *gravar*; *hierba* e *hierva*; *poyo* y *pollo*; *sumo* y *zumo*; *valla* y *vaya*. En dialectos sin yeísmo, *poyo* y *pollo* se distinguen; en dialectos con distinción, *sumo* y *zumo* también.
2. El tono moral indica que la escritura no es para Saussure una simple representación neutral, sino una amenaza: algo que puede ocupar el lugar de la lengua, engañar sobre ella, modificarla. Derrida lee esa vehemencia como un síntoma de que la escritura no está tan fuera de la lengua como Saussure afirma, y de que la jerarquía necesita ser defendida porque no se sostiene sola.
3. P1: un signo es arbitrario, es decir, ningún rasgo material lo vincula con su significado. P2: si ningún rasgo material vincula el signo con su significado, la materia sonora no tiene más derecho que la gráfica a ser el soporte del signo. C: la voz no tiene un privilegio natural sobre la escritura. Un lingüista atacaría P2: diría que la voz tiene un privilegio no por su relación con el significado, sino por razones de desarrollo y de historia, porque es el medio en el que el lenguaje se adquiere y evoluciona.
4. Una huella en la arena es una marca que funciona en ausencia de quien la hizo: dice "alguien pasó por aquí" cuando ya no está. Un gesto aprendido, como el saludo militar, es una forma de archiescritura en el cuerpo: repite una marca que nadie inventó, que tiene sentido por su diferencia con otros gestos y que funciona igual quien sea el que la haga.
5. "La cola era larga, pero llegué a tiempo para pegar el sobre" ("cola": fila o pegamento). "El gato estaba debajo del auto, listo para cambiar la llanta" ("gato": animal o herramienta). "Vi la planta desde lejos y me pareció que necesitaba más obreros" ("planta": vegetal o fábrica).
6. Basta eliminar la regla del seseo, la que convierte *ce*, *ci* y *z* en *s*, y transcribir esos sonidos con otro símbolo, por ejemplo *θ*. Entonces *casa* y *caza*, *ciervo* y *siervo*, *cocer* y *coser* dejan de sonar igual, y esos tres grupos desaparecen. Los de la *h*, de la *b* y la *v* y del yeísmo se mantienen, salvo que el dialecto tampoco tenga yeísmo.
7. Si "cuenta" aparece al principio, por ejemplo "abrí una cuenta en el banco", el sentido de institución queda casi decidido antes de que llegue "banco", y el aplazamiento es mínimo. El sentido no está en la palabra, sino en su posición en la cadena: la misma palabra queda más o menos diferida según lo que la precede.
8. Leer una frase: al llegar al punto, entiendes la frase porque retienes las palabras anteriores. Reconocer una cara: lo que ves ahora se reconoce por las huellas de veces anteriores. Escuchar un chiste: la gracia del remate depende de lo que se dijo antes. En los tres casos, el presente solo tiene sentido como prolongación de un pasado que ya no está.
9. A favor: muchas descripciones filosóficas de condiciones de posibilidad, como la del tiempo o la causalidad en Kant, no son falsables y sin embargo iluminan algo; pedirles falsabilidad es aplicar un criterio que no les corresponde. En contra: si una noción no puede ser contrastada con nada, tampoco puede distinguirse de una noción falsa, y su valor depende entonces solo de la autoridad o la elocuencia de quien la propone.
10. En el sentido del aplazamiento, sí, de manera muy literal: el sentido de lo que el modelo genera se completa con cada palabra nueva, y cada palabra depende de las anteriores. En el sentido de la diferencia, también, porque cada palabra se elige por su probabilidad relativa frente a todas las demás. Derrida podría decir que un sistema que solo trabaja con escritura, sin voz ni presencia, muestra que el sentido nunca dependió de una voz presente. Un crítico diría que muestra lo contrario: que se puede producir un texto con apariencia de sentido sin que nadie quiera decir nada, y que eso es justamente lo que Thamus temía.

## 11. Conexión con el resto del curso

Esta clase mostró cómo Derrida, leyendo a Saussure, convirtió la subordinación de la escritura en una teoría general del sentido. La siguiente clase sigue el mismo movimiento en Rousseau, el autor al que Derrida dedicó la segunda parte de *De la gramatología*. Allí aparece la noción de **suplemento**, que ya vimos anunciada en la clase de 1966: algo que se agrega para completar lo que debía estar completo, y que, al hacerlo, revela una falta originaria.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Saussure, *Cours de linguistique générale*, en Wikisource](https://fr.wikisource.org/wiki/Cours_de_linguistique_g%C3%A9n%C3%A9rale) — el capítulo VI de la introducción trata la escritura (francés).

**Panoramas (gratuitos)**

- [Stanford Encyclopedia of Philosophy, "Jacques Derrida"](https://plato.stanford.edu/archives/sum2026/entries/derrida/) — con secciones sobre la *différance*, la huella y la lectura de Husserl (inglés).

**Para leer después**

- Jacques Derrida, *De la gramatología* (Siglo XXI) — el capítulo 2 de la primera parte, "Lingüística y gramatología", es el que resume esta clase.
- Jacques Derrida, "La *différance*", en *Márgenes de la filosofía* (Cátedra) — la conferencia de 1968.
- Jacques Derrida, *La voz y el fenómeno* (Pre-Textos) — la lectura de Husserl y del presente vivo.
