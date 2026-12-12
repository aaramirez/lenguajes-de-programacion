---
titulo: "Un lenguaje es un acuerdo: sintaxis, semántica y pragmática"
curso: "Lenguajes de programación"
posicion: "Capítulo 01 de 14"
url: https://aaramirez.github.io/lenguajes-de-programacion/01-un-lenguaje-es-un-acuerdo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Un lenguaje es un acuerdo: sintaxis, semántica y pragmática

*Cuando escribes 1 + 2 * 3, tú, el analizador, el evaluador y el verificador de tipos tienen que ponerse de acuerdo en qué significa, y ese acuerdo no está en ningún procesador: está en una definición. Este capítulo separa lo que se escribe, lo que significa y cómo se usa, muestra por qué el lenguaje no es su intérprete, recorre ocho lenguajes que cambiaron la disciplina y presenta Ceiba, el lenguaje pequeño que se diseña en todo el curso, con el programa primos.ceiba que lo acompaña.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lenguajes-de-programacion/01-un-lenguaje-es-un-acuerdo.html.

El material de Computación está en proceso de curado: puede tener errores.

## Sintaxis, semántica y pragmática: qué se escribe, qué significa y cómo se usa

Piensa en las reglas de tránsito de una ciudad. Hay un repertorio de señales (el disco rojo, la flecha, la raya continua), hay un significado para cada una (detenerse, girar, no adelantar) y hay costumbres que ninguna norma escribe pero que todos siguen (no detenerse en medio de un cruce aunque la luz esté verde). Si falta lo primero, nadie sabe qué se puede dibujar en la calle. Si falta lo segundo, los conductores ven las señales y hacen lo que quieren. Si falta lo tercero, el tráfico funciona, pero mal. Un lenguaje de programación es un acuerdo de este tipo entre quien escribe un programa y quien lo ejecuta, sea una máquina o una persona que lo lee.

La división en tres planos viene de la semiótica, el estudio de los signos. Charles Morris la propuso en 1938 en *Foundations of the Theory of Signs*, y la informática la adoptó entera:

- La **sintaxis** (*syntax*) dice qué textos son programas válidos: qué se puede escribir. Es una cuestión de forma, sin significado.
- La **semántica** (*semantics*) dice qué significa cada programa válido: qué valor calcula, qué efectos produce o qué error se produce si falla. Es una cuestión de significado, sin importar cómo se escribió.
- La **pragmática** (*pragmatics*) dice cómo se usa el lenguaje en la práctica: qué estilo es idiomático, qué nombres conviene elegir, qué herramientas lo rodean. Es una cuestión de uso, y ninguna regla del lenguaje la impone.

*Diagrama: **Las tres capas de un lenguaje, aplicadas a `1 + 2 * 3`.** A la izquierda, la sintaxis: el texto pasa por el analizador y queda como un árbol cuya raíz es la suma, con el 1 a un lado y el producto del 2 y el 3 al otro; un texto mal escrito como `1 +` no llega a ser árbol. En el centro, la semántica: el árbol se evalúa de las hojas a la raíz (el producto da 6, la suma 7) y se le asigna el tipo `int`; dos errores distintos, `1 / 0` en ejecución y `1 + true` en tipos. A la derecha, la pragmática: lo que ninguna gramática dicta y que, sin embargo, decide cuán legible es el programa.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/01-un-lenguaje-es-un-acuerdo.html#01-diagrama-1))

Tomemos las expresiones aritméticas con enteros, sumas y productos. Su sintaxis cabe en una línea de notación de Backus y Naur (BNF, *Backus-Naur form*, que se estudia en el [capítulo 2](https://aaramirez.github.io/lenguajes-de-programacion/02-sintaxis-concreta-y-abstracta.html)): una expresión $e$ es un número $n$, o dos expresiones unidas por `+`, o dos unidas por `*`.

$$
e ::= n \;\mid\; e + e \;\mid\; e * e
$$

Esa línea define un conjunto, el de las expresiones, que se pueden dibujar como árboles. La semántica es una función que a cada árbol le asigna un valor, definida por **recursión estructural** (*structural recursion*): por cada forma de construir un árbol, una ecuación.

**Definición 1.1** (lenguaje de programación (como par sintaxis-semántica)). Un **lenguaje de programación** (*programming language*) es un par $L = (\mathsf{Syn}, \mathsf{Sem})$, donde $\mathsf{Syn}$ es un conjunto de programas válidos (cadenas o, mejor, árboles) y $\mathsf{Sem}$ es una función parcial que a cada programa $p \in \mathsf{Syn}$ le asigna su significado $\mathsf{Sem}(p)$ en algún dominio de significados. Que la función sea **parcial** admite programas que no terminan o que fallan: su significado no está definido o es un error.

**Ejemplo 1.2** (una sintaxis, varias semánticas). Con la gramática de arriba, la función $\mathsf{val}$ da el valor: $\mathsf{val}(n) = n$, $\mathsf{val}(e_1 + e_2) = \mathsf{val}(e_1) + \mathsf{val}(e_2)$ y $\mathsf{val}(e_1 * e_2) = \mathsf{val}(e_1) \cdot \mathsf{val}(e_2)$. Para `1 + 2 * 3` resulta $\mathsf{val} = 1 + (2 \cdot 3) = 7$. Pero sobre la **misma** sintaxis se puede definir $\mathsf{tam}(n) = 1$ y $\mathsf{tam}(e_1 \circ e_2) = \mathsf{tam}(e_1) + \mathsf{tam}(e_2) + 1$ para $\circ \in \{+, *\}$, que cuenta nodos: $\mathsf{tam}(1 + 2 * 3) = 5$. O una que escriba la expresión en notación polaca inversa: $1\ 2\ 3\ *\ +$. Ninguna es «la» semántica: la elección de qué significa un programa es parte del diseño del lenguaje.

La semántica por recursión estructural invita a demostrar propiedades por **inducción estructural** (*structural induction*), el mismo principio que la inducción sobre los naturales, adaptado a los árboles. La inducción y la recursión están en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html). Aquí un caso mínimo.

**Proposición 1.3** (el tamaño de toda expresión es impar). Para toda expresión $e$ de la gramática anterior, $\mathsf{tam}(e)$ es impar.

**Demostración · [Proposición 1.3](https://aaramirez.github.io/lenguajes-de-programacion/01-un-lenguaje-es-un-acuerdo.html#c1-tam-impar).** Por inducción estructural sobre $e$. Si $e = n$, entonces $\mathsf{tam}(e) = 1$, que es impar. Si $e = e_1 \circ e_2$, la hipótesis inductiva dice que $\mathsf{tam}(e_1) = 2a + 1$ y $\mathsf{tam}(e_2) = 2b + 1$ para algunos enteros $a$ y $b$. Entonces $\mathsf{tam}(e) = (2a + 1) + (2b + 1) + 1 = 2(a + b + 1) + 1$, que es impar. $\blacksquare$

∎

La frontera entre las capas es una decisión de diseño. Un texto como `1 + true` está bien escrito: su árbol existe. Que sea o no un programa válido depende de si el lenguaje comprueba los tipos antes de ejecutar (entonces lo llama **semántica estática**, *static semantics*, aunque suene paradójico) o si lo deja pasar y falla en ejecución. De igual modo, `let x = 1 in y` es un árbol correcto, pero `y` no significa nada: la regla «todo nombre debe estar ligado» es de semántica estática. En Ceiba, el analizador detecta lo primero que se puede detectar, el verificador de tipos lo segundo y el evaluador lo que queda (`1 / 0`). Cada error se atrapa en una etapa distinta, y eso se verá en el primer laboratorio.

## Especificación e implementación: el lenguaje no es su intérprete

Un intérprete (*interpreter*) ejecuta un programa leyéndolo; un compilador (*compiler*) lo traduce a otro lenguaje, por lo general más cercano a la máquina. Ambos son **implementaciones** (*implementations*): programas que dan una realización concreta de un lenguaje. La **especificación** (*specification*) es otra cosa: el documento, escrito en prosa, en reglas formales o en ambas, que dice qué debe hacer cualquier implementación. El lenguaje es la especificación, y las implementaciones son intentos de cumplirla.

La distinción no es un purismo. Tiene tres consecuencias prácticas.

La primera: **puede haber muchas implementaciones del mismo lenguaje**. C tiene un estándar internacional (ISO/IEC 9899, de la *International Organization for Standardization* y la *International Electrotechnical Commission*, con ediciones como C99, C11 y C17) y varias implementaciones: GCC (*GNU Compiler Collection*), Clang y el compilador de Microsoft. JavaScript se define en el estándar ECMA-262 (*ECMAScript*), y los motores V8, SpiderMonkey y JavaScriptCore lo implementan. Python tiene una implementación de referencia, CPython, y otras como PyPy. Un programa que respeta el estándar debe dar lo mismo en todas.

La segunda: **la especificación puede dejar cosas abiertas a propósito**. El estándar de C declara indefinido (*undefined behavior*) el desbordamiento de un `int` con signo: no promete ningún resultado. Eso permite al compilador suponer que nunca ocurre y optimizar. Por eso un programa con comportamiento indefinido puede «funcionar» con un compilador y fallar con otro sin que haya un error del compilador: quien escribió el programa dejó el acuerdo.

La tercera: **cuando no hay especificación, la implementación se convierte en la especificación**, y el lenguaje queda atado a sus accidentes. Reimplementar un lenguaje así exige imitar hasta sus errores, y por eso los lenguajes con vocación de durar escriben una especificación aparte. Standard ML se definió con reglas formales de inferencia, publicadas como *The Definition of Standard ML* (Milner, Tofte y Harper, 1990; revisada con MacQueen en 1997), y la especificación de WebAssembly incluye reglas formales de tipado y de reducción.

*Diagrama: **El lenguaje es la especificación; el intérprete es una implementación.** A la izquierda, Ceiba: un documento con gramática y reglas de inferencia del que derivan el intérprete en TypeScript de los laboratorios, la máquina CEK del capítulo 7 y el compilador del curso Compiladores. Las tres se someten a las mismas pruebas de conformidad, por ejemplo `primos.ceiba`, que debe dar la misma lista de diez primos. A la derecha, lo mismo para C: un estándar y tres implementaciones, con el comportamiento indefinido como zona en la que la especificación calla.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/01-un-lenguaje-es-un-acuerdo.html#01-diagrama-2))

**Definición 1.4** (implementación correcta). Una implementación $I$ de un lenguaje $L = (\mathsf{Syn}, \mathsf{Sem})$ es **correcta** (*conformant*) si, para todo programa $p \in \mathsf{Syn}$ cuyo significado $\mathsf{Sem}(p)$ está definido, $I$ produce exactamente ese significado. Cuando $\mathsf{Sem}(p)$ no está definido (comportamiento indefinido), la implementación puede hacer cualquier cosa.

Este curso va a hacer lo mismo con Ceiba. La especificación son las reglas del [capítulo 3](https://aaramirez.github.io/lenguajes-de-programacion/03-primer-interprete.html) en adelante, escritas como reglas de inferencia (como las de la [deducción natural](https://aaramirez.github.io/logica-simbolica/03-deduccion-natural.html) de Lógica simbólica). El intérprete en TypeScript de los laboratorios y el compilador de Compiladores serán dos implementaciones del mismo lenguaje, y la prueba de que ambas son correctas será que dan lo mismo sobre `primos.ceiba` y sobre una batería de programas. Ahí vive la utilidad de escribir la semántica con precisión.

> **En la práctica.** **Dónde vive la especificación hoy.** El *Language Server Protocol* (LSP, de Microsoft, 2016) permite que un solo servidor dé autocompletado y errores en cualquier editor, porque trabaja sobre las reglas del lenguaje y no sobre un intérprete concreto. Una especificación precisa es lo que permite que herramientas escritas por personas distintas coincidan.

## Historia en ideas: Fortran, Lisp, ALGOL 60, Simula, ML, Smalltalk, Haskell y Rust

Lo que importa de la historia de los lenguajes es qué idea quedó. Aquí van ocho lenguajes y la idea que cada uno puso en la caja de herramientas; casi todo el curso es el desarrollo formal de ellas.

**Fortran** (*Formula Translation*, 1957). Un equipo de IBM dirigido por John Backus entregó el primer compilador en 1957, con una apuesta práctica: que las fórmulas se tradujeran a código tan rápido como el que escribía a mano un especialista en ensamblador. Ganó, y de allí viene la idea de que el compilador es quien optimiza.

**Lisp** (1958 a 1960). John McCarthy, en el MIT, mostró en su artículo de 1960 que un intérprete de Lisp cabe en el propio Lisp. De Lisp vienen los programas como datos (que permitió las macros), la recursión habitual, las funciones como valores y el **recolector de basura** (*garbage collector*), que libera la memoria que ya nadie usa.

**ALGOL 60** (*Algorithmic Language*, 1960). Un comité internacional, con Peter Naur como editor del informe, escribió un lenguaje para publicar algoritmos. Su legado es la descripción de la sintaxis con BNF, los **bloques** con variables locales y el **alcance léxico** (*lexical scope*). C, Pascal y los lenguajes de llaves descienden de él.

**Simula** (Simula I, 1962 a 1965; Simula 67). Ole-Johan Dahl y Kristen Nygaard, en el Centro Noruego de Cómputo, inventaron las **clases** (*classes*), los **objetos** (*objects*) y la **herencia** (*inheritance*) mientras simulaban sistemas con muchos actores. Se retoma en el capítulo 14.

**ML** (*Meta Language*, desde 1973). Robin Milner lo diseñó en Edimburgo como metalenguaje del demostrador de teoremas LCF (*Logic for Computable Functions*). De ahí salen la **inferencia de tipos** (*type inference*: el verificador calcula los tipos sin que se escriban) y el **polimorfismo paramétrico** (*parametric polymorphism*: una función sirve para listas de cualquier tipo), que desarrollan los capítulos 10 y 11. La **coincidencia de patrones** (*pattern matching*) viene de NPL y Hope, lenguajes de Rod Burstall y su grupo en la misma Edimburgo (NPL, *New Programming Language*), y ML la adoptó. OCaml y F# son sus descendientes directos.

**Smalltalk** (Smalltalk-72, 1972; Smalltalk-80, 1980). Alan Kay, Dan Ingalls y Adele Goldberg lo desarrollaron en el centro de investigación de Xerox en Palo Alto (PARC, *Palo Alto Research Center*). Su idea es radical: todo es un objeto, y todo se hace enviando mensajes, hasta los números y las estructuras de control.

**Haskell** (comité formado en 1987; informe 1.0 en 1990). Un grupo de investigadores acordó un lenguaje funcional puro común, con **evaluación perezosa** (*lazy evaluation*: un argumento se evalúa solo si se necesita, tema del capítulo 8) y **clases de tipos** (*type classes*). Mostró que un lenguaje sin mutación libre es utilizable.

**Rust** (Graydon Hoare lo inició en 2006; Mozilla lo adoptó en 2009; versión 1.0 en 2015). Su idea es una respuesta al problema más viejo de C: gestionar la memoria sin recolector y sin errores. Lo logra con un sistema de **propiedad y préstamos** (*ownership and borrowing*) que el verificador comprueba al compilar. Se verá en el capítulo 12 y a fondo en el curso [Rust](https://aaramirez.github.io/rust/temario.html).

*Diagrama: **Ocho lenguajes, ocho ideas.** La línea del tiempo sigue el orden del temario, alternando tarjetas arriba y abajo. Cada tarjeta lleva el nombre, el año y la gente, la idea que perdura y el capítulo del curso que la retoma: Fortran (compiladores que compiten con el ensamblador), Lisp (programas como datos, recursión, recolector de basura), ALGOL 60 (BNF, bloques y alcance léxico), Simula 67 (clases, objetos y herencia), ML (tipos inferidos, polimorfismo y patrones), Smalltalk (todo es un objeto que recibe mensajes), Haskell (pereza, pureza y clases de tipos) y Rust (propiedad y préstamos).* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/01-un-lenguaje-es-un-acuerdo.html#01-diagrama-3))

Faltan C, Scheme y Prolog, que abrió la programación lógica de [Lógica simbólica](https://aaramirez.github.io/logica-simbolica/07-resolucion-y-unificacion.html). La lista no es un ranking.

## «The Next 700 Programming Languages» (Landin, 1966): pocas ideas, muchas combinaciones

En marzo de 1966, Peter Landin publicó en *Communications of the ACM* (la revista de la *Association for Computing Machinery*, la asociación profesional de computación) un artículo corto con un título provocador: «The Next 700 Programming Languages». Su tesis: casi todo lenguaje es, en parte, una forma de expresar unas cosas en términos de otras, y en parte un conjunto de cosas básicas dadas (números, caracteres, operaciones sobre ellos). Si se separan las dos partes, lo primero es una estructura común que sirve a todo el mundo y lo segundo es un parámetro.

Landin llamó a esa estructura común ISWIM (*If You See What I Mean*), «si ves lo que quiero decir»: no un lenguaje, sino una **familia** de lenguajes. Su núcleo consta de expresiones, funciones (de ahí el cálculo lambda, tema del capítulo 6), aplicación, y una forma cómoda de dar nombre a los valores: `let` y `where`. Cambiando el conjunto de datos primitivos, se obtiene un lenguaje distinto sin tocar el núcleo. El artículo trae la **regla del fuera de lado** (*off-side rule*: la sangría delimita los bloques, como en Python y Haskell), la insistencia en definir un lenguaje por su significado y no por su implementación (Landin había propuesto en 1964 la máquina SECD (*Stack, Environment, Control, Dump*: pila, entorno, control y volcado), antecesora de la CEK (*Control, Environment, Kontinuation*) del capítulo 7) y la expresión **azúcar sintáctica** (*syntactic sugar*), que él acuñó en 1964, para las formas de escribir que solo dan comodidad.

El diseño con núcleo más azúcar es exactamente el de Ceiba. El núcleo es pequeño; todo lo demás se traduce a él antes de interpretar. Algunos ejemplos que se verán en los capítulos 2 y 5:

| Se escribe (con azúcar) | Se traduce a (núcleo) |
|---|---|
| `let f x y = e` | `let f = fun x -> fun y -> e` |
| `fun x y -> e` | `fun x -> fun y -> e` |
| `[1, 2, 3]` | `1 :: 2 :: 3 :: []` |
| `if c then a else b` y `let` | constructores del núcleo |

No todo signo es azúcar: el `;` de la versión 0.8 es un constructor propio del núcleo, `Seq`, y se estudia en el capítulo 12. La ganancia es que toda demostración sobre Ceiba se hace sobre el núcleo y vale para el azúcar. La lección de Landin: unas pocas ideas (expresiones, funciones, nombres) combinadas dan casi todos los lenguajes, y el trabajo está en elegir las combinaciones.

> **Imagínalo así.** Piensa en un set de piezas de ensamblaje: con pocas formas de pieza se arman una casa, un barco o un robot. Los lenguajes son los modelos y el núcleo es el repertorio de piezas. Estudiar las piezas hace que un lenguaje nuevo se parezca más a uno viejo de lo que su sintaxis deja ver.

## Panorama de paradigmas y tipado: qué resuelve cada uno, antes de definirlos con precisión

Antes de definir los conceptos con reglas, un mapa en lenguaje cotidiano. Un **paradigma** (*paradigm*) es un estilo de organizar los programas.

| Paradigma | Un programa es… | Ejemplos | Qué resuelve |
|---|---|---|---|
| **Imperativo** (*imperative*) | una secuencia de órdenes que cambian un estado | Fortran, C, Go | control fino del hardware y de la memoria |
| **Funcional** (*functional*) | un conjunto de funciones y expresiones que se componen | Lisp, ML, Haskell | razonar sobre el programa como matemática |
| **Orientado a objetos** (*object-oriented*) | objetos que guardan estado y se envían mensajes | Simula, Smalltalk, Java | modelar entidades con estado y comportamiento |
| **Lógico** (*logic*) | hechos y reglas sobre los que se hacen consultas | Prolog | buscar soluciones declarando restricciones |

Casi ningún lenguaje actual es de un solo paradigma: Python, JavaScript, Rust y Kotlin mezclan estilos. Lo que cambia es qué es fácil y qué es difícil.

El **tipado** (*typing*) es otro eje, independiente del paradigma. Un **tipo** (*type*) es una clasificación de los valores («entero», «lista de cadenas», «función de entero a booleano»), y un sistema de tipos impide combinarlos sin sentido. Las preguntas que un diseñador debe responder son estas:

- **¿Cuándo se comprueban?** En **tipado estático** (*static typing*), antes de ejecutar, con un verificador (*type checker*): C, Java, Haskell, Rust. En **tipado dinámico** (*dynamic typing*), mientras corre: Python, JavaScript, Scheme. Hay un punto medio, el **tipado gradual** (*gradual typing*), donde se anota lo que se quiere comprobar (TypeScript, las pistas de tipo de Python).
- **¿Quién los escribe?** El programador los anota, o el verificador los **infiere** (*type inference*) del uso. Haskell y OCaml infieren casi todo; Java pide anotar, aunque hoy infiere variables locales con `var`.
- **¿Qué tan estricto es el lenguaje con las conversiones?** «Tipado fuerte» y «débil» no tienen una definición única: JavaScript acepta `"7" % 2` y da 1; Python rechaza `"7" + 2`. Conviene describir el comportamiento concreto.
- **¿Cuándo dos tipos son iguales?** Por nombre (**nominal**) o por forma (**estructural**). Es el tema del capítulo 11, y la práctica de TypeScript está en [su curso](https://aaramirez.github.io/typescript/04-tipado-estructural.html).

*Diagrama: **Estilo y tipado, en una tabla.** Tres columnas por el tipado (dinámico, estático con anotaciones, estático con inferencia) y cuatro filas por el estilo dominante (imperativo, funcional, objetos, lógico). Cada celda lista lenguajes representativos: Python y Bash; C y Go; Rust, en lo imperativo. Scheme, Clojure y Elixir; Haskell, OCaml y Ceiba, en lo funcional. Smalltalk, Ruby y JavaScript; Java y C#; Kotlin, Scala y TypeScript, en lo de objetos. Prolog, en lo lógico. Las celdas son tendencias, no reglas.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/01-un-lenguaje-es-un-acuerdo.html#01-diagrama-4))

> **Laboratorio interactivo: El mismo programa en cinco lenguajes y en Ceiba: marca qué decisión de diseño cambia en cada uno**
>
> Elige un lenguaje (C, Python, JavaScript, Haskell, Rust o Ceiba) y una decisión de diseño (tipos, evaluación, memoria, mutación, abstracción o sintaxis). Las líneas del programa que muestran esa decisión se resaltan, la lectura explica qué se decidió y la tabla compara los seis lenguajes en la misma columna. Con «Ocultar la tabla y adivinar», las celdas quedan en blanco: mira el código, decide y toca la celda para comprobarlo.
>
> Elige un lenguaje y una decisión de diseño: las líneas resaltadas son donde el código la muestra, y la lectura explica qué se decidió. La tabla compara los seis lenguajes en la misma decisión (columna en naranja). Con «Ocultar la tabla y adivinar» las celdas quedan en blanco: antes de tocar una, mira el código de ese lenguaje y adivina qué decisión tomó; al tocarla se revela. Fíjate en que ningún lenguaje cambia el resultado, y que cada uno cambia varias decisiones a la vez: eso es lo que un lenguaje es, un conjunto de decisiones.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/01-un-lenguaje-es-un-acuerdo.html#01-lab-2

Las etiquetas de la tabla son tendencias con excepciones, y ningún paradigma ni sistema de tipos es «el correcto»: son compromisos. «¿Tipado estático o dinámico?» se vuelve concreta al preguntar qué errores se quieren atrapar, y cuándo.

### Práctica (en la terminal): Tipado dinámico y listas perezosas en Python

Vas a ver dos decisiones de diseño de la tabla en un solo programa: que los tipos se comprueban al ejecutar y que `filter` es perezoso en Python 3. Necesitas Python 3.10 o más reciente.

1. Guarda este programa como `primos.py`:

```
def es_primo(n):
    if n < 2:
        return False
    d = 2
    while d * d <= n:
        if n % d == 0:
            return False
        d += 1
    return True

print(filter(es_primo, range(1, 31)))
print(list(filter(es_primo, range(1, 31))))
print(es_primo("7"))
```

2. Ejecútalo:

```
# Windows (PowerShell)
python primos.py

# macOS y Linux
python3 primos.py
```

3. Quita la última línea. Después cambia `list(filter(...))` por `sum(filter(es_primo, range(1, 31)))`.

**Qué observar:** la primera línea imprime algo como `<filter object at 0x…>`: `filter` no calculó nada todavía, devolvió un iterador perezoso, y `list` es quien lo consume y da `[2, 3, 5, 7, 11, 13, 17, 19, 23, 29]`. La tercera línea no falla al «compilar», porque en Python no hay verificación de tipos previa: falla al ejecutar, en la comparación `n < 2`, con un `TypeError` que dice que no se puede comparar una cadena con un entero. Con `sum`, el resultado es 129, la suma de los diez primos. La misma decisión que hace cómodo escribir `es_primo` sin anotaciones deja pasar el error hasta ejecutar.

## Ceiba: el lenguaje que se diseña en este curso y se compila en Compiladores

**Ceiba** (por el árbol tropical de tronco amplio y copa abierta) es el lenguaje del curso. Es de la familia ML, la misma de OCaml, F# y Standard ML, por una razón pedagógica: es el que mejor se lleva con las reglas de inferencia, los tipos inferidos y los intérpretes pequeños. Sus principios son cinco.

1. **Todo es una expresión.** No hay instrucciones: `let`, `if` y `match` producen un valor. Un programa es una expresión, y la ejecución es su evaluación.
2. **Pequeño y por capas.** El lenguaje crece una pieza por capítulo (la tabla de abajo), y cada capítulo usa solo lo que ya existe en su versión.
3. **Estricto por defecto.** Los argumentos se evalúan antes de la llamada, y de izquierda a derecha. En el capítulo 8 se agrega un modo perezoso.
4. **Estáticamente tipado, con inferencia.** Desde la versión 0.6 (capítulo 10), el verificador de Hindley-Milner (*Hindley-Milner type inference*, el algoritmo de inferencia de Roger Hindley y Robin Milner) calcula los tipos sin anotaciones.
5. **Inmutable salvo que se pida lo contrario.** La mutación existe, pero solo con `ref` (versión 0.8), de modo que se vea.

Las palabras reservadas están en inglés, como en OCaml (`let`, `fun`, `if`, `match`), y los nombres de los programas del curso en español con guion bajo (`es_primo`, `sin_divisor`). Los comentarios empiezan con `--` y llegan hasta el final de la línea. Un archivo es una sucesión de declaraciones (`let`, `let rec`, `type`) seguida de una expresión final, que es el valor del programa. Tres líneas dan una idea de la forma:

```
let doble x = x * 2
let cuadrado x = x * x
cuadrado (doble 3)   -- 36
```

Ceiba crece por versiones, una por capítulo. La tabla es el plan del curso, y la figura la dibuja.

| Versión | Capítulo | Agrega |  |  |
|---|---|---|---|---|
| 0.1 | 3 | enteros, `true`/`false`, `+ - * / %`, comparaciones, `&&`, `\ | \ | `, `not`, `-` unario, `if … then … else …` |
| 0.2 | 4 | `let x = e in e`, variables |  |  |
| 0.3 | 5 | `fun x -> e`, aplicación por yuxtaposición, `let rec`, listas, declaraciones de nivel superior |  |  |
| 0.4 | 8 | modo perezoso del intérprete |  |  |
| 0.5 | 9 | verificador de tipos simples con anotaciones |  |  |
| 0.6 | 10 | inferencia de Hindley-Milner |  |  |
| 0.7 | 11 | `type`, constructores, tuplas, `match`, registros |  |  |
| 0.8 | 12 | `unit`, `ref`, `!`, `:=`, `;`, cadenas, `effect`, `perform`, `handle` |  |  |
| 0.9 | 13 | `callcc`, generadores, `spawn`, canales |  |  |
| 1.0 | 14 | objetos como registros de clausuras, módulos, interfaces, macros |  |  |

Los capítulos 6 y 7 no agregan sintaxis: reescriben el núcleo de Ceiba como cálculo lambda y como máquina abstracta.

*Diagrama: **El recorrido de un programa y las diez versiones de Ceiba.** Arriba, un programa pasa por el analizador (capítulo 2), que construye el árbol; el verificador de tipos (capítulos 9 y 10), que calcula el tipo; y el evaluador (capítulos 3 y 7), que recorre el árbol y da el valor. Abajo, las versiones 0.1 a 1.0, cada una con el capítulo que la agrega y las piezas nuevas, coloreadas por parte del curso: el núcleo en azul, la evaluación en morado, los tipos en verde y los efectos, el control y la estructura en rosa.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/01-un-lenguaje-es-un-acuerdo.html#01-diagrama-5))

El sentido de Ceiba es doble. Para este curso es el sujeto de estudio: cada propiedad que se demuestra (que la evaluación es determinista, que lo bien tipado no se atasca) se demuestra de un lenguaje real. Para el curso [Compiladores](https://aaramirez.github.io/compiladores/temario.html), es la especificación que se compila: allí se escribirán el analizador léxico y sintáctico, la inferencia eficiente, la conversión de clausuras y el recolector de basura de Ceiba. El capítulo 14 cierra con la especificación completa de la versión 1.0, para que esa tarea parta de un documento.

## `primos.ceiba`: el programa que acompaña al curso

Un lenguaje se entiende con un programa. El de este curso filtra los números primos de una lista, y se usará en cada capítulo para estrenar una pieza nueva. Esta es la versión 0.3 (capítulos 5 a 10), la primera con funciones y listas:

```
-- primos.ceiba, versión 0.3
let rec filter p xs =
  if es_vacia xs then []
  else if p (cabeza xs) then cabeza xs :: filter p (cola xs)
  else filter p (cola xs)

let rec rango a b =
  if a > b then [] else a :: rango (a + 1) b

let es_primo n =
  let rec sin_divisor d =
    if d * d > n then true
    else if n % d == 0 then false
    else sin_divisor (d + 1)
  in n >= 2 && sin_divisor 2

filter es_primo (rango 1 30)
```

Cada pieza responde a una pregunta de diseño que el curso retoma. `filter` recibe una **función como argumento**: es una función de orden superior (*higher-order function*), y exige que las funciones sean valores (capítulo 5). `rango a b` construye una lista por recursión. `es_primo` define una función auxiliar con `let rec` dentro de otra, que usa el `n` de la exterior: eso es una **clausura** (*closure*), un código que se lleva consigo el entorno donde nació (capítulos 4 y 5). Y `n >= 2 && sin_divisor 2` usa `&&` en **cortocircuito** (*short-circuit evaluation*): si `n >= 2` es falso, `sin_divisor` ni se llama. La última línea es el valor del programa.

A partir del capítulo 11, el mismo programa se escribe con `match`, que reemplaza las tres preguntas de `es_vacia`, `cabeza` y `cola` por un patrón:

```
-- primos.ceiba, versión 1.0
let rec filter p xs =
  match xs with
  | [] -> []
  | x :: resto -> if p x then x :: filter p resto else filter p resto
```

El resto del programa no cambia. El resultado es `[2, 3, 5, 7, 11, 13, 17, 19, 23, 29]`: diez primos. Contar el trabajo da cifras que el curso usará para comprobar que dos implementaciones coinciden. Con `&&` en cortocircuito, la ejecución hace 31 llamadas a `filter` (una por cada elemento de una lista de 30, más la de la lista vacía), 31 a `rango`, 30 a `es_primo` y **55** a `sin_divisor`. Esa cifra sale de que `sin_divisor` no se llama con $n = 1$, se llama una vez con los pares y varias con los primos: el 29 la llama cinco veces, con $d$ de 2 a 6. El verificador del capítulo 10 infiere sin una anotación: `filter : ('a -> bool) -> 'a list -> 'a list`, `rango : int -> int -> int list`, `es_primo : int -> bool`, y el programa entero, `int list`.

| Capítulo | Qué se hace con `primos.ceiba` |
|---|---|
| 2 | se dibuja su árbol sintáctico |
| 3 y 4 | se evalúan por separado sus piezas (`n % d == 0` y el `if` en el 3, los `let` y el entorno en el 4); el laboratorio del 4 la deja correr como anticipo |
| 5 | se evalúa completa, siguiendo cada llamada a `filter` y la clausura que recibe |
| 6 y 7 | se traduce a cálculo lambda y se ejecuta en la máquina CEK |
| 8 | se pide la lista de *todos* los primos en modo perezoso |
| 9 y 10 | se verifican los tipos y se infieren sin anotaciones |
| 11 en adelante | se reescribe con `match`; cada efecto o control nuevo se prueba sobre él |

> **Laboratorio interactivo: El REPL de Ceiba terminado: escribe expresiones y mira el árbol, el tipo y el valor, para ver a dónde se llega**
>
> Un **REPL** (*read-eval-print loop*: leer, evaluar, imprimir) es un intérprete interactivo. El de abajo es el de Ceiba 1.0, el lenguaje completo, que no vas a entender entero todavía: sirve para ver a dónde se llega. Empieza con `primos.ceiba` y mira el árbol de 80 nodos y el tipo `int list`. Después prueba `1 - 2 - 3` y `1 - 2 * 3 - 4`, y pregunta por qué el árbol tiene esa forma. Escribe `if 1 then 2 else 3` y mira qué etapa lo rechaza.
>
> Cambia el programa y mira las tres etapas: sintaxis, tipos y evaluación. Prueba «1 - 2 - 3» y «1 - 2 * 3 - 4» y cuenta cómo cambia el árbol; escribe «if 1 then 2 else 3» y mira que el verificador lo rechaza antes de ejecutar nada; sube y baja la profundidad para plegar un árbol grande. Este intérprete es el de Ceiba 1.0, el que se construye capítulo a capítulo: lo que aún no entiendas (tipos, efectos, módulos) lo harás en los capítulos que siguen. Sus límites: no tiene el modo perezoso del capítulo 8, la concurrencia es cooperativa (un proceso corre hasta que espera en un canal) y los procesos que quedan pendientes cuando termina el programa no llegan a correr.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/01-un-lenguaje-es-un-acuerdo.html#01-lab-1

> **Un caso real.** **Un lenguaje para cada trabajo.** Un banco mediano de la región tiene programas en varios lenguajes a la vez: scripts de Python que concilian archivos de pagos, un servicio en Go que atiende la banca en línea y páginas en TypeScript para la gestión de clientes. El equipo no discute cuál es «el mejor»: elige según qué errores le cuesta más cometer. Donde un error de tipo en producción significa un cobro duplicado, prefiere lenguajes de tipado estático; donde importa escribir y cambiar rápido, prefiere los dinámicos. Es la tabla de este capítulo aplicada a un presupuesto.

### Práctica (en el navegador): El mismo `primos.ceiba` en OCaml, un pariente cercano de Ceiba

Vas a ejecutar el programa de este capítulo en el *playground* público de OCaml y comparar los tipos que infiere con los de Ceiba. No hace falta registrarse.

1. Abre [ocaml.org/play](https://ocaml.org/play).
2. Borra el contenido y pega este programa:

```
let rec filter p xs =
  match xs with
  | [] -> []
  | x :: resto -> if p x then x :: filter p resto else filter p resto

let rec rango a b =
  if a > b then [] else a :: rango (a + 1) b

let es_primo n =
  let rec sin_divisor d =
    if d * d > n then true
    else if n mod d = 0 then false
    else sin_divisor (d + 1)
  in n >= 2 && sin_divisor 2

let () = List.iter (Printf.printf "%d ") (filter es_primo (rango 1 30))
```

3. Ejecútalo con el botón de correr y mira la salida. Si el panel muestra además las firmas (`val filter : …`), compáralas con las de abajo; si no, escribe después del programa `let _ = filter` y busca el tipo en el mensaje.
4. Cambia `d * d > n` por `d >= n` y vuelve a ejecutar: el resultado debe ser el mismo, pero hay más trabajo.

**Qué observar:** la salida es `2 3 5 7 11 13 17 19 23 29`. Los tipos que OCaml infiere, `('a -> bool) -> 'a list -> 'a list` para `filter`, `int -> int -> int list` para `rango` y `int -> bool` para `es_primo`, son los mismos que el capítulo 10 calculará para Ceiba, sin una sola anotación en el código. Solo cambia la escritura: `mod` en vez de `%` y `=` en vez de `==`. El cambio del paso 4 mantiene el resultado, porque `d * d > n` es solo una cota para parar antes y `d >= n` también para: la semántica, lo que el programa significa, no cambia, y sí cambia el costo. Con `d > n` el resultado sería otro: como `n mod n` vale 0, todo `n >= 2` parecería compuesto y la lista saldría vacía.

## Ejercicios

**Ejercicio 1.1** ★☆☆. Clasifica cada error de Ceiba según la etapa que lo detecta (sintaxis, semántica estática o ejecución): (a) `1 +`, (b) `1 + true`, (c) `1 / 0`, (d) `let x = 1 in y`, (e) `if true then 1`.

**Pista.** Pregunta, para cada texto: ¿llega a ser un árbol? Si llega, ¿se puede decidir mirando solo el árbol, sin calcular? Si no, ¿qué hace falta calcular?

**Solución.** (a) sintaxis: falta el segundo operando y no hay árbol. (b) semántica estática: el árbol existe, pero el verificador de tipos ve que `+` pide enteros y `true` es booleano. (c) ejecución: el árbol y los tipos están bien, y el error aparece al evaluar la división, porque el divisor vale 0. (d) semántica estática: el árbol existe pero la variable `y` no está ligada; el REPL lo detecta antes de ejecutar. (e) sintaxis: en Ceiba un `if` siempre lleva `else`, así que el texto no es un programa válido.

**Ejercicio 1.2** ★☆☆. Con la gramática $e ::= n \mid e + e \mid e * e$, define $\mathsf{hojas}(e)$, el número de números que aparecen en $e$, por recursión estructural, y calcúlalo para `1 + 2 * 3`.

**Pista.** Una expresión formada con un número tiene una hoja. Una formada con dos subexpresiones tiene las hojas de las dos.

**Solución.** $\mathsf{hojas}(n) = 1$ y $\mathsf{hojas}(e_1 \circ e_2) = \mathsf{hojas}(e_1) + \mathsf{hojas}(e_2)$ para $\circ \in \{+, *\}$. Para `1 + 2 * 3`: $\mathsf{hojas} = 1 + (1 + 1) = 3$.

**Ejercicio 1.3** ★★☆. Demuestra por inducción estructural que $\mathsf{tam}(e) = 2\,\mathsf{hojas}(e) - 1$ para toda expresión $e$.

**Pista.** El caso base es un número. En el paso inductivo, suma las hipótesis de las dos subexpresiones y suma 1 por el nodo nuevo.

**Solución.** Si $e = n$: $\mathsf{tam}(e) = 1$ y $2 \cdot 1 - 1 = 1$. Si $e = e_1 \circ e_2$ y vale la hipótesis para $e_1$ y $e_2$: $\mathsf{tam}(e) = \mathsf{tam}(e_1) + \mathsf{tam}(e_2) + 1 = (2h_1 - 1) + (2h_2 - 1) + 1 = 2(h_1 + h_2) - 1 = 2\,\mathsf{hojas}(e) - 1$. Con `1 + 2 * 3` se comprueba: $\mathsf{tam} = 5 = 2 \cdot 3 - 1$. De paso, esto da otra demostración de la proposición [Proposición 1.3](https://aaramirez.github.io/lenguajes-de-programacion/01-un-lenguaje-es-un-acuerdo.html#c1-tam-impar): $2h - 1$ es impar.

**Ejercicio 1.4** ★★☆. Un estudiante dice: «mi programa en C hace `x + 1 > x` con un `int x` y, compilado con optimización, el compilador decide que siempre es verdadero; con `x = INT_MAX` yo esperaba falso, así que el compilador tiene un error». ¿Tiene razón? Responde con la definición de implementación correcta.

**Pista.** ¿Está definido el significado de `INT_MAX + 1` en el estándar?

**Solución.** No tiene razón. El estándar de C declara indefinido el desbordamiento de un `int` con signo, de modo que $\mathsf{Sem}(p)$ no está definido para ese programa con $x = \mathtt{INT\_MAX}$. Por la definición [Definición 1.4](https://aaramirez.github.io/lenguajes-de-programacion/01-un-lenguaje-es-un-acuerdo.html#c1-def-correcta), cuando el significado no está definido la implementación puede hacer cualquier cosa, incluida la de suponer que `x + 1 > x`. El error está en el programa, que dejó el acuerdo, no en el compilador.

**Ejercicio 1.5** ★★☆. Traduce al núcleo de Ceiba (solo `fun`, `let … in` y aplicación de un argumento) el programa `let suma x y = x + y in suma 1 2` y la función `fun x y z -> e`. Después, aplica la traducción a `[1, 2]`.

**Pista**

`let f x y = e` equivale a `let f = fun x -> fun y -> e`, y una función de tres parámetros es una `Fun` dentro de otra dentro de otra.

**Solución**

`let suma = fun x -> fun y -> x + y in (suma 1) 2`, donde la aplicación `suma 1 2` se lee `(suma 1) 2`. La función `fun x y z -> e` se traduce a `fun x -> fun y -> fun z -> e`. Y `[1, 2]` se traduce a `1 :: 2 :: []`, es decir, `Cons(1, Cons(2, Nil))` en la sintaxis abstracta. Cada forma con azúcar se reduce al núcleo, y por eso las demostraciones se hacen solo sobre él. El `;` de la versión 0.8 no entra en esta cuenta: no es azúcar, sino un constructor propio, `Seq`.

**Ejercicio 1.6** ★★★. Considera dos implementaciones del lenguaje de expresiones aritméticas, $I_1$ que evalúa los operandos de izquierda a derecha y $I_2$ de derecha a izquierda. (a) Demuestra que dan el mismo valor para toda expresión de la gramática del capítulo. (b) Agrega una expresión `escribir(n)` que imprime $n$ y vale $n$: muestra un programa donde $I_1$ e $I_2$ se distinguen y di qué debe hacer la especificación.

**Pista.** Para (a), demuestra por inducción que ambas calculan $\mathsf{val}(e)$. Para (b), mira el orden de las impresiones.

**Solución.** (a) Sea $I_k(e)$ el resultado. Por inducción estructural: $I_k(n) = n = \mathsf{val}(n)$. Si $e = e_1 + e_2$, las dos implementaciones evalúan $e_1$ y $e_2$, cada una en su orden, y por hipótesis inductiva obtienen $\mathsf{val}(e_1)$ y $\mathsf{val}(e_2)$ sin importar el orden, porque evaluar una subexpresión no modifica nada que la otra lea. Suman: $\mathsf{val}(e_1) + \mathsf{val}(e_2) = \mathsf{val}(e)$. El caso del producto es igual. (b) La expresión `escribir(1) + escribir(2)` vale 3 en ambas, pero $I_1$ imprime `1` y luego `2`, e $I_2$ imprime `2` y luego `1`. Con efectos, el orden de evaluación pasa a ser parte del significado y la especificación tiene que fijarlo (como hace Ceiba: de izquierda a derecha) o declararlo **no especificado** (*unspecified*: cada implementación elige un orden, como hace C con los argumentos de una llamada; no es comportamiento indefinido, porque el programa sigue teniendo significado).

## La idea clave

Un lenguaje de programación es un acuerdo con tres planos: la sintaxis dice qué se puede escribir, la semántica qué significa y la pragmática cómo se usa bien. El lenguaje es su especificación, no su intérprete: puede haber muchas implementaciones, cada una correcta si da el significado que la especificación define, y lo que la especificación calla es comportamiento indefinido. Landin propuso entender los lenguajes como una familia: un núcleo pequeño más azúcar sintáctica. Los paradigmas y los sistemas de tipos son ejes independientes de decisión. Ceiba, el lenguaje de este curso, es un núcleo de la familia ML que crece una pieza por capítulo hasta la versión 1.0, y `primos.ceiba` es el programa que lo acompaña.

## Pruébate

### Pruébate

- **¿Qué estudian la sintaxis, la semántica y la pragmática?**
  Respuesta: La sintaxis, qué textos son programas válidos; la semántica, qué significa cada programa válido; la pragmática, cómo se usa el lenguaje en la práctica (estilo, convenciones, herramientas).
- **¿Por qué `1 + true` está «bien escrito» pero no es un programa válido en Ceiba?**
  Respuesta: Tiene un árbol sintáctico correcto, pero el verificador de tipos lo rechaza porque `+` pide enteros: es un error de semántica estática, que se detecta antes de ejecutar.
- **¿Qué diferencia hay entre una especificación y una implementación?**
  Respuesta: La especificación define qué debe hacer cualquier implementación y puede ser un documento o reglas formales; una implementación es un programa concreto (un intérprete o un compilador) que intenta cumplirla.
- **¿Qué significa que el desbordamiento de un `int` con signo sea comportamiento indefinido en C?**
  Respuesta: Que el estándar no promete ningún resultado: el compilador puede suponer que no ocurre y optimizar.
- **¿Qué aportó Landin con ISWIM?**
  Respuesta: La idea de una familia de lenguajes: un núcleo común (expresiones, funciones, `let`) parametrizado por los datos primitivos, más azúcar sintáctica.
- **¿Cuántas llamadas a `sin_divisor` hace `primos.ceiba` con el rango de 1 a 30?**
  Respuesta: 55, con `&&` en cortocircuito; el 29 la llama cinco veces y el 1 ninguna.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el estándar de C sobre el orden de evaluación de los argumentos de una función, y qué es un «punto de secuencia»?
   Pista: busca «C sequence points unspecified order of evaluation».
2. ¿Cómo y por qué se creó el lenguaje Rust dentro de Mozilla, y qué problema de Firefox buscaba resolver?
   Pista: busca «Rust Graydon Hoare Mozilla Servo history».
3. ¿Qué es test262 y cómo se usa para comprobar que un motor de JavaScript cumple el estándar ECMA-262?
   Pista: busca «test262 ECMAScript conformance tests».
4. ¿Qué es el tipado gradual y qué garantías da un lenguaje como TypeScript sobre las partes sin anotar?
   Pista: busca «gradual typing Siek Taha».
5. ¿Qué diferencia hay entre un lenguaje compilado, uno interpretado y uno que usa una máquina virtual con compilación justo a tiempo (JIT, *just-in-time*)?
   Pista: busca «JIT compilation virtual machine bytecode interpreter».

## Para saber más

### Para saber más

- [The Next 700 Programming Languages](https://www.cs.cmu.edu/~crary/819-f09/Landin66.pdf) · el artículo de Landin (1966), en inglés
- [Programming Languages: Application and Interpretation](https://www.plai.org/) · el libro libre de Krishnamurthi, en inglés
- [Types and Programming Languages](https://www.cis.upenn.edu/~bcpierce/tapl/) · la ficha del libro de Pierce, con material de apoyo, en inglés
- [Practical Foundations for Programming Languages](https://www.cs.cmu.edu/~rwh/pfpl/) · el libro de Harper, con borradores, en inglés
- [Essentials of Programming Languages](https://eopl3.com/) · el libro de Friedman y Wand, en inglés
- [Structure and Interpretation of Computer Programs](https://mitp-content-server.mit.edu/books/content/sectbyfn/books_pres_0/6515/sicp.zip/index.html) · el libro de Abelson y Sussman, en línea, en inglés
- [Lenguaje de programación](https://es.wikipedia.org/wiki/Lenguaje_de_programaci%C3%B3n) · la entrada en castellano
- [Especificación de WebAssembly](https://webassembly.github.io/spec/) · un lenguaje real con reglas formales de tipado y reducción, en inglés
