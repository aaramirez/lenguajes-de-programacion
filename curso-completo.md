# Lenguajes de programación

> Cómo se diseña y se define un lenguaje: sintaxis, alcance, cálculo lambda, semántica operacional y denotacional, sistemas de tipos con inferencia de Hindley-Milner, continuaciones, efectos, objetos y macros, construyendo con un intérprete un lenguaje pequeño propio, Ceiba.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/lenguajes-de-programacion/

---

# Tabla de contenido

*Los 14 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lenguajes-de-programacion/temario.html.

El material de Computación está en proceso de curado: puede tener errores.

## Parte 1 · Qué es un lenguaje

Un lenguaje es una sintaxis más un significado. Aquí nace Ceiba como una calculadora con árbol sintáctico y su primer intérprete.

### 01. Un lenguaje es un acuerdo: sintaxis, semántica y pragmática

Qué define a un lenguaje, por qué hay tantos y el plan para diseñar Ceiba desde cero.

- Sintaxis, semántica y pragmática: qué se escribe, qué significa y cómo se usa
- Especificación e implementación: el lenguaje no es su intérprete
- Historia en ideas: Fortran, Lisp, ALGOL 60, Simula, ML, Smalltalk, Haskell y Rust
- «The Next 700 Programming Languages» (Landin, 1966): pocas ideas, muchas combinaciones
- Panorama de paradigmas y tipado: qué resuelve cada uno, antes de definirlos con precisión
- Ceiba: el lenguaje que se diseña en este curso y se compila en Compiladores
- `primos.ceiba`: el programa que acompaña al curso

**Laboratorios**

- El REPL de Ceiba terminado: escribe expresiones y mira el árbol, el tipo y el valor, para ver a dónde se llega
- El mismo programa en cinco lenguajes y en Ceiba: marca qué decisión de diseño cambia en cada uno

**La idea clave:** Un lenguaje se define por su sintaxis y su semántica; el intérprete y el compilador son solo implementaciones.

### 02. Sintaxis concreta y abstracta

Gramáticas en BNF, ambigüedad, precedencia y el árbol de sintaxis abstracta que usa todo el curso.

- Del texto al árbol: la sintaxis concreta y la abstracta
- BNF y EBNF: escribir la gramática de Ceiba
- Ambigüedad: `1 - 2 - 3` y el `else` colgante
- Precedencia y asociatividad
- El árbol de sintaxis abstracta como tipo de datos algebraico
- Azúcar sintáctica: lo que se traduce antes de interpretar
- Las gramáticas libres de contexto están en Teoría de la computación; cómo se construye un analizador, en Compiladores

**Laboratorios**

- Escribe una expresión de Ceiba y mira su árbol sintáctico abstracto dibujado al lado
- Cambia la asociatividad y la precedencia de los operadores en la gramática y mira cómo cambia el árbol de `1 - 2 * 3 - 4`

**La idea clave:** Se razona sobre árboles, no sobre texto: la sintaxis abstracta es el objeto de estudio de todo lo que sigue.

### 03. El primer intérprete: evaluar por recursión estructural

Ceiba como calculadora: valores, un evaluador recursivo y la semántica de paso grande escrita como reglas.

- Valores y expresiones: lo que se calcula y lo que ya está calculado
- Un evaluador por recursión estructural sobre el árbol
- Booleanos, condicionales y errores en tiempo de ejecución
- Reglas de inferencia: la semántica de paso grande (natural)
- Derivaciones: la evaluación como un árbol de pruebas
- Demostrar por inducción estructural que la evaluación es determinista

**Laboratorios**

- Evalúa una expresión de Ceiba paso a paso y mira el árbol de derivación que se construye regla por regla
- Agrega un operador nuevo a Ceiba (su regla y su caso en el intérprete) y pruébalo en vivo

**La idea clave:** Un intérprete es una función recursiva sobre el árbol, y cada caso es una regla de la semántica.

## Parte 2 · Nombres, funciones y significado

Ceiba gana variables, funciones y recursión. Con eso aparecen las preguntas centrales: qué significa un nombre, qué es una función y en qué orden se evalúa.

### 04. Ligaduras, entornos y alcance

`let`, variables libres y ligadas, sustitución y entornos, y la diferencia entre alcance estático y dinámico.

- `let` en Ceiba: ligar un nombre a un valor
- Variables libres y ligadas
- Sustitución y la captura de variables
- Entornos: sustituir de manera perezosa
- Alcance estático (léxico) y alcance dinámico: Lisp antiguo, Emacs Lisp y Perl
- Ocultamiento de nombres e índices de De Bruijn

**Laboratorios**

- Diagrama de entornos: ejecuta un programa de Ceiba y mira cómo se apilan y encadenan los marcos
- Un interruptor entre alcance estático y dinámico: el mismo programa da dos resultados distintos

**La idea clave:** El alcance estático permite saber a qué se refiere un nombre leyendo el código, sin ejecutarlo.

### 05. Funciones de primera clase y clausuras

Funciones como valores, clausuras que recuerdan su entorno, recursión y funciones de orden superior.

- Funciones como valores: pasarlas, devolverlas y guardarlas
- La clausura: código más el entorno donde nació
- Recursión: `letrec` y el entorno circular
- Funciones de orden superior: `map`, `filter` y `fold` escritas en Ceiba
- `primos.ceiba` con `filter` y una clausura
- El problema de los *funarg*: por qué las clausuras obligan a guardar entornos en el montículo

**Laboratorios**

- Crea un contador con una clausura y mira el entorno que captura, vivo después de que la función terminó
- `primos.ceiba` en el intérprete: sigue cada llamada a `filter` y la clausura que recibe

**La idea clave:** Una clausura es código más entorno: así una función lleva consigo los nombres que usaba.

### 06. El cálculo lambda

Tres reglas que bastan para computar todo: reducción β, codificaciones de Church y el teorema de Church-Rosser.

- Alonzo Church (1936): variables, abstracción y aplicación
- Conversión α y reducción β
- Formas normales y términos que no terminan: Ω
- Codificaciones de Church: booleanos, números y pares hechos con funciones
- Recursión sin nombres: el combinador Y
- El teorema de Church-Rosser: la confluencia, con la demostración por reducción paralela
- Ceiba como cálculo lambda con azúcar

**Laboratorios**

- Un reductor de cálculo lambda: elige qué redex reducir y mira cómo el término cambia paso a paso
- Aritmética de Church: suma y multiplica números escritos como funciones y mira la reducción completa

**La idea clave:** Todo lenguaje funcional es cálculo lambda más azúcar: las tres reglas bastan para computar.

### 07. Semántica formal: operacional, denotacional y axiomática

Tres maneras de decir con precisión qué significa un programa, y cuándo conviene cada una.

- Semántica de paso pequeño (estructural, Plotkin 1981) frente a la de paso grande
- Máquinas abstractas: la máquina CEK que ejecuta Ceiba
- Semántica denotacional (Scott y Strachey): el significado como función matemática
- Recursión como punto fijo: el teorema de Kleene y las aproximaciones sucesivas
- Semántica axiomática: tripletas de Hoare en una línea (la verificación está en Lógica simbólica)
- Equivalencia de programas y equivalencia observacional

**Laboratorios**

- La máquina CEK: ejecuta `primos.ceiba` y mira el control, el entorno y la continuación en cada paso
- El factorial como punto fijo: mira cómo cada aproximación define un valor más del factorial

**La idea clave:** Dar semántica formal es la forma de saber si dos implementaciones del mismo lenguaje son correctas.

### 08. Estrategias de evaluación: estricta y perezosa

Paso por valor, por nombre y por necesidad, *thunks* y listas infinitas.

- Cuándo se evalúa un argumento: paso por valor, por nombre y por necesidad
- Orden aplicativo y orden normal en el cálculo lambda
- *Thunks* y memorización: cómo se implementa la pereza
- Estructuras infinitas: la lista de todos los primos en Ceiba perezoso
- El costo de la pereza: fugas de espacio y efectos que no se sabe cuándo ocurren
- Lenguajes estrictos con pereza opcional y lenguajes perezosos (Haskell)

**Laboratorios**

- Cambia la estrategia del intérprete de Ceiba y cuenta cuántas veces se evalúa cada argumento
- Pide los primeros *n* primos de una lista infinita y mira qué *thunks* se fuerzan y cuáles quedan sin evaluar

**La idea clave:** La estrategia de evaluación cambia qué programas terminan, no lo que calculan los que terminan.

## Parte 3 · Tipos

Un sistema de tipos es una demostración ligera que acompaña al programa. Ceiba gana un verificador de tipos, polimorfismo e inferencia.

### 09. Sistemas de tipos: reglas y seguridad

Reglas de tipado, el cálculo lambda simplemente tipado y la demostración de que los programas bien tipados no se atascan.

- Qué es un error de tipo: el programa que se atasca
- Juicios y reglas de tipado
- El cálculo lambda simplemente tipado y su verificador para Ceiba
- Seguridad de tipos: progreso y preservación, con la demostración completa
- Lo que se gana y lo que se pierde: programas correctos que el verificador rechaza
- Normalización fuerte y la correspondencia de Curry-Howard: tipos como proposiciones

**Laboratorios**

- Escribe un programa de Ceiba y mira el árbol de derivación de tipos; en el que no tipa, mira en qué regla falla
- Ejecuta un programa mal tipado sin el verificador y mira en qué paso se atasca

**La idea clave:** Bien tipado no se atasca: progreso y preservación son el contrato de cualquier sistema de tipos.

### 10. Polimorfismo e inferencia de Hindley-Milner

Tipos genéricos sin anotaciones: unificación, el algoritmo W y el polimorfismo de `let`.

- Polimorfismo paramétrico: un `map` para todos los tipos
- Sistema F en una sección: polimorfismo explícito
- Variables de tipo y restricciones
- Unificación (Robinson, 1965) y la comprobación de ocurrencia
- El algoritmo W de Damas y Milner y el tipo principal
- Polimorfismo de `let` y la generalización
- Dónde se usa: ML, OCaml, Haskell, Rust y la inferencia local de TypeScript

**Laboratorios**

- Unificación paso a paso: dos tipos con variables y la sustitución que se va armando
- Inferencia en vivo: escribe `primos.ceiba` sin anotaciones y mira el tipo que se infiere para cada nombre

**Prácticas**

- En el *playground* público de OCaml (ocaml.org/play), escribe `let componer f g x = f (g x)` y `let par = (componer, componer)` sin anotar nada. Qué observar: el tipo más general que infiere el algoritmo W, con sus variables `'a`, `'b` y `'c`, es el mismo que calcula el laboratorio.

**La idea clave:** Los tipos se pueden calcular: unificar restricciones da el tipo más general sin que el programador lo escriba.

### 11. Tipos algebraicos, coincidencia de patrones y subtipos

Productos, sumas, registros, exhaustividad de los patrones, subtipos y varianza.

- Productos y sumas: por qué se llaman algebraicos
- Coincidencia de patrones y la verificación de exhaustividad
- Tipos recursivos: listas y árboles en Ceiba
- Registros y subtipos por anchura y por profundidad
- Varianza: covarianza, contravarianza y el problema de los arreglos de Java
- Nominal o estructural, en teoría (la práctica está en TypeScript)
- Tipos abstractos y existenciales

**Laboratorios**

- Agrega un caso a un tipo suma de Ceiba y mira qué `match` el verificador marca como incompletos
- El juego de la varianza: decide si un tipo de función es subtipo de otro y comprueba la respuesta con un contraejemplo

**La idea clave:** Modelar los datos como sumas y productos deja que el verificador pruebe que se cubrieron todos los casos.

## Parte 4 · Efectos, control y estructura

Los programas reales mutan estado, saltan, esperan y se organizan en módulos. Ceiba gana referencias, continuaciones, objetos, módulos y macros.

### 12. Estado mutable y efectos

Referencias, el almacén en la semántica, el aliasing y los efectos algebraicos con sus manejadores.

- Referencias y asignación: el almacén en las reglas de la semántica
- Aliasing: dos nombres para la misma celda
- Paso por referencia, por valor y por compartición
- Referencias y polimorfismo: la restricción de valores de ML
- Efectos como tipos: mónadas en una sección
- Efectos algebraicos y manejadores: excepciones, estado y generadores con una sola idea
- La propiedad y los préstamos de Rust como respuesta al aliasing (a fondo en Rust)

**Laboratorios**

- El almacén a la vista: ejecuta un programa con referencias y mira las celdas y los nombres que apuntan a cada una
- Un manejador de efectos en Ceiba: el mismo código produce un registro, un estado o una excepción según el manejador

**La idea clave:** Hacer explícito el estado en la semántica es lo que permite razonar sobre programas con efectos.

### 13. Continuaciones, control y concurrencia en el lenguaje

El resto del cómputo como valor: CPS, `call/cc`, excepciones, generadores, `async` y procesos.

- La continuación: lo que falta por hacer
- Estilo de paso de continuaciones (CPS) y la transformación CPS
- `call/cc` en Scheme y las continuaciones delimitadas
- Excepciones, generadores y corrutinas construidos con continuaciones
- `async` y `await` como transformación del lenguaje
- Concurrencia como característica del lenguaje: hilos, actores (Erlang) y canales (CSP, Go)
- Los modelos de concurrencia en un servidor están en Backend y APIs

**Laboratorios**

- La transformación CPS: escribe una función de Ceiba y mira su versión con continuaciones explícitas
- Generadores en Ceiba: un generador de primos que se pausa y se reanuda, con la continuación guardada a la vista
- Dos procesos de Ceiba que se pasan mensajes por un canal: avanza el planificador paso a paso

**La idea clave:** Si la continuación es un valor, excepciones, generadores y `async` son la misma idea.

### 14. Objetos, módulos y macros: Ceiba completo

Objetos como clausuras, despacho dinámico, módulos con tipos abstractos y macros higiénicas, y la especificación de Ceiba para Compiladores.

- Objetos como clausuras con estado: el despacho de mensajes
- Clases, prototipos y herencia: Smalltalk, Self y JavaScript
- Despacho dinámico, `self` y el problema de la expresión
- Módulos, interfaces y tipos abstractos: los funtores de ML
- Macros: de la sustitución de texto de C a las macros higiénicas de Scheme y Rust
- Ceiba 1.0: la especificación completa que se compila en Compiladores

**Laboratorios**

- Un objeto hecho con una clausura: envíale mensajes y mira el despacho
- Una macro sin higiene y una higiénica: el mismo uso, la variable capturada en una y no en la otra
- El REPL de Ceiba 1.0: todo lo construido en el curso en un solo intérprete

**La idea clave:** Objetos, módulos y macros son formas de abstraer: esconder un detalle detrás de una interfaz que no cambia.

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

---

# Sintaxis concreta y abstracta

*Un programa llega como una fila de caracteres, pero lo que se interpreta, se tipa y se compila es un árbol. Este capítulo fija la gramática de Ceiba en BNF, muestra por qué `1 - 2 - 3` y el `else` colgante obligan a decidir cómo se agrupa, escribe esas decisiones como precedencia y asociatividad, y define el árbol de sintaxis abstracta como un tipo de datos algebraico. Todo lo que sigue en el curso razona sobre ese árbol.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lenguajes-de-programacion/02-sintaxis-concreta-y-abstracta.html.

El material de Computación está en proceso de curado: puede tener errores.

## Del texto al árbol: la sintaxis concreta y la abstracta

> **Imagínalo así.** En la escuela te enseñaron a analizar oraciones: «el gato come pescado» tiene un sujeto, un verbo y un complemento, y se dibuja como un árbol. Hasta que alguien hace ese análisis, la frase es solo una fila de palabras. Y a veces la fila admite dos árboles: «vi al hombre con el telescopio» puede significar que usé un telescopio o que el hombre lo tenía. Un lenguaje de programación necesita lo mismo, pero sin margen de duda: antes de que un programa signifique algo, una máquina tiene que convertir la fila de caracteres en un árbol, siempre el mismo.

Un programa llega al intérprete como un archivo: caracteres, espacios, saltos de línea. Ese texto es la **sintaxis concreta** (*concrete syntax*): lo que el programador escribe, con sus paréntesis, sus palabras clave y su sangría. Pero la semántica del [capítulo anterior](https://aaramirez.github.io/lenguajes-de-programacion/01-un-lenguaje-es-un-acuerdo.html) y todo lo que viene hablan de otra cosa: de un **árbol** donde cada nodo es una construcción del lenguaje (una suma, un condicional, una función) y los hijos de un nodo son sus partes. Ese árbol es la **sintaxis abstracta** (*abstract syntax*), idea de John McCarthy (1962): una representación que conserva el significado y tira todo lo demás.

**Definición 2.1** (sintaxis concreta y sintaxis abstracta). La **sintaxis concreta** de un lenguaje es el conjunto de textos (cadenas de caracteres) que son programas válidos. La **sintaxis abstracta** es el conjunto de árboles que representan sus construcciones. El **analizador** (*parser*) es una función parcial del primero al segundo: lleva cada texto válido a su árbol y no está definida para los textos con error de sintaxis. El **impresor** (*pretty printer*) hace el camino de vuelta, de un árbol a un texto que el analizador reconoce.

El camino tiene dos pasos, y se ve en la figura. El **análisis léxico** (*lexical analysis*) corta el texto en **fichas** (*tokens*): cada ficha tiene una clase (número, nombre, operador, paréntesis) y descarta los espacios y los comentarios. El **análisis sintáctico** (*syntactic analysis* o *parsing*) agrupa las fichas en un árbol según una gramática. Con `(1 + 2) * 3`, las siete fichas se agrupan en un producto cuyo operando izquierdo es una suma. Los paréntesis cumplieron su función, que era decir cómo agrupar, y ya no aparecen: en el árbol, el agrupamiento está en la forma.

*Diagrama: **Del texto al árbol.** Arriba, los tres estados de un programa: el texto `(1 + 2) * 3` (sintaxis concreta), las siete fichas que produce el análisis léxico y el árbol que produce el análisis sintáctico (sintaxis abstracta, sin paréntesis). El árbol es lo que reciben el intérprete, el verificador de tipos y el compilador. Abajo, tres sintaxis concretas del condicional, en C, en Ceiba y en Lisp, que producen el mismo nodo `If` con tres hijos: `cond`, `entonces` y `sino`.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/02-sintaxis-concreta-y-abstracta.html#02-diagrama-1))

Dos sintaxis concretas distintas pueden tener la misma sintaxis abstracta, y es la razón de fondo para estudiar la segunda. El condicional se escribe `c ? a : b` en C, `if c then a else b` en Ceiba y `(if c a b)` en Lisp, pero es el mismo nodo con las mismas tres partes, y significa lo mismo. Lisp escribe el árbol casi tal cual con paréntesis, y por eso es tan fácil escribir programas que manipulan programas.

### Las fichas de Ceiba

Antes de la gramática, las reglas del texto. Ceiba tiene tres clases de ficha (enteros, nombres y símbolos) y los comentarios, que el análisis léxico descarta. Se describen en la notación que se explica en la sección siguiente:

```
entero      ::= dígito { dígito }
nombre      ::= ( letra | "_" ) { letra | dígito | "_" | "'" }     (* menos las palabras reservadas *)
comentario  ::= "--" { cualquier carácter salvo el fin de línea }  (* se descarta *)
símbolo     ::= "+" | "-" | "*" | "/" | "%" | "==" | "!=" | "<" | "<=" | ">" | ">="
              | "&&" | "||" | "::" | "->" | "=" | "(" | ")" | "[" | "]" | ","
              | ":" | "|" | "{" | "}" | "."                    (* desde 0.5 y 0.7 *)
              | ";" | ":=" | "^" | "!"                         (* desde 0.8 *)
```

Las dos últimas líneas de `símbolo` son de versiones posteriores. Las **palabras reservadas** (*reserved words*) de Ceiba 0.3 son `let`, `rec`, `in`, `fun`, `if`, `then`, `else`, `true`, `false` y `not`. Están en inglés, como en OCaml, mientras que los nombres que escribe el programador, `es_primo` o `sin_divisor`, van en español con guion bajo. Cada versión de Ceiba agrega palabras: `match` y `type` llegan en el capítulo 11.

Hay una regla léxica más, que es la que permite escribir `primos.ceiba` sin signos de puntuación entre declaraciones: **una línea que empieza en la primera columna, fuera de paréntesis, abre una declaración nueva**. Es una **regla de disposición** (*layout rule*), como la sangría de Python o la de Haskell. El analizador léxico la convierte en una ficha invisible, `SEP`, y la gramática la usa para separar declaraciones. Por eso las líneas de continuación de `filter` van con sangría: sin ella, serían otra declaración.

## BNF y EBNF: escribir la gramática de Ceiba

Para decir con precisión qué textos son programas hace falta una notación. La que usan casi todos los lenguajes es la **forma de Backus-Naur** (*Backus-Naur form*, BNF). John Backus la propuso en 1959 para describir ALGOL 58 (*Algorithmic Language*), y Peter Naur la usó en 1960 en el informe de ALGOL 60, el primer lenguaje cuya sintaxis se definió con rigor. Es una gramática libre de contexto con otra apariencia: cada **regla** (*production*) dice de qué se compone una construcción, `::=` se lee «se define como» y `|` separa alternativas. Los nombres a la izquierda son **no terminales** (*non-terminals*) y las fichas entre comillas son **terminales** (*terminals*).

La **BNF extendida** (*Extended BNF*, EBNF) agrega tres abreviaturas que ahorran reglas recursivas: `{ x }` es «cero o más veces `x`», `[ x ]` es «`x` opcional» y los paréntesis agrupan. Niklaus Wirth la propuso en 1977 y hay una norma, ISO/IEC 14977 (de 1996, de la *International Organization for Standardization*). Ceiba usa EBNF con estas abreviaturas y con `::=`.

**Definición 2.2** (gramática de un lenguaje). Una **gramática** en BNF es una gramática libre de contexto $G = (N, \Sigma, P, S)$: un conjunto $N$ de no terminales, un alfabeto $\Sigma$ de terminales (aquí, las fichas), un conjunto $P$ de reglas $A ::= \alpha$ y un símbolo inicial $S$. Una **derivación** (*derivation*) parte de $S$ y reemplaza un no terminal por el lado derecho de una de sus reglas, una y otra vez, hasta quedar solo con terminales; el **lenguaje** $L(G)$ es el conjunto de las secuencias de terminales que se alcanzan así. Cada derivación se dibuja como un **árbol de derivación** (*parse tree*).

La teoría de estas gramáticas, con sus derivaciones, su ambigüedad y los algoritmos que las reconocen, está en [Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/06-gramaticas.html). Aquí la usamos como herramienta de diseño. La primera gramática de Ceiba 0.3 es la más compacta que se puede escribir:

```
programa    ::= { declaración SEP } expr
declaración ::= "let" [ "rec" ] nombre { nombre } "=" expr

expr ::= "let" [ "rec" ] nombre { nombre } "=" expr "in" expr
       | "fun" nombre { nombre } "->" expr
       | "if" expr "then" expr "else" expr
       | expr binop expr
       | "not" expr | "-" expr
       | expr expr                                  (* aplicación *)
       | entero | "true" | "false" | nombre
       | "[" [ expr { "," expr } ] "]"
       | "(" expr ")"
binop ::= "+" | "-" | "*" | "/" | "%" | "==" | "!=" | "<" | "<=" | ">" | ">=" | "&&" | "||" | "::"
```

Esta es la **gramática A**. Cabe en doce líneas y cualquier lector entiende qué quiere decir. Su defecto está a la vista: `expr binop expr` no dice cómo agrupar `1 - 2 - 3`.

## Ambigüedad: `1 - 2 - 3` y el `else` colgante

Con la gramática A, el texto `1 - 2 - 3` se deriva de dos maneras. Se puede agrupar la primera resta con el 1 y el 2, o la segunda con el 2 y el 3.

**Definición 2.3** (gramática ambigua). Una gramática es **ambigua** (*ambiguous*) si algún texto de su lenguaje tiene dos árboles de derivación distintos. Es una propiedad de la gramática y no del lenguaje: otra gramática puede generar los mismos textos sin ambigüedad.

Para un compilador es un defecto grave, porque dos árboles son dos significados. Aquí los valores son distintos: $(1 - 2) - 3 = -4$ y $1 - (2 - 3) = 2$. La ambigüedad crece rápido. Con un solo operador y $n$ operandos, los árboles posibles son los **números de Catalan** (*Catalan numbers*): $C_{n-1}$, es decir 1, 2, 5, 14, 42, … para 2, 3, 4, 5 y 6 operandos. `1 - 2 * 3 - 4` tiene cinco árboles y cinco valores distintos: −7, −9, 1, −1 y 3.

*Diagrama: **Dos ambigüedades.** Arriba, `1 - 2 - 3` con la gramática A tiene dos árboles: el A agrupa por la izquierda y vale −4; el B, por la derecha, y vale 2. Abajo, el `else` colgante de un lenguaje de juguete donde el `if` puede no tener `else`: en `if a then if b then x else y`, el `else` pertenece al `if` de adentro (A) o al de afuera (B). Ceiba no tiene el segundo problema, porque su `if` siempre lleva `else`.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/02-sintaxis-concreta-y-abstracta.html#02-diagrama-2))

La otra ambigüedad famosa es el **`else` colgante** (*dangling else*). Imagina un lenguaje de juguete donde `if c then a` puede escribirse sin `else`. Entonces `if a then if b then x else y` admite dos lecturas, según a qué `if` se pegue el `else`, y los dos programas hacen cosas distintas. Hay tres salidas, y cada lenguaje elige una:

- **Una regla aparte.** C, Java y Pascal dejan la gramática ambigua y agregan una regla: el `else` va con el `if` más cercano.
- **Cambiar la sintaxis.** Python usa la sangría; Rust y Go obligan a escribir llaves en cada rama; ALGOL 60 prohibía un `if` directamente después de `then`.
- **Exigir el `else`.** Es la de Ceiba, y no es un capricho: en Ceiba todo es una expresión, y toda expresión tiene un valor. Un `if` sin `else` no sabría qué valor tener cuando la condición es falsa. Como cada `if` de Ceiba trae sus dos ramas, cada `else` se pega al `if` que lo abre y el problema no existe. El capítulo 12 agrega `unit` y podrá reabrir la discusión.

Para la ambigüedad de `1 - 2 - 3` la salida es otra y ocupa la siguiente sección.

## Precedencia y asociatividad

Hay dos maneras de arreglar la gramática A. La primera es una regla aparte, como la del `else`: «el `*` ata más que el `-`, y el `-` agrupa por la izquierda». La segunda es meter la decisión en la propia gramática, y es la que usaremos, porque deja una sola definición de lo que es un programa.

**Definición 2.4** (precedencia y asociatividad). La **precedencia** (*precedence*) ordena los operadores por cuánto atan a sus operandos: el que ata más queda más abajo en el árbol. En `1 + 2 * 3`, el `*` ata más y el árbol es $1 + (2 \cdot 3)$. La **asociatividad** (*associativity*) dice cómo se agrupan operadores seguidos del mismo nivel: **a la izquierda** (`1 - 2 - 3` es $(1 - 2) - 3$), **a la derecha** (`1 :: 2 :: []` es `1 :: (2 :: [])`) o **ninguna**, que prohíbe encadenarlos y exige paréntesis.

Ceiba tiene doce niveles, de los que atan menos a los que atan más. Es la tabla que usan todos los capítulos, y los operadores que todavía no existen aparecen en su lugar para que no cambie después.

*Diagrama: **La escalera de precedencia de Ceiba.** Doce niveles, del 1 (el que ata menos) al 12 (el que ata más). Cada fila trae los operadores, su asociatividad (derecha en violeta, izquierda en verde), un ejemplo y cómo se lee. Los niveles 3 y 6 son los que no admiten encadenar: `a < b < c` es un error de sintaxis. Las formas `let`, `fun`, `if` y `match` del nivel 1 se extienden a la derecha todo lo posible: `if c then a else b + 1` es `else (b + 1)`.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/02-sintaxis-concreta-y-abstracta.html#02-diagrama-3))

Para pasar de la tabla a la gramática, se escribe **un no terminal por nivel**. Cada regla dice cómo se agrupa su nivel y delega sus operandos al nivel de arriba. La asociatividad sale de la forma de la regla: una repetición `{ … }` da la izquierda, una recursión por la derecha da la derecha y un operando opcional sin recursión da «ninguna».

```
programa ::= { declaración SEP } expr
declaración ::= "let" [ "rec" ] nombre { nombre } "=" expr

expr   ::= "let" [ "rec" ] nombre { nombre } "=" expr "in" expr
         | "fun" nombre { nombre } "->" expr
         | "if" expr "then" expr "else" expr
         | sec
sec    ::= asig [ ";" expr ]                         (* nivel 2, derecha, desde 0.8 *)
asig   ::= disy [ ":=" disy ]                        (* nivel 3, ninguna, desde 0.8 *)
disy   ::= conj [ "||" disy ]                        (* nivel 4, derecha *)
conj   ::= comp [ "&&" conj ]                        (* nivel 5, derecha *)
comp   ::= cons [ opcomp cons ]                      (* nivel 6, ninguna *)
cons   ::= adit [ "::" cons ]                        (* nivel 7, derecha *)
adit   ::= mult { ( "+" | "-" | "^" ) mult }         (* nivel 8, izquierda; "^" desde 0.8 *)
mult   ::= unario { ( "*" | "/" | "%" ) unario }     (* nivel 9, izquierda *)
unario ::= ( "not" | "-" ) unario | aplic            (* nivel 10 *)
aplic  ::= atomo { atomo }                           (* nivel 11, izquierda *)
atomo  ::= entero | "true" | "false" | nombre
         | "(" expr ")" | "[" [ expr { "," expr } ] "]"
         | "!" atomo                                 (* nivel 12, desde 0.8 *)
opcomp ::= "==" | "!=" | "<" | "<=" | ">" | ">="
```

Esta es la **gramática B**, la definitiva de Ceiba. Tres detalles de la gramática B merecen atención:

- **Un `let`, un `fun` o un `if` solo puede estar donde se espera una `expr`**, es decir, al empezar una expresión o después de `then`, `else`, `in`, `=`, `->`, `;` o un paréntesis. Como operando de un operador hay que ponerlo entre paréntesis: `1 + (if c then 2 else 3)`. Si se permitiera sin ellos, `1 + if c then 2 else 3 + 4` tendría dos árboles y volvería la ambigüedad. OCaml la resuelve con la regla «lo más largo posible»; Ceiba, con la gramática.
- **`-` unario ata más que `*`**, por eso `- 2 * 3` es $(-2) \cdot 3$. Y `f -1` se lee como la resta `f - 1`: para pasar un negativo se escribe `f (-1)`.
- **La aplicación no tiene operador.** `f x y` es `aplic` con tres átomos, y como el nivel 11 asocia a la izquierda es `(f x) y`.

Un analizador a mano sigue la tabla, no las reglas una por una. El fragmento siguiente es la técnica de **escalada de precedencia** (*precedence climbing*, de la familia de los analizadores de Pratt): una función recibe el nivel mínimo que acepta, lee un operando y, mientras el siguiente operador ate lo suficiente, lo consume y lee su operando derecho. Para asociar a la izquierda pide un nivel más al operando derecho, y para asociar a la derecha, el mismo nivel.

```
type Asoc = "izq" | "der";
const tabla: Record<string, [number, Asoc]> = {
  "+": [1, "izq"], "-": [1, "izq"], "*": [2, "izq"], "/": [2, "izq"],
};
type Arbol = number | { op: string; izq: Arbol; der: Arbol };

function analizar(fichas: string[]): Arbol {
  let i = 0;
  function expr(minimo: number): Arbol {
    let izq: Arbol = Number(fichas[i++]);
    while (i < fichas.length && tabla[fichas[i]] && tabla[fichas[i]][0] >= minimo) {
      const op = fichas[i++];
      const [nivel, asoc] = tabla[op];
      const der = expr(asoc === "der" ? nivel : nivel + 1);
      izq = { op, izq, der };
    }
    return izq;
  }
  return expr(0);
}
```

Con la tabla de arriba, `1 - 2 * 3 - 4` da `((1 - (2 * 3)) - 4)`. Cambia una sola entrada de la tabla, `"-": [1, "der"]`, y da `(1 - ((2 * 3) - 4))`; cambia `"-"` al nivel 3 y da `((1 - 2) * (3 - 4))`. La gramática entera cambia con una línea de datos, y es lo que explora el laboratorio 2.

*Diagrama: **Una línea de la tabla cambia el árbol.** El mismo texto, `1 - 2 * 3 - 4`, con tres tablas de precedencia. Con la de Ceiba (`*` ata más y `-` agrupa a la izquierda) el árbol es `((1 - (2 * 3)) - 4)` y vale −9. Con `-` agrupando a la derecha es `(1 - ((2 * 3) - 4))` y vale −1. Con `-` por encima de `*` es `((1 - 2) * (3 - 4))` y vale 1.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/02-sintaxis-concreta-y-abstracta.html#02-diagrama-4))

> **Laboratorio interactivo: Escribe una expresión de Ceiba y mira su árbol sintáctico abstracto dibujado al lado**
>
> El laboratorio parte de `primos.ceiba`, con el árbol del programa completo plegado a cinco niveles; mueve la profundidad para ver más o menos. Después prueba expresiones pequeñas: `1 - 2 - 3`, `a && b || c`, `fun x y -> x + y` o `[1, 2, 3]`. El botón «Ver el árbol con azúcar» muestra el árbol antes de la traducción que describe la sección sobre azúcar sintáctica. Un error de sintaxis se señala con el mismo mensaje que daría el analizador del curso.
>
> Cada caja es un constructor de `Expr`; el rótulo de cada arista es el campo del que cuelga el hijo. Las líneas sin sangría separan las declaraciones, como en el archivo `primos.ceiba`. Prueba `1 - 2 - 3` y mira cómo agrupa, o activa «ver el árbol con azúcar» para ver `&&`, `fun x y` y `[1, 2, 3]` antes de que se traduzcan.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/02-sintaxis-concreta-y-abstracta.html#02-lab-1

> **Laboratorio interactivo: Cambia la asociatividad y la precedencia de los operadores en la gramática y mira cómo cambia el árbol de `1 - 2 * 3 - 4`**
>
> Elige un preajuste, o cambia el nivel y la asociatividad de cada operador de la tabla. Debajo del árbol, el laboratorio escribe la gramática EBNF que corresponde a tu tabla. Con la gramática de Ceiba, `1 - 2 * 3 - 4` vale −9; con la resta a la derecha, −1; con la resta por encima de `*`, 1. Después prueba `1 < 2 < 3` con las comparaciones en «ninguna» y en «izquierda».
>
> Cada fila de la tabla es una regla de la gramática por niveles. Un nivel más alto queda más abajo en el árbol. Con «ninguna» dos operadores del mismo nivel seguidos son un error de sintaxis. Prueba el preajuste «resta por encima de *» con `1 - 2 * 3 - 4`, y `1 < 2 < 3` con comparaciones asociativas.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/02-sintaxis-concreta-y-abstracta.html#02-lab-2

### Práctica (en la terminal): Un analizador de precedencia que se programa con una tabla

Vas a guardar el analizador de la sección en un archivo, correrlo y cambiar la tabla para que el mismo texto, `1 - 2 * 3 - 4`, dé los resultados de los tres árboles de la figura. Necesitas Node.js 22 o más reciente (desde la 22.18 ejecuta TypeScript directamente); con `node --version` ves cuál tienes. Si no puedes instalarlo, pega el código en el TypeScript Playground (https://www.typescriptlang.org/play) y mira la consola.

```
# Windows (PowerShell)
node --version
New-Item -ItemType Directory -Force $HOME\lenguajes | Out-Null
cd $HOME\lenguajes

# macOS y Linux
node --version
mkdir -p ~/lenguajes
cd ~/lenguajes
```

1. Guarda este programa como `precedencia.ts`:

```
type Asoc = "izq" | "der";
type Arbol = number | { op: string; izq: Arbol; der: Arbol };

function analizar(fichas: string[], tabla: Record<string, [number, Asoc]>): Arbol {
  let i = 0;
  function expr(minimo: number): Arbol {
    let izq: Arbol = Number(fichas[i++]);
    while (i < fichas.length && tabla[fichas[i]] && tabla[fichas[i]][0] >= minimo) {
      const op = fichas[i++];
      const [nivel, asoc] = tabla[op];
      const der = expr(asoc === "der" ? nivel : nivel + 1);
      izq = { op, izq, der };
    }
    return izq;
  }
  return expr(0);
}

const mostrar = (a: Arbol): string => (typeof a === "number" ? String(a) : `(${mostrar(a.izq)} ${a.op} ${mostrar(a.der)})`);
const valor = (a: Arbol): number => {
  if (typeof a === "number") return a;
  const [x, y] = [valor(a.izq), valor(a.der)];
  return a.op === "+" ? x + y : a.op === "-" ? x - y : x * y;
};

const tablas: Record<string, Record<string, [number, Asoc]>> = {
  "Ceiba": { "+": [1, "izq"], "-": [1, "izq"], "*": [2, "izq"] },
  "resta a la derecha": { "+": [1, "izq"], "-": [1, "der"], "*": [2, "izq"] },
  "resta sobre el producto": { "+": [1, "izq"], "-": [3, "izq"], "*": [2, "izq"] },
};
const texto = "1 - 2 * 3 - 4";
for (const [nombre, tabla] of Object.entries(tablas)) {
  const a = analizar(texto.split(" "), tabla);
  console.log(`${nombre.padEnd(26)} ${mostrar(a)} = ${valor(a)}`);
}
```

2. Corre `node precedencia.ts`.
3. Cambia `texto` por `"1 - 2 - 3"` y por `"8 - 4 - 2 - 1"` y vuelve a correrlo.
4. Agrega a la tabla `"Ceiba"` la entrada `"/": [2, "izq"]` y a `valor` el caso de la división; prueba `"8 / 2 / 2"`.

**Qué observar:** el mismo texto da tres árboles y tres valores, −9, −1 y 1, con una sola línea distinta en la tabla. Con `"1 - 2 - 3"` la tabla de Ceiba da −4 y la de la resta a la derecha, 2. En el paso 3, `8 - 4 - 2 - 1` vale 1 por la izquierda y 5 por la derecha. Fíjate en que `analizar` no cambió nunca: la precedencia y la asociatividad son datos, no código.

### Práctica (en la terminal): Qué hacen Python y JavaScript con la misma ambigüedad

Los lenguajes reales toman decisiones distintas sobre los mismos textos. Vas a comparar Python y JavaScript en cuatro casos: una resta encadenada, una potencia encadenada, un menos unario delante de una potencia y una comparación encadenada. Necesitas Python 3 y Node.js.

```
# Windows (PowerShell)
python -c "print(1 - 2 - 3, 2 ** 3 ** 2, -2 ** 2, 3 > 2 > 1)"
node -e "console.log(1 - 2 - 3, 2 ** 3 ** 2, 3 > 2 > 1)"
node -e "console.log(-2 ** 2)"

# macOS y Linux
python3 -c "print(1 - 2 - 3, 2 ** 3 ** 2, -2 ** 2, 3 > 2 > 1)"
node -e "console.log(1 - 2 - 3, 2 ** 3 ** 2, 3 > 2 > 1)"
node -e "console.log(-2 ** 2)"
```

1. Lee la línea de Python: cuatro resultados, uno por cada expresión.
2. Compara con la línea de Node: tres resultados.
3. Lee el mensaje de error de la tercera línea, que viene de JavaScript.

**Qué observar:** `1 - 2 - 3` da −4 en los dos: la resta asocia a la izquierda en casi todos los lenguajes. `2 ** 3 ** 2` da 512 en los dos, porque la potencia asocia a la derecha: $2^{(3^2)}$. En Python, `-2 ** 2` da −4, porque el `**` ata más que el menos unario; JavaScript lo rechaza con un `SyntaxError` y obliga a escribir paréntesis, una salida que Ceiba elegiría si tuviera potencia. Y `3 > 2 > 1` da `True` en Python (una comparación encadenada, que se lee `3 > 2 and 2 > 1`) y `false` en JavaScript, que agrupa `(3 > 2) > 1`, es decir `true > 1`. Ceiba hace una tercera cosa: lo declara un error de sintaxis, con comparaciones sin asociatividad.

## El árbol de sintaxis abstracta como tipo de datos algebraico

Ya sabemos de dónde sale el árbol. Falta decir qué es, y la respuesta es un **tipo de datos algebraico** (*algebraic data type*): un tipo definido como una **suma** de **productos**. Cada constructor es un producto, con tantos campos como partes tenga la construcción, y el tipo es la suma, la unión de todos los constructores. Los lenguajes de la familia ML, Haskell y Rust lo escriben así; en TypeScript se escribe con una **unión discriminada** (*discriminated union*), de la que ya hay una explicación en [Tipado estructural](https://aaramirez.github.io/typescript/04-tipado-estructural.html) y [Uniones](https://aaramirez.github.io/typescript/05-uniones.html). Este es el tipo que usarán todos los fragmentos de TypeScript del curso:

```
type Expr =
  | { nodo: "Num"; n: number }
  | { nodo: "Bool"; b: boolean }
  | { nodo: "Var"; nombre: string }
  | { nodo: "Op"; op: string; izq: Expr; der: Expr }
  | { nodo: "Not"; e: Expr }
  | { nodo: "Neg"; e: Expr }
  | { nodo: "If"; cond: Expr; entonces: Expr; sino: Expr }
  | { nodo: "Let"; nombre: string; valor: Expr; cuerpo: Expr }
  | { nodo: "Fun"; param: string; cuerpo: Expr }
  | { nodo: "App"; fn: Expr; arg: Expr }
  | { nodo: "LetRec"; nombre: string; valor: Expr; cuerpo: Expr }
  | { nodo: "Nil" }
  | { nodo: "Cons"; cabeza: Expr; cola: Expr };
```

El campo `nodo` es el **discriminante** (*discriminant*): dice qué constructor es y permite que `switch (e.nodo)` sepa qué campos hay. En OCaml sería `type expr = Num of int | Bool of bool | Op of string * expr * expr | …`. Son trece constructores, y los de la figura son todo lo que Ceiba tendrá hasta el capítulo 10; los capítulos 11 a 13 agregan `Unit`, `Tupla`, `Match`, `Ref`, `Deref`, `Asig`, `Seq`, `Perform` y `Handle`.

*Diagrama: **Los trece constructores de `Expr`.** Agrupados por cuántas subexpresiones tienen: las hojas (`Num`, `Bool`, `Var`, `Nil`), los de un hijo (`Not`, `Neg`, `Fun`), los de dos (`Op`, `App`, `Cons`, `Let`, `LetRec`) y el de tres (`If`). Cada tarjeta muestra los campos del constructor y un ejemplo de la sintaxis concreta que lo produce. Los colores son los de los árboles de los laboratorios: verde para los valores, azul para los operadores, violeta para el condicional, naranja para los nombres y rosa para las funciones.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/02-sintaxis-concreta-y-abstracta.html#02-diagrama-6))

En el texto, un árbol se escribe con sus constructores, como un término: el árbol de `1 - 2 * 3 - 4` con la gramática B es

$$
\mathrm{Op}(\texttt{"-"},\ \mathrm{Op}(\texttt{"-"},\ \mathrm{Num}\ 1,\ \mathrm{Op}(\texttt{"*"},\ \mathrm{Num}\ 2,\ \mathrm{Num}\ 3)),\ \mathrm{Num}\ 4).
$$

### Definir por casos y razonar por inducción

Un tipo algebraico es una definición **inductiva**: el conjunto de las expresiones es el menor conjunto que contiene a las hojas y que, si contiene a $e_1, \dots, e_k$, contiene a $C(e_1, \dots, e_k)$ para cada constructor $C$ de $k$ hijos. Esto da dos herramientas, que son el motor del curso. Por un lado, se puede **definir una función por recursión estructural** (*structural recursion*): un caso por constructor, con llamadas recursivas solo sobre los hijos. Por otro, se puede **demostrar una propiedad por inducción estructural**, como en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html).

**Definición 2.5** (inducción estructural sobre expresiones). Sea $P$ una propiedad de las expresiones. Si (1) $P$ vale para cada constructor sin hijos y (2) para cada constructor $C$ con hijos $e_1, \dots, e_k$, de $P(e_1), \dots, P(e_k)$ (las **hipótesis de inducción**) se sigue $P(C(e_1, \dots, e_k))$, entonces $P(e)$ vale para toda expresión $e$.

El primer ejemplo de recursión estructural es contar los nodos, y sirve de calentamiento para el evaluador del capítulo siguiente: tiene un caso por constructor y ninguna llamada fuera de los hijos.

```
function tamano(e: Expr): number {
  switch (e.nodo) {
    case "Num": case "Bool": case "Var": case "Nil": return 1;
    case "Not": case "Neg": return 1 + tamano(e.e);
    case "Fun": return 1 + tamano(e.cuerpo);
    case "Op": return 1 + tamano(e.izq) + tamano(e.der);
    case "App": return 1 + tamano(e.fn) + tamano(e.arg);
    case "Cons": return 1 + tamano(e.cabeza) + tamano(e.cola);
    case "Let": case "LetRec": return 1 + tamano(e.valor) + tamano(e.cuerpo);
    case "If": return 1 + tamano(e.cond) + tamano(e.entonces) + tamano(e.sino);
  }
}
```

Si olvidas un constructor, TypeScript marca el error en esta función: una función que no cubre todos los casos no compila. Es la gran ventaja práctica del tipo algebraico, y la razón por la que agregar un constructor es seguro: el compilador te dice dónde falta. El programa `primos.ceiba` completo tiene 106 fichas y su árbol, una vez traducido el azúcar, 89 nodos y altura 11.

Y un primer teorema, con la demostración por inducción estructural que será el modelo de la del capítulo 3.

**Proposición 2.6** (hojas y operadores). En toda expresión formada solo con `Num` y `Op`, el número de hojas es el número de nodos `Op` más uno.

**Demostración · [Proposición 2.6](https://aaramirez.github.io/lenguajes-de-programacion/02-sintaxis-concreta-y-abstracta.html#c2-prop-hojas).** Por inducción estructural sobre $e$. Sea $h(e)$ el número de hojas y $o(e)$ el de nodos `Op`. **Caso base**, $e = \mathrm{Num}\ n$: tiene una hoja y ningún `Op`, y $1 = 0 + 1$. **Caso inductivo**, $e = \mathrm{Op}(\oplus, e_1, e_2)$, con las hipótesis $h(e_1) = o(e_1) + 1$ y $h(e_2) = o(e_2) + 1$. Las hojas de $e$ son las de $e_1$ y las de $e_2$: $h(e) = h(e_1) + h(e_2) = o(e_1) + o(e_2) + 2$. Los `Op` de $e$ son los de los dos hijos más la raíz: $o(e) = o(e_1) + o(e_2) + 1$. Entonces $h(e) = o(e) + 1$. $\blacksquare$

∎

## Azúcar sintáctica: lo que se traduce antes de interpretar

La gramática B acepta más formas de las que tiene `Expr`. No existe un constructor `And`, ni uno para una función de dos parámetros, ni otro para un literal de lista. Esas formas son **azúcar sintáctica** (*syntactic sugar*), el término que acuñó Peter Landin en 1964: construcciones que existen para que el texto sea cómodo y que el analizador **traduce** a formas más básicas antes de que nadie las interprete. Lo que queda, el **núcleo** (*core*), es lo que ven el evaluador, el verificador de tipos y todas las demostraciones.

*Diagrama: **Seis formas de azúcar y su árbol del núcleo.** `a && b` se traduce a `If(a, b, Bool false)`. `fun x y -> e` se traduce a una `Fun` dentro de otra. `f a b` se traduce a `App(App(f, a), b)`. El literal `[1, 2, 3]` es una cadena de `Cons` que termina en `Nil`. `let f x = e1 in e2` liga `f` a una `Fun`. Y un programa de dos líneas, una declaración y una expresión, se traduce a un `Let`. En cada caso el árbol de la derecha es lo que ve el intérprete.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/02-sintaxis-concreta-y-abstracta.html#02-diagrama-5))

| Se escribe | Se traduce a |  |  |
|---|---|---|---|
| `a && b` | `If(a, b, Bool false)` |  |  |
| `a \ | \ | b` | `If(a, Bool true, b)` |
| `fun x y -> e` | `Fun("x", Fun("y", e))` |  |  |
| `f a b` | `App(App(f, a), b)` |  |  |
| `let f x y = e1 in e2` | `Let("f", Fun("x", Fun("y", e1)), e2)` |  |  |
| `[1, 2, 3]` | `Cons(Num 1, Cons(Num 2, Cons(Num 3, Nil)))` |  |  |
| `x :: xs` | `Cons(x, xs)` |  |  |
| `let a = 1` en una línea y `a + 2` en la siguiente | `Let("a", Num 1, Op("+", Var "a", Num 2))` |  |  |

Dos detalles. El primero: `&&` y `||` como azúcar de `if` regalan el **cortocircuito** (*short-circuit evaluation*) sin una sola regla extra, porque el `if` solo evalúa una rama. Lo veremos en el capítulo 3: la semántica de los operadores lógicos no necesita reglas propias. El segundo: `fun x y -> e` es una función de un parámetro que devuelve otra función, una forma que se llama **currificación** (*currying*) y que el [capítulo 5](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html) usa a fondo. La traducción cabe en dos líneas, una por cada forma, con `reduceRight` y `reduce`:

```
const currificar = (params: string[], cuerpo: Expr): Expr =>
  params.reduceRight((acc: Expr, p) => ({ nodo: "Fun", param: p, cuerpo: acc }), cuerpo);

const aplicar = (fn: Expr, args: Expr[]): Expr =>
  args.reduce((f: Expr, a) => ({ nodo: "App", fn: f, arg: a }), fn);
```

Quitar el azúcar tiene un precio: el programa que ejecuta ya no es exactamente el que se escribió, y un mensaje de error debe poder volver al texto original. Los compiladores guardan la posición de cada nodo en el texto por esa razón. Y tiene una ventaja que decide el diseño de todo el curso: **menos casos**. El evaluador del capítulo 3 tiene seis casos, el del capítulo 4 ocho y el del capítulo 5 llega a trece, y cada demostración sobre expresiones tiene uno por constructor. Un lenguaje con trece constructores se razona entero; uno con cuarenta, no. Los **macros** del capítulo 14 generalizan la idea: dejan que el programador defina su propio azúcar.

> **Un caso real.** Una tienda en línea de la región escribió un lenguaje pequeño para que sus analistas definieran reglas de descuento: «si la antigüedad pasa de 12 meses y el plan es premium, entonces…». Con el tiempo, el editor y el servidor usaban analizadores escritos aparte, y la regla `a o b y c` se agrupaba de dos maneras. La solución fue la de este capítulo: una sola gramática, con la precedencia en la tabla, y un solo analizador que produce un árbol que comparten el editor, el validador y el servidor.

> **En la práctica.** **Dónde vive esto.** El módulo `ast` de Python (de *abstract syntax tree*, árbol de sintaxis abstracta; `ast.parse`, `ast.dump`) devuelve el árbol de cualquier código Python, y las herramientas de análisis y de formato lo usan. JavaScript tiene la especificación ESTree (*ECMAScript tree*, el formato común de su árbol), con nodos como `BinaryExpression`, que usan Babel y ESLint.

## Las gramáticas libres de contexto están en Teoría de la computación; cómo se construye un analizador, en Compiladores

Este capítulo usó las gramáticas como herramienta de diseño y no estudió cómo se reconocen. La teoría de las gramáticas libres de contexto, con derivaciones, ambigüedad y formas normales, está en el capítulo de [gramáticas de Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/06-gramaticas.html). La construcción de un analizador de verdad, con análisis léxico, descenso recursivo (*recursive descent*), las familias LL (*left-to-right, leftmost derivation*) y LR (*left-to-right, rightmost derivation*) y manejo de errores, es el tema del curso de [Compiladores](https://aaramirez.github.io/compiladores/temario.html). Aquí el analizador es una caja: el texto entra y sale el árbol.

## Ejercicios

**Ejercicio 2.1** ★☆☆. Con la gramática B, ¿cuáles de estos textos son un error de sintaxis y cuáles no? Para los que no lo son, di cómo se leen: `1 < 2 < 3`, `f (if a then b else c)`, `1 + if a then b else c`, `a && b || c`, `let x = 1 in`.

**Pista.** Mira la tabla de precedencia: ¿qué niveles no admiten encadenar? ¿Dónde puede aparecer un `if`? Un texto puede fallar por faltar una parte.

**Solución**

`1 < 2 < 3` es un error: las comparaciones están en el nivel 6, sin asociatividad. `f (if a then b else c)` es válido: el `if` está entre paréntesis, donde se espera una `expr`, y es la aplicación de `f` a ese `if`. `1 + if a then b else c` es un error: un `if` no puede ser operando de `+` sin paréntesis. `a && b || c` es válido y se lee `(a && b) || c`, porque `&&` ata más que `||`. `let x = 1 in` es un error: falta la expresión del cuerpo.

**Ejercicio 2.2** ★☆☆. Escribe el árbol, con constructores, de `not a && b || c` en el núcleo (después de quitar el azúcar) y cuenta sus nodos.

**Pista.** Primero agrupa con paréntesis completos según la tabla: `not` ata más que `&&`, y `&&` más que `||`. Después aplica las dos traducciones del `if`.

**Solución.** Se lee `((not a) && b) || c`. Traduciendo `||`: `If((not a) && b, Bool true, c)`, y traduciendo `&&`: `If(If(Not(Var a), Var b, Bool false), Bool true, Var c)`. Los nodos son: dos `If`, un `Not`, tres `Var` y dos `Bool`: 8 nodos en total, con altura 4.

**Ejercicio 2.3** ★☆☆. Calcula `1 - 2 * 3 - 4` si todos los operadores están en un solo nivel, primero asociando a la izquierda y después a la derecha. ¿Cuáles de los cinco valores posibles son?

**Pista.** Con un solo nivel y asociatividad izquierda, se resuelve de izquierda a derecha, sin dar prioridad al `*`.

**Solución.** A la izquierda: $((1 - 2) \cdot 3) - 4 = (-1)(3) - 4 = -7$. A la derecha: $1 - (2 \cdot (3 - 4)) = 1 - (2 \cdot (-1)) = 1 + 2 = 3$. Son dos de los cinco valores posibles, −7 y 3; los otros tres (−9, 1 y −1) salen de las agrupaciones que respetan o invierten la prioridad del `*`.

**Ejercicio 2.4** ★★☆. Demuestra que `a - b - c - d - e`, con la gramática A, tiene 14 árboles. Generaliza: ¿cuántos tiene con $n$ operandos?

**Pista.** El último operador que se aplica parte la expresión en dos mitades. ¿Cuántas formas hay de partir? Cada mitad se agrupa de forma independiente.

**Solución.** Sea $T(n)$ el número de árboles de $n$ operandos. Con un operando hay uno: $T(1) = 1$. Con $n \ge 2$, la raíz es uno de los $n - 1$ operadores; si es el $k$-ésimo, la mitad izquierda tiene $k$ operandos y la derecha $n - k$, y se agrupan de forma independiente: $T(n) = \sum_{k=1}^{n-1} T(k)\,T(n-k)$. Es la recurrencia de los números de Catalan: $T(n) = C_{n-1}$, con $C_m = \frac{1}{m+1}\binom{2m}{m}$. Con cinco operandos, $T(5) = T(1)T(4) + T(2)T(3) + T(3)T(2) + T(4)T(1) = 5 + 2 + 2 + 5 = 14$.

**Ejercicio 2.5** ★★☆. Demuestra por inducción estructural que una expresión formada con `Num` y `Op` y de altura $h$ (el número de nodos del camino más largo de la raíz a una hoja) tiene a lo sumo $2^{h-1}$ hojas.

**Pista.** Para `Op(e₁, e₂)`, la altura es $1 + \max(h_1, h_2)$ y las hojas son la suma de las de los hijos. Acota cada hijo por $2^{\max - 1}$.

**Solución.** Caso base: `Num n` tiene altura 1 y una hoja, y $1 \le 2^0$. Caso inductivo: `Op(⊕, e₁, e₂)` con alturas $h_1, h_2$ y $m = \max(h_1, h_2)$. Su altura es $h = 1 + m$. Por hipótesis, las hojas de $e_1$ son a lo sumo $2^{h_1 - 1} \le 2^{m-1}$, y las de $e_2$, a lo sumo $2^{m-1}$. Entonces las hojas de la raíz son a lo sumo $2 \cdot 2^{m-1} = 2^m = 2^{h-1}$. $\blacksquare$ Se sigue que $h \ge 1 + \log_2(\text{hojas})$: un árbol de $n$ hojas tiene altura al menos logarítmica.

**Ejercicio 2.6** ★★☆. Agrega a la gramática B un operador de potencia `**`, que asocie a la derecha y ate más que `*`. Decide si debe ir por encima o por debajo del menos unario, justifica la elección con el texto `-2 ** 2` y escribe la regla.

**Pista.** Un nivel nuevo entre `mult` y `unario`, o entre `unario` y `aplic`. En matemáticas, $-2^2$ es $-(2^2) = -4$.

**Solución.** Si `**` va por debajo del unario (entre `mult` y `unario`), el operando izquierdo de `**` es un `unario`, y `-2 ** 2` se lee $(-2)^2 = 4$, contra la costumbre matemática. Si va por encima (entre `unario` y `aplic`), el menos queda afuera y `-2 ** 2` es $-(2^2) = -4$, como en Python. La regla: `unario ::= ( "not" | "-" ) unario | pot` y `pot ::= aplic [ "**" unario ]`. El operando derecho es un `unario`, y no un `pot`, para que `2 ** -1` sea válido y asocie a la derecha: `2 ** 3 ** 2` es `2 ** (3 ** 2)`, porque el `unario` de la derecha desciende otra vez a `pot`. JavaScript prefirió prohibir `-2 ** 2` sin paréntesis.

**Ejercicio 2.7** ★★★. En el capítulo 12 Ceiba tendrá `()` y `unit`. Se quiere aceptar `if c then a` sin `else`, como azúcar de `if c then a else ()`. ¿Reaparece el `else` colgante? ¿Qué hay que agregar a la gramática B para que el azúcar sea no ambigua?

**Pista.** Escribe `if a then if b then x else y` con la regla opcional. ¿Cuántas formas de derivarlo hay? ¿Qué nivel ocupa cada `if`?

**Solución.** Sí reaparece: con la regla opcional `"if" expr "then" expr [ "else" expr ]`, el texto `if a then if b then x else y` se deriva de dos maneras, y el `else` puede unirse a cualquiera de los dos `if`. Para eliminar la ambigüedad hay que agregar una regla aparte, la de C («el `else` va con el `if` más cercano»), o separar la gramática en `if` cerrados y abiertos, como en el capítulo de gramáticas de Teoría de la computación. Con la primera, el analizador de descenso recursivo la cumple solo: tras leer la rama `then`, consume un `else` si el siguiente token lo es, y el `if` más interno es el que lo encuentra primero. El resultado es una sintaxis más cómoda y una regla más que explicar, que es lo que Ceiba evita.

## La idea clave

La sintaxis concreta, el texto, se convierte en sintaxis abstracta, un árbol, y es el árbol lo que se interpreta, se tipa y se compila. La gramática de Ceiba se escribe en BNF extendida; su versión compacta es ambigua, porque no dice cómo agrupar `1 - 2 - 3`, y la ambigüedad se resuelve con la tabla de doce niveles de precedencia y asociatividad, que da la gramática B, o cambiando la sintaxis, como el `else` obligatorio. El árbol es un tipo de datos algebraico, la suma de trece constructores, sobre el que se define cada función por recursión estructural y se demuestra cada propiedad por inducción estructural. El azúcar sintáctica (`&&`, `fun x y`, `[1, 2, 3]`, las declaraciones) se traduce al núcleo antes de interpretar, para que todo lo que sigue tenga pocos casos.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre sintaxis concreta y abstracta?**
  Respuesta: La concreta es el texto del programa; la abstracta, el árbol que conserva la estructura y descarta lo demás. El analizador convierte la primera en la segunda.
- **¿Por qué `1 - 2 - 3` es un problema para la gramática A?**
  Respuesta: Porque `expr binop expr` permite dos árboles, $(1-2)-3 = -4$ y $1-(2-3) = 2$. La gramática es ambigua: dos árboles son dos significados.
- **¿Cómo se pasa de la tabla de precedencia a la gramática B?**
  Respuesta: Con un no terminal por nivel; la asociatividad sale de la forma de la regla.
- **¿Por qué Ceiba no tiene el `else` colgante?**
  Respuesta: Porque todo es una expresión y el `if` siempre trae sus dos ramas: un `if` sin `else` no tendría valor cuando la condición es falsa. Cada `else` se pega al `if` que lo abre.
- **¿Qué es la inducción estructural y para qué sirve?**
  Respuesta: Es el principio para demostrar algo de todas las expresiones: se prueba para cada hoja y, para cada constructor, se supone para los hijos y se prueba para el nodo.
- **¿Qué es azúcar sintáctica y por qué se quita antes de interpretar?**
  Respuesta: Son formas cómodas de escribir que equivalen a otras más básicas, como `a && b` por `if a then b else false`. Se traducen al núcleo para que el evaluador, el verificador de tipos y las demostraciones tengan pocos casos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo guardan los compiladores la posición de cada nodo del árbol (el *span*) para que un mensaje de error señale el texto original?
   Pista: busca «source location span AST error messages».
2. ¿Qué es una gramática de expresiones de análisis (PEG, *parsing expression grammar*) y por qué una PEG no puede ser ambigua?
   Pista: busca «parsing expression grammar Bryan Ford packrat».
3. ¿Qué diferencia hay entre un analizador LL(1) y uno LR(1), y qué generadores como yacc (*Yet Another Compiler Compiler*) o ANTLR (*ANother Tool for Language Recognition*) usan cada uno?
   Pista: busca «LL parser LR parser yacc ANTLR».
4. ¿Qué es el «problema de la expresión» (*expression problem*) de Philip Wadler y qué dice sobre los tipos algebraicos frente a los objetos?
   Pista: busca «expression problem Wadler».

## Para saber más

### Para saber más

- [Programming Languages: Application and Interpretation (Shriram Krishnamurthi)](https://www.plai.org/) · el libro libre que construye intérpretes paso a paso, con la sintaxis abstracta en el capítulo inicial, en inglés
- [Operator-precedence parser en Wikipedia](https://en.wikipedia.org/wiki/Operator-precedence_parser) · la precedencia y la asociatividad con analizadores de escalada y de descenso, en inglés
- [Simple but Powerful Pratt Parsing (matklad)](https://matklad.github.io/2020/04/13/simple-but-powerful-pratt-parsing.html) · la escalada de precedencia explicada con código, en inglés
- [Notación de Backus-Naur en Wikipedia](https://es.wikipedia.org/wiki/Notaci%C3%B3n_de_Backus-Naur) · la BNF con sus variantes y ejemplos, en castellano
- [AST Explorer](https://astexplorer.net) · dibuja el árbol de sintaxis abstracta (AST, abstract syntax tree) de lo que escribas, para muchos lenguajes, en inglés

---

# El primer intérprete: evaluar por recursión estructural

*Ceiba 0.1 es una calculadora: enteros, booleanos, operadores y un condicional. Es el lenguaje más pequeño que todavía necesita un intérprete, y alcanza para ver las dos formas de decir qué significa un programa: una función recursiva en TypeScript y un conjunto de reglas de inferencia. Las dos se pueden comparar línea por línea, y con las reglas se demuestra, por inducción estructural, que cada programa tiene a lo sumo un valor.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lenguajes-de-programacion/03-primer-interprete.html.

El material de Computación está en proceso de curado: puede tener errores.

## Valores y expresiones: lo que se calcula y lo que ya está calculado

> **Imagínalo así.** Una calculadora de bolsillo tiene dos clases de cosas. Lo que tecleas, `(1 + 2) * 3`, es una expresión: una receta de cálculo que todavía no se hizo. Lo que aparece en la pantalla, `9`, es un valor: un resultado que no se puede reducir más. Entre los dos está el botón «=», y un intérprete es ese botón. Lo que este capítulo agrega a la calculadora es una descripción exacta de qué hace el botón, tan exacta que se puede demostrar algo sobre ella.

Ceiba 0.1 es la primera versión del lenguaje del curso. Tiene números enteros, los booleanos `true` y `false`, las operaciones aritméticas `+ - * / %`, las comparaciones `== != < <= > >=`, los conectores `&&`, `||` y `not`, el menos unario y el condicional `if … then … else …`. Todavía no tiene variables, funciones ni listas: llegan en los capítulos 4 y 5, y la figura muestra cómo crece el lenguaje y dónde está este capítulo.

*Diagrama: **Dónde estamos.** A la izquierda, las versiones de Ceiba: la 0.1 de este capítulo es la calculadora, y cada capítulo siguiente agrega una pieza (variables, funciones, tipos, estado, hasta la 1.0). A la derecha, la tubería de un intérprete: el texto pasa por el analizador del capítulo anterior, que produce el árbol, y el evaluador que se escribe aquí convierte el árbol en un valor.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/03-primer-interprete.html#03-diagrama-1))

Del [capítulo anterior](https://aaramirez.github.io/lenguajes-de-programacion/02-sintaxis-concreta-y-abstracta.html) se hereda el árbol. En la versión 0.1 solo se usan seis de sus trece constructores: `Num`, `Bool`, `Op`, `Not`, `Neg` e `If`. Los conectores `&&` y `||` no cuentan: son azúcar sintáctica y el analizador los traduce a `If`, así que `a && b` llega al evaluador como `if a then b else false`. La separación entre expresión y valor se escribe en el tipo:

```
// Ceiba 0.1: solo hay enteros y booleanos (en los capítulos 4 y 5 el tipo crece)
type Valor = number | boolean;
```

En Ceiba, `int` es un entero de 63 bits con aritmética modular, como en OCaml (lo fija el [capítulo 14](https://aaramirez.github.io/lenguajes-de-programacion/14-objetos-modulos-y-macros.html)). El intérprete en TypeScript y los laboratorios usan los `number` de JavaScript, exactos hasta $2^{53}$: los teoremas de este capítulo valen en ese rango.

**Definición 3.1** (valor). Un **valor** (*value*) es una expresión que ya no se puede evaluar más: el resultado de un cálculo. En Ceiba 0.1 los valores son los enteros $n$ y los booleanos $b \in \{\mathsf{true}, \mathsf{false}\}$. Cada valor es a la vez una expresión (`Num n`, `Bool b`), pero no toda expresión es un valor: `1 + 2` es una expresión y `3` es un valor.

La distinción es pequeña, y el curso la usa en todo lo que sigue. En el capítulo 5 los valores incluirán funciones con su entorno (las clausuras), y entonces ya no serán un subconjunto de las expresiones. Por ahora se pueden pensar de las dos maneras.

## Un evaluador por recursión estructural sobre el árbol

Evaluar una expresión es una función `evaluar(e: Expr): Valor`, y se define por **recursión estructural**: una cláusula por constructor, y las llamadas recursivas se hacen solo sobre los hijos. Si la expresión es un número, el resultado es ese número. Si es una operación, se evalúan los dos operandos y se combinan los valores. Esa es toda la idea, y el programa la repite seis veces:

```
function evaluar(e: Expr): Valor {
  switch (e.nodo) {
    case "Num": return e.n;
    case "Bool": return e.b;
    case "Op": return delta(e.op, evaluar(e.izq), evaluar(e.der));
    case "Not": return !booleano(evaluar(e.e));
    case "Neg": return -entero(evaluar(e.e));
    case "If": return booleano(evaluar(e.cond)) ? evaluar(e.entonces) : evaluar(e.sino);
    default: throw new ErrorCeiba(`Error: Ceiba 0.1 todavía no tiene ${e.nodo}`);
  }
}
```

La función `delta` es la tabla de las **operaciones primitivas**: recibe el operador y los dos valores y devuelve el resultado, o falla cuando la operación no tiene sentido. Se escribe $\delta$ en las reglas y se define a mano, una vez, para todos los operadores. Las funciones `entero` y `booleano` comprueban que un valor sea del tipo esperado (se verán en la siguiente sección); todo el código está en la práctica.

La figura sigue la evaluación de `(1 + 2) * 3`. La raíz es un producto: `evaluar` se llama sobre el operando izquierdo, que es una suma y llama a su vez sobre `1` y sobre `2`; devuelve 3; después evalúa el `3` de la derecha y combina con `delta`. La pila de llamadas del programa **es** el recorrido del árbol, y cada nodo se visita una vez.

*Diagrama: **Evaluar `(1 + 2) * 3`.** A la izquierda, el árbol con el orden en que `evaluar` visita cada nodo (de 1 a 5). A la derecha, la pila de llamadas en tres instantes: dentro de `1`, dentro de `2` y al volver con el producto. Los valores suben por el árbol de las hojas a la raíz, y el resultado, 9, es el de la raíz.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/03-primer-interprete.html#03-diagrama-2))

Dos propiedades de esta definición importan para lo que sigue. Primera: `evaluar` **termina** siempre. Cada llamada recursiva es sobre un hijo, un árbol estrictamente menor, y un árbol no tiene cadenas infinitas hacia abajo. Segunda: `evaluar` está **definida** para algunas expresiones y para otras falla con una excepción, y esa diferencia es el tema de la sección siguiente.

**Proposición 3.2** (terminación del evaluador). Para toda expresión $e$ de Ceiba 0.1, `evaluar(e)` termina: devuelve un valor o lanza una excepción, y hace en total a lo sumo una llamada por nodo de $e$.

**Demostración · [Proposición 3.2](https://aaramirez.github.io/lenguajes-de-programacion/03-primer-interprete.html#c3-prop-terminacion).** Por inducción estructural sobre $e$, con $|e|$ el número de nodos (la función `tamano` del capítulo anterior). Si $e$ es `Num` o `Bool`, la función responde sin llamadas recursivas: una llamada, y $|e| = 1$. Si $e$ tiene hijos $e_1$ (y $e_2$, $e_3$ si los hay), `evaluar(e)` llama a `evaluar` solo sobre los hijos que necesita, a lo sumo uno por hijo, y después llama a `delta`, `entero` o `booleano`, que no son recursivas y terminan. Por hipótesis de inducción cada llamada sobre $e_i$ termina con a lo sumo $|e_i|$ llamadas, y la excepción de una llamada interrumpe todo sin más trabajo. El total es a lo sumo $1 + \sum |e_i| = |e|$. $\blacksquare$

∎

### Práctica (en la terminal): Corre el evaluador de Ceiba 0.1

Vas a guardar el evaluador completo en un archivo, correrlo sobre once programas y cambiarlo para ver cómo responde cada caso del `switch`. Los últimos cuatro programas se atascan: por qué, lo explica la sección siguiente. Necesitas Node.js 22 o más reciente (desde la 22.18 ejecuta TypeScript directamente); `node --version` dice cuál tienes. Si no puedes instalarlo, pega el código en el TypeScript Playground (https://www.typescriptlang.org/play) y mira la consola.

```
# Windows (PowerShell)
node --version
New-Item -ItemType Directory -Force $HOME\lenguajes | Out-Null
cd $HOME\lenguajes

# macOS y Linux
node --version
mkdir -p ~/lenguajes
cd ~/lenguajes
```

1. Guarda este programa como `ceiba01.ts`:

```
type Expr =
  | { nodo: "Num"; n: number }
  | { nodo: "Bool"; b: boolean }
  | { nodo: "Var"; nombre: string }
  | { nodo: "Op"; op: string; izq: Expr; der: Expr }
  | { nodo: "Not"; e: Expr }
  | { nodo: "Neg"; e: Expr }
  | { nodo: "If"; cond: Expr; entonces: Expr; sino: Expr }
  | { nodo: "Let"; nombre: string; valor: Expr; cuerpo: Expr }
  | { nodo: "Fun"; param: string; cuerpo: Expr }
  | { nodo: "App"; fn: Expr; arg: Expr }
  | { nodo: "LetRec"; nombre: string; valor: Expr; cuerpo: Expr }
  | { nodo: "Nil" }
  | { nodo: "Cons"; cabeza: Expr; cola: Expr };

type Valor = number | boolean;

class ErrorCeiba extends Error {}

const tipo = (v: Valor): string => (typeof v === "number" ? "int" : "bool");

function entero(v: Valor): number {
  if (typeof v !== "number") throw new ErrorCeiba(`Error de tipo: se esperaba int y llegó ${tipo(v)}`);
  return v;
}

function booleano(v: Valor): boolean {
  if (typeof v !== "boolean") throw new ErrorCeiba(`Error de tipo: se esperaba bool y llegó ${tipo(v)}`);
  return v;
}

// δ: la tabla de operaciones primitivas, una función parcial
function delta(op: string, v1: Valor, v2: Valor): Valor {
  if (op === "==" || op === "!=") {
    if (tipo(v1) !== tipo(v2)) throw new ErrorCeiba(`Error de tipo: se esperaba ${tipo(v1)} y llegó ${tipo(v2)}`);
    return op === "==" ? v1 === v2 : v1 !== v2;
  }
  const n1 = entero(v1);
  const n2 = entero(v2);
  switch (op) {
    case "+": return n1 + n2;
    case "-": return n1 - n2;
    case "*": return n1 * n2;
    case "/":
      if (n2 === 0) throw new ErrorCeiba("Error: división por cero");
      return Math.trunc(n1 / n2);
    case "%":
      if (n2 === 0) throw new ErrorCeiba("Error: división por cero");
      return n1 - n2 * Math.trunc(n1 / n2);
    case "<": return n1 < n2;
    case "<=": return n1 <= n2;
    case ">": return n1 > n2;
    case ">=": return n1 >= n2;
    default: throw new ErrorCeiba(`Error: operador desconocido ${op}`);
  }
}

function evaluar(e: Expr): Valor {
  switch (e.nodo) {
    case "Num": return e.n;
    case "Bool": return e.b;
    case "Op": return delta(e.op, evaluar(e.izq), evaluar(e.der));
    case "Not": return !booleano(evaluar(e.e));
    case "Neg": return -entero(evaluar(e.e));
    case "If": return booleano(evaluar(e.cond)) ? evaluar(e.entonces) : evaluar(e.sino);
    default: throw new ErrorCeiba(`Error: Ceiba 0.1 todavía no tiene ${e.nodo}`);
  }
}

// Constructores cortos para armar árboles a mano (todavía no hay analizador en este archivo)
const num = (n: number): Expr => ({ nodo: "Num", n });
const bool = (b: boolean): Expr => ({ nodo: "Bool", b });
const op = (o: string, izq: Expr, der: Expr): Expr => ({ nodo: "Op", op: o, izq, der });
const no = (e: Expr): Expr => ({ nodo: "Not", e });
const neg = (e: Expr): Expr => ({ nodo: "Neg", e });
const si = (cond: Expr, entonces: Expr, sino: Expr): Expr => ({ nodo: "If", cond, entonces, sino });

const pruebas: [string, Expr][] = [
  ["(1 + 2) * 3", op("*", op("+", num(1), num(2)), num(3))],
  ["1 - 2 - 3", op("-", op("-", num(1), num(2)), num(3))],
  ["1 - (2 - 3)", op("-", num(1), op("-", num(2), num(3)))],
  ["if 3 > 2 then 1 + 2 else 1 / 0", si(op(">", num(3), num(2)), op("+", num(1), num(2)), op("/", num(1), num(0)))],
  ["false && 1 / 0 == 0", si(bool(false), op("==", op("/", num(1), num(0)), num(0)), bool(false))],
  ["not (1 < 2) || 3 == 3", si(no(op("<", num(1), num(2))), bool(true), op("==", num(3), num(3)))],
  ["-7 / 2", op("/", neg(num(7)), num(2))],
  ["1 / 0", op("/", num(1), num(0))],
  ["1 + true", op("+", num(1), bool(true))],
  ["if 1 then 2 else 3", si(num(1), num(2), num(3))],
  ["if true then 1 else (1 + true)", si(bool(true), num(1), op("+", num(1), bool(true)))],
];

for (const [texto, arbol] of pruebas) {
  try {
    console.log(`${texto.padEnd(34)} => ${evaluar(arbol)}`);
  } catch (error) {
    if (!(error instanceof ErrorCeiba)) throw error;
    console.log(`${texto.padEnd(34)} => ${error.message}`);
  }
}
```

2. Corre `node ceiba01.ts`.
3. Cambia en `delta` la línea de `"/"` para que devuelva `n1 / n2` sin `Math.trunc` y corre de nuevo; mira el resultado de `-7 / 2`. Deshaz el cambio.
4. Agrega a `pruebas` la línea `["(1 + 2) * 3 == 9", op("==", op("*", op("+", num(1), num(2)), num(3)), num(9))]` y corre otra vez.

**Qué observar:** cada línea de la salida es el valor del árbol, o el mensaje del primer nodo atascado. `if 3 > 2 then 1 + 2 else 1 / 0` da 3, y `false && 1 / 0 == 0` da `false`: la división por cero está en una rama que no se evalúa. En cambio `1 / 0` da el error de dominio, `1 + true` y `if 1 then 2 else 3` dan errores de tipo, y `if true then 1 else (1 + true)` da 1, porque el error está en la rama que no se visita (la comprobación es dinámica). `-7 / 2` da −3, truncado hacia cero. En el paso 3, sin `Math.trunc`, el resultado es −3.5, que no es un entero: `delta` dejaría de ser una operación sobre enteros, y por eso el redondeo es parte de la definición del operador y no un detalle del lenguaje anfitrión.

## Booleanos, condicionales y errores en tiempo de ejecución

El condicional es el único constructor que no evalúa todos sus hijos. `if c then a else b` evalúa primero `c`; si da `true` evalúa `a` y nunca toca `b`; si da `false` evalúa `b` y nunca toca `a`. La figura lo dibuja, y también muestra que `&&` y `||` heredan esa conducta por ser azúcar de `if`: `a && b` no evalúa `b` cuando `a` es falso.

*Diagrama: **El condicional evalúa una sola rama.** Arriba, `if 3 > 2 then 1 + 2 else 1 / 0`: la condición vale `true`, solo se visita la rama `then` (en color) y la rama `else`, que dividiría por cero, queda sin tocar. Abajo, las dos traducciones: `a && b` es `if a then b else false` y `a || b` es `if a then true else b`.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/03-primer-interprete.html#03-diagrama-3))

Esa propiedad se llama **evaluación en cortocircuito** (*short-circuit evaluation*), y no es un detalle: `false && 1 / 0 == 0` vale `false` en Ceiba, porque la división nunca se ejecuta. Los lenguajes que evalúan los dos lados de `&&` dan un error en el mismo programa. Y nada de lo anterior es lo que hacen `+` o `*`, que sí evalúan sus dos operandos.

¿Qué pasa con un programa sin sentido, como `1 + true`? Ceiba 0.1 no tiene un verificador de tipos: el programa se acepta y falla cuando el evaluador llega al nodo. Hay dos fuentes de fallo, y las dos están en `delta`, `entero` y `booleano`:

```
const tipo = (v: Valor): string => (typeof v === "number" ? "int" : "bool");

function entero(v: Valor): number {
  if (typeof v !== "number") throw new ErrorCeiba(`Error de tipo: se esperaba int y llegó ${tipo(v)}`);
  return v;
}

// dentro de delta
case "/":
  if (n2 === 0) throw new ErrorCeiba("Error: división por cero");
  return Math.trunc(n1 / n2);
```

El **error de tipo** (`1 + true`, `not 3`, `if 1 then 2 else 3`) es un valor del tipo equivocado donde la operación espera otro. El **error de dominio** (`1 / 0`) es un valor del tipo correcto, pero fuera de lo que la operación puede calcular. Cuando ocurre alguno, se dice que la expresión está **atascada** (*stuck*): no tiene valor, y `evaluar` lanza una excepción.

Como la comprobación ocurre cuando se ejecuta, se llama **comprobación dinámica** (*dynamic checking*), y tiene una consecuencia que sorprende: `if true then 1 else (1 + true)` vale 1, porque el error está en una rama que no se visita. En el capítulo 9 el verificador de tipos rechazará ese programa **antes** de correr, y Robin Milner resumió lo que se gana con una frase que se demuestra allí: los programas bien tipados «no se atascan» (*well-typed programs can't go wrong*, 1978). Para eso hay que escribir con precisión qué significa atascarse, y ese es el trabajo de las reglas.

Dos decisiones de diseño quedan fijadas en `delta`. La división es entera y **trunca hacia cero**: `-7 / 2` vale −3, y `%` cumple $n_1 = n_2 \cdot (n_1 / n_2) + (n_1 \% n_2)$, así que `-7 % 2` vale −1. Es lo que hacen C, Java, JavaScript y OCaml; Python redondea hacia abajo y da −4 y 1. Y `==` y `!=` exigen que los dos valores sean del mismo tipo: `1 == true` es un error y no `false`.

### Práctica (en la terminal): La división de Ceiba frente a la de Python y la de JavaScript

El operador `/` de Ceiba hace lo que la regla de $\delta$ dice. Los lenguajes reales tomaron otras decisiones para el mismo símbolo, y se ven con dos líneas cada uno. Necesitas Python 3 y Node.js.

```
# Windows (PowerShell)
python -c "print(-7 // 2, -7 % 2)"
python -c "print(1 / 0)"
node -e "console.log(Math.trunc(-7 / 2), -7 % 2)"
node -e "console.log(1 / 0)"

# macOS y Linux
python3 -c "print(-7 // 2, -7 % 2)"
python3 -c "print(1 / 0)"
node -e "console.log(Math.trunc(-7 / 2), -7 % 2)"
node -e "console.log(1 / 0)"
```

1. Compara las dos primeras salidas: la división entera y el resto de −7 entre 2, en Python y en JavaScript.
2. Mira lo que hace cada lenguaje con `1 / 0`.

**Qué observar:** Python da −4 y 1 (la división entera redondea hacia abajo y el resto lleva el signo del divisor); JavaScript da −3 y −1 (trunca hacia cero), que es lo que hace `delta` en Ceiba. En `1 / 0`, Python lanza `ZeroDivisionError` y JavaScript responde `Infinity`: un caso donde $\delta$ no está definida en un lenguaje y sí en el otro, con un valor que en Ceiba ni siquiera existe. Cada lenguaje tiene su propia tabla $\delta$, y la semántica de `/` está en esa tabla, no en el símbolo.

## Reglas de inferencia: la semántica de paso grande (natural)

El evaluador dice qué hace el programa, pero está escrito en TypeScript, y para demostrar algo sobre Ceiba haría falta demostrarlo sobre TypeScript. La **semántica operacional** (*operational semantics*) describe el significado con un sistema de reglas más pequeño que el lenguaje. La de **paso grande** (*big-step*) o **natural**, propuesta por Gilles Kahn en 1987, responde con un solo **juicio** (*judgment*): «la expresión $e$ evalúa al valor $v$», que se escribe

$$
e \Downarrow v.
$$

Un juicio es una afirmación que puede ser verdadera o no. Las **reglas de inferencia** (*inference rules*) dicen cuándo lo es. Cada regla tiene arriba sus premisas, que son otros juicios, y abajo su conclusión; si no tiene premisas, es un axioma. Se lee: «si las premisas son verdaderas, la conclusión también».

**Definición 3.3** (evaluación de paso grande de Ceiba 0.1). El juicio $e \Downarrow v$ es la relación más pequeña entre expresiones y valores que cumple estas reglas, con $n$ un entero, $b$ un booleano y $v$, $v_1$, $v_2$ valores:

$$
\dfrac{}{\mathrm{Num}\ n \Downarrow n}\;\textsf{E-Num} \qquad \dfrac{}{\mathrm{Bool}\ b \Downarrow b}\;\textsf{E-Bool}
$$

$$
\dfrac{e_1 \Downarrow v_1 \qquad e_2 \Downarrow v_2 \qquad \delta(\oplus, v_1, v_2) = v}{\mathrm{Op}(\oplus, e_1, e_2) \Downarrow v}\;\textsf{E-Op}
$$

$$
\dfrac{e \Downarrow b}{\mathrm{Not}\ e \Downarrow \lnot b}\;\textsf{E-Not} \qquad \dfrac{e \Downarrow n}{\mathrm{Neg}\ e \Downarrow -n}\;\textsf{E-Neg}
$$

$$
\dfrac{e_1 \Downarrow \mathsf{true} \qquad e_2 \Downarrow v}{\mathrm{If}(e_1, e_2, e_3) \Downarrow v}\;\textsf{E-IfV} \qquad \dfrac{e_1 \Downarrow \mathsf{false} \qquad e_3 \Downarrow v}{\mathrm{If}(e_1, e_2, e_3) \Downarrow v}\;\textsf{E-IfF}
$$

La función parcial $\delta$ define cada operador sobre valores: $\delta(\oplus, n_1, n_2)$ es $n_1 + n_2$, $n_1 - n_2$ o $n_1 \cdot n_2$ para `+`, `-` y `*`; para `/` y `%` está definida solo cuando $n_2 \neq 0$ y da el cociente truncado hacia cero y su resto; para las comparaciones da el booleano correspondiente; y para `==` y `!=` está definida cuando los dos valores son del mismo tipo. En cualquier otro caso $\delta$ **no está definida**.

Las siete reglas son las seis cláusulas del evaluador (el `If` tiene dos reglas), escritas al revés. Cada regla dice lo mismo que una línea de `evaluar`: las premisas son las llamadas recursivas, y la conclusión es el valor devuelto. La figura pone cada regla junto a su código.

*Diagrama: **Cada regla es un caso del evaluador.** A la izquierda, cinco de las siete reglas: `E-Num`, `E-Bool`, `E-Op`, `E-IfV` y `E-IfF` (`E-Not` y `E-Neg` son como `E-Op` con un solo hijo); a la derecha, la línea de `evaluar` que las implementa. Las premisas con `⇓` son las llamadas recursivas sobre los hijos; la premisa con $\delta$ es la llamada a `delta`; y las dos reglas del condicional, que son dos conclusiones para una misma forma, son las dos salidas del operador `? :`.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/03-primer-interprete.html#03-diagrama-5))

El texto de la definición dice «la más pequeña» por una razón: son todos los pares $(e, v)$ que se pueden **construir** aplicando las reglas, y ninguno más. Esa cláusula hace que `1 / 0 ⇓ v` sea falso para todo $v$, aunque ninguna regla lo diga: no hay manera de construirlo, porque $\delta(/, 1, 0)$ no está definida y `E-Op` es la única regla para `Op`. **Atascarse es no tener derivación.** Nótese también qué no está en la lista: no hay una regla para `&&` ni para `||`, porque son azúcar; y no hay regla de error, porque un error no es un valor.

## Derivaciones: la evaluación como un árbol de pruebas

Un juicio $e \Downarrow v$ es verdadero cuando se puede construir con las reglas, y esa construcción es un objeto con forma de árbol.

**Definición 3.4** (derivación). Una **derivación** (*derivation*) de $e \Downarrow v$ es un árbol finito cuya raíz es $e \Downarrow v$ y en el que cada nodo es la conclusión de una regla, con sus premisas como hijos. Las hojas son axiomas (`E-Num` y `E-Bool`). La derivación de $e \Downarrow v$ existe si y solo si $e \Downarrow v$ es verdadero.

La derivación de `(1 + 2) * 3 ⇓ 9` se escribe con las premisas encima de la raya:

$$
\dfrac{\dfrac{\dfrac{}{1 \Downarrow 1}\;\textsf{E-Num} \quad \dfrac{}{2 \Downarrow 2}\;\textsf{E-Num} \quad \delta(+, 1, 2) = 3}{1 + 2 \Downarrow 3}\;\textsf{E-Op} \qquad \dfrac{}{3 \Downarrow 3}\;\textsf{E-Num} \qquad \delta(*, 3, 3) = 9}{(1 + 2) * 3 \Downarrow 9}\;\textsf{E-Op}
$$

El árbol de derivación tiene **la misma forma que el árbol de la expresión**: un nodo de la derivación por cada nodo de la expresión que `evaluar` visita. Por eso la pila de llamadas de la sección anterior y la derivación son el mismo dibujo, uno en el tiempo y otro en el espacio. En el condicional la derivación es más pequeña que el árbol: solo aparece la rama que se evaluó.

*Diagrama: **Derivación de `if 3 > 2 then 1 + 2 else 1 / 0 ⇓ 3`.** La raíz es `E-IfV`, con dos premisas: la condición `3 > 2 ⇓ true` (con `E-Op` y dos `E-Num`) y la rama `then`, `1 + 2 ⇓ 3`. La rama `else`, `1 / 0`, **no tiene derivación** y no hace falta: la regla no la menciona. Por eso la expresión tiene un valor aunque una de sus partes se atasque.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/03-primer-interprete.html#03-diagrama-4))

Para escribir derivaciones a mano conviene un orden: se mira la forma de la expresión, que decide qué regla aplica; se escriben las premisas; se resuelve cada una con el mismo método, hasta llegar a las hojas. En el laboratorio la máquina lo hace sola, un paso por vez, y el árbol de derivación se va construyendo en el orden en que `evaluar` lo recorre. Cuando la expresión se atasca, el laboratorio marca el nodo culpable y deja el árbol sin completar, que es exactamente lo que significa «no tiene derivación».

> **Laboratorio interactivo: Escribe una expresión de Ceiba y recórrela paso a paso: el laboratorio construye el árbol de derivación una regla por vez**
>
> Con «Siguiente» se aplica la próxima regla en el orden en que `evaluar` recorre el árbol; el recuadro de abajo dice qué regla se usó y por qué. Prueba primero `(1 + 2) * 3`, y después `if 3 > 2 then 1 + 2 else 1 / 0`, que no visita la rama de la división. Después pruébalo con errores: `1 + true`, `1 / 0` y `if 1 then 2 else 3`, y mira en qué nodo se detiene la derivación y qué mensaje daría `evaluar`.
>
> La derivación crece de las hojas a la raíz, en el orden en que `evaluar` termina cada llamada. El borde grueso marca la regla recién aplicada. Fíjate en el `if`: la rama que no se elige nunca entra al árbol. Prueba `false && 1 / 0 == 0` (el `&&` se traduce a un `if`) y `1 + true`, donde ninguna regla se puede aplicar.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/03-primer-interprete.html#03-lab-1

## Demostrar por inducción estructural que la evaluación es determinista

Ahora se puede formular una propiedad sobre **todas** las expresiones y demostrarla. La que interesa primero es el **determinismo** (*determinism*): un programa no puede tener dos valores distintos. Parece evidente, porque el evaluador es una función, pero la semántica son reglas, y un conjunto de reglas puede ser ambiguo: basta una regla de más, o una $\delta$ que no sea función, para que una expresión tenga dos derivaciones con resultados distintos. El determinismo es una propiedad de las **reglas**, y se demuestra sobre ellas.

El primer paso es un **lema de inversión** (*inversion lemma*). Dice, para cada forma de expresión, cuál fue la última regla de cualquier derivación de ella.

**Lema 3.5** (inversión). Si $e \Downarrow v$, entonces según la forma de $e$:

1. Si $e = \mathrm{Num}\ n$, entonces $v = n$.
2. Si $e = \mathrm{Bool}\ b$, entonces $v = b$.
3. Si $e = \mathrm{Op}(\oplus, e_1, e_2)$, entonces existen $v_1$ y $v_2$ con $e_1 \Downarrow v_1$, $e_2 \Downarrow v_2$ y $\delta(\oplus, v_1, v_2) = v$.
4. Si $e = \mathrm{Not}\ e_1$, entonces $e_1 \Downarrow b$ para algún $b$, y $v = \lnot b$.
5. Si $e = \mathrm{Neg}\ e_1$, entonces $e_1 \Downarrow n$ para algún $n$, y $v = -n$.
6. Si $e = \mathrm{If}(e_1, e_2, e_3)$, entonces $e_1 \Downarrow \mathsf{true}$ y $e_2 \Downarrow v$, o bien $e_1 \Downarrow \mathsf{false}$ y $e_3 \Downarrow v$.

**Demostración · [Lema 3.5](https://aaramirez.github.io/lenguajes-de-programacion/03-primer-interprete.html#c3-lema-inversion).** Una derivación de $e \Downarrow v$ termina en una regla cuya conclusión tiene la forma de $e$. Mirando la definición, cada forma de expresión es la conclusión de exactamente una regla, salvo `If`, que lo es de dos: `Num` solo de `E-Num`, `Bool` de `E-Bool`, `Op` de `E-Op`, `Not` de `E-Not`, `Neg` de `E-Neg`, e `If` de `E-IfV` y `E-IfF`. Entonces la última regla es la única posible (o una de las dos, en `If`), y sus premisas son exactamente lo que se afirma en cada punto. $\blacksquare$

∎

El lema parece trivial, y no lo es: usa que las reglas son **dirigidas por la sintaxis** (*syntax-directed*), es decir, que la forma de la expresión determina qué reglas pueden aplicarse. Si alguien agregara una regla `E-Magia` que concluyera `Num n ⇓ 0`, el lema, y el teorema que sigue, dejarían de ser ciertos. Ahora el teorema.

**Teorema 3.6** (determinismo de la evaluación). Si $e \Downarrow v_1$ y $e \Downarrow v_2$, entonces $v_1 = v_2$.

**Demostración · [Teorema 3.6](https://aaramirez.github.io/lenguajes-de-programacion/03-primer-interprete.html#c3-teo-determinismo).** Por inducción estructural sobre $e$. Sea $P(e)$ la propiedad «para todos $v_1$ y $v_2$, si $e \Downarrow v_1$ y $e \Downarrow v_2$ entonces $v_1 = v_2$». Hay que probar $P(e)$ para cada constructor, suponiendo $P$ de sus hijos.

**Caso $e = \mathrm{Num}\ n$.** Por el lema de inversión (1), $v_1 = n$ y $v_2 = n$, así que $v_1 = v_2$. No hay hipótesis de inducción porque no hay hijos.

**Caso $e = \mathrm{Bool}\ b$.** Igual, por (2): $v_1 = b = v_2$.

**Caso $e = \mathrm{Op}(\oplus, e_1, e_2)$.** Hipótesis de inducción: $P(e_1)$ y $P(e_2)$. Por inversión (3), aplicada a cada derivación, existen $a_1, a_2$ con $e_1 \Downarrow a_1$, $e_2 \Downarrow a_2$ y $\delta(\oplus, a_1, a_2) = v_1$, y existen $b_1, b_2$ con $e_1 \Downarrow b_1$, $e_2 \Downarrow b_2$ y $\delta(\oplus, b_1, b_2) = v_2$. Por $P(e_1)$ aplicada a $e_1 \Downarrow a_1$ y $e_1 \Downarrow b_1$, resulta $a_1 = b_1$. Por $P(e_2)$, $a_2 = b_2$. Como $\delta$ es una **función** (da a lo sumo un valor para cada operador y par de valores), $v_1 = \delta(\oplus, a_1, a_2) = \delta(\oplus, b_1, b_2) = v_2$.

**Caso $e = \mathrm{Not}\ e_1$.** Hipótesis: $P(e_1)$. Por inversión (4), $e_1 \Downarrow a$ con $v_1 = \lnot a$, y $e_1 \Downarrow b$ con $v_2 = \lnot b$. Por $P(e_1)$, $a = b$, y entonces $v_1 = \lnot a = \lnot b = v_2$.

**Caso $e = \mathrm{Neg}\ e_1$.** Idéntico, con $-a$ en lugar de $\lnot a$.

**Caso $e = \mathrm{If}(e_1, e_2, e_3)$.** Hipótesis: $P(e_1)$, $P(e_2)$ y $P(e_3)$. Por inversión (6), cada una de las dos derivaciones usó `E-IfV` o `E-IfF`, y hay cuatro combinaciones.

- Las dos usaron `E-IfV`: $e_2 \Downarrow v_1$ y $e_2 \Downarrow v_2$. Por $P(e_2)$, $v_1 = v_2$.
- Las dos usaron `E-IfF`: $e_3 \Downarrow v_1$ y $e_3 \Downarrow v_2$. Por $P(e_3)$, $v_1 = v_2$.
- La primera usó `E-IfV` y la segunda `E-IfF`: entonces $e_1 \Downarrow \mathsf{true}$ y $e_1 \Downarrow \mathsf{false}$. Por $P(e_1)$, $\mathsf{true} = \mathsf{false}$, que es **falso**. Este caso es imposible: las dos derivaciones no pueden diferir en la regla, y no hay nada más que probar.
- La primera usó `E-IfF` y la segunda `E-IfV`: igual que la anterior.

En todos los casos posibles $v_1 = v_2$. Como los seis constructores están cubiertos, $P(e)$ vale para toda expresión $e$. $\blacksquare$

∎

La demostración tiene una forma que se repetirá en todo el curso: un caso por constructor, la hipótesis de inducción sobre los hijos, el lema de inversión para abrir la derivación y, en cada caso, la propiedad de la función auxiliar. Aquí esa función es $\delta$. Si alguien agrega un operador cuyo $\delta$ no es una función, la prueba falla en el caso `Op` y en ningún otro: el ejercicio 6 lo muestra con un operador aleatorio. Así se ve para qué sirve la demostración: dice **dónde mirar** cuando el lenguaje cambia.

La figura resume la estructura de la prueba: el argumento central usa dos derivaciones de la misma expresión y las comprime hijo por hijo, con la hipótesis de inducción.

*Diagrama: **Cómo se demuestra el determinismo.** Se parte de dos derivaciones de la misma expresión, con valores $v_1$ y $v_2$. En cada nodo, el lema de inversión dice que las dos derivaciones usaron la misma regla (o, en el `If`, una contradicción), y la hipótesis de inducción identifica los valores de los hijos, uno por uno. Con $\delta$ función, los valores de la raíz coinciden.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/03-primer-interprete.html#03-diagrama-6))

Falta un último paso para cerrar el círculo: que lo que se demostró sobre las reglas valga para el programa. Es el teorema de **adecuación** (*adequacy*), que justifica llamar a las reglas «la semántica» del evaluador.

**Teorema 3.7** (adecuación del evaluador). Para toda expresión $e$ y todo valor $v$ (con enteros dentro del rango exacto de `number`), `evaluar(e)` devuelve $v$ si y solo si $e \Downarrow v$. En particular, `evaluar(e)` lanza una excepción si y solo si no existe $v$ con $e \Downarrow v$.

**Demostración · [Teorema 3.7](https://aaramirez.github.io/lenguajes-de-programacion/03-primer-interprete.html#c3-teo-adecuacion).** Por inducción estructural sobre $e$, en las dos direcciones a la vez. Caso `Num n`: `evaluar` devuelve $n$, y `E-Num` da $\mathrm{Num}\ n \Downarrow n$; por inversión (1), es el único valor. `Bool` es igual. Caso `Op`$(\oplus, e_1, e_2)$: `evaluar(e)` evalúa `evaluar(e1)` y `evaluar(e2)`, y devuelve $v$ si y solo si las dos devuelven valores $v_1$ y $v_2$ y `delta` devuelve $v$ con ellos. Por hipótesis de inducción, esto ocurre si y solo si $e_1 \Downarrow v_1$ y $e_2 \Downarrow v_2$, y por la definición de `delta`, si y solo si $\delta(\oplus, v_1, v_2) = v$. Por `E-Op` y por inversión (3), es lo mismo que $e \Downarrow v$. `Not` y `Neg` son análogos. Caso `If`$(e_1, e_2, e_3)$: `evaluar(e)` devuelve $v$ si y solo si `evaluar(e1)` devuelve `true` y `evaluar(e2)` devuelve $v$, o `evaluar(e1)` devuelve `false` y `evaluar(e3)` devuelve $v$. Por hipótesis de inducción y por inversión (6), es lo mismo que $e \Downarrow v$. La segunda afirmación sale de la primera y de la proposición de terminación: `evaluar` termina, y si no devuelve ningún valor es que lanzó una excepción. $\blacksquare$

∎

Con la adecuación, el determinismo de las reglas y el hecho de que `evaluar` sea una función dicen lo mismo desde dos lados, y la segunda mirada tiene un valor propio. Las reglas se pueden leer, discutir y demostrar sin abrir el intérprete, y el intérprete se puede probar contra ellas. Esa es la función de una semántica formal, y el capítulo 7 la lleva al caso completo, con entornos y con los pasos pequeños de una máquina.

> **Laboratorio interactivo: Agrega un operador nuevo a Ceiba: escribe su regla, su caso en el intérprete, y pruébalo en vivo**
>
> Elige un preajuste (`**`, `%%` o `<=>`) o escribe el tuyo: un símbolo, un nivel de precedencia, una asociatividad, un tipo de resultado y el cuerpo de $\delta$. El laboratorio muestra la regla de inferencia que resulta, el caso que habría que agregar a `delta` en TypeScript y la derivación de lo que escribas. El preajuste `<?>` devuelve un número al azar: el laboratorio advierte que su $\delta$ no es una función y muestra por qué se rompe el determinismo.
>
> El intérprete de arriba es el de la página: lo que escribes entra de verdad en `delta` y en el analizador, con el nivel y la asociatividad que elijas. Prueba `2 ** 3 ** 2` con asociatividad derecha (512) y con izquierda (64); prueba `-7 %% 3` contra `-7 % 3`; y elige «Elige uno al azar»: `delta` deja de ser una función y el teorema de determinismo deja de valer.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/03-primer-interprete.html#03-lab-2

> **Un caso real.** Una distribuidora de la región tenía un pequeño motor de reglas para calcular descuentos: `si plan == "premium" entonces 100 / cuotas sino 0`. Funcionó hasta que alguien probó una cuenta sin cuotas, y el motor cayó con una división por cero en una regla cuyo `sino` ni siquiera aplicaba a esa cuenta. El motor evaluaba las dos ramas antes de elegir una, y el error estaba en la que se iba a descartar. La corrección fue la de esta sección: evaluar primero la condición y después **solo** la rama elegida. Con la semántica escrita como reglas (`E-IfV` y `E-IfF`), el equipo la usó como especificación para las pruebas.

> **En la práctica.** **Dónde vive esto.** Una hoja de cálculo evalúa expresiones de Ceiba 0.1: en `=SI(A1=0; 0; 1/A1)` la división solo se calcula cuando `A1` no es cero, porque `SI` evalúa una sola rama, igual que el `If` de este capítulo. Python hace lo mismo en `0 if a == 0 else 1 / a`. Las bases de datos SQL (*Structured Query Language*) evalúan `CASE WHEN … THEN … ELSE … END` de la misma manera, aunque con matices sobre el orden. Y las semánticas formales de lenguajes reales (la de WebAssembly, por ejemplo) se publican con reglas de este estilo, con premisas y conclusión, que los implementadores leen como especificación.

## Ejercicios

**Ejercicio 3.1** ★☆☆. Construye la derivación de `if 1 < 2 then 10 % 4 else 0 ⇓ 2`, escribiendo el nombre de cada regla usada.

**Pista.** La raíz es un `If`: ¿cuál de las dos reglas aplica, según lo que valga la condición? Después hace falta una derivación para la condición y otra para la rama elegida, y cada una usa `E-Op` con dos axiomas.

**Solución.** La condición `1 < 2` tiene derivación con `E-Op`: `1 ⇓ 1` y `2 ⇓ 2` por `E-Num`, y $\delta(<, 1, 2) = \mathsf{true}$. Por `E-IfV`, falta derivar la rama `then`, `10 % 4 ⇓ 2`: `E-Op` con `10 ⇓ 10` y `4 ⇓ 4` por `E-Num` y $\delta(\%, 10, 4) = 10 - 4 \cdot 2 = 2$. Por `E-IfV`, el `If` evalúa a 2. La rama `else`, `0`, no aparece en la derivación.

**Ejercicio 3.2** ★☆☆. Calcula el valor de cada expresión, o di que se atasca y por qué: `-7 % 2`, `7 / -2`, `not (1 == 1) || 2 > 3`, `1 == true`, `-(3 - 5)`.

**Pista.** Recuerda cómo trunca `/` y cuál es el resto que va con ese cociente. Un atasco es un error de tipo o de dominio.

**Solución**

`-7 % 2` vale −1, porque −7 / 2 trunca a −3 y −7 − 2·(−3) = −1. `7 / -2` da −3. `not (1 == 1) || 2 > 3` es `if not true then true else (2 > 3)`, que vale `false`. `1 == true` se atasca: `==` exige valores del mismo tipo y aquí son `int` y `bool`. `-(3 - 5)` vale 2.

**Ejercicio 3.3** ★☆☆. ¿Cuáles de estas expresiones tienen valor y cuáles no? `if true then 1 else (1 + true)`, `(1 + true) * 0`, `if false && (1 / 0 == 0) then 1 else 2`, `true || (1 < true)`.

**Pista.** Para cada una, pregunta qué nodos se visitan. Un nodo que no se visita no se puede atascar.

**Solución.** La primera vale 1: la rama con el error no se visita. La segunda se atasca: `*` evalúa sus dos operandos, y `1 + true` es un error de tipo, aunque se multiplique por cero. La tercera vale 2: `false && …` es `if false then … else false`, que no evalúa el lado derecho y da `false`. La cuarta vale `true`: `true || e` es `if true then true else e`.

**Ejercicio 3.4** ★★☆. Demuestra por inducción estructural que toda derivación de $e \Downarrow v$ tiene a lo sumo $|e|$ nodos, donde $|e|$ es el número de nodos de $e$.

**Pista.** Cuenta los nodos de la derivación en cada caso: un nodo para la conclusión más los de las premisas que son derivaciones. Las premisas con $\delta$ no son nodos. En el `If` las premisas son dos, no tres.

**Solución.** Sea $d(\pi)$ el número de nodos de una derivación $\pi$ de $e \Downarrow v$. Caso `Num` o `Bool`: la derivación es un axioma, $d = 1 = |e|$. Caso `Op`$(\oplus, e_1, e_2)$: por el lema de inversión la derivación termina en `E-Op`, con derivaciones $\pi_1$ y $\pi_2$ de los hijos; por hipótesis de inducción $d(\pi_i) \le |e_i|$, y $d = 1 + d(\pi_1) + d(\pi_2) \le 1 + |e_1| + |e_2| = |e|$. `Not` y `Neg`: $d = 1 + d(\pi_1) \le 1 + |e_1| = |e|$. Caso `If`$(e_1, e_2, e_3)$: por inversión hay una derivación $\pi_1$ de $e_1$ y una $\pi_2$ de $e_2$ (o de $e_3$); $d = 1 + d(\pi_1) + d(\pi_2) \le 1 + |e_1| + |e_2| \le |e|$, porque falta el tamaño de la rama que no se evalúa. Es un caso donde la desigualdad es estricta.

**Ejercicio 3.5** ★★☆. Agrega a Ceiba el operador `**` (potencia, `2 ** 3` vale 8) con la regla de $\delta$ y el caso de TypeScript. ¿Qué hay que decidir para el exponente negativo? ¿Cambia la demostración del determinismo?

**Pista.** Define $\delta(**, n_1, n_2)$ con una condición sobre $n_2$ y decide qué hace el intérprete cuando no se cumple. Mira qué propiedad de $\delta$ usa la demostración.

**Solución.** La regla es `E-Op` con $\delta(**, n_1, n_2) = n_1^{n_2}$, definida solo cuando $n_2 \ge 0$ (con exponente negativo no hay resultado entero, y se elige un atasco, como con la división por cero). El caso: `case "**": if (n2 < 0) throw new ErrorCeiba("Error: exponente negativo"); return n1 ** n2;`. La demostración del determinismo no cambia: el caso `Op` vale para cualquier $\delta$ que sea una función. Hay que agregar `**` a la gramática del capítulo 2 con su nivel y asociatividad (a la derecha, por convención), pero eso es sintaxis y no afecta a la semántica.

**Ejercicio 3.6** ★★☆. Agrega una constante `rand` con la regla $\dfrac{}{\mathsf{rand} \Downarrow n}$ para todo entero $n$. ¿Se rompe el determinismo? ¿En qué paso de la demostración? ¿Qué pasa con `evaluar`?

**Pista.** Piensa en una derivación de `rand ⇓ 1` y otra de `rand ⇓ 2`. Mira el lema de inversión y busca el caso que dejaría de ser cierto. Compara con la proposición de adecuación.

**Solución.** Se rompe en el caso de la propia constante: `rand ⇓ 1` y `rand ⇓ 2` son dos derivaciones de valores distintos, y el teorema es falso. Con la constante nueva, el lema de inversión dice «$v$ es cualquier entero» y no «$v = n$»; ninguna hipótesis de inducción lo corrige porque `rand` no tiene hijos. En los demás casos la demostración sigue funcionando (si los hijos fueran deterministas), y en el `If` se hereda el problema. `evaluar` no puede cumplir la adecuación con una función: devuelve un solo número por llamada, y las reglas dicen que cualquiera es válido. Por eso los lenguajes con aleatoriedad la tratan como un **efecto** (capítulo 12) y no como una constante.

**Ejercicio 3.7** ★★★. Supón que `&&` no es azúcar y tiene sus propias reglas: $\dfrac{e_1 \Downarrow \mathsf{false}}{e_1 \,\&\&\, e_2 \Downarrow \mathsf{false}}$ y $\dfrac{e_1 \Downarrow \mathsf{true} \quad e_2 \Downarrow b}{e_1 \,\&\&\, e_2 \Downarrow b}$. Demuestra que `e1 && e2` y `if e1 then e2 else false` tienen exactamente los mismos valores, y escribe la regla que haría de `&&` un operador estricto (que evalúa los dos lados). ¿Qué cambia en `false && 1 / 0 == 0`?

**Pista.** Para la equivalencia, aplica el lema de inversión a cada lado y compara. Para la regla estricta, ponla dentro de `E-Op`: ¿qué premisas tiene?

**Solución.** Si `e1 && e2 ⇓ v`, por las reglas nuevas hay dos casos: $e_1 \Downarrow \mathsf{false}$ y $v = \mathsf{false}$, que es `E-IfF` con la rama `false ⇓ false`; o $e_1 \Downarrow \mathsf{true}$ y $e_2 \Downarrow b$ con $v = b$, que es `E-IfV` con $e_2 \Downarrow v$. Recíprocamente, por inversión (6) un valor de `if e1 then e2 else false` sale de uno de esos dos casos, y se reconstruye con las reglas de `&&`. Para el operador estricto, $\delta(\&\&, b_1, b_2) = b_1 \wedge b_2$ dentro de `E-Op`, que exige $e_1 \Downarrow b_1$ y $e_2 \Downarrow b_2$. Entonces `false && 1 / 0 == 0` se atasca, porque `E-Op` necesita un valor para el lado derecho y `1 / 0` no lo tiene; con la regla en cortocircuito vale `false`. Dos reglas distintas para el mismo símbolo dan dos lenguajes distintos.

## La idea clave

Un intérprete es una función recursiva sobre el árbol, con una cláusula por constructor, y cada cláusula es una regla de la semántica. Ceiba 0.1 es una calculadora de enteros y booleanos: la expresión es lo que se calcula, el valor es lo ya calculado, y `evaluar(e: Expr): Valor` los relaciona. La semántica de paso grande dice lo mismo con reglas de inferencia, $e \Downarrow v$, donde una expresión atascada (`1 / 0`, `1 + true`) es la que no tiene derivación, y el condicional evalúa solo una rama. Con las reglas se demuestra, por inducción estructural y con un lema de inversión, que cada expresión tiene a lo sumo un valor, y la prueba señala exactamente qué se rompería si $\delta$ dejara de ser una función. El evaluador, además, es fiel a las reglas: devuelve $v$ si y solo si $e \Downarrow v$.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre una expresión y un valor?**
  Respuesta: Una expresión es un cálculo pendiente, como `1 + 2`; un valor es un resultado que ya no se reduce, como `3`. En Ceiba 0.1 los valores son los enteros y los booleanos.
- **¿Por qué `evaluar` siempre termina?**
  Respuesta: Porque cada llamada recursiva es sobre un hijo, un árbol más pequeño, y no hay cadenas infinitas hacia abajo. Hace a lo sumo una llamada por nodo.
- **¿Qué significa que una expresión se atasque?**
  Respuesta: Que no existe ningún valor $v$ con $e \Downarrow v$: ninguna derivación la concluye, porque $\delta$ no está definida (`1 / 0`) o el tipo no es el esperado (`1 + true`).
- **¿Cómo se lee una regla de inferencia?**
  Respuesta: Las premisas están arriba de la raya y la conclusión abajo: si las premisas son verdaderas, la conclusión también. Una regla sin premisas es un axioma.
- **¿Qué dice el lema de inversión y para qué se usa en la prueba del determinismo?**
  Respuesta: Dice cuál fue la última regla de cualquier derivación según la forma de la expresión. Se usa para abrir las dos derivaciones y aplicar la hipótesis de inducción a los hijos.
- **¿En qué caso de la prueba del determinismo se usa que $\delta$ es una función?**
  Respuesta: En el caso `Op`: las dos derivaciones dan los mismos valores para los hijos, y hace falta que $\delta$ dé un solo resultado para esos valores.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la semántica de paso pequeño (*small-step*) y en qué se diferencia de la de paso grande sobre programas que no terminan?
   Pista: busca «small-step vs big-step semantics non-termination».
2. ¿Qué es la semántica denotacional y cómo difiere de una semántica operacional?
   Pista: busca «denotational semantics Scott Strachey».
3. ¿Qué es la semántica operacional estructural de Plotkin y por qué se volvió la forma estándar de definir lenguajes?
   Pista: busca «structural operational semantics Plotkin 1981».
4. ¿Cómo representa OCaml un `int` de 63 bits, con un bit reservado para distinguirlo de un puntero, y qué pasa al desbordarlo?
   Pista: busca «OCaml 63-bit integers tagged representation».

## Para saber más

### Para saber más

- [Programming Languages: Application and Interpretation (Shriram Krishnamurthi)](https://www.plai.org/) · el libro libre que construye el intérprete de una calculadora y lo extiende capítulo a capítulo, en inglés
- [Operational semantics en Wikipedia](https://en.wikipedia.org/wiki/Operational_semantics) · paso grande, paso pequeño y sus variantes, con referencias a los textos originales, en inglés
- [Types and Programming Languages (Benjamin Pierce)](https://www.cis.upenn.edu/~bcpierce/tapl/) · el capítulo 3 es un modelo de este: lenguaje de expresiones, semántica y demostraciones por inducción, en inglés
- [Semántica operacional en Wikipedia](https://es.wikipedia.org/wiki/Sem%C3%A1ntica_operacional) · una introducción breve, en castellano
- [TypeScript Playground](https://www.typescriptlang.org/play) · para correr y modificar los fragmentos del capítulo sin instalar nada, en inglés

---

# Ligaduras, entornos y alcance

*Hasta ahora Ceiba solo calculaba con números y booleanos. En cuanto un programa puede darle un nombre a un valor, aparece la pregunta central de este capítulo: dado un nombre en medio del código, ¿a qué valor se refiere? Responderla bien exige distinguir las variables que un fragmento define de las que toma prestadas, saber qué es sustituir y qué es guardar en un entorno, y elegir entre dos reglas de alcance que dan resultados distintos con el mismo texto: 11 con una y 110 con la otra.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lenguajes-de-programacion/04-ligaduras-y-alcance.html.

El material de Computación está en proceso de curado: puede tener errores.

## `let` en Ceiba: ligar un nombre a un valor

En el [capítulo 3](https://aaramirez.github.io/lenguajes-de-programacion/03-primer-interprete.html) Ceiba era una calculadora: cada expresión se evaluaba por sí sola y el resultado dependía solo de su texto. Pero los programas reales repiten cálculos, y repetir `(3 + 4) * (3 + 4)` es incómodo y propenso a errores. Hace falta poder escribir un cálculo una vez y darle un **nombre**.

> **Imagínalo así.** Piensa en la libreta de cuentas de una tienda de barrio. Cada vez que alguien compra fiado, el tendero escribe una línea al final: «Marta, 12». Para saber cuánto debe Marta, no lee la libreta desde el principio: la recorre desde la **última línea hacia atrás** y se detiene en la primera que dice «Marta». Si Marta pagó y volvió a deber, manda la línea más reciente; la vieja sigue ahí, pero ya nadie la lee. Un **entorno** es esa libreta: una lista de líneas «nombre, valor» que se consulta de la más nueva a la más vieja.

Ceiba 0.2 agrega dos construcciones al lenguaje: la **variable** (`Var`), que es solo un nombre, y la **expresión `let`** (`Let`), que liga un nombre a un valor en el cuerpo de una expresión. Una **ligadura** (*binding*) es esa asociación entre un nombre y un valor; el **alcance** (*scope*) de una ligadura es la región del programa donde el nombre vale.

```
let x = 5 in
let y = x * 2 in
x + y
```

Se lee: «sea `x` igual a 5 en (sea `y` igual a `x * 2` en `x + y`)». Como todo en Ceiba es una expresión, el `let` también es una expresión y da un valor: este programa vale 15. Fíjate en dos cosas. Primero, `x * 2` usa el `x` ligado una línea antes. Segundo, el nombre `y` no existe fuera del `let` que lo liga: es una pregunta de alcance, y la respuesta es que `y` vale desde su `=` hasta el final de **su cuerpo**, la expresión que sigue al `in`.

### Un entorno en las reglas

Para decir con precisión qué hace `let` hay que cambiar la forma del juicio de evaluación. En el capítulo 3 era $e \Downarrow v$; ahora la evaluación de una expresión depende de **qué nombres están ligados** y a qué. Un **entorno** (*environment*) $\rho$ es una lista de ligaduras escrita de la más antigua a la más reciente:

$$
\rho \;::=\; \bullet \;\mid\; \rho,\, x \mapsto v
$$

donde $\bullet$ es el entorno vacío. La **consulta** $\rho(x)$ devuelve el valor de la ligadura de $x$ más a la derecha, es decir, la más reciente, y no está definida si $x$ no aparece. El juicio pasa a ser $\rho \vdash e \Downarrow v$, que se lee «en el entorno $\rho$, la expresión $e$ evalúa al valor $v$». Las reglas del capítulo 3 siguen valiendo con $\rho$ pegado a cada juicio (los entornos pasan sin tocarse a las subexpresiones), y se agregan dos:

$$
\dfrac{\rho(x) = v}{\rho \vdash x \Downarrow v}\;\textsf{E-Var} \qquad\qquad \dfrac{\rho \vdash e_1 \Downarrow v_1 \qquad \rho,\, x \mapsto v_1 \vdash e_2 \Downarrow v}{\rho \vdash \texttt{let } x = e_1 \texttt{ in } e_2 \Downarrow v}\;\textsf{E-Let}
$$

`E-Var` busca el nombre; `E-Let` evalúa primero el valor $e_1$ en el entorno de afuera y luego evalúa el cuerpo $e_2$ en un entorno con una ligadura más. Si $x$ no está en $\rho$, ninguna regla aplica: el intérprete se detiene con `Error: variable no ligada: x`. La derivación de nuestro programa de arriba, con $\rho_1 = (\bullet, x \mapsto 5)$ y $\rho_2 = (\rho_1, y \mapsto 10)$:

$$
\dfrac{\bullet \vdash 5 \Downarrow 5 \qquad \dfrac{\rho_1 \vdash x * 2 \Downarrow 10 \qquad \rho_2 \vdash x + y \Downarrow 15}{\rho_1 \vdash \texttt{let } y = x * 2 \texttt{ in } x + y \Downarrow 15}\;\textsf{E-Let}}{\bullet \vdash \texttt{let } x = 5 \texttt{ in let } y = x * 2 \texttt{ in } x + y \Downarrow 15}\;\textsf{E-Let}
$$

El código, con el tipo `Entorno` fijado para todo el curso, se muestra más abajo, en la sección sobre entornos.

## Variables libres y ligadas

En la expresión `let y = x in y + z` hay tres nombres con papeles distintos. El `y` que aparece justo después de `let` es una **ocurrencia ligante** (*binding occurrence*): crea una ligadura. El `y` de `y + z` es una **ocurrencia ligada** (*bound occurrence*): usa esa ligadura. Los nombres `x` y `z` no los liga nadie dentro de la expresión: son **variables libres** (*free variables*), y para que la expresión tenga valor, el entorno de afuera tiene que dárselas.

*Diagrama: **Quién liga a quién en `let y = x in y + z`.** El árbol sintáctico del `Let`: a la izquierda su valor, `Var x`; a la derecha su cuerpo, `Op +` con `Var y` y `Var z`. La flecha azul va de la ocurrencia de `y` en el cuerpo a la ligadura que la crea, en el `Let`: esa variable es ligada. `x` y `z` quedan en naranja y sin flecha de regreso, porque ningún `Let` las liga: `x` está en el valor, que se evalúa en el entorno de afuera, y el `Let` solo liga a `y` en su cuerpo. Las variables libres son `x` y `z`.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/04-ligaduras-y-alcance.html#04-diagrama-6))

Se define por recursión estructural el conjunto de variables libres $\mathrm{FV}(e)$ (*free variables*) de una expresión de Ceiba 0.2:

**Definición 4.1** (variables libres)

$$
\begin{aligned}
\mathrm{FV}(n) = \mathrm{FV}(b) &= \emptyset\\
\mathrm{FV}(x) &= \{x\}\\
\mathrm{FV}(e_1 \mathbin{\mathit{op}} e_2) &= \mathrm{FV}(e_1) \cup \mathrm{FV}(e_2)\\
\mathrm{FV}(\texttt{not } e) = \mathrm{FV}(-e) &= \mathrm{FV}(e)\\
\mathrm{FV}(\texttt{if } e_1 \texttt{ then } e_2 \texttt{ else } e_3) &= \mathrm{FV}(e_1) \cup \mathrm{FV}(e_2) \cup \mathrm{FV}(e_3)\\
\mathrm{FV}(\texttt{let } x = e_1 \texttt{ in } e_2) &= \mathrm{FV}(e_1) \cup \big(\mathrm{FV}(e_2) \setminus \{x\}\big)
\end{aligned}
$$

Una expresión es **cerrada** (*closed*) si $\mathrm{FV}(e) = \emptyset$. Un programa completo debe ser cerrado.

La última línea es la única que cuenta: el `let` **ligó** a $x$ en el cuerpo $e_2$, así que se le quita; pero no en $e_1$, porque en Ceiba el `let` no es recursivo y el valor se evalúa antes de que $x$ exista. Por eso `let x = x + 1 in x` tiene a `x` libre: el de la derecha es otro `x`, que debe venir de afuera.

El conjunto $\mathrm{FV}$ sirve para saber, sin ejecutar, si un programa puede fallar con «variable no ligada». Es la primera propiedad de este curso que se demuestra sobre un análisis y no sobre una ejecución, y se prueba como el determinismo del capítulo 3, por inducción estructural:

**Lema 4.2** (las variables libres están ligadas). Sea $e$ una expresión de Ceiba 0.2 y $\rho$ un entorno con $\mathrm{FV}(e) \subseteq \mathrm{dom}(\rho)$. Entonces la evaluación de $e$ en $\rho$ nunca se detiene con «variable no ligada».

**Demostración · [Lema 4.2](https://aaramirez.github.io/lenguajes-de-programacion/04-ligaduras-y-alcance.html#c4-lema-cerrado).** Por inducción en la estructura de $e$. Si $e$ es un número o un booleano no consulta el entorno. Si $e = x$, entonces $x \in \mathrm{FV}(e) \subseteq \mathrm{dom}(\rho)$, así que $\rho(x)$ existe. Si $e$ es una operación, un `not`, un `-` o un `if`, cada subexpresión $e_i$ cumple $\mathrm{FV}(e_i) \subseteq \mathrm{FV}(e) \subseteq \mathrm{dom}(\rho)$ y se evalúa en el mismo $\rho$, y la hipótesis de inducción da el resultado para cada una. Queda $e = \texttt{let } x = e_1 \texttt{ in } e_2$. Para $e_1$ se razona igual, con $\mathrm{FV}(e_1) \subseteq \mathrm{FV}(e) \subseteq \mathrm{dom}(\rho)$; sea $v_1$ su valor (si $e_1$ se detiene con otro error, como una división por cero, la evaluación de $e$ termina ahí y no con «variable no ligada»; y en Ceiba 0.2 toda evaluación termina, porque la recursión es estructural). El cuerpo se evalúa en $\rho' = (\rho, x \mapsto v_1)$, con $\mathrm{dom}(\rho') = \mathrm{dom}(\rho) \cup \{x\}$. Todo $y \in \mathrm{FV}(e_2)$ o es $x$, que está en $\mathrm{dom}(\rho')$, o está en $\mathrm{FV}(e_2) \setminus \{x\} \subseteq \mathrm{FV}(e) \subseteq \mathrm{dom}(\rho) \subseteq \mathrm{dom}(\rho')$. Así $\mathrm{FV}(e_2) \subseteq \mathrm{dom}(\rho')$ y la hipótesis de inducción para $e_2$ termina el caso. $\blacksquare$

∎

Un editor puede calcular $\mathrm{FV}$ antes de ejecutar y marcar en rojo los nombres sin ligar: es un error que se detecta **sin correr el programa**, la idea central del capítulo 9.

## Sustitución y la captura de variables

Hay dos maneras de explicar qué hace `let`. La que dimos, con entornos, guarda las ligaduras aparte. La otra, más antigua y más cercana al álgebra del colegio, **reemplaza**: para evaluar `let x = 5 in x + x`, se evalúa 5, se sustituye cada `x` del cuerpo por 5 y se evalúa `5 + 5`. La **sustitución** (*substitution*) $e[x := v]$ reemplaza las ocurrencias **libres** de $x$ en $e$ por $v$:

$$
\begin{aligned}
x[x := v] &= v \qquad\qquad y[x := v] = y \quad (y \neq x)\\
n[x := v] &= n \qquad\qquad (e_1 \mathbin{\mathit{op}} e_2)[x := v] = e_1[x := v] \mathbin{\mathit{op}} e_2[x := v]\\
(\texttt{let } y = e_1 \texttt{ in } e_2)[x := v] &= \texttt{let } y = e_1[x := v] \texttt{ in } \begin{cases} e_2 & \text{si } y = x\\ e_2[x := v] & \text{si } y \neq x\end{cases}
\end{aligned}
$$

(`not`, `-` e `if` se reparten como la operación). La última ecuación es la que importa: si el `let` interior vuelve a ligar el mismo nombre, el cuerpo **no se toca**, porque ahí ya no es la misma $x$. La regla de evaluación con sustitución reemplaza a `E-Let` y no necesita entorno:

$$
\dfrac{e_1 \Downarrow v_1 \qquad e_2[x := v_1] \Downarrow v}{\texttt{let } x = e_1 \texttt{ in } e_2 \Downarrow v}\;\textsf{E-Let-Sust}
$$

En Ceiba 0.2 todos los valores son números o booleanos, que no tienen variables libres, y la sustitución es inofensiva. El peligro aparece cuando lo que se sustituye es una **expresión con variables libres**, cosa que ocurre en cuanto hay funciones (capítulo 5) o evaluación por nombre (capítulo 8). Mira el ejemplo clásico, sustituyendo $x$ por la expresión `y + 1`:

```
(let y = 7 in x + y)[x := y + 1]
```

Si se aplica la ecuación del `let` sin cuidado, queda `let y = 7 in (y + 1) + y`, que vale 15. Pero el `y` de `y + 1` era una variable **libre**, que venía de afuera; al meterla dentro del `let y`, el `let` la **capturó** y ahora se refiere al 7. La **captura de variables** (*variable capture*) cambia el significado de una expresión sin que nadie lo haya pedido. La corrección es renombrar la variable ligante a un nombre fresco antes de sustituir: `let z = 7 in (y + 1) + z`, donde `y` sigue libre. Renombrar una variable ligada no cambia lo que significa una expresión, y ese principio, la **conversión α** (*α-conversion*), se formaliza en el [capítulo 6](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html). Por ahora basta recordar la condición: sustituir solo es seguro si el nombre ligante no aparece libre en lo que se sustituye.

La sustitución y el entorno no son rivales: describen lo mismo. Con valores cerrados, ambas reglas dan el mismo resultado. Sea $e[\rho]$ el resultado de sustituir **a la vez** en $e$ todas las ligaduras de $\rho$.

**Teorema 4.3** (el entorno es una sustitución perezosa). Sea $e$ una expresión de Ceiba 0.2 y $\rho$ un entorno cuyos valores son todos constantes (números o booleanos). Entonces $\rho \vdash e \Downarrow v$ si y solo si $e[\rho] \Downarrow v$ con las reglas de sustitución.

**Demostración · [Teorema 4.3](https://aaramirez.github.io/lenguajes-de-programacion/04-ligaduras-y-alcance.html#c4-teo-equiv).** Por inducción en $e$, aprovechando que la evaluación es determinista (capítulo 3), de modo que basta probar que en cada caso las dos evaluaciones dan el mismo valor o fallan las dos. Si $e$ es constante, $e[\rho] = e$ y ambas dan $e$. Si $e = x$ con $x \in \mathrm{dom}(\rho)$ y $\rho(x) = c$, entonces $e[\rho] = c$, que evalúa a $c$; si $x \notin \mathrm{dom}(\rho)$, $e[\rho] = x$, y ni una ni la otra tienen regla (las dos dan «variable no ligada»). Las operaciones, `not`, `-` y `if` se reducen a sus subexpresiones, porque $(e_1 \mathbin{\mathit{op}} e_2)[\rho] = e_1[\rho] \mathbin{\mathit{op}} e_2[\rho]$ y la hipótesis de inducción da el mismo valor para cada una. Falta $e = \texttt{let } y = e_1 \texttt{ in } e_2$. Por definición, $e[\rho] = \texttt{let } y = e_1[\rho] \texttt{ in } e_2[\rho \setminus y]$, donde $\rho \setminus y$ quita de $\rho$ la ligadura de $y$ (el cuerpo no se toca en $y$, como dice la ecuación de arriba). Por inducción, $\rho \vdash e_1 \Downarrow v_1$ si y solo si $e_1[\rho] \Downarrow v_1$. Con el entorno, el cuerpo se evalúa en $\rho' = (\rho, y \mapsto v_1)$, y por inducción en $e_2$ eso equivale a $e_2[\rho'] \Downarrow v$. Pero $e_2[\rho'] = \big(e_2[\rho \setminus y]\big)[y := v_1]$: primero se sustituye lo de $\rho$ menos $y$ y luego $y$ por $v_1$, y como todos los valores son constantes, el orden no importa y no puede haber captura. Esa es exactamente la premisa de la regla `E-Let-Sust` para $e[\rho]$, que da el mismo $v$. $\blacksquare$

∎

Con $\rho = \bullet$ el teorema dice que, para programas cerrados, las dos semánticas coinciden. La ventaja del entorno es de costo, y es una ventaja precisa: evita **copiar el cuerpo**. Sustituir recorre y reconstruye todo el cuerpo en cada `let`, y con $n$ `let` anidados es del orden de $n^2$ visitas; el entorno agrega un marco en tiempo constante y no toca el cuerpo. La búsqueda no desaparece: la cadena de marcos es lineal y consultar un nombre puede recorrer hasta $n$ marcos, de modo que el entorno evita copiar, no buscar (los índices de De Bruijn, al final del capítulo, son la manera de que un compilador la convierta en un salto fijo). Por eso se llama «sustituir de manera perezosa»: se anota la sustitución y se aplica solo a los nombres que de verdad se consultan.

## Entornos: sustituir de manera perezosa

Un entorno se implementa, en todo el curso, como una **lista enlazada de marcos** (*frames*): cada `let` crea un marco con su nombre, su valor y un puntero al marco anterior, que es su **padre**. El entorno activo es un puntero al marco más reciente, y la consulta recorre los padres hasta encontrar el nombre. Los tipos son los del intérprete de referencia del curso:

```
type Entorno = { nombre: string; valor: Valor; padre: Entorno } | null; // null: entorno vacío

function buscar(entorno: Entorno, nombre: string): Valor {
  for (let m = entorno; m !== null; m = m.padre) {
    if (m.nombre === nombre) return m.valor;     // gana el marco más reciente
  }
  throw new Error("Error: variable no ligada: " + nombre);
}

function evaluar(e: Expr, entorno: Entorno): Valor {
  switch (e.nodo) {
    case "Num": return e.n;
    case "Var": return buscar(entorno, e.nombre);
    case "Let": {
      const v = evaluar(e.valor, entorno);  // valor: entorno de afuera
      const marco: Entorno = { nombre: e.nombre, valor: v, padre: entorno };
      return evaluar(e.cuerpo, marco);  // cuerpo: un marco más
    }
    /* Bool, Op, Not, Neg e If, como en el capítulo 3, pasando `entorno` a las subexpresiones */
    default: throw new Error("Ceiba 0.2 todavía no tiene " + e.nodo);
  }
}
```

Fíjate en lo que **no** pasa: ningún marco se modifica. `Let` no cambia el entorno de afuera; crea un marco nuevo que apunta a él. Cuando el cuerpo termina, `evaluar` devuelve el valor y el entorno de afuera sigue exactamente como estaba, sin que nadie tenga que «deshacer» nada. Es una estructura de datos **persistente** (*persistent data structure*): los entornos viejos siguen existiendo y pueden compartirse.

*Diagrama: **El entorno como lista de marcos.** El programa `let x = 1 in let y = 2 in let x = 3 in x + y`, en el instante de evaluar `x + y`. De izquierda a derecha, del marco más reciente al más antiguo: `x = 3` (#3), `y = 2` (#2), `x = 1` (#1) y el entorno vacío ∅. Una flecha va de cada marco a su padre. Para `x` la búsqueda se detiene en el primer marco (#3) y da 3; el `x = 1` sigue ahí, pero está oculto. Para `y` se salta el marco #3 y se encuentra en el #2. El resultado es 5.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/04-ligaduras-y-alcance.html#04-diagrama-1))

*Diagrama: **Sustituir o guardar.** Dos columnas para `let x = 5 in let y = x * 2 in x + y`. A la izquierda, la sustitución reescribe el programa: se sustituye `x` por 5 y queda `let y = 5 * 2 in 5 + y`; luego `y` por 10 y queda `5 + 10`, que es 15; en cada paso el programa se recorre y se copia. A la derecha, el entorno no toca el programa: crece una lista, `x = 5` y luego `y = 10`, y cada nombre se consulta cuando aparece. El resultado es 15 en las dos columnas.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/04-ligaduras-y-alcance.html#04-diagrama-2))

> **Laboratorio interactivo: Diagrama de entornos: ejecuta un programa de Ceiba y mira cómo se apilan y encadenan los marcos**
>
> Elige un ejemplo o escribe tu propio programa y pulsa «Ejecutar programa». Avanza paso a paso: cada `let` crea un marco nuevo (verde) cuyo padre es el entorno activo, cada consulta de un nombre recorre la cadena de izquierda a derecha y marca el marco donde se detuvo, y al terminar un `let` el entorno vuelve al marco de antes. Prueba el programa «Dos let hermanos»: el marco de `b` no cuelga del de `a`, aunque se haya creado después. Después prueba el de ocultamiento y cuenta cuántos saltos necesita la búsqueda de `x`. El último ejemplo es `primos.ceiba`, un anticipo de la versión 0.3 (funciones y listas, capítulo 5): aquí solo interesa ver cómo se encadenan los marcos de `sin_divisor`.
>
> La cadena de arriba es el entorno activo: a la izquierda el marco más reciente y a la derecha el más antiguo (∅ es el entorno vacío). Un nombre se busca de izquierda a derecha y gana el primer marco que lo tenga. Las etiquetas de abajo son todos los marcos creados: los apagados ya no están en el entorno activo, pero siguen existiendo y otro entorno puede compartirlos. El ejemplo primos.ceiba es un anticipo: usa funciones y listas, que llegan en el capítulo 5, y aquí solo sirve para ver cómo se encadenan los marcos (son muchos pasos: usa el deslizador). Escribe tus propios programas: las variables sin ligar dan «variable no ligada».
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/04-ligaduras-y-alcance.html#04-lab-1

Como los marcos apuntan solo hacia atrás, los entornos de un programa forman un **árbol** y no una pila. Dos `let` que no se contienen entre sí, como los de `(let a = 1 in a + 1) * (let b = 5 in b + 1)`, parten del mismo entorno de afuera: el marco de `a` y el de `b` son hermanos y ninguno ve al otro. Con una pila bastaría para Ceiba 0.2: cuando se crea el marco de `b`, nadie usa ya el de `a`, y una pila lo habría desapilado. Pero aquí no hay pila: el entorno es persistente, y el marco de `a` sigue existiendo aunque nadie lo consulte, hasta que un recolector de basura lo libere. Con funciones (capítulo 5), una función puede guardar un puntero a un marco viejo, y entonces las ramas del árbol sobreviven a quien las creó y se siguen usando.

*Diagrama: **Los entornos forman un árbol.** La expresión `(let a = 1 in a + 1) * (let b = 5 in b + 1)`. Del entorno vacío ∅ salen dos ramas: el marco `a = 1` (#1) y el marco `b = 5` (#2). Cada uno es padre solo de lo que se evalúa dentro de su `let`. Cuando se evalúa `b + 1` el entorno activo es #2 → ∅, y el marco #1 no está en esa cadena: ya nadie lo consulta, pero sigue existiendo, porque el entorno es persistente y no una pila.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/04-ligaduras-y-alcance.html#04-diagrama-4))

### Práctica (en el navegador): Un evaluador con entornos en el *playground* de TypeScript

Vas a pegar el intérprete de Ceiba 0.2 en el *playground* público de TypeScript (www.typescriptlang.org/play), sin instalar nada, y a evaluar programas escritos como árboles. Es el `ceiba01.ts` del [capítulo 3](https://aaramirez.github.io/lenguajes-de-programacion/03-primer-interprete.html) con un entorno y dos casos más, `Var` y `Let`. Si prefieres la terminal, necesitas Node.js 22 o más reciente (desde la 22.18 ejecuta TypeScript directamente) y guardar el código como `ceiba02.ts`.

```
type Expr =
  | { nodo: "Num"; n: number }
  | { nodo: "Bool"; b: boolean }
  | { nodo: "Var"; nombre: string }
  | { nodo: "Op"; op: string; izq: Expr; der: Expr }
  | { nodo: "Not"; e: Expr }
  | { nodo: "Neg"; e: Expr }
  | { nodo: "If"; cond: Expr; entonces: Expr; sino: Expr }
  | { nodo: "Let"; nombre: string; valor: Expr; cuerpo: Expr }
  | { nodo: "Fun"; param: string; cuerpo: Expr }
  | { nodo: "App"; fn: Expr; arg: Expr }
  | { nodo: "LetRec"; nombre: string; valor: Expr; cuerpo: Expr }
  | { nodo: "Nil" }
  | { nodo: "Cons"; cabeza: Expr; cola: Expr };

type Valor = number | boolean;
type Entorno = { nombre: string; valor: Valor; padre: Entorno } | null;

class ErrorCeiba extends Error {}

// Lo que sigue es de ceiba01.ts, sin cambios: tipo, entero, booleano y delta.
const tipo = (v: Valor): string => (typeof v === "number" ? "int" : "bool");

function entero(v: Valor): number {
  if (typeof v !== "number") throw new ErrorCeiba(`Error de tipo: se esperaba int y llegó ${tipo(v)}`);
  return v;
}

function booleano(v: Valor): boolean {
  if (typeof v !== "boolean") throw new ErrorCeiba(`Error de tipo: se esperaba bool y llegó ${tipo(v)}`);
  return v;
}

function delta(op: string, v1: Valor, v2: Valor): Valor {
  if (op === "==" || op === "!=") {
    if (tipo(v1) !== tipo(v2)) throw new ErrorCeiba(`Error de tipo: se esperaba ${tipo(v1)} y llegó ${tipo(v2)}`);
    return op === "==" ? v1 === v2 : v1 !== v2;
  }
  const n1 = entero(v1);
  const n2 = entero(v2);
  switch (op) {
    case "+": return n1 + n2;
    case "-": return n1 - n2;
    case "*": return n1 * n2;
    case "/":
      if (n2 === 0) throw new ErrorCeiba("Error: división por cero");
      return Math.trunc(n1 / n2);
    case "%":
      if (n2 === 0) throw new ErrorCeiba("Error: división por cero");
      return n1 - n2 * Math.trunc(n1 / n2);
    case "<": return n1 < n2;
    case "<=": return n1 <= n2;
    case ">": return n1 > n2;
    case ">=": return n1 >= n2;
    default: throw new ErrorCeiba(`Error: operador desconocido ${op}`);
  }
}

// Lo nuevo de la versión 0.2: buscar en el entorno y un caso para Var y otro para Let.
function buscar(entorno: Entorno, nombre: string): Valor {
  for (let m = entorno; m !== null; m = m.padre) {
    if (m.nombre === nombre) return m.valor; // gana el marco más reciente
  }
  throw new ErrorCeiba("Error: variable no ligada: " + nombre);
}

function evaluar(e: Expr, entorno: Entorno): Valor {
  switch (e.nodo) {
    case "Num": return e.n;
    case "Bool": return e.b;
    case "Var": return buscar(entorno, e.nombre);
    case "Op": return delta(e.op, evaluar(e.izq, entorno), evaluar(e.der, entorno));
    case "Not": return !booleano(evaluar(e.e, entorno));
    case "Neg": return -entero(evaluar(e.e, entorno));
    case "If":
      return booleano(evaluar(e.cond, entorno)) ? evaluar(e.entonces, entorno) : evaluar(e.sino, entorno);
    case "Let": {
      const v = evaluar(e.valor, entorno); // el valor, en el entorno de afuera
      const marco: Entorno = { nombre: e.nombre, valor: v, padre: entorno };
      return evaluar(e.cuerpo, marco); // el cuerpo, con un marco más
    }
    default: throw new ErrorCeiba(`Error: Ceiba 0.2 todavía no tiene ${e.nodo}`);
  }
}

const num = (n: number): Expr => ({ nodo: "Num", n });
const v = (nombre: string): Expr => ({ nodo: "Var", nombre });
const op = (o: string, izq: Expr, der: Expr): Expr => ({ nodo: "Op", op: o, izq, der });
const si = (cond: Expr, entonces: Expr, sino: Expr): Expr => ({ nodo: "If", cond, entonces, sino });
const sea = (nombre: string, valor: Expr, cuerpo: Expr): Expr => ({ nodo: "Let", nombre, valor, cuerpo });

const pruebas: [string, Expr][] = [
  ["let x = 1 in let x = x + 1 in x", sea("x", num(1), sea("x", op("+", v("x"), num(1)), v("x")))],
  ["let x = 5 in let y = x * 2 in x + y", sea("x", num(5), sea("y", op("*", v("x"), num(2)), op("+", v("x"), v("y"))))],
  ["let x = 1 in z", sea("x", num(1), v("z"))],
  ["let x = 5 in if x then 1 else 2", sea("x", num(5), si(v("x"), num(1), num(2)))],
  ["let x = 1 in x / 0", sea("x", num(1), op("/", v("x"), num(0)))],
];

for (const [texto, arbol] of pruebas) {
  try {
    console.log(`${texto.padEnd(36)} => ${evaluar(arbol, null)}`);
  } catch (error) {
    if (!(error instanceof ErrorCeiba)) throw error;
    console.log(`${texto.padEnd(36)} => ${error.message}`);
  }
}
```

```
node ceiba02.ts
```

1. Pega el código en el *playground* y pulsa «Run» (o guárdalo como `ceiba02.ts` y córrelo con el comando de arriba). El resultado sale en la pestaña «Logs» del *playground* o en la terminal.
2. En el primer programa, cambia el nombre de la segunda ligadura a `"y"`: queda `let x = 1 in let y = x + 1 in x`. Vuelve a ejecutar.
3. En ese mismo programa, cambia el cuerpo final a `v("z")` y vuelve a ejecutar.

**Qué observar:** el primer programa da 2, porque el valor `x + 1` se evalúa en el entorno de afuera, con el primer `x`, y el cuerpo ve el segundo `x`, más reciente. Con el cambio del paso 2 da 1, porque `y` no oculta nada. Con `z` el programa da `Error: variable no ligada: z`, el mismo mensaje del intérprete de los laboratorios. Las dos últimas muestran que lo del capítulo 3 sigue intacto: `if x` con `x = 5` da el error de tipo y `x / 0` el de dominio, porque las comprobaciones son las de `ceiba01.ts`.

## Alcance estático (léxico) y dinámico: Lisp antiguo, Emacs Lisp y Perl

Hasta aquí hay una sola manera de buscar un nombre: en el entorno que tenías cuando evaluabas el `let`. La cosa se complica cuando el código de una función se **escribe** en un lugar y se **ejecuta** en otro. Adelantemos la función de Ceiba, que se estudia a fondo en el [capítulo 5](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html): `fun y -> x + y` es un valor que, cuando se le pasa un argumento, evalúa `x + y`. Mira este programa, el ejemplo fijo del capítulo:

```
let x = 1 in
let f = fun y -> x + y in
let x = 100 in
f 10
```

La función `f` suma su argumento al `x` que tenía a la vista cuando se la definió, que vale 1. Pero al llamarla, hay otro `x` más reciente en el entorno de quien llama, que vale 100. ¿A cuál se refiere el `x` del cuerpo de `f`? Hay dos respuestas, y las dos son leyes de lenguajes reales:

- **Alcance estático** o **léxico** (*static scope*, *lexical scope*): un nombre libre dentro de una función se refiere a la ligadura visible donde la función está **escrita**. Se puede decidir leyendo el texto del programa, sin ejecutarlo. Aquí, $x = 1$ y el programa vale **11**.
- **Alcance dinámico** (*dynamic scope*): un nombre libre se refiere a la ligadura más reciente del entorno **de quien la llama**, en el momento de la llamada. Aquí, $x = 100$ y el programa vale **110**.

> **Imagínalo así.** Una receta dice «añade la sal». ¿Qué sal? Con alcance estático, la que había en la **cocina donde se escribió la receta**: si está copiada en un libro, lleva su despensa consigo. Con alcance dinámico, la **sal de la cocina donde alguien la cocina hoy**, sea cual sea: si el cocinero tiene sal marina en vez de sal fina, la receta cambia sin que nadie la haya tocado. El texto es el mismo; el resultado depende de quién la prepara.

La diferencia cabe en una línea de la regla de aplicación. Con $\langle \lambda y.\,e, \rho' \rangle$ para una función que guarda el entorno $\rho'$ donde se definió (una **clausura**, *closure*; capítulo 5), y $\rho$ el entorno de quien llama:

$$
\dfrac{\rho \vdash e_1 \Downarrow \langle \lambda y.\,e, \rho' \rangle \quad \rho \vdash e_2 \Downarrow v_2 \quad \boldsymbol{\rho'},\, y \mapsto v_2 \vdash e \Downarrow v}{\rho \vdash e_1\;e_2 \Downarrow v}\;\textsf{E-App (estático)}
$$

$$
\dfrac{\rho \vdash e_1 \Downarrow \langle \lambda y.\,e, \rho' \rangle \quad \rho \vdash e_2 \Downarrow v_2 \quad \boldsymbol{\rho},\, y \mapsto v_2 \vdash e \Downarrow v}{\rho \vdash e_1\;e_2 \Downarrow v}\;\textsf{E-App (dinámico)}
$$

En el estático, el cuerpo extiende $\rho'$; en el dinámico, extiende $\rho$. En el programa de arriba, con $\rho_f = (\bullet, x \mapsto 1)$ el entorno donde nació `f` y $\rho_c = (\bullet, x \mapsto 1, f \mapsto \ldots, x \mapsto 100)$ el de la llamada, el estático evalúa `x + y` en $(\rho_f, y \mapsto 10)$ y da $1 + 10 = 11$; el dinámico lo hace en $(\rho_c, y \mapsto 10)$ y da $100 + 10 = 110$.

*Diagrama: **El mismo texto, dos resultados.** Arriba, el programa de cuatro líneas. Abajo, dos paneles. A la izquierda, alcance estático: el cuerpo de `f` está unido por una flecha al entorno de su definición, donde `x = 1`, y el resultado es 11. A la derecha, alcance dinámico: el mismo cuerpo está unido por una flecha al entorno de la llamada, donde la ligadura más reciente es `x = 100`, y el resultado es 110. En los dos paneles se ven los mismos tres marcos: `x = 1`, `f` y `x = 100`; lo único que cambia es hacia cuál apunta el nombre libre `x` de `f`.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/04-ligaduras-y-alcance.html#04-diagrama-3))

> **Laboratorio interactivo: Un interruptor entre alcance estático y dinámico: el mismo programa da dos resultados distintos**
>
> Elige un programa y cambia entre «Alcance estático» y «Alcance dinámico»: los dos resultados aparecen arriba y el diagrama muestra, para la llamada elegida, los tres entornos que intervienen: el de definición, el de la llamada y el que usa el cuerpo. Prueba el multiplicador «contaminado» y el programa de renombrar la variable de quien llama: con alcance dinámico, cambiar un nombre que no tenía nada que ver con la función le cambia el resultado. Y prueba el factorial sin `let rec`: ¿en cuál de los dos alcances funciona, y por qué?
>
> Cada llamada tiene tres entornos: el de la función cuando *nació* (arriba), el de quien *llama* (en medio) y el entorno nuevo donde se evalúa su cuerpo (abajo), cuyo marco de parámetro cuelga de uno de los dos de arriba. La unión del marco azul con la fila de arriba o con la de en medio es la diferencia entre los dos alcances. Cambia el interruptor y mira de cuál cuelga. Con el programa «sin let rec», el alcance dinámico hace funcionar un programa que el estático rechaza.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/04-ligaduras-y-alcance.html#04-lab-2

### Dónde existe cada alcance

El **alcance dinámico** fue el de los primeros Lisp: el de McCarthy (1960) lo tenía casi por accidente, por implementar la búsqueda de variables con una lista de asociaciones global; el problema de las funciones que escapan de su contexto, el problema de los *funarg*, es el tema del capítulo 5. Scheme (Steele y Sussman, 1975) fue el primer Lisp léxico, y después lo hizo Common Lisp (1984), salvo las variables **especiales** (`defvar`). Emacs Lisp fue dinámico durante décadas; Emacs 24 (2012) agregó el modo léxico. En Perl, `my` declara una variable léxica y `local` guarda temporalmente una global para que la vean las funciones llamadas: dinámica por definición.

Casi todos los lenguajes de hoy son léxicos: Python, JavaScript, Java, C, Rust, Go, OCaml, Haskell. El alcance dinámico sobrevive donde es útil: una configuración que debe verse en todo lo que se llama sin pasarla como argumento, como las variables de entorno que heredan los procesos hijos. Y los *shells* son dinámicos, como muestra la práctica:

### Práctica (en la terminal): El alcance dinámico está en tu terminal

Vas a escribir el programa de la sección en los *shells* de tu sistema, que usan alcance dinámico, y en Python, que usa alcance léxico. Cada comando va completo en una línea. En Windows, abre PowerShell; en macOS y Linux, una terminal con bash (zsh se comporta igual). Python 3 debe estar instalado.

```
# Windows (PowerShell)
$x = 1; function f($y) { $x + $y }; function g { $x = 100; f 10 }; g
$x = 1; function f($y) { $x + $y }; function g { $z = 100; f 10 }; g
f 10
python -c "x=1; f=lambda y: x+y; g=lambda: (lambda x: f(10))(100); print(g())"

# macOS y Linux
x=1; f() { echo $((x + $1)); }; g() { local x=100; f 10; }; g
x=1; f() { echo $((x + $1)); }; g() { local z=100; f 10; }; g
f 10
python3 -c "x=1; f=lambda y: x+y; g=lambda: (lambda x: f(10))(100); print(g())"
```

1. Ejecuta el primer comando del *shell*: define `x`, una función `f` que suma `x` a su argumento y una función `g` que crea su propio `x = 100` y llama a `f 10`.
2. Ejecuta el segundo comando, igual que el primero pero con la variable de `g` llamada `z`. Después ejecuta `f 10` directamente, fuera de `g`.
3. Ejecuta el comando de Python, que hace lo mismo que el primero: `f` suma un `x` global y quien llama liga su propio `x = 100`.

**Qué observar:** con el primer comando, el *shell* imprime 110: `f` busca `x` en la cadena de llamadas y encuentra primero el `x = 100` de `g`. Con `z`, y con `f 10` suelto, imprime 11. Python imprime 11 siempre: `f` se refiere al `x` global donde se escribió, y el `x` de quien llama no le importa. Ese `z` es el defecto del alcance dinámico: un nombre local de `g` que coincide con uno libre de `f` le cambia el resultado a `f`, y renombrarlo lo devuelve a 11.

### Qué se gana y qué se pierde

El alcance estático tiene una propiedad que el dinámico no puede ofrecer: **renombrar una variable ligada no cambia el significado del programa**, así que se puede razonar sobre una función sin saber quién la llama. En el *shell*, renombrar la `x` de `g` a `z` cambió el resultado de `f`. Con alcance estático, el texto que rodea a un nombre determina a qué se refiere, y eso permite que un editor te lleve de un uso a su definición, que un compilador asigne un lugar a cada variable y que un verificador de tipos (capítulo 9) trabaje función por función. El resto del curso usa alcance estático para Ceiba.

> **En la práctica.** **Dónde vive esto.** `import os` en Python o `const x = …` en JavaScript tienen alcance léxico, que decide un análisis de nombres antes de ejecutar. El alcance dinámico está en `PATH` heredada por un proceso hijo, en `local` de Bash, en `parameterize` de Racket y, disimulado, en el `this` de JavaScript, que depende de **cómo se llama** una función y no de dónde se escribió: por eso existe `función.bind(objeto)`. Cuando un lenguaje moderno necesita un valor «ambiental» para un subárbol de llamadas (un usuario autenticado), lo simula con el contexto de React o `AsyncLocalStorage` de Node.

## Ocultamiento de nombres e índices de De Bruijn

Cuando dos `let` ligan el mismo nombre, el más interno **oculta** (*shadows*) al de afuera, como pasó con `x = 3` sobre `x = 1` en la figura. El marco viejo sigue en la cadena, pero ya no puede alcanzarse por su nombre. En `let x = 1 in let x = x + 1 in x`, el valor del segundo `let` se evalúa **antes** de la ligadura, así que su `x` es el primero, y el programa da 2. Es el comportamiento de Rust, donde ocultar es idiomático (`let datos = limpiar(datos);`), y de OCaml. Los compiladores de C y C++ pueden avisar con `-Wshadow`, porque ocultar sin querer es una fuente de errores.

Los nombres son, para una máquina, un estorbo: `let a = 1 in a + 1` y `let b = 1 in b + 1` significan lo mismo, y compararlos obliga a hablar de renombrado. Nicolaas de Bruijn propuso en 1972 una notación sin nombres: cada ocurrencia ligada se reemplaza por el **índice** (*De Bruijn index*), un número que dice **cuántas ligaduras hay que saltar** hasta la que la creó. Es, exactamente, el número de saltos de la búsqueda en la cadena de marcos. Con índice 0 para el marco más cercano:

```
let x = 1 in let y = 2 in x + y     →    let 1 in let 2 in #1 + #0
let a = 1 in a + 1                  →    let 1 in #0 + 1
let b = 1 in b + 1                  →    let 1 in #0 + 1
let x = 1 in let x = x + 1 in x     →    let 1 in let (#0 + 1) in #0
```

Los dos programas con nombres distintos (`a` y `b`) tienen la **misma** forma con índices, y en el último ejemplo el ocultamiento desapareció: el `#0` de adentro es el segundo `x`, y el `#0` de `x + 1`, evaluado afuera, es el primero. La traducción se escribe en pocas líneas, con el contexto como una lista de nombres, el más cercano primero:

```
function aIndices(e: Expr, contexto: string[]): string {
  switch (e.nodo) {
    case "Num": return String(e.n);
    case "Var": {
      const k = contexto.indexOf(e.nombre);            // contexto[0] es el marco más cercano
      return k < 0 ? "libre(" + e.nombre + ")" : "#" + k;
    }
    case "Op": return "(" + aIndices(e.izq, contexto) + " " + e.op + " " + aIndices(e.der, contexto) + ")";
    case "Let":
      return "let " + aIndices(e.valor, contexto) + " in " + aIndices(e.cuerpo, [e.nombre, ...contexto]);
    default: throw new Error("fuera del fragmento: " + e.nodo);
  }
}
```

*Diagrama: **Índices de De Bruijn.** El programa `let x = 1 in let y = 2 in x + y`, con las dos ligaduras dibujadas como dos marcos y las ocurrencias de `x` y de `y` como flechas hacia atrás. Cada flecha lleva el número de marcos que salta: la de `y` va al marco más cercano y vale `#0`; la de `x` salta un marco y vale `#1`. A la derecha, el programa sin nombres: `let 1 in let 2 in #1 + #0`. Debajo, los programas `let a = 1 in a + 1` y `let b = 1 in b + 1` convergen en el mismo texto.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/04-ligaduras-y-alcance.html#04-diagrama-5))

El índice no es un truco de presentación: es lo que los compiladores hacen. Un compilador convierte cada nombre en una posición, de manera que el código generado nunca vuelve a buscar por texto, y para eso necesita saber que el índice y la búsqueda por nombre dan lo mismo:

**Lema 4.4** (el índice es la búsqueda por nombre). Sea $\rho$ un entorno cuyos marcos, del más reciente al más antiguo, ligan los nombres $x_0, x_1, \dots, x_{n-1}$ (pueden repetirse), y sea $\Gamma = [x_0, \dots, x_{n-1}]$ el contexto con esa misma lista. Si $x \in \Gamma$ y $k$ es la primera posición de $x$ en $\Gamma$, entonces $\rho(x)$ es el valor del marco número $k$ contando desde el más reciente.

**Demostración · [Lema 4.4](https://aaramirez.github.io/lenguajes-de-programacion/04-ligaduras-y-alcance.html#c4-lema-indice).** Por inducción en $n$. Si $k = 0$, entonces $x_0 = x$, el marco más reciente liga $x$ y la consulta se detiene ahí, así que $\rho(x)$ es su valor. Si $k > 0$, $x_0 \neq x$ (si fueran iguales, la primera posición sería 0), de modo que la consulta salta el marco más reciente y es la consulta de $x$ en el entorno de los otros $n - 1$ marcos. En esa lista $x$ está en la posición $k - 1$ y es su primera aparición, y la hipótesis de inducción da el valor del marco $k - 1$ del entorno reducido, que es el marco $k$ del original. $\blacksquare$

∎

Los índices no se pueden leer: cada herramienta mantiene los nombres para el programador y los índices por dentro. La conversión α del capítulo 6 es, en esencia, la afirmación de que dos términos son «el mismo» si tienen los mismos índices. Los marcos de activación de [Arquitectura del computador](https://aaramirez.github.io/arquitectura-del-computador/07-funciones-y-pila.html) llevan la misma idea hasta el hierro: una variable local es un desplazamiento fijo respecto del puntero de marco.

## Ejercicios

**Ejercicio 4.1** ★☆☆. Calcula $\mathrm{FV}$ de `let a = 1 in let b = a + c in b * d` y di cuáles son sus variables libres. ¿Es un programa válido?

**Pista.** Calcula primero el cuerpo interior, después quita `b`, y después quita `a` del conjunto de todo el cuerpo. El valor de cada `let` tiene sus propias variables libres.

**Solución.** El cuerpo de `let b = …` es `b * d`, con $\mathrm{FV} = \{b, d\}$. El valor `a + c` tiene $\{a, c\}$. Así, el `let b` interior tiene $\{a, c\} \cup (\{b, d\} \setminus \{b\}) = \{a, c, d\}$. El `let a` de afuera quita `a` del cuerpo (pero no del valor, que es `1`): $\mathrm{FV} = \emptyset \cup (\{a, c, d\} \setminus \{a\}) = \{c, d\}$. Son libres `c` y `d`: no es un programa válido, porque no es cerrado.

**Ejercicio 4.2** ★☆☆. Evalúa `let x = 2 in let y = x * 3 in let x = y + 1 in x * y` dibujando el entorno al evaluar el cuerpo final. ¿Cuántos marcos hay y cuál de ellos queda oculto?

**Pista.** Cada `let` agrega un marco. Para `x`, la consulta se detiene en el marco más reciente que tenga ese nombre.

**Solución.** Los marcos, del más reciente al más antiguo: `x = 7`, `y = 6`, `x = 2`. El `x = 2` queda oculto por el `x = 7`. El cuerpo `x * y` da $7 \cdot 6 = 42$. Los valores: $y = 2 \cdot 3 = 6$ y el segundo $x = y + 1 = 7$, evaluado en el entorno con `y` pero antes de ligar el segundo `x`.

**Ejercicio 4.3** ★★☆. Calcula $(\texttt{let } y = 7 \texttt{ in } x + y)[x := y + 1]$ de dos maneras: la ingenua y la que evita la captura. ¿Qué valor da cada una si en el entorno de afuera $y = 100$?

**Pista.** La ingenua mete el `y` libre bajo el `let y`. La buena renombra primero la variable ligante.

**Solución.** Ingenua: `let y = 7 in (y + 1) + y`, que vale $8 + 7 = 15$, con ese `y` capturado y sin mirar el entorno. Correcta: se renombra a `let z = 7 in (y + 1) + z`, que vale $(100 + 1) + 7 = 108$. La diferencia (15 contra 108) es exactamente el significado perdido por la captura.

**Ejercicio 4.4** ★★☆. Con alcance estático y con alcance dinámico, ¿qué valor da `let a = 2 in let f = fun y -> y * a in let a = 5 in f 10`? Explica con los entornos.

**Pista.** Para `f`, el entorno de definición tiene $a = 2$. El de la llamada tiene, además, $a = 5$ más reciente.

**Solución.** Estático: el cuerpo de `f` extiende el entorno donde nació, con $a = 2$: $10 \cdot 2 = 20$. Dinámico: extiende el de quien llama, donde el $a$ más reciente es 5: $10 \cdot 5 = 50$. El laboratorio del capítulo da los mismos números.

**Ejercicio 4.5** ★★☆. Traduce a índices de De Bruijn `let a = 3 in let b = a + 1 in let a = b * a in a + b`.

**Pista.** Mantén el contexto con el nombre más cercano primero. Al entrar en un `let`, se agrega su nombre al principio, y el valor se traduce **antes** de agregarlo.

**Solución.** El valor `3` queda igual. En `let b = a + 1`, el contexto es $[a]$ y `a` es `#0`. En `let a = b * a`, el contexto es $[b, a]$: `b` es `#0` y `a` es `#1`. En el cuerpo `a + b`, el contexto es $[a, b, a]$: `a` es `#0` y `b` es `#1`. El resultado: `let 3 in let (#0 + 1) in let (#0 * #1) in (#0 + #1)`.

**Ejercicio 4.6** ★★★. Demuestra que dos entornos que dan la misma consulta sobre $\mathrm{FV}(e)$ dan la misma evaluación de $e$: si para todo $y \in \mathrm{FV}(e)$, $\rho(y)$ y $\rho'(y)$ están las dos indefinidas o son iguales, entonces $\rho \vdash e \Downarrow v$ si y solo si $\rho' \vdash e \Downarrow v$. Deduce el **debilitamiento** (*weakening*): si $x \notin \mathrm{FV}(e)$, insertar o quitar una ligadura de $x$, en cualquier lugar del entorno, no cambia nada.

**Pista.** Inducción en $e$, con la afirmación para todos los pares de entornos. El caso interesante es el `let`: comprueba que los entornos extendidos con $y \mapsto v_1$ siguen coincidiendo sobre $\mathrm{FV}(e_2)$. Para el debilitamiento, ¿en qué entornos coinciden $\rho_1,\, x \mapsto v',\, \rho_2$ y $\rho_1,\, \rho_2$?

**Solución.** Por inducción en $e$, para todo par $\rho, \rho'$ que coincida sobre $\mathrm{FV}(e)$. Constantes: no usan el entorno. Variable $y$: $\rho(y)$ y $\rho'(y)$ coinciden, así que `E-Var` da lo mismo en los dos. Operaciones, `not`, `-` e `if`: cada $e_i$ cumple $\mathrm{FV}(e_i) \subseteq \mathrm{FV}(e)$, y la hipótesis da los mismos valores. Caso $e = \texttt{let } y = e_1 \texttt{ in } e_2$: los entornos coinciden sobre $\mathrm{FV}(e_1) \subseteq \mathrm{FV}(e)$, y la hipótesis da el mismo $v_1$. Los entornos $\rho,\, y \mapsto v_1$ y $\rho',\, y \mapsto v_1$ coinciden sobre $\mathrm{FV}(e_2)$: para $y$ dan los dos $v_1$, y para $z \in \mathrm{FV}(e_2)$ con $z \neq y$ la consulta ignora la ligadura nueva y $z \in \mathrm{FV}(e)$, de modo que se usa la coincidencia de $\rho$ y $\rho'$. La hipótesis de inducción en $e_2$ cierra el caso. $\blacksquare$ **Debilitamiento:** si $x \notin \mathrm{FV}(e)$, los entornos $\rho_1,\, x \mapsto v',\, \rho_2$ y $\rho_1,\, \rho_2$ coinciden sobre $\mathrm{FV}(e)$, porque para todo $y \neq x$ la consulta nunca se detiene en la ligadura de $x$ y encuentra lo mismo en los dos. Por lo anterior, $e$ evalúa igual en ambos.

## La idea clave

El alcance estático permite saber a qué se refiere un nombre leyendo el código, sin ejecutarlo: la ligadura la decide el lugar donde está escrito el nombre, y no el momento en que se evalúa. Un entorno, una lista enlazada de marcos que solo crece hacia atrás, es la manera barata de implementar la sustitución, y el alcance dinámico, con el mismo texto y otro entorno, da otro resultado. Todo el resto del curso usa alcance estático, y con él una función puede llevar consigo los nombres que usaba, que es el tema del próximo capítulo.

## Pruébate

### Pruébate

- **¿Qué es una variable libre?**
  Respuesta: Una ocurrencia de un nombre que ninguna ligadura de la expresión crea; su valor tiene que venir del entorno de afuera.
- **¿Por qué `let x = x + 1 in x` tiene una variable libre?**
  Respuesta: Porque el `let` de Ceiba no es recursivo: el valor `x + 1` se evalúa antes de que exista la ligadura de `x`, así que esa `x` viene de afuera.
- **¿Qué problema evita renombrar una variable ligada antes de sustituir?**
  Respuesta: La captura de variables: meter una variable libre dentro de un `let` que liga ese mismo nombre cambia el significado.
- **¿Cuál es la ventaja de un entorno frente a la sustitución?**
  Respuesta: No copia el cuerpo: agrega un marco por `let`, mientras la sustitución recorre y copia el cuerpo entero (del orden de $n^2$ visitas con $n$ `let`). La búsqueda sigue ahí: el entorno evita copiar, no buscar.
- **¿Qué da `let x = 1 in let f = fun y -> x + y in let x = 100 in f 10` con alcance estático y con dinámico?**
  Respuesta: 11 con el estático, porque `f` usa el `x` visible donde se escribió; 110 con el dinámico, porque usa el `x` más reciente al llamar.
- **¿Qué es un índice de De Bruijn?**
  Respuesta: El número de ligaduras que hay que saltar hasta la que crea la variable; coincide con los saltos de la búsqueda en la cadena de marcos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el problema de los *funarg* y cómo lo resolvieron Lisp 1.5, Scheme y Algol 60?
   Pista: busca «funarg problem Joel Moses 1970».
2. ¿Qué es la higiene en las macros y qué relación tiene con la captura de variables?
   Pista: busca «hygienic macros Kohlbecker».
3. ¿Qué es una lista de asociaciones (*association list*) en Lisp y por qué buscar en ella es lineal, como en la cadena de marcos?
   Pista: busca «Lisp association list alist assoc».

## Para saber más

### Para saber más

- [Scope (computer science), Wikipedia](https://en.wikipedia.org/wiki/Scope_%28computer_science%29) · alcance léxico y dinámico con ejemplos en varios lenguajes, en inglés
- [De Bruijn index, Wikipedia](https://en.wikipedia.org/wiki/De_Bruijn_index) · índices, niveles y la sustitución sin nombres, en inglés
- [perlsub, documentación de Perl](https://perldoc.perl.org/perlsub) · my (léxico) frente a local (dinámico), con ejemplos, en inglés
- [Programming Languages: Application and Interpretation (PLAI)](https://www.plai.org/) · el capítulo sobre sustitución y entornos, libro libre de Krishnamurthi, en inglés
- [about_Scopes, documentación de PowerShell](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_scopes) · cómo PowerShell resuelve las variables a través de los ámbitos

---

# Funciones de primera clase y clausuras

*Una función que solo se puede llamar es una subrutina. Una función que se puede pasar, devolver y guardar es un valor, y ese pequeño cambio obliga a responder una pregunta difícil: cuando una función sale del lugar donde nació, ¿qué pasa con los nombres que usaba? La respuesta, la clausura, es código más el entorno donde se escribió, y con ella Ceiba 0.3 gana funciones, recursión y listas, y puede escribir `primos.ceiba` completo con `filter`.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html.

El material de Computación está en proceso de curado: puede tener errores.

## Funciones como valores: pasarlas, devolverlas y guardarlas

En el [capítulo 4](https://aaramirez.github.io/lenguajes-de-programacion/04-ligaduras-y-alcance.html) Ceiba aprendió a darle nombre a un valor. Falta lo más útil: darle nombre a un **cálculo** que todavía no se hizo, para repetirlo con otros datos. Eso es una función. La novedad de este capítulo no es que Ceiba tenga funciones (todo lenguaje las tiene), sino que sean **valores**, iguales de ciudadanos que los números.

> **Imagínalo así.** Una receta escrita en una tarjeta. Puedes guardarla en una caja con otras (una lista), prestársela a un cocinero para que la use con sus ingredientes (pasarla como argumento) o pedirle a un chef que **te escriba una tarjeta nueva** a tu medida (devolverla como resultado). Una función de primera clase es esa tarjeta: no hace falta cocinar para manipularla. En un lenguaje donde las funciones no son de primera clase, la receta está pegada a la pared de la cocina y solo se puede ir allí a seguirla.

Se dice que una construcción es de **primera clase** (*first-class*, término de Christopher Strachey, 1967) si se puede pasar como argumento, devolver como resultado, guardar en estructuras de datos y ligar a un nombre, sin restricciones. En C las funciones no cumplen del todo: se pueden pasar y guardar como **punteros a función** (*function pointers*), pero no se pueden crear nuevas en tiempo de ejecución con datos propios. En Lisp (*List Processing*, 1958), ML (*Meta Language*, 1973), JavaScript, Python, Java (desde 2014, con las lambdas), C++ (desde 2011), Go y Rust, sí.

### Ceiba 0.3

La versión 0.3 agrega a Ceiba:

| Se escribe | Significa |
|---|---|
| `fun x -> e` | una función de un parámetro (`Fun`) |
| `fun x y -> e` | azúcar de `fun x -> fun y -> e` |
| `f x y` | aplicación (`App`) por yuxtaposición, asociativa a la izquierda: `(f x) y` |
| `let f x y = e in …` | azúcar de `let f = fun x -> fun y -> e in …` |
| `let rec f x = e in …` | `f` puede llamarse a sí misma en `e` (`LetRec`) |
| `[]`, `x :: xs`, `[1, 2, 3]` | listas (`Nil`, `Cons`); el literal es azúcar de `1 :: 2 :: 3 :: []` |
| `cabeza`, `cola`, `es_vacia` | las tres primitivas de listas |

Además, un programa puede empezar con **declaraciones de nivel superior** (`let` y `let rec` sin `in`) seguidas de la expresión final, que es su valor: se traducen a `let … in` anidados, como se vio en el [capítulo 2](https://aaramirez.github.io/lenguajes-de-programacion/02-sintaxis-concreta-y-abstracta.html).

Toda función de Ceiba tiene **un solo parámetro**. La de dos, `fun x y -> x + y`, es en realidad una función que recibe `x` y **devuelve otra función** que recibe `y`. Esa forma se llama **currificación** (*currying*, por Haskell Curry; la idea es de Moses Schönfinkel, 1924), y tiene una ventaja inmediata: aplicar una función a menos argumentos de los que espera es válido y da otra función, la **aplicación parcial** (*partial application*):

```
let suma x y = x + y        -- suma : int -> (int -> int)
let suma5 = suma 5          -- suma5 es la función «y -> 5 + y»
suma5 10 + suma 1 2         -- 15 + 3 = 18
```

Con funciones como valores se pueden escribir cosas que antes eran imposibles: recibir una función, devolverla y guardarla en una lista.

```
let dos_veces f x = f (f x)                       -- recibe una función
dos_veces (fun n -> n * n) 3                      -- 81: aplica «elevar al cuadrado» dos veces

let componer f g = fun x -> f (g x)               -- devuelve una función
let doble = fun x -> x * 2
let mas_tres = fun x -> x + 3
componer doble mas_tres 4                         -- doble (mas_tres 4) = 14

let triple = fun x -> x * 3
map (fun f -> f 10) [doble, triple]               -- las funciones viven en una lista: [20, 30]
```

En `componer`, la función devuelta usa `f` y `g`, parámetros de `componer`, y `componer` ya terminó cuando se la llama: ¿dónde están `f` y `g` en ese momento? Es la sección siguiente. Para repasar funciones desde cero, está [Fundamentos de programación](https://aaramirez.github.io/fundamentos-programacion/07-funciones.html), y la recursión, en [su capítulo 11](https://aaramirez.github.io/fundamentos-programacion/11-recursion.html).

## La clausura: código más el entorno donde nació

Cuando se **evalúa** `fun y -> x + y` no se ejecuta nada: el resultado es un valor, que debe llevar todo lo necesario para ejecutarse **más tarde**. Eso incluye el cuerpo `x + y` y el parámetro `y`, pero también el valor de `x`, que no es parámetro y viene del entorno donde la función está escrita. Peter Landin llamó **clausura** (*closure*, 1964) a este paquete, porque «cierra» la expresión abierta: le da valores a sus variables libres.

**Definición 5.1** (clausura). Una **clausura** es un par $\langle \lambda x.\, e,\, \rho \rangle$: el código de una función (parámetro $x$ y cuerpo $e$) junto con el entorno $\rho$ que estaba activo cuando se evaluó. Es un valor de Ceiba, igual que un número.

La regla de evaluación de una función es la más corta del curso, y la de aplicación es donde se usa el entorno guardado. Con alcance estático, que es el de Ceiba (capítulo 4):

$$
\dfrac{}{\rho \vdash \texttt{fun } x \to e \Downarrow \langle \lambda x.\, e,\, \rho \rangle}\;\textsf{E-Fun}
$$

$$
\dfrac{\rho \vdash e_1 \Downarrow \langle \lambda x.\, e,\, \rho' \rangle \quad \rho \vdash e_2 \Downarrow v_2 \quad \rho',\, x \mapsto v_2 \vdash e \Downarrow v}{\rho \vdash e_1\; e_2 \Downarrow v}\;\textsf{E-App}
$$

`E-Fun` **captura** el entorno $\rho$ actual. `E-App` evalúa la función y el argumento en el entorno de quien llama, y luego evalúa el cuerpo en $\rho'$ (**el entorno guardado en la clausura**), no en $\rho$, más el parámetro. Esa única diferencia con el alcance dinámico del capítulo 4 es todo el alcance estático. Con esas dos reglas, el evaluador de referencia en TypeScript gana dos casos:

```
case "Fun":
  // E-Fun: la clausura guarda el entorno donde nació la función
  return { clase: "clausura", param: e.param, cuerpo: e.cuerpo, entorno };
case "App": {
  const f = evaluar(e.fn, entorno) as Clausura;
  const arg = evaluar(e.arg, entorno);
  // E-App: el cuerpo se evalúa en el entorno de la clausura, NO en el de quien llama
  return evaluar(f.cuerpo, { nombre: f.param, valor: arg, padre: f.entorno });
}
```

Con ellas, el ejemplo del capítulo 4 queda resuelto sin adivinar: la clausura `f` captura el entorno donde `x = 1`, y al llamarla el marco `y = 10` **cuelga de ese entorno** y no del que tiene `x = 100`. Así `x + y` da $1 + 10 = 11$.

### Una clausura sobrevive a quien la creó

El contador de Ceiba es una función que construye otra. Ceiba 0.3 no tiene mutación (llega en el capítulo 12), así que este «contador» no cuenta solo: recuerda de dónde partió.

```
let crear_contador inicio = fun paso -> inicio + paso in
let desde_diez = crear_contador 10 in
desde_diez 5
```

Se evalúa a 15. Llamar `crear_contador 10` crea un marco con `inicio = 10` y evalúa `fun paso -> inicio + paso` en él: la clausura resultante **guarda** ese marco y se devuelve. La llamada termina; si los marcos vivieran solo en una pila, `inicio = 10` se destruiría. Pero `desde_diez` todavía lo necesita: al llamarla con 5, el cuerpo busca `inicio` en el entorno capturado y lo encuentra. El marco sobrevivió a la función que lo creó.

*Diagrama: **Quién sobrevive después de `crear_contador 10`.** Tres momentos, cada uno con la pila de llamadas a la izquierda y el montículo a la derecha. 1: dentro de la llamada, la pila tiene el programa y el marco `inicio = 10` encima, y el **montículo** (*heap*, la zona de memoria cuyos objetos no mueren al volver de una función) tiene ese marco. 2: la llamada ya volvió y la pila solo tiene el programa, pero el marco `inicio = 10` (en naranja) sigue en el montículo, porque la clausura `desde_diez` lo apunta con una flecha. 3: al llamar `desde_diez 5`, la pila tiene un marco `paso = 5` cuyo padre es el marco `inicio`, no el programa. En un lenguaje con solo pila, el marco habría desaparecido en el segundo momento.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html#05-diagrama-1))

> **Laboratorio interactivo: Crea un contador con una clausura y mira el entorno que captura, vivo después de que la función terminó**
>
> Pulsa «Paso siguiente» y sigue las tres columnas: marcos del entorno activo y de la pila (azul), marcos que sobreviven solo porque una clausura los captura (naranja) y marcos que nadie alcanza (punteados). Cuando `crear_contador` devuelve su clausura, su marco `inicio = 10` pasa de azul a naranja. Prueba «Dos contadores»: cada uno captura su propio `inicio`.
>
> Cada caja es un marco del entorno: su nombre, su valor y, en una clausura, la flecha ↗#k hacia el marco que capturó. Avanza hasta que `crear_contador` termine: su marco con `inicio` pasa de la columna azul a la naranja. Si el lenguaje guardara los marcos solo en una pila, ese marco ya habría desaparecido y `desde_diez 5` no podría dar 15.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html#05-lab-1

### Práctica (en la terminal): Una clausura de Python por dentro

Vas a escribir en Python el contador de Ceiba y a mirar qué guarda la función devuelta. Necesitas Python 3 instalado; guarda el script como `clausuras.py`.

```
def crear_contador(inicio):
    def contador(paso):
        return inicio + paso
    return contador

desde_diez = crear_contador(10)
print(desde_diez(5))
print(desde_diez.__code__.co_freevars)
print(desde_diez.__closure__[0].cell_contents)

fs = [lambda: i for i in range(3)]
print([f() for f in fs])
```

```
# Windows (PowerShell)
python clausuras.py

# macOS y Linux
python3 clausuras.py
```

1. Ejecuta el comando y lee las cuatro líneas que imprime.
2. Cambia `crear_contador(10)` por `crear_contador(100)` y vuelve a ejecutar.
3. Cambia la última función a `[lambda i=i: i for i in range(3)]` y mira la lista.

**Qué observar:** `desde_diez(5)` imprime 15 aunque `crear_contador` ya terminó: la función guarda sus variables libres. `co_freevars` lista los nombres capturados, `('inicio',)`, y `__closure__` guarda una **celda** con el valor, 10. La última lista imprime `[2, 2, 2]` y no `[0, 1, 2]`: Python captura la **variable** `i`, no su valor, y las tres funciones comparten la misma celda, que al final del bucle vale 2. Con el truco `i=i`, cada función copia el valor como argumento por omisión y da `[0, 1, 2]`. En Ceiba esa diferencia no existe, porque sin mutación una variable no cambia; reaparece en el capítulo 12.

### Una clausura solo necesita lo que usa

Una clausura guarda un entorno entero, pero solo consultará los nombres libres de su cuerpo. Esa observación es la base de cómo los compiladores implementan clausuras: en vez de guardar un puntero al entorno completo (como hace nuestro intérprete), pueden copiar **solo los valores de las variables libres** de la función. Se puede demostrar que no se pierde nada. Dos entornos **concuerdan** en un conjunto de nombres $S$ si dan valores equivalentes a todos los nombres de $S$; y dos valores son **equivalentes** ($\approx$) si son iguales (números y booleanos) o si son clausuras con el mismo código cuyos entornos concuerdan en las variables libres de ese código.

**Lema 5.2** (coincidencia). Sea $e$ una expresión de Ceiba sin `let rec`, y sean $\rho$, $\rho'$ entornos que concuerdan en $\mathrm{FV}(e)$. Si $\rho \vdash e \Downarrow v$, existe $v' \approx v$ con $\rho' \vdash e \Downarrow v'$.

**Demostración · [Lema 5.2](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html#c5-lema-coincidencia).** Por inducción en la derivación de $\rho \vdash e \Downarrow v$. Constantes: $v' = v$. Variable $x$: está en $\mathrm{FV}(e)$, así que $\rho(x) \approx \rho'(x)$ y se toma $v' = \rho'(x)$. Operaciones y `if`: las subexpresiones tienen sus variables libres contenidas en $\mathrm{FV}(e)$, la hipótesis da valores equivalentes, y en números y booleanos equivalente es igual, así que el resultado es el mismo (y la rama elegida por un `if` también). `let x = e_1 in e_2`: la hipótesis para $e_1$ da $v_1' \approx v_1$; los entornos $(\rho, x \mapsto v_1)$ y $(\rho', x \mapsto v_1')$ concuerdan en $\mathrm{FV}(e_2)$, porque para $x$ valen $v_1 \approx v_1'$ y para cualquier otro nombre de $\mathrm{FV}(e_2)$, que está en $\mathrm{FV}(e)$, concuerdan $\rho$ y $\rho'$; la hipótesis para $e_2$ termina el caso. `fun x -> b`: los resultados son $\langle \lambda x.\, b,\, \rho \rangle$ y $\langle \lambda x.\, b,\, \rho' \rangle$, con el mismo código y entornos que concuerdan en $\mathrm{FV}(e)$, que es justo lo que pide la equivalencia. Aplicación $e_1\, e_2$: por hipótesis, $e_1$ da en $\rho'$ una clausura $\langle \lambda y.\, b,\, \sigma' \rangle \approx \langle \lambda y.\, b,\, \sigma \rangle$ (mismo código, con $\sigma$ y $\sigma'$ concordando en $\mathrm{FV}(\lambda y.\, b)$) y $e_2$ da $v_2' \approx v_2$. El cuerpo se evaluó en $(\sigma, y \mapsto v_2)$; esos entornos y $(\sigma', y \mapsto v_2')$ concuerdan en $\mathrm{FV}(b)$, porque $\mathrm{FV}(b) \subseteq \mathrm{FV}(\lambda y.\, b) \cup \{y\}$; la hipótesis aplicada a la derivación del cuerpo, que es más pequeña, da $v' \approx v$ con $\sigma',\, y \mapsto v_2' \vdash b \Downarrow v'$, y por `E-App` se tiene $\rho' \vdash e_1\, e_2 \Downarrow v'$. $\blacksquare$

∎

En palabras: si dos entornos se parecen en lo que el programa va a mirar, el programa no nota la diferencia. La consecuencia es la **clausura plana** (*flat closure*): guardar solo los valores de las variables libres, sin perder significado. Es lo que hacen los compiladores de OCaml y de varios Scheme en la **conversión de clausuras** (*closure conversion*), tema de [Compiladores](https://aaramirez.github.io/compiladores/temario.html), y evita retener en memoria un marco enorme del que solo se necesitaba una variable.

## Recursión: `letrec` y el entorno circular

Una función recursiva se llama a sí misma por su nombre. Probemos en Ceiba el factorial con un `let` normal:

```
let fact = fun n -> if n == 0 then 1 else n * fact (n - 1) in
fact 3
```

Con alcance estático, esto falla con `Error: variable no ligada: fact`. La razón está en las reglas: el valor `fun n -> …` se evalúa **antes** de que el `let` ligue `fact` (el `let` no es recursivo), así que la clausura captura un entorno donde `fact` aún no existe. Con alcance dinámico el mismo programa funciona (por accidente: cuando se llama a `fact`, el nombre `fact` ya está en el entorno de quien llama), y es una de las razones por las que los primeros Lisp, de alcance dinámico, sintieron menos urgencia por una construcción recursiva aparte (aun así, Lisp 1.5 traía `LABEL` para nombrar una función anónima recursiva). El laboratorio del capítulo 4 lo muestra. Con alcance estático hay que pedir la recursión de forma explícita, con `let rec`:

```
let rec fact n = if n == 0 then 1 else n * fact (n - 1) in
fact 3                        -- 6
```

La regla `E-LetRec` define un entorno $\rho'$ que se incluye a sí mismo: el marco de `fact` contiene una clausura cuyo entorno capturado **es ese mismo marco**.

$$
\dfrac{\rho' = \rho,\; f \mapsto \langle \lambda x.\, e_1,\, \rho' \rangle \qquad \rho' \vdash e_2 \Downarrow v}{\rho \vdash \texttt{let rec } f = \texttt{fun } x \to e_1 \texttt{ in } e_2 \Downarrow v}\;\textsf{E-LetRec}
$$

Fíjate en que $\rho'$ aparece a ambos lados de la primera premisa: el entorno se define en términos de sí mismo. En el intérprete no hay manera de construirlo en un solo paso con marcos inmutables, así que se hace en dos: se crea el marco con un valor provisional, se evalúa la función **dentro de ese marco** (la clausura captura el marco) y se **corrige** el marco para que apunte a la clausura. Es la única mutación del intérprete:

```
case "LetRec": {
  const marco = { nombre: e.nombre, valor: 0 as Valor, padre: entorno }; // valor provisional
  marco.valor = evaluar(e.valor, marco);   // la clausura captura el marco que la contiene
  return evaluar(e.cuerpo, marco);
}
```

Los dos objetos se apuntan entre sí: el marco guarda la clausura y la clausura guarda el marco. Es un **ciclo** en memoria: el entorno circular del título.

*Diagrama: **El entorno circular de `let rec`.** A la izquierda, el entorno de afuera, vacío. Un marco `fact` (#1) tiene como padre ese entorno; su valor es una clausura `fun n -> …` dibujada como una caja aparte. De la clausura sale una flecha de vuelta al marco #1: es su entorno capturado. La flecha del marco a la clausura y la de la clausura al marco forman un ciclo. Debajo, la comparación con `let` normal: la clausura captura el entorno de afuera, donde `fact` no existe, y no hay ciclo.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html#05-diagrama-2))

Con ese ciclo, cada llamada recursiva encuentra a `fact` en el entorno de la clausura. Un detalle que sorprende: los marcos de las llamadas recursivas **no se apilan unos sobre otros**. El marco `n = 3` y el marco `n = 2` tienen como padre el mismo marco de `fact`, porque se evalúa el cuerpo en el entorno capturado, no en el del llamador:

*Diagrama: **`fact 3`: una rama por llamada.** Del marco de `fact` (#1), con su clausura circular, cuelgan cuatro marcos hermanos: `n = 3` (#2), `n = 2` (#3), `n = 1` (#4) y `n = 0` (#5), uno por llamada. Cada uno tiene como padre el marco #1 (la flecha apunta a #1), y no al marco de la llamada anterior. A la derecha, el cálculo: $3 \cdot (2 \cdot (1 \cdot 1)) = 6$ con cuatro llamadas a `fact`.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html#05-diagrama-3))

Ceiba solo admite una función a la derecha del `=` en `let rec`: `let rec x = x + 1 in x` no tiene sentido (el valor de `x` depende de sí mismo) y el intérprete lo rechaza. La alternativa sin ciclos ni mutación es calcular la recursión como un **punto fijo**, con el combinador $Y$ del [capítulo 6](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html) y el teorema de Kleene del [capítulo 7](https://aaramirez.github.io/lenguajes-de-programacion/07-semantica-formal.html).

Un ciclo de objetos no lo libera un contador de referencias (cada objeto sigue apuntado por el otro): hace falta un **recolector de basura** (*garbage collector*) que trace ciclos, tema de [Compiladores](https://aaramirez.github.io/compiladores/temario.html).

## Funciones de orden superior: `map`, `filter` y `fold` escritas en Ceiba

Una **función de orden superior** (*higher-order function*) es una que recibe funciones como argumentos o las devuelve. Con ellas se abstrae una forma de recorrer los datos, y se deja afuera lo que cambia: qué hacer con cada elemento. Tres bastan para casi todo recorrido de una lista, y Ceiba las trae escritas en el propio lenguaje, como un **preludio** (*prelude*): no son primitivas, son el código que sigue.

```
let rec map f xs =
  if es_vacia xs then []
  else f (cabeza xs) :: map f (cola xs)

let rec filter p xs =
  if es_vacia xs then []
  else if p (cabeza xs) then cabeza xs :: filter p (cola xs)
  else filter p (cola xs)

let rec fold f acc xs =
  if es_vacia xs then acc
  else fold f (f acc (cabeza xs)) (cola xs)
```

`map f xs` aplica `f` a cada elemento y junta los resultados; `filter p xs` conserva los elementos para los que el **predicado** `p` da `true`; `fold f acc xs` (en español, **pliegue**; en otros lenguajes `reduce` o `foldl`) recorre la lista de izquierda a derecha con un **acumulador**: empieza con `acc`, y en cada elemento calcula el acumulador nuevo `f acc x`. Todo se compone con aplicación parcial:

```
map (fun x -> x * x) [1, 2, 3, 4]              -- [1, 4, 9, 16]
let suma = fold (fun a x -> a + x) 0           -- suma : lista de enteros -> entero
suma [1, 2, 3, 4]                              -- 10
let invertir = fold (fun a x -> x :: a) []
invertir [1, 2, 3]                             -- [3, 2, 1]
fold (fun a x -> a - x) 100 [1, 2, 3]          -- ((100 - 1) - 2) - 3 = 94
```

`suma` e `invertir` no mencionan la lista: son `fold` con tres de sus argumentos puestos, y la lista llega después. `fold` también explica por qué estas dos son parientes: cada una cambia solo la función y el valor inicial.

*Diagrama: **`fold` con `suma` sobre `[1, 2, 3, 4]`.** Una fila de cinco cajas con el acumulador: 0 al empezar y luego 1, 3, 6 y 10. Entre cada par, una flecha rotulada con el elemento que entra: `f 0 1`, `f 1 2`, `f 3 3` y `f 6 4`, donde `f` es `fun a x -> a + x`. Abajo, la lista que se va consumiendo: `[1, 2, 3, 4]`, `[2, 3, 4]`, `[3, 4]`, `[4]` y `[]`. La última llamada a `fold`, con la lista vacía, devuelve el acumulador, 10. En total son 5 llamadas a `fold`.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html#05-diagrama-4))

Para recorrer una lista de $n$ elementos, `map`, `filter` y `fold` hacen $n + 1$ llamadas a sí mismos: una por elemento y una más para la lista vacía. Esa cuenta se usa en la sección siguiente.

Estas funciones también obedecen leyes que permiten reescribir programas sin ejecutarlos. La más conocida dice que dos `map` seguidos son un solo `map` de la composición, y se demuestra por inducción en la lista, como en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html):

**Teorema 5.3** (fusión de map). Para funciones totales `f` y `g` y toda lista finita `xs`, `map f (map g xs)` y `map (fun x -> f (g x)) xs` dan la misma lista.

**Demostración · [Teorema 5.3](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html#c5-teo-fusion).** Sea $h = $ `fun x -> f (g x)`. Por inducción en la longitud de `xs`. Si `xs` es `[]`, `map g []` es `[]` y `map f []` es `[]`; el otro lado también es `map h [] = []`. Si `xs` es `x :: resto`, por la definición de `map`, `map g (x :: resto)` es `g x :: map g resto`, y entonces `map f (g x :: map g resto)` es `f (g x) :: map f (map g resto)`. Por la hipótesis de inducción para `resto`, `map f (map g resto)` es `map h resto`. Del otro lado, `map h (x :: resto)` es `h x :: map h resto`, y `h x` es `f (g x)`. Los dos lados son `f (g x) :: map h resto`. $\blacksquare$

∎

La ley no es una curiosidad: los compiladores la usan para fusionar recorridos y evitar la lista intermedia (eliminación de estructuras intermedias, *deforestation*, en Haskell; los adaptadores perezosos de los iteradores de Rust).

### Práctica (en el navegador): `map`, `filter` y `fold` en el *playground* de OCaml

Vas a escribir las tres funciones en el *playground* público de OCaml (ocaml.org/play), sin instalar nada, y a compararlas con las de la biblioteca estándar.

```
let rec map f xs = match xs with [] -> [] | x :: resto -> f x :: map f resto;;
let rec fold f acc xs = match xs with [] -> acc | x :: resto -> fold f (f acc x) resto;;
let suma = fold (+) 0;;
suma [1; 2; 3; 4];;
List.map (fun x -> x * x) [1; 2; 3; 4];;
List.filter (fun x -> x mod 2 = 0) [1; 2; 3; 4];;
List.fold_left (fun a x -> a - x) 100 [1; 2; 3];;
```

1. Pega las líneas en el editor del *playground* y pulsa «Run». La salida muestra, para cada línea, el tipo y el valor.
2. Cambia el `0` de `suma` por `100` y vuelve a evaluar `suma [1; 2; 3; 4]`.
3. Quita `rec` de la definición de `map` y vuelve a ejecutar.

**Qué observar:** OCaml imprime los tipos que infiere: `map : ('a -> 'b) -> 'a list -> 'b list`, que dice que `map` sirve para cualquier par de tipos, y `suma : int list -> int`. Con el acumulador inicial 100, la suma da 110. `List.fold_left (fun a x -> a - x) 100 [1; 2; 3]` da 94, igual que el `fold` de Ceiba: el mismo pliegue por la izquierda. Quitar `rec` da `Unbound value map`: el mismo error que Ceiba da con `variable no ligada`. Los tipos de `map` y de `fold` son el tema del capítulo 10.

## `primos.ceiba` con `filter` y una clausura

Ahora `primos.ceiba` queda completo en su versión 0.3, la que acompañará al curso hasta el capítulo 10:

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

El resultado es `[2, 3, 5, 7, 11, 13, 17, 19, 23, 29]`. Hay tres clausuras que mirar. `filter` recibe como `p` la clausura de `es_primo`, cuyo entorno guardado es el de las declaraciones anteriores (`rango` y `filter`). Cada llamada a `es_primo n` crea una clausura **nueva**, `sin_divisor`, que captura el `n` de esa llamada y a sí misma (es un `let rec`): una función definida dentro de otra que usa una variable de la de afuera, el uso más común de una clausura en el código de todos los días.

*Diagrama: **Los entornos de `primos.ceiba` cuando se prueba si 29 es primo.** Una cadena de marcos del más reciente al más antiguo: `d = 2`, `sin_divisor` (que se apunta a sí mismo), `n = 29`, `rango`, `filter` y el entorno vacío. Un corchete naranja marca lo que guarda la clausura `sin_divisor`: su propio marco y todo lo que hay detrás. Uno morado marca lo que guarda la clausura `es_primo`: solo `rango` y `filter`. Al buscar `n` desde el cuerpo se saltan dos marcos, el de `d` y el de `sin_divisor`. La numeración de los marcos es esquemática: el laboratorio los numera en su propio orden de creación.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html#05-diagrama-5))

### Las cuentas

La versión del capítulo 1 cuenta cuántas llamadas hace el programa. Se justifica con una propiedad de `filter`, que es como la de `map`:

**Lema 5.4** (llamadas de filter). Si `xs` tiene $n$ elementos y `p` termina siempre, `filter p xs` hace exactamente $n + 1$ llamadas a `filter` (contando la inicial) y $n$ llamadas a `p`.

**Demostración · [Lema 5.4](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html#c5-lema-filter).** Por inducción en $n$. Si $n = 0$, `es_vacia xs` es `true` y se devuelve `[]`: una llamada a `filter` y ninguna a `p`, que son $0 + 1$ y $0$. Si $n > 0$, `filter p xs` llama una vez a `p (cabeza xs)` y después, sea cual sea el resultado, hace exactamente una llamada recursiva `filter p (cola xs)` (en las dos ramas), sobre una lista de $n - 1$ elementos. Por inducción, esa llamada hace $n$ llamadas a `filter` y $n - 1$ a `p`. En total: $1 + n$ llamadas a `filter` (la actual y las de adentro) y $1 + (n - 1) = n$ a `p`. $\blacksquare$

∎

`rango 1 30` produce una lista de 30 elementos y `filter es_primo` la recorre, así que hay $30 + 1 = 31$ llamadas a `filter` y 30 a `es_primo`. `rango` hace 31 llamadas: $a = 1, \dots, 30$ producen un elemento cada una y $a = 31$ devuelve la lista vacía. Falta `sin_divisor`: por cada $n$ de 2 a 30 se prueba $d = 2, 3, \dots$ hasta encontrar un divisor o hasta que $d^2 > n$, y para $n = 1$, `n >= 2` es `false` y `&&` en cortocircuito no llama a `sin_divisor`. Las cuentas por $n$ suman 55:

| Familia | $n$ | Llamadas a `sin_divisor` por cada $n$ | Suma |
|---|---|---|---|
| `n` par (2 a 30, salvo el 2) | 4, 6, …, 30 | 1 (divide por 2) | 14 |
| el 2 y el 3 | 2, 3 | 1 y 1 (ya $2 \cdot 2 > n$) | 2 |
| compuestos impares | 9, 15, 21, 25, 27 | 2, 2, 2, 4, 2 | 12 |
| primos 5 y 7 | 5, 7 | 2 y 2 | 4 |
| primos 11 y 13 | 11, 13 | 3 y 3 | 6 |
| primos 17, 19, 23 | 17, 19, 23 | 4, 4, 4 | 12 |
| el primo 29 | 29 | 5 ($d = 2, 3, 4, 5, 6$) | 5 |
| **Total** |  |  | **55** |

La suma por familias es $14 + 2 + 12 + 4 + 6 + 12 + 5 = 55$, y el 1 no llama.

### Con una clausura que se arma a la medida

Lo que hace útil a `filter` es que el predicado es un parámetro. Se puede armar uno a la medida con una función que **devuelve** una función. Por ejemplo, para quedarse con los primos mayores que 10:

```
let mayor_que m = fun n -> n > m

filter (mayor_que 10) (filter es_primo (rango 1 30))
```

`mayor_que 10` es una clausura: su código es `n > m` y su entorno guardado tiene `m = 10`. El resultado es `[11, 13, 17, 19, 23, 29]`, con 42 llamadas a `filter` en total: 31 del filtro de primos y 11 del segundo, que recorre los 10 primos. Y con `fold` se pueden sumar los primos: `fold (fun a x -> a + x) 0 (filter es_primo (rango 1 30))` da 129, con 11 llamadas a `fold`.

> **Laboratorio interactivo: `primos.ceiba` en el intérprete: sigue cada llamada a `filter` y la clausura que recibe**
>
> Pulsa «Ejecutar programa»: el contador muestra 31 llamadas a `filter`, 31 a `rango`, 30 a `es_primo` y 55 a `sin_divisor`. Elige una llamada a `filter`: el primer dibujo es su entorno (`xs`, el `p` recibido y los nombres globales) y el segundo, la clausura `sin_divisor` que `es_primo` creó para el primer elemento. Con la variante «mayor que 10» las llamadas a `filter` suben a 42.
>
> Cada llamada a `filter` recibe el predicado `p` (aquí, una clausura) y una lista. El dibujo de arriba es el entorno que captura la clausura `p`; el de abajo es el de la clausura `sin_divisor`, que `es_primo` crea de nuevo en cada llamada y que recuerda su `n` y a sí misma. Mueve la llamada con el selector o con los botones. Edita el programa: las cuentas se recalculan.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html#05-lab-2

## El problema de los *funarg*: por qué las clausuras obligan a guardar entornos en el montículo

Las clausuras parecen naturales hoy, pero costaron una década de trabajo. En los primeros Lisp, una función podía recibir otra (un **argumento funcional**, *funarg*) y devolverla, y la implementación no sabía qué entorno asociarle. En 1970, Joel Moses describió el problema en «The Function of FUNCTION in LISP» y distinguió dos casos:

- **Funarg hacia abajo** (*downward funarg*): una función se pasa **a** otra, como el predicado que recibe `filter`. La función pasada vive menos que quien la creó, así que el entorno que necesita todavía está en la pila cuando se la usa. Algol 60 y Pascal permitían esto, con un puntero a la cadena de marcos de la pila (el *static link*).
- **Funarg hacia arriba** (*upward funarg*): una función se **devuelve** o se guarda y sobrevive a quien la creó, como `desde_diez`. Su entorno ya no está en la pila: tiene que seguir existiendo en otro lado.

Un lenguaje con pila de llamadas, como C, no puede dar el segundo caso sin ayuda: al volver de `crear_contador`, su marco se pisa con el de la siguiente llamada, y una clausura que lo apunte lee basura. Las soluciones son tres, y los lenguajes reales usan las tres:

1. **Prohibirlo**: C no tiene funciones anidadas en el estándar, y Pascal clásico no permitía devolver funciones.
2. **Guardar el entorno en el montículo** y dejar que lo libere un recolector de basura, cuando nadie lo apunta. Es lo que hacen Scheme, ML, JavaScript, Python, Go y Haskell, y lo que hace nuestro intérprete: los marcos son objetos con puntero al padre. Los compiladores optimizan con el **análisis de escape** (*escape analysis*): si una clausura no sale de su función, el marco puede quedarse en la pila (Go lo hace así).
3. **Copiar lo que se usa**, la clausura plana de la sección 2: Java guarda **una copia** de los valores de las variables locales que la lambda usa, que por eso deben ser *efectivamente finales* (*effectively final*: no se pueden reasignar, porque la copia no vería el cambio).

En C++, `[&]` captura por referencia y, si la lambda sale de su función, **apunta a un marco muerto**; `[=]` copia. En Rust, el verificador de préstamos rechaza esa clausura, y `move` la obliga a quedarse con los valores ([Rust](https://aaramirez.github.io/rust/temario.html) lo estudia a fondo). La pila de marcos en el hardware está en [Arquitectura del computador](https://aaramirez.github.io/arquitectura-del-computador/07-funciones-y-pila.html).

*Diagrama: **Cómo captura cada lenguaje.** Una tabla con seis filas. C: puntero a función, sin entorno; no hay funarg hacia arriba. Pascal y Algol 60: funarg hacia abajo con enlace estático a la pila; no se pueden devolver funciones. Python, JavaScript, OCaml y Scheme: el entorno vive en el montículo y lo libera el recolector. Java: copia de las variables locales, que deben ser efectivamente finales. C++: elige el programador, `[=]` copia y `[&]` toma referencias, que pueden quedar colgando. Rust: `move` o préstamos, y el verificador rechaza la referencia que sobrevive al marco.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html#05-diagrama-6))

> **En la práctica.** **Dónde vive esto.** Un retorno de llamada (*callback*) de JavaScript, `onClick={() => contar(n)}` en React o un decorador de Python es una clausura. De ahí un error conocido: en React, una función capturada en un *render* viejo guarda el valor de `n` de ese momento (una **clausura rancia**, *stale closure*). También es la base de las **continuaciones** (capítulo 13) y de los **objetos como clausuras** (capítulo 14).

## Ejercicios

**Ejercicio 5.1** ★☆☆. Evalúa a mano `let componer f g = fun x -> f (g x) in let doble = fun x -> x * 2 in let mas_tres = fun x -> x + 3 in componer doble mas_tres 4`. ¿Qué entorno captura la función devuelta por `componer`?

**Pista**

`componer doble mas_tres` es una aplicación parcial: crea una clausura con el marco de `f` y `g`. Aplica esa clausura a 4.

**Solución**

`componer doble mas_tres` crea los marcos `f = doble` y `g = mas_tres`, y devuelve la clausura de `fun x -> f (g x)`, que **guarda** esos marcos. Al aplicarla a 4, se crea el marco `x = 4`, hijo del que tiene `f` y `g`. `g x` es `mas_tres 4 = 7` y `f 7` es `doble 7 = 14`. El resultado es 14.

**Ejercicio 5.2** ★☆☆. ¿Qué da `let a = 1 in let f = fun x -> x + a in let a = 2 in f 0` en Ceiba? ¿Y si el alcance fuera dinámico? Di en cuál de los dos casos `f` captura el valor 2.

**Pista.** La clausura de `f` guarda el entorno que había cuando se evaluó `fun x -> x + a`.

**Solución.** En Ceiba, 1: `f` guardó el entorno con `a = 1`, y el `a = 2` posterior no la afecta. Con alcance dinámico daría 2, porque el cuerpo se evalúa en el entorno de quien llama, donde el `a` más reciente vale 2. En ningún caso la clausura «captura» el 2: en el dinámico no captura nada.

**Ejercicio 5.3** ★★☆. Dibuja los marcos de `let suma x y = x + y in suma 3 4`. ¿Cuántas clausuras se crean y cuántos marcos?

**Pista**

`let suma x y = …` es `let suma = fun x -> fun y -> x + y`. Aplicar `suma 3` evalúa la función de afuera y devuelve la de adentro.

**Solución.** Clausuras: la de `fun x -> …` (al ligar `suma`), y la de `fun y -> …` (al llamar con `x = 3`): dos. Marcos: `suma` (hijo del entorno exterior), el de `x = 3` y el de `y = 4`: tres. El de `x = 3` **no** es hijo del de `suma`: la clausura de `fun x` se creó con un `let` no recursivo, y guardó el entorno exterior, así que ese es su padre. El de `y = 4` es hijo del de `x = 3`, porque la clausura de `fun y` guardó el marco de `x`. El cuerpo `x + y` encuentra `y` en el marco más reciente y `x` en su padre: $3 + 4 = 7$.

**Ejercicio 5.4** ★★☆. Escribe en Ceiba, usando solo `fold`, las funciones `longitud` (cuántos elementos tiene una lista) y `maximo_o_cero` (el mayor de una lista de enteros no negativos, con 0 si está vacía). Evalúa `fold (fun a x -> a - x) 100 [1, 2, 3]` y explica por qué no es `1 - (2 - (3 - 100))`.

**Pista.** La función de `fold` recibe primero el acumulador y después el elemento. El valor inicial de `maximo_o_cero` es 0.

**Solución**

`let longitud = fold (fun a x -> a + 1) 0`; `let maximo_o_cero = fold (fun a x -> if x > a then x else a) 0`. El `fold` de Ceiba plega **por la izquierda**: `fold f (f acc x) resto`. Entonces `fold (fun a x -> a - x) 100 [1, 2, 3]` es $((100 - 1) - 2) - 3 = 94$. El plegado por la derecha, `foldr`, daría $1 - (2 - (3 - 100)) = -98$.

**Ejercicio 5.5** ★★☆. Explica por qué `let fact = fun n -> if n == 0 then 1 else n * fact (n - 1) in fact 3` falla con alcance estático y funciona con dinámico. ¿Qué cambia en el entorno con `let rec`?

**Pista.** Mira qué entorno captura la clausura de `fact` en cada caso.

**Solución.** Con `let`, la clausura captura el entorno de afuera, en el que `fact` todavía no está ligado; al llamar a `fact (n - 1)`, el cuerpo se evalúa en ese entorno y no encuentra `fact`: `Error: variable no ligada: fact`. Con alcance dinámico el cuerpo se evalúa en el entorno de quien llama, donde `fact` ya está ligado, y funciona. Con `let rec`, el marco de `fact` se crea **antes** de evaluar la función y la clausura lo captura: el marco y la clausura se apuntan entre sí.

**Ejercicio 5.6** ★★★. Demuestra por inducción en `xs` que, para toda función total `f` y todo `g`, `fold f a (map g xs)` da lo mismo que `fold (fun acc x -> f acc (g x)) a xs`, para todo acumulador `a`.

**Pista.** Generaliza sobre `a`: la hipótesis de inducción debe valer para cualquier acumulador, porque la llamada recursiva cambia el acumulador.

**Solución.** Sea $h = $ `fun acc x -> f acc (g x)`. Por inducción en `xs`, para todo `a`. Si `xs = []`: `map g []` es `[]` y `fold f a []` es `a`; del otro lado, `fold h a []` también es `a`. Si `xs = x :: resto`: `map g xs` es `g x :: map g resto`, y `fold f a (g x :: map g resto)` es `fold f (f a (g x)) (map g resto)`. Por la hipótesis con el acumulador `f a (g x)`, eso es `fold h (f a (g x)) resto`. Del otro lado, `fold h a (x :: resto)` es `fold h (h a x) resto`, y `h a x` es `f a (g x)`. Los dos son iguales. $\blacksquare$

## La idea clave

Una clausura es código más entorno: así una función lleva consigo los nombres que usaba. El alcance estático se implementa en una línea, evaluando el cuerpo en el entorno guardado y no en el de quien llama; la recursión se consigue con un entorno circular, donde el marco de la función contiene una clausura que apunta al mismo marco. Las funciones de orden superior (`map`, `filter`, `fold`) abstraen recorridos y se escriben en el propio lenguaje, y `primos.ceiba` queda completo. El precio es de memoria: como una clausura puede sobrevivir a la función que creó su entorno, los marcos no pueden vivir solo en una pila.

## Pruébate

### Pruébate

- **¿Qué es una clausura?**
  Respuesta: Un par formado por el código de una función (parámetro y cuerpo) y el entorno que estaba activo cuando se evaluó. Es un valor, y le permite a la función usar después los nombres de su entorno.
- **¿En qué entorno se evalúa el cuerpo de una función al llamarla, con alcance estático?**
  Respuesta: En el entorno guardado en su clausura, extendido con el parámetro, no en el entorno de quien la llama. Con alcance dinámico se usaría el de quien llama.
- **¿Por qué `let fact = fun n -> … fact (n - 1) …` falla con alcance estático?**
  Respuesta: Porque la clausura captura el entorno anterior al `let`, donde `fact` todavía no está ligado. `let rec` crea el marco antes y la clausura lo captura, de modo que `fact` sí se encuentra.
- **¿Qué es un entorno circular?**
  Respuesta: Un marco que guarda una clausura cuyo entorno capturado es ese mismo marco: el marco y la clausura se apuntan entre sí. Es la manera de implementar `let rec` con marcos.
- **¿Qué es un funarg hacia arriba y qué problema causa?**
  Respuesta: Una función que se devuelve o se guarda y sobrevive a quien la creó. Su entorno ya no puede estar en la pila de llamadas, así que debe guardarse en el montículo o copiarse en la clausura.
- **¿Cuántas llamadas a `filter` hace `filter es_primo (rango 1 30)`?**
  Respuesta: 31: una por cada uno de los 30 elementos y una más con la lista vacía.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la conversión de clausuras (*closure conversion*) y la elevación de lambdas (*lambda lifting*)?
   Pista: busca «closure conversion lambda lifting compilers».
2. ¿Qué es la optimización de llamadas de cola (*tail call optimization*) y por qué `fold` la necesita en listas largas?
   Pista: busca «proper tail calls Scheme».
3. ¿Cómo encuentra Pascal una variable de una función que la contiene (el *static link* o el *display*) y por qué eso basta para los funarg hacia abajo?
   Pista: busca «static link display nested procedures».
4. ¿Cómo se extiende `let rec` a funciones que se llaman entre sí (`let rec f … and g …`) y cómo cambia el entorno circular?
   Pista: busca «mutual recursion letrec environment».
5. ¿Cómo libera un recolector de marcado y barrido (*mark and sweep*) los ciclos de marcos que un contador de referencias no puede liberar?
   Pista: busca «mark and sweep garbage collection cycles».

## Para saber más

### Para saber más

- [Funarg problem, Wikipedia](https://en.wikipedia.org/wiki/Funarg_problem) · los dos casos de Moses y las soluciones, en inglés
- [Structure and Interpretation of Computer Programs, sección 3.2](https://sarabander.github.io/sicp/html/3_002e2.xhtml) · el modelo de entornos del libro clásico de Abelson y Sussman, con los marcos que se dibujan en este capítulo
- [Programming Languages: Application and Interpretation](https://www.plai.org/) · «Lenguajes de programación: aplicación e interpretación», el intérprete con clausuras y entornos, libro libre de Krishnamurthi, en inglés
- [Closures, The Rust Programming Language](https://doc.rust-lang.org/book/ch13-01-closures.html) · cómo Rust captura el entorno por préstamo o por movimiento, en inglés

---

# El cálculo lambda

*En el capítulo anterior Ceiba ganó funciones, clausuras y recursión. ¿Cuántas de esas piezas hacen falta de verdad? Casi ninguna: con variables, funciones de un parámetro y aplicación se puede escribir todo lo que una computadora calcula. Este capítulo presenta ese núcleo, el cálculo lambda de Alonzo Church, demuestra con todo detalle que el orden en que se reduce no cambia el resultado (el teorema de Church y Rosser) y termina mostrando que Ceiba es cálculo lambda con azúcar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html.

El material de Computación está en proceso de curado: puede tener errores.

## Alonzo Church (1936): variables, abstracción y aplicación

En el [capítulo 5](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html) las funciones se volvieron valores: se pasan, se devuelven y recuerdan su entorno. Ahora hacemos la pregunta contraria: ¿cuál es la **menor** cantidad de ideas con la que todavía se puede programar? Sin números, sin `if`, sin `let`, sin listas, sin siquiera nombres para las funciones.

> **Imagínalo así.** Una función es una **plantilla con un hueco**. «Saluda a ______» es una plantilla; aplicarla a «Ana» rellena el hueco y da «Saluda a Ana». El cálculo lambda es el estudio de las plantillas con huecos y nada más: cómo se escriben, cómo se rellenan y qué pasa cuando lo que rellena el hueco es otra plantilla.

**Alonzo Church** (1903-1995) inventó el **cálculo lambda** (*lambda calculus*, escrito λ-cálculo) en los años treinta para estudiar las funciones como reglas de cálculo, no como conjuntos de pares. En 1936 lo usó para demostrar que el *Entscheidungsproblem* (el problema de decisión de Hilbert) no tiene solución algorítmica (su artículo *An Unsolvable Problem of Elementary Number Theory*), casi al mismo tiempo que Alan Turing llegaba a lo mismo con sus máquinas. Las dos formas de calcular resultan equivalentes, y el capítulo [8 de Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/08-maquinas-de-turing.html) cuenta esa historia. Veinte años después, Lisp (1958) tomó la notación de Church, y desde entonces todo lenguaje funcional, y hoy casi todo lenguaje con funciones anónimas, la lleva por dentro.

El cálculo tiene **tres piezas** y solo tres:

**Definición 6.1** (términos del cálculo lambda). Sea $\mathcal{V}$ un conjunto infinito de nombres de variables. Los **términos** (*terms*) son los que se obtienen con estas reglas, y solo con ellas:

$$
M, N \;::=\; x \;\mid\; \lambda x.\,M \;\mid\; M\,N \qquad (x \in \mathcal{V}).
$$

$x$ es una **variable**; $\lambda x.\,M$ es una **abstracción** (*abstraction*), la función de parámetro $x$ y cuerpo $M$; $M\,N$ es una **aplicación** (*application*), el uso de la función $M$ sobre el argumento $N$.

Se escribe menos con tres convenciones: la aplicación asocia **a la izquierda** ($M\,N\,P$ es $(M\,N)\,P$), el cuerpo de una $\lambda$ llega **lo más lejos posible a la derecha** ($\lambda x.\,x\,y$ es $\lambda x.\,(x\,y)$), y $\lambda x\,y.\,M$ abrevia $\lambda x.\,\lambda y.\,M$. En Ceiba, $\lambda x.\,M$ es `fun x -> M` y $M\,N$ es `M N`, con las mismas reglas de agrupación que ya conoces. Un término es, como siempre en este curso, un árbol:

*Diagrama: **Las tres piezas y el árbol de $(\lambda x.\,x\,x)\,(\lambda y.\,y)$.** A la izquierda, el árbol: la raíz es una aplicación (`@`) de la abstracción $\lambda x$ a la abstracción $\lambda y$. Dentro de $\lambda x$ hay otra aplicación, de $x$ a $x$. Las flechas punteadas unen cada variable con la $\lambda$ que la liga. A la derecha, las tres piezas del cálculo con su equivalente en Ceiba.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html#06-diagrama-1))

No todas las variables significan lo mismo. En $\lambda x.\,x\,y$ la $x$ es un hueco de la plantilla; la $y$, en cambio, viene de afuera. Es la distinción de [ligadas y libres](https://aaramirez.github.io/lenguajes-de-programacion/04-ligaduras-y-alcance.html) del capítulo 4, ahora definida para el cálculo:

**Definición 6.2** (variables libres). El conjunto $\mathrm{FV}(M)$ de las **variables libres** (*free variables*) de $M$ se define por recursión sobre el término:

$$
\mathrm{FV}(x) = \{x\}, \qquad \mathrm{FV}(\lambda x.\,M) = \mathrm{FV}(M) \setminus \{x\}, \qquad \mathrm{FV}(M\,N) = \mathrm{FV}(M) \cup \mathrm{FV}(N).
$$

Una variable que no es libre está **ligada** (*bound*). Un término sin variables libres es **cerrado** (*closed*), también llamado **combinador** (*combinator*).

Por ejemplo, $\mathrm{FV}(\lambda x.\,x\,y) = \{y\}$, mientras que $\lambda x.\,x$ y $\lambda f.\,\lambda x.\,f\,(f\,x)$ son cerrados. Lo único que hace falta saber de un término cerrado es lo que *hace*, y eso se define en la sección siguiente.

## Conversión α y reducción β

Los nombres de los parámetros no importan: $\lambda x.\,x$ y $\lambda y.\,y$ son la misma función identidad. Esa observación se llama **conversión α** (*α-conversion*): cambiar el nombre de una variable ligada, y todas sus ocurrencias, a un nombre que no choque con otro. Escribimos $M =_\alpha N$ cuando se pasa de uno a otro así. De aquí en adelante **los términos se consideran módulo α**: $\lambda x.\,x$ y $\lambda y.\,y$ son el mismo término. Se adopta, además, la *convención de las variables* de Barendregt: en todo lo que se escribe, las variables ligadas se eligen distintas de las libres, y siempre se puede, renombrando.

Rellenar el hueco es **sustituir**. $M[x := N]$ es el término que resulta de reemplazar en $M$ las ocurrencias **libres** de $x$ por $N$. Hay una trampa que ya conoces del capítulo 4, la captura: si $N$ mencionara una variable libre $y$ y la sustitución la dejara bajo una $\lambda y$, esa $y$ cambiaría de significado.

**Definición 6.3** (sustitución sin captura)

$$
\begin{aligned}
x[x := N] &= N, & y[x := N] &= y \quad (y \neq x),\\
(M_1\,M_2)[x := N] &= M_1[x := N]\;M_2[x := N], & (\lambda x.\,M)[x := N] &= \lambda x.\,M,\\
(\lambda y.\,M)[x := N] &= \lambda y.\,M[x := N] \quad &&\text{si } y \neq x \text{ y } y \notin \mathrm{FV}(N).
\end{aligned}
$$

Si $y \in \mathrm{FV}(N)$ se renombra primero el parámetro $y$ de la abstracción a un nombre nuevo (conversión α) y después se aplica la última regla.

Un ejemplo: $(\lambda y.\,x)[x := y]$ **no** es $\lambda y.\,y$ (la función constante que devolvía algo de afuera se habría vuelto la identidad). Se renombra: $\lambda y'.\,x$ y luego $\lambda y'.\,y$. Con eso se define el único paso de cálculo que existe:

**Definición 6.4** (reducción β). La **reducción β** (*β-reduction*) $\to_\beta$ es la menor relación entre términos que cumple

$$
\dfrac{}{(\lambda x.\,M)\,N \to_\beta M[x := N]}\;\textsf{Beta} \qquad\qquad \dfrac{M \to_\beta M'}{\lambda x.\,M \to_\beta \lambda x.\,M'}\;\textsf{Abs}
$$

$$
\dfrac{M \to_\beta M'}{M\,N \to_\beta M'\,N}\;\textsf{App-I} \qquad\qquad \dfrac{N \to_\beta N'}{M\,N \to_\beta M\,N'}\;\textsf{App-D}
$$

Un **redex** (*reducible expression*) es un término de la forma $(\lambda x.\,M)\,N$. Escribimos $\to_\beta^*$ para cero o más pasos, y $=_\beta$ para la menor equivalencia que contiene a $\to_\beta$ (se puede ir y venir).

`Beta` es la analogía de la plantilla: aplicar $\lambda x.\,M$ al relleno $N$ da el cuerpo $M$ con $N$ en cada hueco $x$. Las otras tres reglas permiten reducir **en cualquier parte**: dentro de una función, a la izquierda o a la derecha de una aplicación. Con varios redexes hay varios caminos.

El siguiente fragmento, en TypeScript, es todo el motor de la reducción, con la sustitución sin captura. Es el mismo estilo del intérprete del [capítulo 3](https://aaramirez.github.io/lenguajes-de-programacion/03-primer-interprete.html), con un tipo para los términos y una función recursiva por caso:

```
type Lam =
  | { t: "var"; x: string }
  | { t: "abs"; x: string; cuerpo: Lam }
  | { t: "app"; f: Lam; a: Lam };

function libres(m: Lam): Set<string> {
  if (m.t === "var") return new Set([m.x]);
  if (m.t === "app") return new Set([...libres(m.f), ...libres(m.a)]);
  const s = libres(m.cuerpo);
  s.delete(m.x);
  return s;
}

// m[x := n], sin capturar variables: si hace falta, se renombra el parámetro (conversión α)
function sustituir(m: Lam, x: string, n: Lam): Lam {
  if (m.t === "var") return m.x === x ? n : m;
  if (m.t === "app") return app(sustituir(m.f, x, n), sustituir(m.a, x, n));
  if (m.x === x) return m;                                   // x está ligada aquí: nada que sustituir
  if (libres(n).has(m.x) && libres(m.cuerpo).has(x)) {       // capturaría: renombrar
    let y = m.x + "'";
    while (libres(n).has(y) || libres(m.cuerpo).has(y)) y += "'";
    return abs(y, sustituir(sustituir(m.cuerpo, m.x, v(y)), x, n));
  }
  return abs(m.x, sustituir(m.cuerpo, x, n));
}

// un paso β en orden normal: el redex más externo y más a la izquierda (null si no hay)
function paso(m: Lam): Lam | null {
  if (m.t === "app") {
    if (m.f.t === "abs") return sustituir(m.f.cuerpo, m.f.x, m.a);
    const f = paso(m.f);
    if (f) return app(f, m.a);
    const a = paso(m.a);
    return a && app(m.f, a);
  }
  if (m.t === "abs") {
    const c = paso(m.cuerpo);
    return c && abs(m.x, c);
  }
  return null;
}
```

(`v`, `abs` y `app` son los constructores obvios de cada nodo.) El término $(\lambda x.\,x\,x)\,((\lambda y.\,y)\,z)$ tiene dos redexes: el externo y el $(\lambda y.\,y)\,z$ del argumento. `paso` toma siempre el externo; ¿qué pasa si se toma el otro?

*Diagrama: **Dos caminos para el mismo término.** Arriba, $(\lambda x.\,x\,x)\,((\lambda y.\,y)\,z)$. A la izquierda, en rojo, el orden normal: se reduce el redex externo, que copia el argumento sin reducir, y después hay que reducir las dos copias; son 3 pasos. A la derecha, en rosa, el orden aplicativo: se reduce primero el argumento y luego la aplicación externa; son 2 pasos. Los dos caminos terminan en $z\,z$.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html#06-diagrama-2))

> **Laboratorio interactivo: Un reductor de cálculo lambda: elige qué redex reducir y mira cómo el término cambia paso a paso**
>
> Elige un ejemplo o escribe tu término. Los redexes aparecen subrayados en el texto, numerados en la lista y con borde naranja en el árbol: pulsa cualquiera para reducirlo, o deja que lo elija una estrategia con «Paso». Con el diamante prueba los dos órdenes y compara el número de pasos. Con «K a Ω» el orden normal termina y el aplicativo no. Con `plus 2 3` mira cuántos redexes hay en cada momento y cómo el término crece y se encoge.
>
> Un redex es una aplicación cuya función es una abstracción: (λx. M) N. Pulsa cualquiera (en el texto, en la lista o en el árbol) y se reduce. Con el diamante, el orden normal tarda 3 pasos y el aplicativo 2, y los dos llegan a z z. Con «K a Ω», solo el orden normal termina (2 pasos); el aplicativo se queda para siempre en el argumento Ω. Con «Y g» el término crece en cada paso.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html#06-lab-1

Dos estrategias son las clásicas. El **orden normal** (*normal order*) reduce siempre el redex más externo y, entre varios, el de más a la izquierda. El **orden aplicativo** (*applicative order*) reduce el más interno y, entre varios, el de más a la izquierda: primero los argumentos, después la aplicación, como hace un lenguaje de **paso por valor** (*call by value*: se evalúan los argumentos antes de llamar). El capítulo [8](https://aaramirez.github.io/lenguajes-de-programacion/08-evaluacion-estricta-y-perezosa.html) las compara a fondo; aquí basta ver que dan caminos distintos.

## Formas normales y términos que no terminan: Ω

Un término sin redexes ya no se puede reducir: es una **forma normal** (*normal form*), el equivalente en el cálculo de «el valor final». $\lambda x.\,x$ y $z\,z$ lo son. Y hay una pregunta natural: ¿todo término llega a una forma normal si se reduce lo suficiente? No.

**Ejemplo 6.5** (Ω se reduce a sí mismo). Sea $\omega = \lambda x.\,x\,x$ y $\Omega = \omega\,\omega = (\lambda x.\,x\,x)\,(\lambda x.\,x\,x)$. Por `Beta`, con $M = x\,x$ y $N = \omega$:

$$
\Omega = (\lambda x.\,x\,x)\,(\lambda x.\,x\,x) \;\to_\beta\; (x\,x)[x := \omega] = \omega\,\omega = \Omega.
$$

Es un redex que se reduce a sí mismo. Por cualquier camino que se reduzca, sigue siendo $\Omega$: **no tiene forma normal**.

Es el modelo de todos los bucles infinitos, y hace visible una diferencia entre los caminos: $K\,a\,\Omega$, con $K = \lambda x\,y.\,x$ (la función que ignora su segundo argumento), vale $a$ **si** se reduce primero lo de afuera, y no termina si se insiste en reducir antes el argumento $\Omega$.

*Diagrama: **Ω y K a Ω.** A la izquierda, $\Omega$ se reduce a sí mismo: no hay forma normal. A la derecha, $K\,a\,\Omega$ da $(\lambda y.\,a)\,\Omega$ en el primer paso. Desde ahí, el orden normal descarta $\Omega$ sin tocarlo y llega a $a$ en el segundo paso; el orden aplicativo reduce $\Omega$ por dentro, una y otra vez, y no termina.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html#06-diagrama-3))

Hay tres hechos conocidos sobre las formas normales. El primero se demuestra en la sección sobre Church-Rosser: **si un término tiene forma normal, es única**. El segundo es el **teorema de normalización** (Curry y Feys, 1958; en la forma de la *estandarización* (*standardization*: todo camino hasta una forma normal se puede reordenar para reducir de izquierda a derecha)): si un término tiene forma normal, el orden normal la encuentra; es decir, es la estrategia que no se pierde en un $\Omega$ que sobra. El tercero es un resultado negativo de Church (1936): **no existe un programa que decida si un término tiene forma normal**. Es la misma pregunta que la del problema de la parada, que verás en el [capítulo 9 de Teoría de la computación](https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html), y la razón por la que ningún sistema de tipos puede aceptar a la vez todos los programas que terminan y rechazar todos los que no.

## Codificaciones de Church: booleanos, números y pares hechos con funciones

Sin números, sin booleanos, sin estructuras. ¿Se puede calcular? Church mostró que sí: **codificar** cada dato como una función que sabe lo que se hace con él. Un número $n$ no se guarda como una cifra, sino como la receta «repite $n$ veces».

**Definición 6.6** (numerales y booleanos de Church). El **numeral de Church** (*Church numeral*) de $n$ es $\overline{n} = \lambda f.\,\lambda x.\,f^n\,x$, donde $f^n\,x$ es $f\,(f\,(\cdots(f\,x)))$ con $n$ aplicaciones de $f$. Así, $\overline{0} = \lambda f\,x.\,x$, $\overline{1} = \lambda f\,x.\,f\,x$, $\overline{2} = \lambda f\,x.\,f\,(f\,x)$. Los **booleanos** (*Church booleans*) escogen una de dos entradas: $\textsf{true} = \lambda t\,f.\,t$ y $\textsf{false} = \lambda t\,f.\,f$. Fíjate en que $\overline{0}$ y $\textsf{false}$ son el mismo término salvo el nombre de los parámetros, es decir, $\alpha$-equivalentes: el cálculo no distingue «cero» de «falso», y es el contexto el que decide cómo leer el resultado.

*Diagrama: **Numerales y booleanos de Church.** Arriba, los numerales de 0 a 3: cada uno es la regla «aplica $f$, $n$ veces, a $x$», dibujada como $n$ cajas $f$ encadenadas hacia $x$. Abajo, $\textsf{true}$ y $\textsf{false}$ como selectores: reciben dos entradas, $t$ y $f$, y devuelven la primera o la segunda. El condicional es el propio booleano aplicado a las dos ramas.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html#06-diagrama-4))

Con esos dos tipos de datos se arma lo demás con funciones que **usan** los datos:

$$
\begin{aligned}
\textsf{succ} &= \lambda n\,f\,x.\,f\,(n\,f\,x) && \text{sucesor: una } f \text{ más}\\
\textsf{plus} &= \lambda m\,n\,f\,x.\,m\,f\,(n\,f\,x) && \text{suma: } m \text{ veces } f \text{ sobre } (n \text{ veces } f \text{ sobre } x)\\
\textsf{mult} &= \lambda m\,n\,f.\,m\,(n\,f) && \text{producto: repetir } m \text{ veces «repetir } n \text{ veces } f\text{»}\\
\textsf{exp} &= \lambda b\,e.\,e\,b && \text{potencia: } e \text{ veces «multiplicar por } b\text{»}\\
\textsf{iszero} &= \lambda n.\,n\,(\lambda z.\,\textsf{false})\,\textsf{true} && \text{¿cero?: si hay una } f \text{ o más, es falso}\\
\textsf{not} &= \lambda p.\,p\,\textsf{false}\,\textsf{true} && \text{negación: intercambia las ramas}\\
\textsf{and} &= \lambda p\,q.\,p\,q\,p && \text{conjunción: si } p\text{, lo que diga } q\text{; si no, } p\\
\textsf{pair} &= \lambda a\,b\,s.\,s\,a\,b && \text{par: espera un selector; } \textsf{fst} = \lambda p.\,p\,\textsf{true}
\end{aligned}
$$

El predecesor ($\lambda n\,f\,x.\,n\,(\lambda g\,h.\,h\,(g\,f))\,(\lambda u.\,x)\,(\lambda u.\,u)$) es mucho más difícil de inventar que las demás; se dice que Kleene lo descubrió en el consultorio de un dentista, en 1932, y dura mucho más en reducirse: `pred 3` cuesta 11 pasos. Mira cómo se calcula $\textsf{succ}\;\overline{2}$, con el orden normal:

**Ejemplo 6.7** (el sucesor de 2)

$$
\begin{aligned}
\textsf{succ}\;\overline{2} &= (\lambda n\,f\,x.\,f\,(n\,f\,x))\,(\lambda f\,x.\,f\,(f\,x)) \\
&\to_\beta \lambda f\,x.\,f\,((\lambda f\,x.\,f\,(f\,x))\,f\,x) \\
&\to_\beta \lambda f\,x.\,f\,((\lambda x.\,f\,(f\,x))\,x) \\
&\to_\beta \lambda f\,x.\,f\,(f\,(f\,x)) = \overline{3}.
\end{aligned}
$$

Tres pasos; el resultado es el numeral de 3, como debía. (Cada paso es una $\beta$; la segunda y tercera reducen dentro de la función $\lambda f\,x.\ldots$, que es lo que permite `Abs`.)

> **Laboratorio interactivo: Aritmética de Church: suma y multiplica números escritos como funciones y mira la reducción completa**
>
> Elige la operación y mueve $m$ y $n$. El laboratorio reduce con los dos órdenes y dibuja el tamaño del término en cada paso; con el deslizador «Ver el paso» recorres la reducción. Mira cómo el resultado se lee como un numeral, cuántos pasos cuesta cada operación y por qué la suma siempre cuesta lo mismo. Con `exp` los dos órdenes se separan: prueba $4^4$.
>
> Cada paso es una reducción β; las definiciones (plus, mult…) se expanden sin costo. Mira dos cosas. Primero, `plus` cuesta 6 pasos para cualquier m y n, y `mult` cuesta 2m + 3: un numeral es una función, y aplicarlo una vez no recorre sus f. Segundo, con `exp` los dos órdenes se separan: exp 4 4 son 172 pasos en orden normal y 19 en aplicativo, porque el normal repite el trabajo de un argumento que todavía no se ha reducido. Con `exp` el exponente empieza en 1: con exponente 0, `exp b 0` da λx. x, que es el numeral 1 solo módulo la reducción η (extensionalidad) y no se lee como numeral.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html#06-lab-2

Dos cosas se ven en el laboratorio y en el ejemplo. Primero, el costo no es el que uno espera. `plus` cuesta **6 pasos** para todos los $m$ y $n$ de 0 a 6 que se probaron, y `mult` cuesta $2m + 3$: aplicar un numeral una vez no recorre sus $f$, solo las pone en su lugar. Segundo, `exp` es donde los dos órdenes se separan (con exponente 0, `exp b 0` da $\lambda x.\,x$, que es $\overline{1}$ solo módulo la reducción $\eta$ de «Para investigar»; por eso el laboratorio pide $n \ge 1$): $2^3$ cuesta 16 pasos en orden normal y 10 en aplicativo; $4^4$, 172 y 19. El orden normal copia un argumento todavía sin reducir y lo reduce una vez por cada copia. Es el precio de la pereza sin compartir, y el capítulo [8](https://aaramirez.github.io/lenguajes-de-programacion/08-evaluacion-estricta-y-perezosa.html) la repara memorizando. (Las cuentas cuentan solo reducciones β: las definiciones como `plus` se expanden sin costo.)

Las estructuras se codifican igual. Una **lista de Church** (*Church list*) es su propio plegado: $\textsf{nil} = \lambda c\,n.\,n$ y $\textsf{cons}\;h\;t = \lambda c\,n.\,c\,h\,(t\,c\,n)$. Con eso, `filter` ya no necesita recursión: $\textsf{filter}\;p\;xs = xs\;(\lambda x\,r.\,p\,x\,(\textsf{cons}\;x\;r)\;r)\;\textsf{nil}$. La lista **sabe** recorrerse a sí misma.

### Práctica (en la terminal): Numerales y booleanos de Church con lambdas de Python

Vas a escribir el cálculo de Church con las `lambda` de Python, que son cálculo lambda de verdad, y a leer los resultados con dos funciones auxiliares. Necesitas Python 3 y una carpeta de trabajo.

1. Guarda este programa como `church.py`:

```
"""Numerales y booleanos de Church con lambdas de Python (capítulo 6 de «Lenguajes de programación»)."""
import sys

sys.stdout.reconfigure(encoding="utf-8")   # para los acentos en la consola de Windows

cero = lambda f: lambda x: x
suc = lambda n: lambda f: lambda x: f(n(f)(x))
suma = lambda m: lambda n: lambda f: lambda x: m(f)(n(f)(x))
mult = lambda m: lambda n: lambda f: m(n(f))
pot = lambda b: lambda e: e(b)

verdad = lambda t: lambda f: t
falso = lambda t: lambda f: f
no = lambda p: p(falso)(verdad)
y_ = lambda p: lambda q: p(q)(p)

def a_int(n):
    """Lee un numeral: aplica «+1» n veces a 0."""
    return n(lambda k: k + 1)(0)

def de_int(k):
    """Escribe el numeral de k."""
    return cero if k == 0 else suc(de_int(k - 1))

def a_bool(b):
    return b(True)(False)

dos, tres = de_int(2), de_int(3)
print("2 + 3 =", a_int(suma(dos)(tres)))
print("2 * 3 =", a_int(mult(dos)(tres)))
print("2 ^ 3 =", a_int(pot(dos)(tres)))
print("no verdad =", a_bool(no(verdad)), "| y_ verdad falso =", a_bool(y_(verdad)(falso)))
print("si verdad entonces 10 si no 20:", verdad(10)(20))
```

2. Ejecútalo:

```
# Windows (PowerShell)
python church.py

# macOS y Linux
python3 church.py
```

3. Cambia `dos, tres = de_int(2), de_int(3)` por `de_int(4), de_int(4)` y vuelve a ejecutar.

**Qué observar:** el programa imprime 5, 6 y 8, el resultado de $2 + 3$, $2 \cdot 3$ y $2^3$ hecho solo con funciones; los numerales no guardan ningún entero, y `a_int` solo lo recupera aplicando «+1» $n$ veces. La última línea muestra el condicional como `verdad(10)(20)`: el booleano elige. Con 4 y 4 sale $4^4 = 256$ (la tercera línea). Python evalúa los argumentos antes de llamar (paso por valor), así que aquí no se ve la diferencia entre órdenes del laboratorio.

## Recursión sin nombres: el combinador Y

En el cálculo lambda una función **no puede mencionarse a sí misma**: no hay `let rec`, porque no hay nombres para las funciones, solo parámetros. ¿Cómo se escribe entonces el factorial? La idea es la del capítulo 5 puesta al revés. En vez de que $f$ se llame a sí misma, $f$ recibe a «sí misma» como parámetro. Para el factorial:

$$
G = \lambda f.\,\lambda n.\,\textsf{if}\;(\textsf{iszero}\;n)\;\overline{1}\;(\textsf{mult}\;n\;(f\;(\textsf{pred}\;n))).
$$

$G$ no es el factorial: es una **receta** que, dada una función $f$ que ya calcula bien los factoriales más chicos, devuelve una que calcula uno más. El factorial es lo que queda **fijo** al aplicarle la receta: $\textsf{fact} = G\,\textsf{fact}$. Hace falta algo que encuentre esa solución.

**Definición 6.8** (el combinador Y)

$$
Y = \lambda f.\,(\lambda x.\,f\,(x\,x))\,(\lambda x.\,f\,(x\,x)).
$$

**Teorema 6.9** (del punto fijo). Para todo término $F$ existe un término $X$ tal que $X =_\beta F\,X$. En concreto, $X = Y\,F$.

**Demostración · [Teorema 6.9](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html#c6-teo-ptofijo).** Sea $W = (\lambda x.\,F\,(x\,x))\,(\lambda x.\,F\,(x\,x))$. Por `Beta` con $f := F$, $Y\,F \to_\beta W$. Por `Beta` otra vez, con $x := \lambda x.\,F\,(x\,x)$, se obtiene $W \to_\beta F\,((\lambda x.\,F\,(x\,x))\,(\lambda x.\,F\,(x\,x))) = F\,W$. Entonces $Y\,F \to_\beta W \to_\beta F\,W$. Por otro lado $Y\,F \to_\beta W$ implica $F\,(Y\,F) \to_\beta F\,W$ por `App-D`. Los dos extremos, $Y\,F$ y $F\,(Y\,F)$, llegan a $F\,W$, así que $Y\,F =_\beta F\,(Y\,F)$. $\blacksquare$

∎

*Diagrama: **Y desenrolla la recursión.** $Y\,g$ se reduce a $(\lambda x.\,g\,(x\,x))\,(\lambda x.\,g\,(x\,x))$, que a su vez da $g$ aplicada a ese mismo término, y otra vez $g\,(g\,\ldots)$, sin fin. Cada vuelta deja una $g$ más por fuera: $Y\,g$ se comporta como $g\,(Y\,g)$, sin que $g$ tenga un nombre. A la derecha, la versión $Z$ para lenguajes estrictos.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html#06-diagrama-5))

Así que `fact` $= Y\,G$: cada vez que $G$ pide a $f$, se la da otra copia del desenrollado. Esta es la idea que está detrás de `let rec` y la que viste, de otra forma, en el entorno circular del capítulo 5.

Pero $Y$ tiene un problema en un lenguaje **estricto**, uno que evalúa los argumentos antes de aplicar: para reducir $Y\,F$ hay que evaluar $x\,x$ dentro de $F\,(x\,x)$, y $x\,x$ vuelve a evaluarse a sí mismo; el programa se cuelga **antes** de usar $F$. La solución es retrasar $x\,x$ detrás de una función:

$$
Z = \lambda f.\,(\lambda x.\,f\,(\lambda v.\,x\,x\,v))\,(\lambda x.\,f\,(\lambda v.\,x\,x\,v)).
$$

Como $\lambda v.\,x\,x\,v$ es una función, es un valor, y no se evalúa $x\,x$ hasta que alguien la llama con un argumento.

### Práctica (en la terminal): Y se cuelga y Z funciona

Vas a escribir el factorial como receta $G$ y a probar los dos combinadores en Python, que es un lenguaje estricto. Necesitas Python 3.

1. Guarda este programa como `ptofijo.py`:

```
"""El combinador Y se cuelga en un lenguaje estricto; Z, no (capítulo 6)."""
import sys

sys.stdout.reconfigure(encoding="utf-8")

Y = lambda f: (lambda x: f(x(x)))(lambda x: f(x(x)))
Z = lambda f: (lambda x: f(lambda v: x(x)(v)))(lambda x: f(lambda v: x(x)(v)))

# el factorial sin que la función conozca su propio nombre: recibe «fact» como parámetro
paso_fact = lambda fact: lambda n: 1 if n == 0 else n * fact(n - 1)

try:
    print(Y(paso_fact)(5))
except RecursionError:
    print("Y se cuelga: Python evalúa x(x) antes de llamar a f (RecursionError)")

fact = Z(paso_fact)
print("Z:", [fact(n) for n in range(7)])
```

2. Ejecútalo:

```
# Windows (PowerShell)
python ptofijo.py

# macOS y Linux
python3 ptofijo.py
```

3. En `Z`, cambia `lambda v: x(x)(v)` por `x(x)` (en las dos partes) y vuelve a ejecutar.

**Qué observar:** con $Y$, Python agota la pila (`RecursionError`) sin llegar a calcular nada, porque evalúa `x(x)` antes de llamar a `f`. Con $Z$, el factorial sale: `[1, 1, 2, 6, 24, 120, 720]`, los mismos factoriales del curso. El tercer paso devuelve $Z$ a $Y$ y reaparece el error: el retraso detrás de `lambda v:` es lo único que lo evita.

## El teorema de Church-Rosser: la confluencia, con la demostración por reducción paralela

Hay un problema que el cálculo lambda debe resolver para tener sentido como lenguaje: si un término tiene dos redexes, ¿importa cuál se reduce primero? El diamante de la sección anterior sugiere que no, porque los dos caminos llegan a $z\,z$, pero un ejemplo no es una demostración. Lo que se quiere es esto.

**Teorema 6.10** (de Church y Rosser (1936): confluencia). Si $M \to_\beta^* N_1$ y $M \to_\beta^* N_2$, existe un término $P$ tal que $N_1 \to_\beta^* P$ y $N_2 \to_\beta^* P$.

Una propiedad así se llama **confluencia** (*confluence*) o propiedad del diamante. Sus consecuencias son el fundamento del cálculo:

**Corolario 6.11** (unicidad de la forma normal y consistencia). (a) Si $M \to_\beta^* N_1$ y $M \to_\beta^* N_2$ con $N_1$ y $N_2$ formas normales, entonces $N_1 =_\alpha N_2$. (b) $\textsf{true} \neq_\beta \textsf{false}$.

**Demostración · [Corolario 6.11](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html#c6-cor-unica).** (a) Por el teorema existe $P$ al que llegan los dos. Como $N_1$ no tiene redexes, $N_1 \to_\beta^* P$ solo puede ser la secuencia vacía: $P = N_1$. Igual, $P = N_2$. (b) Si $\textsf{true} =_\beta \textsf{false}$, por el teorema aplicado a la equivalencia (ejercicio 7) tendrían un reducto común. Pero las dos son formas normales distintas, y por (a) eso es imposible. $\blacksquare$

∎

(a) dice que el **resultado** de un programa no depende de la estrategia, aunque sí el costo y la terminación; (b) dice que el cálculo no es trivial, que no todos los términos son iguales entre sí.

Una prueba natural sería por un diamante de un solo paso: «si $M \to_\beta N_1$ y $M \to_\beta N_2$, existe $P$ con $N_1 \to_\beta P$ y $N_2 \to_\beta P$», y pegarlos. Pero **es falso**: en ese diamante, $M = (\lambda x.\,x\,x)\,((\lambda y.\,y)\,z)$ llega en un paso a $N_2 = (\lambda x.\,x\,x)\,z$, que da $z\,z$ en un solo paso, y a $N_1 = (\lambda y.\,y)\,z\,((\lambda y.\,y)\,z)$, que necesita **dos**. Reducir el argumento *después* lo duplicó. La solución, de William Tait y Per Martin-Löf, es una relación nueva que reduce **varios redexes a la vez**.

**Definición 6.12** (reducción paralela). La **reducción paralela** (*parallel reduction*) $\Rightarrow$ es la menor relación entre términos tal que

$$
\dfrac{}{x \Rightarrow x}\;\textsf{Var} \qquad\qquad \dfrac{M \Rightarrow M'}{\lambda x.\,M \Rightarrow \lambda x.\,M'}\;\textsf{Abs}
$$

$$
\dfrac{M \Rightarrow M' \quad N \Rightarrow N'}{M\,N \Rightarrow M'\,N'}\;\textsf{App} \qquad\qquad \dfrac{M \Rightarrow M' \quad N \Rightarrow N'}{(\lambda x.\,M)\,N \Rightarrow M'[x := N']}\;\textsf{Beta-par}
$$

En un paso paralelo se reducen **todos los redexes que se quiera** (también ninguno: $\textsf{Var}$, $\textsf{Abs}$ y $\textsf{App}$ dan $M \Rightarrow M$), cada uno **una sola vez**, y los redexes anidados se reducen antes. Es justo lo que le faltaba a $N_1$: $N_1 = (\lambda y.\,y)\,z\,((\lambda y.\,y)\,z) \Rightarrow z\,z$ en **un** paso paralelo.

El plan de la demostración tiene tres etapas y cada una tiene su lema (la figura siguiente las resume): (1) $\to_\beta$ y $\Rightarrow$ tienen la misma **clausura transitiva y reflexiva** (*reflexive transitive closure*: la relación «en cero o más pasos»); (2) $\Rightarrow$ sí tiene la propiedad del diamante; (3) la propiedad del diamante se extiende a la clausura. Seguimos, para (2), la idea de Masako Takahashi (1995): el **desarrollo completo**.

*Diagrama: **El plan de la demostración.** Arriba a la izquierda, lo que se quiere demostrar. Arriba a la derecha, el paso clave: de $M$, cualquier reducción paralela a $M_1$ o a $M_2$ puede completarse hasta $M^*$, el desarrollo completo de $M$. Abajo, el mosaico: con diamantes de un paso se llena una cuadrícula de $m$ por $n$ y la esquina opuesta es el $P$ buscado.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html#06-diagrama-6))

**Etapa 1.** Primero un lema de rutina y otro de sustitución.

**Lema 6.13** (reflexividad y variables libres). (a) Para todo $M$, $M \Rightarrow M$. (b) Si $M \Rightarrow M'$, entonces $\mathrm{FV}(M') \subseteq \mathrm{FV}(M)$.

**Demostración · [Lema 6.13](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html#c6-lema-refl).** (a) Por inducción en $M$: $x \Rightarrow x$ por `Var`; $\lambda x.\,M \Rightarrow \lambda x.\,M$ por `Abs` con la hipótesis; $M\,N \Rightarrow M\,N$ por `App`. (b) Por inducción en la derivación. Para `Var`, `Abs` y `App` es inmediato. Para `Beta-par`, $\mathrm{FV}(M'[x := N']) \subseteq (\mathrm{FV}(M') \setminus \{x\}) \cup \mathrm{FV}(N') \subseteq (\mathrm{FV}(M) \setminus \{x\}) \cup \mathrm{FV}(N) = \mathrm{FV}((\lambda x.\,M)\,N)$. $\blacksquare$

∎

**Lema 6.14** (las clausuras coinciden). Si $M \to_\beta N$ entonces $M \Rightarrow N$; y si $M \Rightarrow N$ entonces $M \to_\beta^* N$. En consecuencia, $\Rightarrow^*$ y $\to_\beta^*$ son la misma relación.

**Demostración · [Lema 6.14](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html#c6-lema-inclusion).** Primera parte, por inducción en la derivación de $M \to_\beta N$. `Beta`: $(\lambda x.\,M)\,N \to_\beta M[x := N]$ es un caso de `Beta-par` con $M \Rightarrow M$ y $N \Rightarrow N$ (lema [Lema 6.13](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html#c6-lema-refl)). `Abs`: de $M \Rightarrow M'$ sale $\lambda x.\,M \Rightarrow \lambda x.\,M'$. `App-I` y `App-D`: por `App` y la reflexividad del otro lado.

Segunda parte, por inducción en la derivación de $M \Rightarrow N$. `Var` se cumple con cero pasos. Para `Abs` y `App` se juntan los pasos de las hipótesis dentro del contexto, lo que permiten las reglas `Abs`, `App-I` y `App-D`. Para `Beta-par`, de $M \to_\beta^* M'$ y $N \to_\beta^* N'$ se tiene $(\lambda x.\,M)\,N \to_\beta^* (\lambda x.\,M')\,N' \to_\beta M'[x := N']$. Entonces $\to_\beta \subseteq \Rightarrow \subseteq \to_\beta^*$, y al cerrar por transitividad, $\to_\beta^* = \Rightarrow^*$. $\blacksquare$

∎

**Etapa 2.** El corazón: la reducción paralela se lleva bien con la sustitución. Primero un hecho puramente sintáctico, sobre cómo se intercambian dos sustituciones.

**Lema 6.15** (intercambio de sustituciones). Si $x \neq y$ y $x \notin \mathrm{FV}(L)$, entonces

$$
M[x := N][y := L] = M[y := L][x := N[y := L]].
$$

**Demostración · [Lema 6.15](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html#c6-lema-sust-sint).** Por inducción en $M$ (con la convención de las variables: una variable ligada es distinta de $x$, de $y$ y de las libres de $N$ y $L$). Si $M = x$: el lado izquierdo es $N[y := L]$ y el derecho, $x[x := N[y := L]] = N[y := L]$. Si $M = y$: el izquierdo es $y[y := L] = L$; el derecho, $L[x := N[y := L]] = L$, porque $x \notin \mathrm{FV}(L)$. Si $M = z$ distinta de las dos, ambos lados son $z$. Si $M = M_1\,M_2$, se aplica la hipótesis a cada parte. Si $M = \lambda z.\,P$, ambos lados son $\lambda z.\,(\cdots)$ con la hipótesis sobre $P$. $\blacksquare$

∎

**Lema 6.16** (la sustitución respeta la reducción paralela). Si $M \Rightarrow M'$ y $N \Rightarrow N'$, entonces $M[x := N] \Rightarrow M'[x := N']$.

**Demostración · [Lema 6.16](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html#c6-lema-sust-par).** Por inducción en la derivación de $M \Rightarrow M'$.

*`Var`.* $M = M' = y$. Si $y = x$, $M[x := N] = N \Rightarrow N' = M'[x := N']$. Si $y \neq x$, ambos lados son $y$ y vale `Var`.

*`Abs`.* $M = \lambda y.\,P$, $M' = \lambda y.\,P'$ con $P \Rightarrow P'$. Por la convención $y \neq x$ y $y \notin \mathrm{FV}(N)$, y por el lema [Lema 6.13](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html#c6-lema-refl), parte (b), $y \notin \mathrm{FV}(N')$. Entonces $M[x := N] = \lambda y.\,P[x := N] \Rightarrow \lambda y.\,P'[x := N'] = M'[x := N']$, por la hipótesis y `Abs`.

*`App`.* $M = P\,Q$, $M' = P'\,Q'$, con $P \Rightarrow P'$ y $Q \Rightarrow Q'$. La hipótesis da $P[x := N] \Rightarrow P'[x := N']$ y lo mismo para $Q$, y se aplica `App`.

*`Beta-par`.* $M = (\lambda y.\,P)\,Q$ y $M' = P'[y := Q']$ con $P \Rightarrow P'$ y $Q \Rightarrow Q'$. Con $y \neq x$ y $y \notin \mathrm{FV}(N)$, $M[x := N] = (\lambda y.\,P[x := N])\,Q[x := N]$. Por la hipótesis, $P[x := N] \Rightarrow P'[x := N']$ y $Q[x := N] \Rightarrow Q'[x := N']$, y `Beta-par` da

$$
M[x := N] \Rightarrow P'[x := N'][y := Q'[x := N']].
$$

Por el lema [Lema 6.15](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html#c6-lema-sust-sint) (con los papeles de $x$ e $y$ cambiados: $y \neq x$ y $y \notin \mathrm{FV}(N')$) ese término es $P'[y := Q'][x := N'] = M'[x := N']$. $\blacksquare$

∎

Para el diamante hace falta un candidato a «el término al que todos llegan». Es el resultado de reducir **todos los redexes a la vez**:

**Definición 6.17** (desarrollo completo). El **desarrollo completo** (*complete development*) $M^*$ de un término se define por recursión sobre $M$:

$$
\begin{aligned}
x^* &= x, & (\lambda x.\,M)^* &= \lambda x.\,M^*,\\
(M\,N)^* &= M^*\,N^* \quad \text{si } M \text{ no es una abstracción}, & ((\lambda x.\,M)\,N)^* &= M^*[x := N^*].
\end{aligned}
$$

Por ejemplo, $(\lambda x.\,x\,x)\,((\lambda y.\,y)\,z)$ tiene desarrollo completo $z\,z$, justo el término al que se llegaba por los dos caminos del diamante. La definición reduce de un golpe todos los redexes visibles del término; los que **aparecen** al sustituir quedan para la vuelta siguiente. Es la jugada máxima de un paso paralelo desde $M$. Lo importante es que **cualquier** otra reducción paralela desde $M$ todavía puede completarse hasta ella:

**Lema 6.18** (de Takahashi). Si $M \Rightarrow M'$, entonces $M' \Rightarrow M^*$.

**Demostración · [Lema 6.18](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html#c6-lema-takahashi).** Por inducción en la derivación de $M \Rightarrow M'$.

*`Var`.* $M = M' = x = M^*$, y $x \Rightarrow x$.

*`Abs`.* $M = \lambda x.\,P$, $M' = \lambda x.\,P'$ con $P \Rightarrow P'$. Por hipótesis, $P' \Rightarrow P^*$, y por `Abs`, $M' = \lambda x.\,P' \Rightarrow \lambda x.\,P^* = M^*$.

*`App`.* $M = P\,Q$, $M' = P'\,Q'$, con $P \Rightarrow P'$ y $Q \Rightarrow Q'$. Por hipótesis, $P' \Rightarrow P^*$ y $Q' \Rightarrow Q^*$. Hay dos casos según $P$. Si $P$ **no** es una abstracción, $M^* = P^*\,Q^*$ y por `App`, $P'\,Q' \Rightarrow P^*\,Q^*$. Si $P = \lambda y.\,R$, entonces $M^* = R^*[y := Q^*]$; como $P \Rightarrow P'$ y la única regla que puede tener una abstracción a la izquierda es `Abs`, es $P' = \lambda y.\,R'$ con $R \Rightarrow R'$, y por hipótesis $R' \Rightarrow R^*$. Entonces `Beta-par` da $(\lambda y.\,R')\,Q' \Rightarrow R^*[y := Q^*] = M^*$.

*`Beta-par`.* $M = (\lambda y.\,R)\,Q$ y $M' = R'[y := Q']$ con $R \Rightarrow R'$ y $Q \Rightarrow Q'$. Por hipótesis, $R' \Rightarrow R^*$ y $Q' \Rightarrow Q^*$, y el lema [Lema 6.16](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html#c6-lema-sust-par) da $R'[y := Q'] \Rightarrow R^*[y := Q^*] = M^*$. $\blacksquare$

∎

**Corolario 6.19** (el diamante de ⇒). Si $M \Rightarrow M_1$ y $M \Rightarrow M_2$, existe $P$ con $M_1 \Rightarrow P$ y $M_2 \Rightarrow P$. (Basta $P = M^*$.)

**Etapa 3.** Falta pasar del diamante de un paso al de cualquier número de pasos, lo que en la figura es el mosaico.

**Lema 6.20** (el mosaico). Si una relación $\Rightarrow$ tiene la propiedad del diamante, también la tiene $\Rightarrow^*$: si $M \Rightarrow^* N_1$ y $M \Rightarrow^* N_2$, existe $P$ con $N_1 \Rightarrow^* P$ y $N_2 \Rightarrow^* P$.

**Demostración · [Lema 6.20](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html#c6-lema-mosaico).** Primero, un solo paso contra muchos: si $M \Rightarrow N_1$ y $M \Rightarrow^n N_2$, existe $P$ con $N_1 \Rightarrow^n P$ y $N_2 \Rightarrow P$. Por inducción en $n$. Con $n = 0$, $N_2 = M$ y $P = N_1$. Si $M \Rightarrow^{n} N_2' \Rightarrow N_2$: por la hipótesis hay $P'$ con $N_1 \Rightarrow^{n} P'$ y $N_2' \Rightarrow P'$; el diamante aplicado a $N_2' \Rightarrow N_2$ y $N_2' \Rightarrow P'$ da $P$ con $N_2 \Rightarrow P$ y $P' \Rightarrow P$; entonces $N_1 \Rightarrow^{n+1} P$. Ahora, muchos contra muchos, por inducción en $m$ en $M \Rightarrow^m N_1$. Con $m = 0$, $N_1 = M$ y $P = N_2$. Si $M \Rightarrow^{m} N_1' \Rightarrow N_1$: por la hipótesis hay $P'$ con $N_1' \Rightarrow^* P'$ y $N_2 \Rightarrow^* P'$. Por la parte anterior aplicada a $N_1' \Rightarrow N_1$ y $N_1' \Rightarrow^* P'$, hay $P$ con $N_1 \Rightarrow^* P$ y $P' \Rightarrow P$; entonces $N_2 \Rightarrow^* P$. $\blacksquare$

∎

Ya se tiene todo.

**Demostración · [Teorema 6.10](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html#c6-teo-cr).** Sean $M \to_\beta^* N_1$ y $M \to_\beta^* N_2$. Por el lema [Lema 6.14](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html#c6-lema-inclusion), $M \Rightarrow^* N_1$ y $M \Rightarrow^* N_2$. Por el corolario [Corolario 6.19](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html#c6-cor-diamante), $\Rightarrow$ tiene la propiedad del diamante, y por el lema [Lema 6.20](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html#c6-lema-mosaico) la tiene $\Rightarrow^*$: existe $P$ con $N_1 \Rightarrow^* P$ y $N_2 \Rightarrow^* P$. Otra vez por el lema [Lema 6.14](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html#c6-lema-inclusion), $\Rightarrow^*$ es $\to_\beta^*$, y se obtiene $N_1 \to_\beta^* P$ y $N_2 \to_\beta^* P$. $\blacksquare$

∎

Dos observaciones. La demostración usa la convención de las variables como atajo: lo riguroso es trabajar con *clases de términos módulo α*, donde la sustitución está bien definida, y comprobar que todo lo anterior respeta esa equivalencia; esa parte es larga y de rutina. Y la reducción paralela es una herramienta de **demostración**, no una estrategia de evaluación: un paso paralelo puede costar muchos pasos β.

## Ceiba como cálculo lambda con azúcar

Todo lo que Ceiba tiene se traduce al cálculo, y eso es lo que hace de él un *núcleo*: el resto es **azúcar sintáctica** (*syntactic sugar*), como la del [capítulo 2](https://aaramirez.github.io/lenguajes-de-programacion/02-sintaxis-concreta-y-abstracta.html), solo que más profunda.

| Ceiba | Cálculo lambda |
|---|---|
| `fun x -> e` | $\lambda x.\,e$ |
| `f a` | $f\,a$ |
| `let x = e1 in e2` | $(\lambda x.\,e_2)\,e_1$ |
| `if c then a else b` | $c\;a\;b$ (con booleanos de Church) |
| `a && b` | $a\;b\;\textsf{false}$ |
| `let rec f = e1 in e2` | `let f = Y (fun f -> e1) in e2` (con $Z$ en un lenguaje estricto) |
| los enteros `0`, `1`, `2`… | numerales $\overline{0}$, $\overline{1}$, $\overline{2}$… |
| `[]` y `x :: xs` | $\textsf{nil}$ y $\textsf{cons}\;x\;xs$ |
| `cabeza`, `cola`, `es_vacia` | plegados sobre la lista |

Una advertencia: en un lenguaje estricto, la traducción de `if` no es fiel. $c\;a\;b$ evalúa **las dos ramas** antes de escoger, de modo que `if n == 0 then 1 else n * fact (n - 1)` entraría en un bucle infinito. Se arregla igual que con $Z$: se retrasan las ramas detrás de una función, $c\,(\lambda u.\,a)\,(\lambda u.\,b)\,I$, con $I = \lambda x.\,x$. En un lenguaje perezoso no hace falta, y por eso el capítulo [8](https://aaramirez.github.io/lenguajes-de-programacion/08-evaluacion-estricta-y-perezosa.html) viene justo aquí.

Esa traducción, nodo por nodo del árbol sintáctico del capítulo 2, es en esencia lo que hace un compilador al reducir un lenguaje a su **núcleo** (*core*): GHC (*Glasgow Haskell Compiler*, el compilador principal de Haskell) traduce Haskell a Core, un cálculo lambda tipado, y el compilador de OCaml tiene una forma intermedia con `let`, `fun` y aplicación como piezas centrales. Todo `primos.ceiba` cabe en esas piezas. Lo que el cálculo lambda puro no tiene, y Ceiba y los lenguajes reales sí, es *eficiencia* (un entero ocupa una palabra, no $n$ aplicaciones), **errores** controlados y, sobre todo, **tipos**: en el [capítulo 9](https://aaramirez.github.io/lenguajes-de-programacion/09-sistemas-de-tipos.html) se verá que el cálculo lambda simplemente tipado no puede escribir $\Omega$ ni $Y$, y por eso todos sus programas terminan, a costa de no poder expresar ciertos programas útiles.

> **En la práctica.** **Dónde vive esto.** Las funciones anónimas de Python (`lambda`), JavaScript (`x => x + 1`), Java (desde 2014, con Java 8), C++ y Rust son abstracciones $\lambda$ con clausura. Haskell, Scheme y OCaml se definen como cálculo lambda con azúcar y tipos. Los compiladores de lenguajes funcionales (GHC y el de OCaml) traducen a una forma intermedia que es, casi literalmente, lo que has visto en este capítulo: abstracción, aplicación y `let`. La confluencia es la razón por la que un compilador puede reordenar, inlinear y simplificar expresiones puras sin cambiar su resultado.

## Ejercicios

**Ejercicio 6.1** ★☆☆. Reduce $(\lambda x\,y.\,x)\;a\;((\lambda z.\,z)\;b)$ a forma normal en orden normal y en orden aplicativo, y cuenta los pasos de cada una.

**Pista.** Con $K = \lambda x\,y.\,x$, el argumento $(\lambda z.\,z)\,b$ es un redex. ¿Importa reducirlo, si $K$ lo va a ignorar?

**Solución.** Orden normal: $(\lambda x\,y.\,x)\,a\,((\lambda z.\,z)\,b) \to (\lambda y.\,a)\,((\lambda z.\,z)\,b) \to a$. Son 2 pasos y el redex del argumento nunca se reduce. Orden aplicativo: se reduce primero lo interno más a la izquierda, que es $(\lambda x\,y.\,x)\,a$, y queda $(\lambda y.\,a)\,((\lambda z.\,z)\,b)$; después el argumento, $(\lambda y.\,a)\,b$, y por último $a$. Son 3 pasos. Los dos terminan en $a$, como pide Church-Rosser.

**Ejercicio 6.2** ★☆☆. Calcula $(\lambda y.\,x\,y)[x := y\,z]$ y $(\lambda x.\,x\,y)[x := y\,z]$. ¿En cuál hay que renombrar?

**Pista.** Mira la regla del parámetro de la abstracción: ¿es igual a $x$? ¿está libre en $y\,z$?

**Solución.** En $(\lambda y.\,x\,y)[x := y\,z]$ el parámetro es $y$, distinto de $x$, pero $y \in \mathrm{FV}(y\,z)$: hay que renombrar. Queda $\lambda y'.\,(y\,z)\,y'$. En $(\lambda x.\,x\,y)[x := y\,z]$ el parámetro es $x$, que ligaría la $x$ a sustituir: no hay nada que sustituir y el resultado es el mismo término, $\lambda x.\,x\,y$.

**Ejercicio 6.3** ★★☆. Demuestra con reducciones que $\textsf{and}\;\textsf{true}\;\textsf{false} =_\beta \textsf{false}$ y que $\textsf{or}\;\textsf{false}\;\textsf{true} =_\beta \textsf{true}$, con $\textsf{or} = \lambda p\,q.\,p\,p\,q$.

**Pista.** Por `Beta`, $\textsf{and}\;\textsf{true}\;\textsf{false}$ pasa a $\textsf{true}\;\textsf{false}\;\textsf{true}$. Recuerda que $\textsf{true}$ devuelve su primer argumento.

**Solución.** $\textsf{and}\;\textsf{true}\;\textsf{false} \to^* \textsf{true}\;\textsf{false}\;\textsf{true} \to^* \textsf{false}$, porque $\textsf{true}$ escoge su primer argumento, $\textsf{false}$. En el laboratorio, `and true false` son 4 pasos. Igual: $\textsf{or}\;\textsf{false}\;\textsf{true} \to^* \textsf{false}\;\textsf{false}\;\textsf{true} \to^* \textsf{true}$, porque $\textsf{false}$ escoge el segundo.

**Ejercicio 6.4** ★★☆. Demuestra que $\textsf{plus}\;\overline{m}\;\overline{n} =_\beta \overline{m + n}$ para todos los naturales $m$ y $n$.

**Pista.** Primero comprueba que $\overline{k}\;g\;a \to_\beta^* g^k\,a$ para cualesquiera términos $g$ y $a$: bastan dos pasos $\beta$.

**Solución.** Lema: $\overline{k}\,g\,a = (\lambda f\,x.\,f^k\,x)\,g\,a \to_\beta (\lambda x.\,g^k\,x)\,a \to_\beta g^k\,a$. Con eso, $\textsf{plus}\;\overline{m}\;\overline{n} \to_\beta^* \lambda f\,x.\,\overline{m}\,f\,(\overline{n}\,f\,x)$, y como $\overline{n}\,f\,x \to^* f^n\,x$, el cuerpo es $\overline{m}\,f\,(f^n\,x) \to^* f^m\,(f^n\,x) = f^{m+n}\,x$. El término resultante es $\lambda f\,x.\,f^{m+n}\,x = \overline{m + n}$.

**Ejercicio 6.5** ★★☆. El combinador de punto fijo de Turing es $\Theta = A\,A$ con $A = \lambda x\,f.\,f\,(x\,x\,f)$. Demuestra que $\Theta\,F \to_\beta^* F\,(\Theta\,F)$ **literalmente** (no solo $=_\beta$).

**Pista.** Aplica $A\,A\,F$ y reduce el redex externo dos veces.

**Solución.** $\Theta\,F = A\,A\,F = (\lambda x\,f.\,f\,(x\,x\,f))\,A\,F \to_\beta (\lambda f.\,f\,(A\,A\,f))\,F \to_\beta F\,(A\,A\,F) = F\,(\Theta\,F)$. Dos pasos y el término de la derecha es literalmente $F$ aplicada a $\Theta\,F$. A diferencia de $Y$, aquí no hace falta pasar por una equivalencia.

**Ejercicio 6.6** ★★★. Comprueba que la reducción de **un** paso no tiene la propiedad del diamante: da $M$, $N_1$ y $N_2$ con $M \to_\beta N_1$ y $M \to_\beta N_2$ pero **sin** ningún $P$ con $N_1 \to_\beta P$ y $N_2 \to_\beta P$ en un paso.

**Pista.** Usa un término que duplique su argumento, como $(\lambda x.\,x\,x)\,((\lambda y.\,y)\,z)$.

**Solución.** Sea $M = (\lambda x.\,x\,x)\,((\lambda y.\,y)\,z)$, $N_1 = (\lambda y.\,y)\,z\,((\lambda y.\,y)\,z)$ y $N_2 = (\lambda x.\,x\,x)\,z$. Los reductos de un paso de $N_2$ son solo $z\,z$ (es el único redex). Los de $N_1$ son $z\,((\lambda y.\,y)\,z)$ y $(\lambda y.\,y)\,z\,z$ (hay dos redexes, y ninguno da $z\,z$ en un paso). Como los dos conjuntos no comparten ningún término, no hay $P$. En dos pasos sí se llega ($z\,z$), y por eso el teorema usa $\to_\beta^*$ y la reducción paralela.

**Ejercicio 6.7** ★★★. Demuestra que si $M =_\beta N$, existe $P$ con $M \to_\beta^* P$ y $N \to_\beta^* P$.

**Pista.** $M =_\beta N$ significa que hay una cadena $M = M_0, M_1, \dots, M_k = N$ donde cada par consecutivo cumple $M_i \to_\beta M_{i+1}$ o $M_{i+1} \to_\beta M_i$. Haz inducción en $k$ y usa el teorema.

**Solución.** Por inducción en $k$. Con $k = 0$, $P = M$. Si la cadena de $M$ a $M_{k-1}$ tiene un reducto común $P'$ ($M \to^* P'$ y $M_{k-1} \to^* P'$): si $M_{k-1} \to_\beta M_k$, entonces $M_{k-1} \to^* P'$ y $M_{k-1} \to^* M_k$, así que por Church-Rosser existe $P$ con $P' \to^* P$ y $M_k \to^* P$; luego $M \to^* P$ y $M_k \to^* P$. Si $M_k \to_\beta M_{k-1}$, entonces $M_k \to^* M_{k-1} \to^* P'$, y $P = P'$.

## La idea clave

Todo lenguaje funcional es cálculo lambda más azúcar: variables, abstracción y aplicación, con un único paso de cálculo, la reducción $\beta$, bastan para computar todo lo que una máquina de Turing computa. Los números y los booleanos son funciones (numerales de Church), y la recursión no necesita nombres: el combinador $Y$ encuentra el punto fijo de cualquier receta, y su variante $Z$ lo hace en un lenguaje estricto. Hay términos sin forma normal, como $\Omega$, y la estrategia decide si un término termina, pero **no** a qué valor llega: el teorema de Church y Rosser, demostrado aquí por reducción paralela (desarrollo completo y mosaico), dice que dos caminos cualesquiera se reencuentran, y de ahí sale que la forma normal, si existe, es única. Ceiba es ese núcleo más una capa de azúcar: `let`, `if`, enteros y listas se traducen a $\lambda$.

## Pruébate

### Pruébate

- **¿Cuáles son las tres piezas del cálculo lambda y cuál es su único paso de cálculo?**
  Respuesta: Variable, abstracción $\lambda x.\,M$ y aplicación $M\,N$. El paso es la reducción $\beta$: $(\lambda x.\,M)\,N \to M[x := N]$.
- **¿Por qué hace falta renombrar al sustituir?**
  Respuesta: Para evitar la **captura**: si el término que se inserta tiene una variable libre con el mismo nombre que un parámetro del cuerpo, esa variable quedaría ligada y cambiaría de significado. Se renombra el parámetro (conversión $\alpha$) antes de sustituir.
- **¿Qué tiene $\Omega$ de especial?**
  Respuesta: Es un redex que se reduce a sí mismo, así que no tiene forma normal: es el ejemplo más sencillo de un término que no termina.
- **¿Cómo se representa el número 3 sin números?**
  Respuesta: Como $\lambda f\,x.\,f\,(f\,(f\,x))$: la función que aplica $f$ tres veces a $x$.
- **¿Para qué sirve $Y$ y por qué se cuelga en un lenguaje estricto?**
  Respuesta: Para escribir recursión sin nombres: $Y\,F =_\beta F\,(Y\,F)$. En un lenguaje estricto se cuelga porque evalúa $x\,x$ antes de usar $F$; $Z$ lo retrasa detrás de una función.
- **¿Qué dice el teorema de Church y Rosser y qué se sigue de él?**
  Respuesta: Que si un término se reduce a dos resultados distintos, ambos se reducen a un tercero común. Se sigue que la forma normal, si existe, es única, y que el cálculo no es trivial (por ejemplo, $\textsf{true} \neq_\beta \textsf{false}$).
- **¿Qué relación nueva introduce la demostración y qué tiene de bueno?**
  Respuesta: La reducción paralela, que reduce varios redexes a la vez. A diferencia de $\to_\beta$, sí tiene la propiedad del diamante, gracias al desarrollo completo $M^*$, y su clausura transitiva coincide con $\to_\beta^*$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son la reducción $\eta$ y la extensionalidad, y qué agregan al cálculo lambda?
   Pista: busca «eta conversion lambda calculus extensionality».
2. ¿Qué es la lógica combinatoria de Schönfinkel y Curry (los combinadores S y K) y por qué no necesita variables?
   Pista: busca «combinatory logic S K combinators».
3. ¿Qué son los índices de De Bruijn y por qué las implementaciones los usan en vez de nombres?
   Pista: busca «De Bruijn index lambda calculus».
4. ¿Qué son las etiquetas y las familias de redexes de Lévy (1978), y cómo la reducción óptima de Lamping (1990) evita repetir trabajo?
   Pista: busca «optimal reduction lambda calculus Lamping».
5. ¿Cómo se construye el predecesor de Church, `pred`, y por qué es mucho más difícil que `succ`?
   Pista: busca «Church predecessor Kleene pairs trick».

## Para saber más

### Para saber más

- [Cálculo lambda en Wikipedia](https://es.wikipedia.org/wiki/C%C3%A1lculo_lambda) · definición, ejemplos y la historia de Church, en español
- [Teorema de Church-Rosser en Wikipedia](https://en.wikipedia.org/wiki/Church%E2%80%93Rosser_theorem) · el enunciado, la historia y las demostraciones conocidas, en inglés
- [Lecture Notes on the Lambda Calculus, de Peter Selinger](https://arxiv.org/abs/0804.3434) · un curso corto y completo, con las codificaciones de Church y la confluencia, en inglés
- [Types and Programming Languages, de Benjamin Pierce](https://www.cis.upenn.edu/~bcpierce/tapl/) · el libro de referencia del curso; los capítulos 5 y 6 cubren el cálculo lambda, en inglés
- [Programming Languages: Application and Interpretation, de Shriram Krishnamurthi](https://www.plai.org/) · libro libre con intérpretes en un lenguaje funcional, en inglés

---

# Semántica formal: operacional, denotacional y axiomática

*Hasta aquí el significado de Ceiba lo daba un intérprete: el programa hace lo que el código del evaluador dice que hace. Este capítulo da tres maneras de decirlo con precisión, sin depender de ningún intérprete: como pasos de cálculo (operacional), como funciones matemáticas (denotacional) y como promesas sobre el estado (axiomática). En el camino aparece la máquina CEK, que ejecuta Ceiba con una pila explícita, y el teorema de Kleene, que explica por qué una definición recursiva significa algo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lenguajes-de-programacion/07-semantica-formal.html.

El material de Computación está en proceso de curado: puede tener errores.

## Paso pequeño frente a paso grande

El intérprete del [capítulo 3](https://aaramirez.github.io/lenguajes-de-programacion/03-primer-interprete.html) contesta una pregunta, «¿cuánto vale esta expresión?», pero su respuesta es un programa en TypeScript, con todos sus accidentes. Si dos implementaciones de Ceiba difieren, ¿cuál tiene razón? Hace falta una definición que no sea otra implementación. Eso es una **semántica formal** (*formal semantics*), y la primera familia, la **semántica operacional** (*operational semantics*), define el significado como un sistema de reglas que dicen cómo se ejecuta un programa.

> **Imagínalo así.** Piensa en la receta de un pastel. Hay dos maneras de escribirla. La primera es una lista de **pasos pequeños**: «bate los huevos», «agrega la harina», «hornea»; en cada instante se ve el estado de la cocina. La segunda es una **garantía global**: «de estos ingredientes sale este pastel», con una justificación armada de justificaciones más chicas, sin decir en qué orden se hizo cada cosa. Las dos describen la misma receta; sirven para cosas distintas.

La primera forma es la **semántica de paso pequeño** (*small-step semantics*, también *estructural*, de Gordon Plotkin, 1981): una relación $e \to e'$ que hace **un** paso de cálculo. La segunda es la de **paso grande** (*big-step semantics*, o *natural*, de Gilles Kahn, 1987): una relación $e \Downarrow v$ que relaciona la expresión directamente con su valor final.

*Diagrama: **La misma expresión, `(1 + 2) * (3 + 4)`, con las dos semánticas.** A la izquierda, paso pequeño: una cadena de tres pasos, de `(1 + 2) * (3 + 4)` a `3 * (3 + 4)`, a `3 * 7` y a `21`; cada flecha es una regla y se ve cada estado intermedio. A la derecha, paso grande: un árbol de derivación cuya raíz dice que la expresión vale 21, con dos hijos (`1 + 2` vale 3 y `3 + 4` vale 7) y los números como hojas. No hay estados intermedios: solo el resultado y su prueba.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/07-semantica-formal.html#07-diagrama-1))

### El paso pequeño, con contextos de evaluación

Trabajamos con Ceiba 0.3 (capítulos 1 a 5) sobre expresiones **cerradas** (sin variables libres). Los **valores** (*values*) son los números, los booleanos, `[]`, las funciones `fun x -> e`, las primitivas `cabeza`, `cola` y `es_vacia`, y las listas de valores `v :: w`. Falta decir **dónde** ocurre el siguiente paso, y para eso sirven los contextos.

**Definición 7.1** (contexto de evaluación). Un **contexto de evaluación** (*evaluation context*) $E$ es una expresión con un hueco $[\;]$ en el lugar donde Ceiba, que evalúa de izquierda a derecha y por valor, calcula primero (⊕ son los operadores aritméticos, de comparación y lógicos; `::` lleva sus propios contextos):

$$
E \;::=\; [\;] \;\mid\; E\;e \;\mid\; v\;E \;\mid\; \texttt{if}\;E\;\texttt{then}\;e_1\;\texttt{else}\;e_2 \;\mid\; E \oplus e \;\mid\; v \oplus E \;\mid\; E :: e \;\mid\; v :: E \;\mid\; \texttt{let}\;x = E\;\texttt{in}\;e.
$$

$E[e]$ es el resultado de poner $e$ en el hueco.

Un contexto señala el **siguiente redex**. En `(1 + 2) * (3 + 4)` el contexto es `[ ] * (3 + 4)` y lo que va en el hueco es `1 + 2`: el operando derecho no se toca hasta que el izquierdo sea un valor. Con los contextos, el paso pequeño necesita solo reglas para los redexes mismos y una regla que los encuentra:

**Definición 7.2** (semántica de paso pequeño de Ceiba). La relación $e \to e'$ es la menor que cumple:

$$
\begin{aligned}
&\textsf{P-Op}: && v_1 \oplus v_2 \to v \quad (v \text{ es el resultado de } \oplus) \\
&\textsf{P-Prim}: && \texttt{cabeza}\,(v :: w) \to v \qquad \texttt{cola}\,(v :: w) \to w \\
& && \texttt{es\_vacia}\,[\,] \to \texttt{true} \qquad \texttt{es\_vacia}\,(v :: w) \to \texttt{false} \\
&\textsf{P-IfV}: && \texttt{if true then}\;e_1\;\texttt{else}\;e_2 \to e_1 \qquad \textsf{P-IfF}: \;\; \texttt{if false then}\;e_1\;\texttt{else}\;e_2 \to e_2 \\
&\textsf{P-Beta}: && (\texttt{fun}\;x\;\texttt{->}\;e)\;v \to e[x := v] \qquad \textsf{P-Let}: \;\; \texttt{let}\;x = v\;\texttt{in}\;e \to e[x := v] \\
&\textsf{P-LetRec}: && \texttt{let rec}\;f\;x = e_1\;\texttt{in}\;e_2 \to e_2[f := \texttt{fun}\;x\;\texttt{->}\;\texttt{let rec}\;f\;x = e_1\;\texttt{in}\;e_1]
\end{aligned}
$$

$$
\textsf{P-Ctx}: \quad \frac{e \to e'}{E[e] \to E[e']}
$$

`::` no necesita regla base: sus contextos `E :: e` y `v :: E` evalúan los dos lados, y `v :: w` con `w` lista de valores ya es un valor (si `w` no es lista, la expresión queda atascada). Ocurre algo que ya conoces. `P-Beta` es la reducción $\beta$ del [capítulo 6](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html), pero **solo** con un valor como argumento: es paso por valor. `P-LetRec` desenrolla la recursión una vez, como $Y$. Y la regla `P-Ctx` hace lo que en el cálculo lambda hacían las reglas de congruencia, pero solo en el lugar que el contexto permite, de modo que el orden queda **fijo**:

**Lema 7.3** (descomposición única). Toda expresión cerrada $e$ cumple una de tres cosas: es un valor, o existen un único contexto $E$ y un único redex $r$ (el lado izquierdo de una regla base) con $e = E[r]$, o está **atascada** (*stuck*), como `1 + true` o `3 4`.

**Demostración · [Lema 7.3](https://aaramirez.github.io/lenguajes-de-programacion/07-semantica-formal.html#c7-lema-descomposicion).** Por inducción estructural en $e$. Un literal o una `fun` es valor. Para `e1 e2`: si $e_1$ no es valor, por hipótesis es $E_1[r]$ (o está atascada) y $E_1\,e_2$ es el contexto, único porque la gramática de $E$ exige $v\,E$ solo cuando la izquierda ya es valor. Si $e_1$ es valor y $e_2$ no, se usa $e_1\,E_2$. Si ambos son valores, la aplicación es un redex (`P-Beta`) o está atascada (la función no es una `fun`). Los demás operadores son idénticos. La unicidad viene de que, en cada forma, **exactamente un** caso de la gramática de $E$ aplica. $\square$

∎

**Consecuencia.** El paso pequeño es **determinista**: si $e \to e'$ y $e \to e''$, entonces $e' = e''$, porque hay un solo contexto y un solo redex. Como Ceiba es determinista, la semántica lo es.

### El paso grande

La semántica de paso grande evalúa de una vez, con una regla por forma de expresión:

**Definición 7.4** (semántica de paso grande de Ceiba). La relación $e \Downarrow v$ se define por estas reglas de inferencia (las premisas arriba, la conclusión abajo):

$$
\frac{}{v \Downarrow v}\;\textsf{E-Val} \qquad
\frac{e_1 \Downarrow v_1 \quad e_2 \Downarrow v_2}{e_1 \oplus e_2 \Downarrow v_1 \oplus v_2}\;\textsf{E-Op} \qquad
\frac{e_0 \Downarrow \texttt{true} \quad e_1 \Downarrow v}{\texttt{if}\;e_0\;\texttt{then}\;e_1\;\texttt{else}\;e_2 \Downarrow v}\;\textsf{E-IfV}
$$

$$
\frac{e_0 \Downarrow \texttt{false} \quad e_2 \Downarrow v}{\texttt{if}\;e_0\;\texttt{then}\;e_1\;\texttt{else}\;e_2 \Downarrow v}\;\textsf{E-IfF} \qquad
\frac{e_1 \Downarrow v_1 \quad e_2[x := v_1] \Downarrow v}{\texttt{let}\;x = e_1\;\texttt{in}\;e_2 \Downarrow v}\;\textsf{E-Let}
$$

$$
\frac{e_1 \Downarrow \texttt{fun}\;x\;\texttt{->}\;e \quad e_2 \Downarrow v_2 \quad e[x := v_2] \Downarrow v}{e_1\;e_2 \Downarrow v}\;\textsf{E-App} \qquad
\frac{e_2[f := \texttt{fun}\;x\;\texttt{->}\;\texttt{let rec}\;f\;x = e_1\;\texttt{in}\;e_1] \Downarrow v}{\texttt{let rec}\;f\;x = e_1\;\texttt{in}\;e_2 \Downarrow v}\;\textsf{E-LetRec}
$$

$$
\frac{e_1 \Downarrow v_1 \quad e_2 \Downarrow w}{e_1 :: e_2 \Downarrow v_1 :: w}\;\textsf{E-Cons} \qquad \frac{e_1 \Downarrow p \quad e_2 \Downarrow v \quad p(v) = w}{e_1\;e_2 \Downarrow w}\;\textsf{E-Prim}
$$

(`E-Val` cubre `[]` y las primitivas; en `E-Prim`, $p$ es una de ellas y $p(v)$ el resultado de `P-Prim`.)

Un resultado $e \Downarrow v$ se justifica con un **árbol de derivación** (*derivation tree*): en la figura de arriba, cada nodo es una regla y sus hijos son sus premisas. Se demuestra por inducción **sobre la derivación**, el mismo principio de la inducción estructural.

¿Dicen lo mismo las dos? Sí, y el teorema es el resultado básico de este capítulo.

**Teorema 7.5** (paso pequeño y paso grande coinciden). Para toda expresión cerrada $e$ y todo valor $v$: $\;e \Downarrow v \iff e \to^* v$.

**Demostración · [Teorema 7.5](https://aaramirez.github.io/lenguajes-de-programacion/07-semantica-formal.html#c7-teo-equivalencia).** $(\Rightarrow)$ Por inducción en la derivación de $e \Downarrow v$. Hace falta un lema de **congruencia**: si $e \to^* e'$ entonces $E[e] \to^* E[e']$ (aplica `P-Ctx` paso a paso). `E-Val`: cero pasos. `E-Op`: por hipótesis $e_1 \to^* v_1$ y $e_2 \to^* v_2$; entonces $e_1 \oplus e_2 \to^* v_1 \oplus e_2 \to^* v_1 \oplus v_2 \to v$ usando los contextos $[\;] \oplus e_2$ y $v_1 \oplus [\;]$ y `P-Op`. `E-App`: $e_1\,e_2 \to^* (\texttt{fun}\;x\;\texttt{->}\;e)\,e_2 \to^* (\texttt{fun}\;x\;\texttt{->}\;e)\,v_2 \to e[x := v_2] \to^* v$, por congruencia, `P-Beta` y la tercera hipótesis. Los demás casos se hacen igual.

$(\Leftarrow)$ Primero un lema: **si $e \to e'$ y $e' \Downarrow v$, entonces $e \Downarrow v$.** Se prueba por inducción en la derivación de $e \to e'$. Si es una regla base, se arma la derivación de $e$ con la regla grande correspondiente; por ejemplo, con `P-Beta`, $e = (\texttt{fun}\;x\;\texttt{->}\;b)\,w$ y $e' = b[x := w]$, y se usa `E-App` con `E-Val` para $\texttt{fun}\;x\;\texttt{->}\;b$ y para $w$. Si es `P-Ctx`, se hace inducción en el contexto $E$. Si $E = E_1\,e_2$, la derivación de $E_1[r']\,e_2 \Downarrow v$ termina en `E-App` y sus tres premisas dan, por hipótesis de inducción en la primera, $E_1[r] \Downarrow$ la misma función, y se rearma con `E-App`. Los demás contextos son iguales. Ahora, si $e \to^n v$, por inducción en $n$: $v \Downarrow v$ por `E-Val`, y cada paso hacia atrás conserva $\Downarrow$ por el lema. $\square$

∎

Entonces, ¿para qué dos? Porque **no** dicen lo mismo de todo. Si $e$ diverge, no existe ninguna derivación de $e \Downarrow v$, y si $e$ está atascada, tampoco: el paso grande **no distingue** un bucle de un error. El paso pequeño sí: un bucle da una cadena infinita de pasos, un error da una expresión que no es valor y no avanza. A cambio, el paso grande es más corto de escribir, se parece al intérprete recursivo del capítulo 3 y suele ser lo mejor para demostrar propiedades de programas que terminan. El paso pequeño es lo mejor para ver la ejecución, para la concurrencia (los pasos de varios hilos se intercalan) y para demostrar que los tipos nunca dejan una expresión atascada (el capítulo [9](https://aaramirez.github.io/lenguajes-de-programacion/09-sistemas-de-tipos.html)).

## Máquinas abstractas: la máquina CEK que ejecuta Ceiba

La semántica de paso pequeño sigue usando la sustitución $e[x := v]$, que copia el término entero en cada llamada. Un intérprete real no sustituye: guarda un **entorno**, como el del [capítulo 4](https://aaramirez.github.io/lenguajes-de-programacion/04-ligaduras-y-alcance.html). Y todavía queda escondido otro dato: «lo que falta por hacer» después de calcular una subexpresión, que el paso pequeño guarda en el contexto $E$ y el intérprete recursivo del capítulo 3 guarda en la **pila de llamadas de TypeScript**. Una **máquina abstracta** (*abstract machine*) hace explícitas las dos cosas. La que usamos se llama **CEK**, por sus tres componentes: **C**ontrol, **E**ntorno y **K**ontinuación (*Control, Environment, Kontinuation*). Matthias Felleisen y Daniel Friedman la publicaron en 1987; sus ancestros son la máquina SECD (*Stack, Environment, Control, Dump*) de Landin (1964) y la máquina de Krivine (1985).

> **Imagínalo así.** Cocinas un menú de tres tiempos con una sola hornilla. Mientras el guiso hierve, tienes pegada en la pared una **lista de pendientes**: «después, el arroz; después, servir». Esa lista es la **continuación**: lo que falta por hacer cuando termine lo que tienes entre manos. La **receta** que estás siguiendo es el **control**, y las **etiquetas de frascos** («sal», «aceite») son el **entorno**. Con esas tres cosas cualquiera podría seguir cocinando por ti.

**Definición 7.6** (la máquina CEK). Un **estado** (*state*) de la máquina es una tripleta $\langle c, \rho, \kappa \rangle$. El **control** $c$ es la expresión que se está evaluando, o un valor ya calculado. El **entorno** $\rho$ liga nombres a valores; un valor función es una **clausura** $\langle \lambda x.\,e, \rho \rangle$ (el código y el entorno que lo vio nacer). La **continuación** $\kappa$ es una pila de **marcos** (*frames*) que termina en la continuación vacía $\textsf{mt}$:

$$
\begin{aligned}
\kappa \;::=\;& \textsf{mt} \;\mid\; \textsf{arg}(e,\rho,\kappa) \;\mid\; \textsf{fun}(v,\kappa) \;\mid\; \textsf{if}(e_1,e_2,\rho,\kappa) \
\;\mid\;& \textsf{op-izq}(\oplus,e,\rho,\kappa) \;\mid\; \textsf{op-der}(\oplus,v,\kappa) \;\mid\; \textsf{let}(x,e,\rho,\kappa)
\end{aligned}
$$

Cada marco guarda **lo que falta** y apunta al siguiente. Los literales (números, booleanos, `[]`) ya son valores. El estado inicial es $\langle e, \emptyset, \textsf{mt}\rangle$ y la máquina termina al llegar a $\langle v, \rho, \textsf{mt}\rangle$.

La figura siguiente muestra qué recuerda cada marco: es, exactamente, un contexto de evaluación con el hueco donde llegará el valor que la máquina está calculando. Una continuación completa es un contexto $E$ **anidado**, puesto en una pila.

*Diagrama: **Los seis marcos y el contexto que cada uno recuerda.** Cada fila une un marco de la continuación, el contexto de evaluación con hueco que representa, y qué espera la máquina. `arg(e, ρ, κ)` es «hueco aplicado a $e$»; `fun(v, κ)` es «$v$ aplicado al hueco»; `if` es un `if` cuyo hueco es la condición; `op-izq` y `op-der` son un operador con el hueco a la izquierda o a la derecha; `let` es un `let` con el hueco en el valor ligado. Debajo, la continuación completa como pila de marcos.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/07-semantica-formal.html#07-diagrama-2))

Las transiciones, una por forma de control, son las reglas siguientes. Las de arriba **descomponen** el control (empujan un marco) y las de abajo **lo consumen** (sacan uno):

**Definición 7.7** (transiciones de la CEK)

$$
\begin{array}{llll}
\textsf{Var}: & \langle x, \rho, \kappa \rangle & \to & \langle \rho(x), \rho, \kappa \rangle \\
\textsf{Fun}: & \langle \texttt{fun}\;x\;\texttt{->}\;e, \rho, \kappa \rangle & \to & \langle \langle \lambda x.\,e, \rho \rangle, \rho, \kappa \rangle \\
\textsf{App}: & \langle e_1\;e_2, \rho, \kappa \rangle & \to & \langle e_1, \rho, \textsf{arg}(e_2,\rho,\kappa) \rangle \\
\textsf{Arg}: & \langle v, \_, \textsf{arg}(e,\rho,\kappa) \rangle & \to & \langle e, \rho, \textsf{fun}(v,\kappa) \rangle \\
\textsf{Beta}: & \langle v, \_, \textsf{fun}(\langle \lambda x.\,e, \rho \rangle, \kappa) \rangle & \to & \langle e, \rho[x \mapsto v], \kappa \rangle \\
\textsf{Prim}: & \langle v, \rho, \textsf{fun}(p, \kappa) \rangle & \to & \langle p(v), \rho, \kappa \rangle \quad (p \text{ primitiva}) \\
\textsf{If}: & \langle \texttt{if}\;e_0\;\texttt{then}\;e_1\;\texttt{else}\;e_2, \rho, \kappa \rangle & \to & \langle e_0, \rho, \textsf{if}(e_1,e_2,\rho,\kappa) \rangle \\
\textsf{IfV}, \textsf{IfF}: & \langle b, \_, \textsf{if}(e_1,e_2,\rho,\kappa) \rangle & \to & \langle e_1 \text{ si } b = \texttt{true}, \; e_2 \text{ si no};\; \rho, \kappa \rangle \\
\textsf{Op}: & \langle e_1 \oplus e_2, \rho, \kappa \rangle & \to & \langle e_1, \rho, \textsf{op-izq}(\oplus,e_2,\rho,\kappa) \rangle \\
\textsf{OpIzq}: & \langle v, \_, \textsf{op-izq}(\oplus,e,\rho,\kappa) \rangle & \to & \langle e, \rho, \textsf{op-der}(\oplus,v,\kappa) \rangle \\
\textsf{OpDer}: & \langle w, \rho, \textsf{op-der}(\oplus,v,\kappa) \rangle & \to & \langle v \oplus w, \rho, \kappa \rangle \\
\textsf{Let}: & \langle \texttt{let}\;x = e_1\;\texttt{in}\;e_2, \rho, \kappa \rangle & \to & \langle e_1, \rho, \textsf{let}(x,e_2,\rho,\kappa) \rangle \\
\textsf{LetV}: & \langle v, \_, \textsf{let}(x,e,\rho,\kappa) \rangle & \to & \langle e, \rho[x \mapsto v], \kappa \rangle \\
\textsf{LetRec}: & \langle \texttt{let rec}\;f\;x = e_1\;\texttt{in}\;e_2, \rho, \kappa \rangle & \to & \langle e_2, \rho[f \mapsto \langle \lambda x.\,e_1, \rho' \rangle], \kappa \rangle
\end{array}
$$

donde en `LetRec` el entorno $\rho' = \rho[f \mapsto \langle \lambda x.\,e_1, \rho' \rangle]$ es **circular**: la clausura de $f$ se ve a sí misma, el mismo truco del capítulo [5](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html). Las primitivas `cabeza`, `cola` y `es_vacia` son valores que se aplican por `Prim`; `&&`, `||`, `not` y el `-` unario se reescriben antes con `if`. El operador `::` es un $\oplus$ más: usa los marcos `op-izq` y `op-der`, y `OpDer` con $\oplus$ igual a `::` arma la celda `v :: w`; el literal `[a, b]` es azúcar de `a :: b :: []`.

Las transiciones siguen un mismo patrón de tres fases: **descomponer** hasta llegar a un valor (`App`, `Op`, `If`, `Let`), **recordar** lo que falta en un marco, y **consumir** el marco cuando el valor llega (`Arg`, `OpIzq`, `OpDer`, `IfV`, `LetV`, `Beta`). Veamos una ejecución.

*Diagrama: **Traza de la CEK para `(fun x -> x + 1) (2 * 3)`, en 11 pasos.** Cada fila es un estado con su control, su entorno, su continuación y la regla que lo produjo. La continuación crece al empezar el argumento `2 * 3` (marcos `arg`, `fun`, `op-izq`, `op-der`), se vacía al aplicar la clausura con `x` ligada a 6, vuelve a crecer para calcular `x + 1` y termina vacía con el valor 7. A la derecha, la altura de la pila en cada paso.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/07-semantica-formal.html#07-diagrama-3))

Se ve la **disciplina de pila**: cada subexpresión se evalúa dentro del marco que dejó su contexto. Y se ve la diferencia con el paso pequeño: aquí no se reescribió ninguna expresión; solo se movieron punteros. Esta es una **versión reducida** de la máquina en TypeScript, una rama por regla; el programa imprime `{ valor: 7, pasos: 11 }`. Le faltan `Nil`, `Cons`, `LetRec`, las primitivas de listas y los operadores `/`, `%`, `<=` y `>`, que el laboratorio sí incluye: cada uno es una rama más con la regla de la tabla (los operadores, un `case` en `aplicar`).

```
type Expr =
  | { nodo: "Num"; n: number }
  | { nodo: "Bool"; b: boolean }
  | { nodo: "Var"; nombre: string }
  | { nodo: "Op"; op: string; izq: Expr; der: Expr }
  | { nodo: "If"; cond: Expr; entonces: Expr; sino: Expr }
  | { nodo: "Let"; nombre: string; valor: Expr; cuerpo: Expr }
  | { nodo: "Fun"; param: string; cuerpo: Expr }
  | { nodo: "App"; fn: Expr; arg: Expr };

type Valor = number | boolean | Clausura;
type Clausura = { clase: "clausura"; param: string; cuerpo: Expr; entorno: Entorno };
type Entorno = { nombre: string; valor: Valor; padre: Entorno } | null;

// κ: la continuación es una pila de marcos; cada marco apunta al siguiente
type Kont =
  | { k: "mt" }
  | { k: "arg"; e: Expr; rho: Entorno; sig: Kont }
  | { k: "fun"; v: Valor; sig: Kont }
  | { k: "if"; e1: Expr; e2: Expr; rho: Entorno; sig: Kont }
  | { k: "op-izq"; op: string; e: Expr; rho: Entorno; sig: Kont }
  | { k: "op-der"; op: string; v: Valor; sig: Kont }
  | { k: "let"; x: string; e: Expr; rho: Entorno; sig: Kont };

type Estado = { c: Expr | Valor; rho: Entorno; kont: Kont };

const esValor = (c: Expr | Valor): c is Valor =>
  typeof c === "number" || typeof c === "boolean" || "clase" in c;

// los literales ya son valores: al instalarlos como control no cuestan una transición aparte
const lit = (e: Expr): Expr | Valor => (e.nodo === "Num" ? e.n : e.nodo === "Bool" ? e.b : e);

function buscar(rho: Entorno, x: string): Valor {
  for (let r = rho; r; r = r.padre) if (r.nombre === x) return r.valor;
  throw new Error("Error: variable no ligada: " + x);
}

function aplicar(op: string, a: Valor, b: Valor): Valor {
  if (typeof a !== "number" || typeof b !== "number") throw new Error("Error de tipo: se esperaba int");
  switch (op) {
    case "+": return a + b;
    case "-": return a - b;
    case "*": return a * b;
    case "<": return a < b;
    case "==": return a === b;
    default: throw new Error("operador desconocido " + op);
  }
}

// una transición de la máquina CEK; cada rama es una fila de la tabla del capítulo
function paso({ c, rho, kont }: Estado): Estado {
  if (!esValor(c)) {
    switch (c.nodo) {
      case "Num": case "Bool": throw new Error("un literal ya es un valor");
      case "Var": return { c: buscar(rho, c.nombre), rho, kont };
      case "Fun": return { c: { clase: "clausura", param: c.param, cuerpo: c.cuerpo, entorno: rho }, rho, kont };
      case "App": return { c: lit(c.fn), rho, kont: { k: "arg", e: c.arg, rho, sig: kont } };
      case "If": return { c: lit(c.cond), rho, kont: { k: "if", e1: c.entonces, e2: c.sino, rho, sig: kont } };
      case "Op": return { c: lit(c.izq), rho, kont: { k: "op-izq", op: c.op, e: c.der, rho, sig: kont } };
      case "Let": return { c: lit(c.valor), rho, kont: { k: "let", x: c.nombre, e: c.cuerpo, rho, sig: kont } };
    }
  }
  switch (kont.k) {
    case "arg": return { c: lit(kont.e), rho: kont.rho, kont: { k: "fun", v: c, sig: kont.sig } };
    case "fun": {
      const f = kont.v as Clausura;
      return { c: lit(f.cuerpo), rho: { nombre: f.param, valor: c, padre: f.entorno }, kont: kont.sig };
    }
    case "if": return { c: lit(c ? kont.e1 : kont.e2), rho: kont.rho, kont: kont.sig };
    case "op-izq": return { c: lit(kont.e), rho: kont.rho, kont: { k: "op-der", op: kont.op, v: c, sig: kont.sig } };
    case "op-der": return { c: aplicar(kont.op, kont.v, c), rho, kont: kont.sig };
    case "let": return { c: lit(kont.e), rho: { nombre: kont.x, valor: c, padre: kont.rho }, kont: kont.sig };
    case "mt": throw new Error("la máquina ya terminó");
  }
}

// corre hasta ⟨valor, ρ, mt⟩ y cuenta las transiciones
function ejecutar(e: Expr): { valor: Valor; pasos: number } {
  let s: Estado = { c: lit(e), rho: null, kont: { k: "mt" } };
  let pasos = 0;
  while (!(esValor(s.c) && s.kont.k === "mt")) { s = paso(s); pasos++; }
  return { valor: s.c as Valor, pasos };
}

const num = (n: number): Expr => ({ nodo: "Num", n });
const v = (nombre: string): Expr => ({ nodo: "Var", nombre });
// (fun x -> x + 1) (2 * 3)
const e: Expr = {
  nodo: "App",
  fn: { nodo: "Fun", param: "x", cuerpo: { nodo: "Op", op: "+", izq: v("x"), der: num(1) } },
  arg: { nodo: "Op", op: "*", izq: num(2), der: num(3) },
};
console.log(ejecutar(e));
```

> **Laboratorio interactivo: La máquina CEK: ejecuta `primos.ceiba` paso a paso y mira el control, el entorno y la continuación**
>
> Elige `primos.ceiba` (con `rango 1 30` o recortado a `rango 1 10`) y avanza con «Paso», «+10» o «+100». Ves el control, el entorno y la pila de marcos de la continuación; «Hasta la próxima llamada» salta al siguiente `Beta`. Mira cómo la pila sube con cada llamada recursiva y baja al volver, y compara los pasos totales de los dos recortes.
>
> Cada transición de la máquina cuenta un paso: leer una variable, crear una clausura, apilar o desapilar un marco, aplicar una función. El programa completo, con `rango 1 30`, tarda 3.385 pasos; el recorte con `rango 1 10`, 970. Mira cómo el marco `arg` recuerda el argumento mientras se evalúa la función, cómo `fun` espera al argumento y cómo la pila crece con `::` (el `op-der` espera la cola) y se vacía al volver.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/07-semantica-formal.html#07-lab-1

El programa completo `primos.ceiba` con `rango 1 30` cuesta **3.385 transiciones** y devuelve `[2, 3, 5, 7, 11, 13, 17, 19, 23, 29]`; con `rango 1 10` cuesta **970** y devuelve `[2, 3, 5, 7]`. Son cifras exactas, comprobadas con dos implementaciones independientes. Un programa pequeño ya necesita miles de pasos: el lápiz y el papel sirven solo para ejemplos de juguete.

### Corrección de la máquina

Falta justificar que la máquina hace lo que dice la semántica. Cada estado $\langle c, \rho, \kappa \rangle$ **representa** una expresión cerrada: el control con el entorno aplicado, puesto dentro del contexto que describe $\kappa$. Llamemos $\textsf{lee}(\langle c,\rho,\kappa\rangle)$ a esa expresión.

**Teorema 7.8** (corrección de la CEK). Para toda expresión cerrada $e$: si $e \to^* v$ en paso pequeño, la CEK, partiendo de $\langle e, \emptyset, \textsf{mt}\rangle$, llega a $\langle v', \rho, \textsf{mt}\rangle$ con $v'$ que se lee como $v$; y si $e$ diverge, la CEK diverge. Además, la CEK se atasca en los mismos casos que el paso pequeño.

*Idea de la demostración* (la completa está en Felleisen y Friedman, 1987). Se prueba una **simulación**: cada transición de la CEK o bien deja intacta la expresión que representa el estado (las transiciones que solo descomponen o reordenan: `Var`, `Fun`, `App`, `Arg`, `If`, `Op`, `OpIzq` y `Let`) o bien corresponde a **exactamente un** paso de $\to$ (`Beta`, `Prim`, `OpDer`, `IfV`, `IfF`, `LetV`, `LetRec`). La primera clase termina siempre: la medida «el doble de los nodos del control (un valor cuenta 1) más el doble de los nodos de las expresiones guardadas en los marcos» baja al menos en 1 con cada una (`Var` y `Fun` cambian una expresión por un valor; `App`, `If`, `Op` y `Let` parten un nodo en un control y un marco; `Arg` y `OpIzq` pasan una expresión del marco al control y dejan un valor en el marco, que no cuenta). Con esa propiedad, la inducción en el número de pasos da ambos sentidos. La consecuencia práctica: **se puede implementar Ceiba con una pila propia** y no con la del lenguaje anfitrión, y por eso el capítulo [13](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html) puede copiar la continuación $\kappa$ en un valor (`callcc`): ahí está el contexto $E$ del paso pequeño convertido en un dato.

## Semántica denotacional: el significado como función matemática

Las dos operacionales explican **cómo** se ejecuta. La **semántica denotacional** (*denotational semantics*), de Dana Scott y Christopher Strachey (1971), responde otra pregunta: **¿qué es** un programa? Su respuesta es un objeto matemático. Cada expresión $e$ **denota** un elemento $\llbracket e \rrbracket\rho$ de un conjunto $D$, el **dominio** (*domain*) de los valores; $\rho$ es el entorno, que ahora asigna elementos de $D$ a los nombres. El significado de una expresión se define **por sus partes** (es *composicional*, *compositional*):

**Definición 7.9** (semántica denotacional del núcleo de Ceiba). El dominio $D$ contiene los números, los booleanos y las funciones de $D$ en $D$ (las continuas, que se definen más abajo), y un elemento especial $\bot$ («indefinido»: lo que denota un programa que no termina o falla). Las ecuaciones son:

$$
\begin{aligned}
\llbracket n \rrbracket\rho &= n \qquad\quad \llbracket x \rrbracket\rho = \rho(x) \\
\llbracket e_1 \oplus e_2 \rrbracket\rho &= \llbracket e_1 \rrbracket\rho \;\oplus_\bot\; \llbracket e_2 \rrbracket\rho \\
\llbracket \texttt{if}\;e_0\;\texttt{then}\;e_1\;\texttt{else}\;e_2 \rrbracket\rho &= \begin{cases} \llbracket e_1 \rrbracket\rho & \text{si } \llbracket e_0 \rrbracket\rho = \texttt{true} \\ \llbracket e_2 \rrbracket\rho & \text{si } \llbracket e_0 \rrbracket\rho = \texttt{false} \\ \bot & \text{si no} \end{cases} \\
\llbracket \texttt{fun}\;x\;\texttt{->}\;e \rrbracket\rho &= \lambda d \in D.\;\llbracket e \rrbracket\rho[x \mapsto d] \\
\llbracket e_1\;e_2 \rrbracket\rho &= \llbracket e_1 \rrbracket\rho \,\star\, \llbracket e_2 \rrbracket\rho \\
\llbracket \texttt{let}\;x = e_1\;\texttt{in}\;e_2 \rrbracket\rho &= \begin{cases} \llbracket e_2 \rrbracket\rho[x \mapsto d] & \text{si } d = \llbracket e_1 \rrbracket\rho \neq \bot \\ \bot & \text{si no} \end{cases} \\
\llbracket \texttt{let rec}\;f\;x = e_1\;\texttt{in}\;e_2 \rrbracket\rho &= \llbracket e_2 \rrbracket\rho[f \mapsto \mathrm{fix}(F)]
\end{aligned}
$$

con $\oplus_\bot$ **estricta** (*strict*): da $\bot$ si algún operando es $\bot$. En la aplicación, $g \star d$ es $\bot$ si $d = \bot$ y $g(d)$ si no: como Ceiba pasa por valor, tanto la aplicación como el `let` son estrictos. En la última ecuación, $F(g) = \lambda d.\,\llbracket e_1 \rrbracket\rho[f \mapsto g,\, x \mapsto d]$.

Hay un reparo con $D$: como conjuntos, $D$ igual a «números, booleanos y funciones de $D$ en $D$» no tiene solución, porque por el teorema de Cantor hay más funciones de $D$ en $D$ que elementos de $D$. Scott lo resolvió a fines de los años sesenta pidiendo funciones **continuas** y construyendo un **dominio reflexivo** $D_\infty$, un $D$ isomorfo al espacio de sus propias funciones continuas. No lo construimos: solo usamos que existe.

La función recursiva $f$ se define **en términos de sí misma**: $f = F(f)$. Esa ecuación no define nada por sí sola; $f(n) = f(n)$ la cumple cualquier función. ¿Cuál es «la» solución? Aquí entra el objeto central del capítulo.

La **adecuación** (*adequacy*) de esta semántica, es decir, que $\llbracket e \rrbracket = v$ exactamente cuando $e \Downarrow v$ para los valores de base, es de Gordon Plotkin (1977, sobre PCF, *Programming Computable Functions*) y excede este curso; la usamos como dato. Lo que sí vale la pena entender es de dónde sale $\mathrm{fix}(F)$ y por qué existe.

## Recursión como punto fijo: el teorema de Kleene

Piensa en el factorial. La definición recursiva dice $f(n) = 1$ si $n = 0$ y $n \cdot f(n-1)$ si no. Reescríbela como una **receta que mejora una aproximación**:

$$
F(f)(n) \;=\; \begin{cases} 1 & \text{si } n = 0 \\ n \cdot f(n-1) & \text{si } n > 0 \text{ y } f(n-1) \text{ está definido} \\ \text{indefinido} & \text{si no.} \end{cases}
$$

$F$ recibe una función **parcial** (*partial function*, definida solo en algunos números) y devuelve otra. Empieza con la menos informada, $f_0 = \bot$, que no está definida en ningún lado. Aplica $F$ una y otra vez:

- $f_1 = F(f_0)$ está definida solo en 0: vale 1.
- $f_2 = F(f_1)$ lo está en 0 y 1: vale 1 y 1.
- $f_3$ en 0, 1 y 2: vale 1, 1 y 2.
- $f_k$ está definida en $0, \dots, k-1$ y vale $1, 1, 2, 6, 24, 120, 720, \dots$

Cada aproximación **contiene** a la anterior y agrega un valor. El factorial es lo que se obtiene «al final» de la cadena.

*Diagrama: **La cadena de aproximaciones del factorial.** Cada fila es una función parcial; las columnas son los números $n$ de 0 a 7. $f_0$ no está definida en ningún punto (símbolo $\bot$); $f_1$ lo está solo en 0; $f_2$ en 0 y 1; y así hasta $f_6$, definida en 0 a 5 con valores 1, 1, 2, 6, 24 y 120. La flecha de la izquierda es la aplicación del funcional $F$, una por fila; en naranja, el único valor nuevo que aporta cada aplicación. El supremo de toda la cadena es el factorial.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/07-semantica-formal.html#07-diagrama-4))

Para convertir esta imagen en un teorema hacen falta tres definiciones, de las que el capítulo [7 de Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html) cuenta la teoría general de los órdenes.

**Definición 7.10** (orden parcial completo y función continua). Un **orden parcial completo** (*complete partial order*, cpo) con mínimo es un conjunto $D$ con un orden parcial $\sqsubseteq$, un elemento mínimo $\bot$ (con $\bot \sqsubseteq d$ para todo $d$) y un **supremo** (*least upper bound*) $\bigsqcup_n d_n$ para toda cadena creciente $d_0 \sqsubseteq d_1 \sqsubseteq \cdots$. Una función $F: D \to D$ es **continua** (*continuous*) si es monótona ($d \sqsubseteq d'$ implica $F(d) \sqsubseteq F(d')$) y conserva supremos: $F\bigl(\bigsqcup_n d_n\bigr) = \bigsqcup_n F(d_n)$.

**Ejemplo 7.11** (las funciones parciales forman un cpo). Sea $D$ el conjunto de funciones parciales de $\mathbb{N}$ en $\mathbb{N}$, ordenadas por inclusión de gráficas: $f \sqsubseteq g$ si $g$ está definida donde lo está $f$ y coincide con ella. El mínimo es la función en ningún punto. El supremo de una cadena es la **unión** de las gráficas, que sigue siendo una función porque dos miembros de una cadena nunca se contradicen. Y la $F$ del factorial es continua: el valor $F(f)(n)$ depende de $f$ en **un solo punto** ($n - 1$), así que una información finita de $f$ basta para cada valor.

**Teorema 7.12** (del punto fijo de Kleene). Sea $D$ un cpo con mínimo y $F: D \to D$ continua. Entonces $\mathrm{fix}(F) = \bigsqcup_{n \ge 0} F^n(\bot)$ existe, es un **punto fijo** de $F$ ($F(\mathrm{fix}\,F) = \mathrm{fix}\,F$) y es el **menor**: si $F(d) = d$, entonces $\mathrm{fix}(F) \sqsubseteq d$.

**Demostración · [Teorema 7.12](https://aaramirez.github.io/lenguajes-de-programacion/07-semantica-formal.html#c7-teo-kleene).** *La cadena es creciente.* $\bot \sqsubseteq F(\bot)$ porque $\bot$ es el mínimo. Si $F^n(\bot) \sqsubseteq F^{n+1}(\bot)$, aplicando $F$ (monótona) queda $F^{n+1}(\bot) \sqsubseteq F^{n+2}(\bot)$. Por inducción, la cadena $\bot \sqsubseteq F(\bot) \sqsubseteq F^2(\bot) \sqsubseteq \cdots$ es creciente y tiene supremo $s = \bigsqcup_n F^n(\bot)$, porque $D$ es completo.

*$s$ es punto fijo.* Por continuidad, $F(s) = F\bigl(\bigsqcup_n F^n(\bot)\bigr) = \bigsqcup_n F^{n+1}(\bot)$. Esta cadena es la misma que la de $s$ sin su primer elemento $\bot$, y quitar el mínimo no cambia el supremo. Entonces $F(s) = s$.

*$s$ es el menor.* Sea $d$ con $F(d) = d$. Por inducción, $F^n(\bot) \sqsubseteq d$ para todo $n$: es verdad para $n = 0$ porque $\bot \sqsubseteq d$, y si $F^n(\bot) \sqsubseteq d$, aplicando $F$ queda $F^{n+1}(\bot) \sqsubseteq F(d) = d$. Así $d$ es cota superior de la cadena, y como $s$ es la menor, $s \sqsubseteq d$. $\square$

∎

Para el factorial, el teorema dice que $\mathrm{fix}(F) = \bigsqcup_k f_k$ es la función definida en todos los naturales con valor $n!$: cada $n$ queda definido en $f_{n+1}$ y ahí se queda. **El significado de una función recursiva es el límite de sus aproximaciones por desenrollado**, y eso es lo que hace $Y$ en el cálculo lambda ([capítulo 6](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html)): ahí desenrollamos términos; aquí, funciones.

El teorema da más que existencia. Con «el menor» como criterio, una receta mal escrita **sigue teniendo significado**, el menos informativo:

- Si el paso recursivo se llama sin avanzar, $F(f)(n) = n \cdot f(n)$ (con el caso base en 0), la cadena se queda en $f_1$, definida solo en 0. Es el significado: **la función indefinida salvo en 0**, y el programa se cuelga en todo lo demás.
- Si falta el caso base, $F(f)(n) = n \cdot f(n-1)$, todas las aproximaciones son $\bot$, y el significado es la función en ningún punto.

El segundo laboratorio muestra estas cadenas con cinco funcionales, incluidos estos dos.

> **Laboratorio interactivo: El factorial como punto fijo: cada aproximación define un valor más**
>
> Elige un funcional (factorial, suma, Fibonacci, y dos recetas mal escritas) y mueve el deslizador de $k$ para pasar de $f_k$ a $f_{k+1}$. Las celdas con ⊥ no están definidas; las definidas se llenan y se marca la nueva. Con el factorial comprueba que $f_k$ tiene valor justo en $0, \dots, k-1$. Con «paso mal dado» y «sin caso base» mira que la cadena **se estanca**: el menor punto fijo existe, pero no es la función que querías.
>
> Cada fila es una función parcial: ⊥ significa «no definida» (el cálculo no termina). La fila 0 es ⊥ en todas partes, y cada fila sale de la anterior aplicando F. Con el factorial, f_k está definida en 0 … k − 1 y cada fila conserva lo de la anterior y suma un valor. Con «paso mal dado» todo se queda en n = 0; con «sin caso base», nunca se define nada: el bucle significa ⊥.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/07-semantica-formal.html#07-lab-2

### Práctica (en la terminal): La cadena de Kleene del factorial con diccionarios de Python

Vas a calcular las aproximaciones $f_0, \dots, f_7$ del factorial como funciones parciales (diccionarios) y a comprobar que cada una contiene a la anterior. Necesitas Python 3 y una carpeta de trabajo.

1. Guarda este programa como `kleene.py`:

```
"""Las aproximaciones de Kleene del factorial (capítulo 7 de «Lenguajes de programación»).

Una función parcial es un diccionario {n: valor}: lo que no está en el diccionario es ⊥ (no definido).
"""
import sys

sys.stdout.reconfigure(encoding="utf-8")   # para los acentos en la consola de Windows

def F(f):
    """El funcional del factorial: recibe una aproximación f y devuelve una mejor."""
    nueva = {}
    for n in range(10):
        if n == 0:
            nueva[0] = 1
        elif n - 1 in f:                     # n * f(n - 1) solo se puede calcular si f(n - 1) está definido
            nueva[n] = n * f[n - 1]
    return nueva

f = {}                                       # f0 = ⊥: no está definida en ningún punto
for k in range(8):
    print(f"f{k} = {f}")
    f = F(f)

print("¿F(f7) extiende a f7?", all(F(f).get(n) == v for n, v in f.items()))
```

2. Ejecútalo:

```
# Windows (PowerShell)
python kleene.py

# macOS y Linux
python3 kleene.py
```

3. Cambia las dos líneas `elif n - 1 in f:` y `nueva[n] = n * f[n - 1]` por `elif n in f:` y `nueva[n] = n * f[n]` (la receta de «paso mal dado») y vuelve a ejecutar.

**Qué observar:** $f_0$ es el diccionario vacío y cada $f_k$ tiene exactamente las claves $0, \dots, k-1$, con los valores 1, 1, 2, 6, 24, 120 y 720: es la cadena de la figura. Aplicar $F$ nunca quita nada, solo agrega. Con la receta cambiada del paso 3, la cadena **no avanza**: todas las aproximaciones valen `{0: 1}`, porque calcular $f(n)$ exige conocer $f(n)$; el menor punto fijo está definido solo en 0.

## Semántica axiomática: las tripletas de Hoare, en una línea

La tercera familia no dice cómo se ejecuta ni qué significa un programa, sino **qué cumple**. Tony Hoare (1969) la propuso con una notación hoy universal: la **tripleta de Hoare** (*Hoare triple*)

$$
\{P\}\;c\;\{Q\}
$$

significa: si el programa $c$ empieza en un estado donde vale la **precondición** (*precondition*) $P$ y termina, termina en un estado donde vale la **poscondición** (*postcondition*) $Q$. Sus reglas hablan de programas con estado y asignación, así que Ceiba las verá en el capítulo [12](https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html). La más famosa, la **regla de la asignación**, corre al revés de lo esperable: $\{Q[x := e]\}\; x := e\; \{Q\}$. Para que $x > 5$ valga después de $x := x + 1$, debe valer $x + 1 > 5$ antes. Con esa regla, la de la secuencia y la del `while` (que exige un **invariante** (*loop invariant*), algo que se conserva en cada vuelta), se prueban programas enteros: el [capítulo 10 de Lógica simbólica](https://aaramirez.github.io/logica-simbolica/10-smt.html) muestra cómo se automatiza con un demostrador SMT (*satisfiability modulo theories*). Como las otras, su corrección se justifica contra la operacional: si una tripleta es derivable y el programa parte de un estado que cumple $P$, cada ejecución que termina cumple $Q$.

*Diagrama: **Tres maneras de dar significado a un programa.** La operacional (paso pequeño, paso grande y la CEK) responde cómo se ejecuta. La denotacional responde qué significa: una función matemática, el menor punto fijo de un funcional. La axiomática responde qué cumple: tripletas de Hoare, con precondición, programa y poscondición. Debajo, los resultados que las unen: la adecuación, entre la denotacional y la operacional, y la corrección de la lógica de Hoare contra la operacional.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/07-semantica-formal.html#07-diagrama-5))

¿Cuándo conviene cada una? La **operacional** para escribir intérpretes, demostrar la seguridad de tipos y razonar sobre concurrencia; la **denotacional** para decir que dos programas significan lo mismo con una igualdad de funciones y para explicar la recursión; la **axiomática** para verificar que un programa cumple su especificación.

## Equivalencia de programas y equivalencia observacional

Reemplazar una expresión por otra «equivalente» es la base de optimizar, refactorizar y razonar en el [capítulo 5](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html) con leyes como `map f (map g xs) = map (f . g) xs`. Pero ¿qué quiere decir «equivalente»? No basta que den el mismo resultado ahora: tiene que dar igual **en cualquier lugar de un programa**. Esa es la idea de la **equivalencia observacional** (*observational equivalence*, también *contextual*).

**Definición 7.13** (equivalencia observacional). Dos expresiones $e_1$ y $e_2$ son **observacionalmente equivalentes**, $e_1 \simeq e_2$, si para todo **contexto de programa** $C$ (una expresión con un hueco, tal que $C[e_1]$ y $C[e_2]$ son cerradas) ocurre que $C[e_1]$ y $C[e_2]$ divergen las dos, o terminan las dos en el mismo valor de base (número o booleano).

Un solo contexto que las separe basta para decir que no son equivalentes; para probar que sí lo son hay que considerar **todos**, y de ahí el interés de tener una semántica compositiva: si $\llbracket e_1 \rrbracket = \llbracket e_2 \rrbracket$, entonces $C[e_1]$ y $C[e_2]$ tienen el mismo significado y, con adecuación, $e_1 \simeq e_2$. Las dos direcciones juntas se llaman **abstracción completa** (*full abstraction*) y son un problema famoso: Plotkin (1977) mostró que para PCF el modelo de funciones continuas **no** es completamente abstracto; Milner (1977) construyó antes uno que sí lo es, hecho de sintaxis.

*Diagrama: **Equivalencia observacional con un contexto.** A la izquierda, `fun x -> x + x` y `fun x -> 2 * x` puestas en el hueco de cualquier contexto dan siempre el mismo resultado: `[ ] 21` da 42 en las dos, `map [ ] [1, 2]` da `[2, 4]` en las dos. Son equivalentes. A la derecha, `fun x -> x` y `fun x -> x + 0` en el contexto `[ ] true` dan resultados distintos: la primera devuelve `true` y la segunda falla con un error de tipo, de modo que no son equivalentes. Un solo contexto basta para separarlas.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/07-semantica-formal.html#07-diagrama-6))

Tres lecciones:

1. **La evaluación por valor cambia la lista de leyes.** En el cálculo lambda, $(\lambda x.\,0)\,\Omega =_\beta 0$. En Ceiba, con `let rec bucle n = bucle (n + 1) in`, `(fun x -> 0) (bucle 0)` **no** es equivalente a `0`: el argumento se evalúa primero y se cuelga. La regla $\beta$ vale solo cuando el argumento es un valor, y por eso `P-Beta` pide $v$.
2. **El estado rompe las equivalencias.** Con referencias (capítulo [12](https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html)), `fun x -> x` ya no es equivalente a `fun x -> (c := !c + 1; x)`: el contexto `let c = ref 0 in ([ ] 5; !c)` da 0 con la primera y 1 con la segunda (las referencias y `;` llegan en ese capítulo). Del mismo modo, dos llamadas a una función que cuenta dejan de ser intercambiables con una sola. La semántica de «un valor a un valor» no alcanza.
3. **Los tipos restauran equivalencias.** Si el contexto debe estar bien tipado ([capítulo 9](https://aaramirez.github.io/lenguajes-de-programacion/09-sistemas-de-tipos.html)), el contexto `[ ] true` ya no puede aplicar a `fun x -> x + 0` (que pide un entero), y las dos funciones, vistas como $\texttt{int} \to \texttt{int}$, son equivalentes. Cuanto más estrictos los contextos, más equivalencias.

> **En la práctica.** **Dónde vive esto.** El estándar de **WebAssembly** se define con reglas de paso pequeño y contextos de evaluación; el de **Standard ML** (un lenguaje funcional clásico) es de paso grande. El compilador **CompCert** de C está verificado en un asistente de demostración contra una semántica formal. La CEK de este capítulo es la más sencilla de una familia de máquinas abstractas que llega a los intérpretes reales.

## Ejercicios

**Ejercicio 7.1** ★☆☆. Reduce `(fun x -> x * x) (1 + 2)` con el paso pequeño de Ceiba, escribiendo el contexto de evaluación y el redex en cada paso. Después escribe la derivación de paso grande.

**Pista.** La función ya es un valor, pero el argumento `1 + 2` no. `P-Beta` exige un valor, así que el primer paso ocurre dentro del contexto `(fun x -> x * x) [ ]`.

**Solución.** Paso pequeño: `(fun x -> x * x) (1 + 2)` $\to$ `(fun x -> x * x) 3` (contexto `(fun x -> x * x) [ ]`, redex `1 + 2`, regla `P-Op`) $\to$ `3 * 3` (contexto `[ ]`, redex la aplicación, `P-Beta`) $\to$ `9` (`P-Op`). Son 3 pasos. Paso grande: la raíz `E-App` tiene tres premisas: `fun x -> x * x` $\Downarrow$ sí mismo (`E-Val`), `1 + 2` $\Downarrow$ 3 (`E-Op` con dos `E-Val`) y `3 * 3` $\Downarrow$ 9 (`E-Op`).

**Ejercicio 7.2** ★☆☆. Ejecuta a mano, con las transiciones de la CEK, `let x = 4 in x + 1`. ¿Cuántas transiciones hay? ¿Qué marco aparece en la continuación y cuándo se saca?

**Pista.** Empieza con `Let`, que apila `let(x, x + 1, ρ, κ)`. Los literales ya son valores, así que no cuestan una transición aparte.

**Solución.** Estado inicial $\langle$ `let x = 4 in x + 1`, $\emptyset$, mt $\rangle$. (1) `Let`: control `4` (ya valor), continuación `let(x, x + 1, ∅, mt)`. (2) `LetV`: se saca el marco, control `x + 1`, entorno $x \mapsto 4$, continuación mt. (3) `Op`: control `x`, marco `op-izq(+, 1)`. (4) `Var`: control 4. (5) `OpIzq`: control 1, marco `op-der(+, 4)`. (6) `OpDer`: control 5, continuación mt. Son 6 transiciones y el resultado es 5. El marco `let` está en la pila solo entre (1) y (2).

**Ejercicio 7.3** ★★☆. ¿Por qué `1 + true` y un bucle infinito (`let rec f x = f x in f 0`) son indistinguibles con paso grande y distinguibles con paso pequeño? Describe qué pasa en cada caso con cada semántica.

**Pista.** Piensa en qué existe en cada semántica: una derivación, una cadena finita, una cadena infinita o una expresión que no avanza.

**Solución.** Con paso grande, ninguna de las dos tiene derivación $e \Downarrow v$: no hay regla para `1 + true` (`E-Op` pide valores compatibles) ni se puede terminar el árbol del bucle, que es infinito. No se ve la diferencia. Con paso pequeño, `1 + true` es una expresión que no es un valor y no tiene ningún paso (atascada), mientras que el bucle produce una cadena infinita: `P-LetRec` lo pasa a `(fun x -> let rec f x = f x in f x) 0` y `P-Beta` devuelve el programa original, así que cada dos pasos se repite. Un error y una divergencia son cosas distintas, y esa distinción es la que necesitan los teoremas de seguridad de tipos.

**Ejercicio 7.4** ★★☆. Calcula a mano $f_0, \dots, f_4$ para el funcional $F(f)(n) = 1$ si $n = 0$, $F(f)(n) = f(n-1) + 2$ si $n > 0$ y $f(n-1)$ está definido. ¿Cuál es su menor punto fijo?

**Pista.** Es la misma estructura que el factorial, con otra operación. Anota para cada $f_k$ en qué números está definida y qué vale.

**Solución.** $f_0 = \bot$; $f_1$: solo $n = 0$, vale 1; $f_2$: $0 \mapsto 1$, $1 \mapsto 3$; $f_3$: además $2 \mapsto 5$; $f_4$: además $3 \mapsto 7$. El patrón es $f_k$ definida en $0, \dots, k-1$ con $f_k(n) = 2n + 1$. El menor punto fijo es $\mathrm{fix}(F)(n) = 2n + 1$ para todo $n \in \mathbb{N}$.

**Ejercicio 7.5** ★★☆. ¿Son observacionalmente equivalentes `fun x -> if x then 1 else 1` y `fun x -> 1`? Si no, encuentra un contexto que las separe.

**Pista.** Piensa en lo que ocurre cuando el argumento no es un booleano, o cuando el argumento diverge.

**Solución.** No. El contexto `[ ] 5` da `1` con la segunda y un error (la condición no es booleana) con la primera. Si los contextos deben estar bien tipados y `x` es de tipo `bool`, sí son equivalentes. El `if` con ramas iguales es una optimización válida solo si el compilador sabe que la condición no falla ni diverge.

## La idea clave

Dar semántica formal a un lenguaje es decir qué significa un programa sin depender de un intérprete, y hay tres maneras. La **operacional** lo define por reglas de ejecución: de **paso pequeño** (una relación $e \to e'$ guiada por contextos de evaluación, que distingue un bucle de un error) o de **paso grande** ($e \Downarrow v$, un árbol de derivación), que coinciden en lo que terminan. La **máquina CEK** las baja a una máquina con control, entorno y una continuación hecha de marcos que no es otra cosa que un contexto de evaluación en una pila. La **denotacional** da a cada programa una función matemática, y la recursión es el **menor punto fijo** (teorema de Kleene): el límite de las aproximaciones $F^n(\bot)$, que para el factorial están definidas en $0, \dots, n-1$. La **axiomática** dice qué cumple un programa con tripletas $\{P\}\,c\,\{Q\}$. Y dos programas son equivalentes de verdad cuando ningún contexto los distingue.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre paso pequeño y paso grande, y qué ve uno que el otro no?**
  Respuesta: El paso pequeño ($e \to e'$) hace un paso de cálculo y deja ver cada estado; el grande ($e \Downarrow v$) va directo al valor con un árbol de derivación. El pequeño distingue un bucle (cadena infinita) de un error (expresión atascada); el grande no, porque en ambos casos no hay derivación.
- **¿Qué es un contexto de evaluación?**
  Respuesta: Una expresión con un hueco que marca dónde ocurre el siguiente paso, con el orden de evaluación de Ceiba (izquierda a derecha, por valor). Es lo que recuerda un marco de la continuación.
- **¿Qué componentes tiene el estado de la CEK y qué guarda la continuación?**
  Respuesta: Control $c$ (qué se evalúa), entorno $\rho$ (qué valen los nombres) y continuación $\kappa$ (lo que falta por hacer, como pila de marcos que termina en $\textsf{mt}$).
- **¿Cuántas transiciones cuesta `(fun x -> x + 1) (2 * 3)` en la CEK?**
  Respuesta: 11, y devuelve 7.
- **¿Qué dice el teorema de Kleene?**
  Respuesta: Que si $F$ es continua en un cpo con mínimo, $\bigsqcup_n F^n(\bot)$ es el menor punto fijo de $F$; da significado a la recursión.
- **¿En qué números está definida la aproximación $f_k$ del factorial?**
  Respuesta: En $0, \dots, k-1$ (con valores 1, 1, 2, 6, 24, 120, 720, …); $f_0$ no está definida en ninguno.
- **¿Qué significa la tripleta $\{P\}\,c\,\{Q\}$?**
  Respuesta: Si $c$ empieza donde vale $P$ y termina, termina donde vale $Q$.
- **¿Por qué `(fun x -> 0) (bucle 0)`, con `bucle` definido con `let rec bucle n = bucle (n + 1)`, no equivale a `0` en Ceiba?**
  Respuesta: Porque Ceiba evalúa el argumento antes de llamar y el argumento no termina; la regla $\beta$ solo vale con argumentos que son valores.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se construye el dominio reflexivo $D_\infty$ de Scott, para que $D$ sea isomorfo a $D \to D$?
   Pista: busca «Scott domain D infinity model lambda calculus».
2. ¿Qué es la lógica de separación (O'Hearn, Reynolds) y qué agrega a las tripletas de Hoare para razonar sobre la memoria compartida?
   Pista: busca «separation logic Hoare triple heap».
3. ¿Cómo se mecaniza una semántica operacional en un asistente de demostración como Coq o Isabelle?
   Pista: busca «mechanized semantics Coq Software Foundations».
4. ¿Qué máquina abstracta usa el compilador de Haskell (la *Spineless Tagless G-machine*) y en qué se diferencia de la CEK?
   Pista: busca «Spineless Tagless G-machine Haskell».
5. ¿Cómo se prueba una equivalencia observacional sin revisar todos los contextos (bisimulación aplicativa, relaciones lógicas)?
   Pista: busca «applicative bisimulation logical relations contextual equivalence».

## Para saber más

### Para saber más

- [Teorema del punto fijo de Kleene en Wikipedia](https://en.wikipedia.org/wiki/Kleene_fixed-point_theorem) · el enunciado general y sus aplicaciones, en inglés
- [Software Foundations, volumen 2: Programming Language Foundations](https://softwarefoundations.cis.upenn.edu/plf-current/index.html) · el libro libre que mecaniza en Coq la semántica operacional, los tipos y la lógica de Hoare, en inglés

---

# Estrategias de evaluación: estricta y perezosa

*Hasta aquí Ceiba hacía siempre lo mismo al llamar una función: calcular el argumento primero y entregar el resultado. Es una decisión de diseño, no una ley. Este capítulo la pone en una balanza con las otras dos que usan los lenguajes reales, pasar el argumento sin calcular o calcularlo solo cuando se use, y muestra qué se gana (listas infinitas, argumentos que nunca estorban) y qué se paga (memoria, efectos que ocurren cuándo y si quieren). Con un interruptor, Ceiba 0.4 se vuelve perezosa y la lista de todos los primos cabe en tres líneas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lenguajes-de-programacion/08-evaluacion-estricta-y-perezosa.html.

El material de Computación está en proceso de curado: puede tener errores.

## Cuándo se evalúa un argumento: paso por valor, por nombre y por necesidad

> **Imagínalo así.** Le pides a un asistente que prepare un informe para el viernes. Hay tres maneras de repartir el trabajo previo. Una: el asistente **investiga todo lo que podrías llegar a necesitar** antes de empezar, aunque después la mitad no se use. Otra: **no investiga nada** y, cada vez que el informe menciona un dato, sale a buscarlo de nuevo. La tercera: **deja un sobre cerrado** por cada dato; la primera vez que lo necesita, lo abre, busca la respuesta, la anota en el sobre y la reutiliza si el dato vuelve a aparecer. Las tres entregan el mismo informe cuando todo sale bien. Difieren en cuánto trabajo hacen, en qué orden y en qué pasa cuando un dato resulta imposible de conseguir.

Hasta el [capítulo 5](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html), Ceiba evaluaba `f e` siguiendo la regla `E-App` de los capítulos [4](https://aaramirez.github.io/lenguajes-de-programacion/04-ligaduras-y-alcance.html) y 5: primero el argumento, hasta que fuera un valor, y recién entonces el cuerpo de la función. Ese es el **paso por valor** (*call by value*), la estrategia **estricta** (*strict*). Pero la regla es solo una de varias posibles, y el lenguaje que diseñas decide cuál. A las que retrasan el cálculo del argumento se las llama **perezosas** (*lazy*), y a esa propiedad, **pereza** (*laziness*).

**Definición 8.1** (estrategias de evaluación de argumentos). Sea $\rho \vdash e_1\,e_2 \Downarrow v$ la evaluación de una aplicación, con $\rho \vdash e_1 \Downarrow \langle \lambda x.\,e, \rho' \rangle$. Hay tres maneras de ligar $x$ antes de evaluar el cuerpo $e$:

- **Por valor** (*call by value*): se evalúa $e_2$ a un valor $v_2$ y se liga $x \mapsto v_2$. El argumento se evalúa **siempre y una vez**.
- **Por nombre** (*call by name*): se liga $x$ a la expresión sin evaluar, junto con su entorno, $x \mapsto \langle e_2, \rho \rangle$, y cada **uso** de $x$ la evalúa de nuevo. El argumento se evalúa **tantas veces como se use**, que puede ser ninguna.
- **Por necesidad** (*call by need*): igual que por nombre, pero el resultado de la primera evaluación se **guarda** y los usos siguientes lo reutilizan. El argumento se evalúa **a lo más una vez**.

Las dos reglas que cambian, escritas con la misma notación de paso grande del [capítulo 3](https://aaramirez.github.io/lenguajes-de-programacion/03-primer-interprete.html):

$$
\dfrac{\rho \vdash e_1 \Downarrow \langle \lambda x.\,e, \rho' \rangle \qquad \rho \vdash e_2 \Downarrow v_2 \qquad \rho'[x \mapsto v_2] \vdash e \Downarrow v}{\rho \vdash e_1\, e_2 \Downarrow v}\;\textsf{E-App}
$$

$$
\dfrac{\rho \vdash e_1 \Downarrow \langle \lambda x.\,e, \rho' \rangle \qquad \rho'[x \mapsto \langle e_2, \rho \rangle] \vdash e \Downarrow v}{\rho \vdash e_1\, e_2 \Downarrow v}\;\textsf{E-AppN}
$$

$$
\dfrac{\rho(x) = \langle e', \rho' \rangle \qquad \rho' \vdash e' \Downarrow v}{\rho \vdash x \Downarrow v}\;\textsf{E-VarN}
$$

Fíjate en dónde está la diferencia. En `E-App` hay una premisa que evalúa $e_2$; en `E-AppN` no hay ninguna, y la evaluación de $e_2$ se movió a `E-VarN`, la regla de la variable, que se ejecuta cada vez que el nombre aparece. Lo que se guarda en el entorno en lugar de un valor es un par $\langle e_2, \rho \rangle$: una expresión con el entorno donde se escribió, es decir, una clausura sin parámetro. Más adelante la llamaremos *thunk*.

Veámoslo con `doble`, que usa su argumento dos veces, y con `ignora`, que no lo usa nunca.

*Diagrama: **Las tres estrategias sobre `doble (2 * 3)` y sobre `ignora (1 / 0)`.** Cada columna sigue una estrategia, de arriba abajo. Por valor, `2 * 3` se calcula antes de llamar y una sola vez. Por nombre, la expresión viaja sin calcular y se calcula en cada uno de los dos usos de `x`, es decir, dos veces. Por necesidad, el primer uso calcula y guarda el 6 en el thunk, y el segundo uso solo lo lee. En la franja inferior, el argumento `1 / 0` de `ignora`: por valor se evalúa y falla, y por nombre y por necesidad nunca se toca.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/08-evaluacion-estricta-y-perezosa.html#08-diagrama-1))

Los tres cálculos dan 12 en el primer caso, así que no hay una estrategia «correcta». Hay una **cuenta** distinta, y con ella un comportamiento distinto cuando el argumento falla, no termina o tiene un efecto. En `ignora (1 / 0)`, por valor se produce `Error: división por cero` y por nombre o por necesidad el resultado es 42: el argumento nunca se mira, así que su error nunca ocurre.

|  | Por valor | Por nombre | Por necesidad |
|---|---|---|---|
| ¿Cuándo se evalúa el argumento? | Antes de llamar | En cada uso | En el primer uso |
| ¿Cuántas veces? | Exactamente 1 | 0, 1 o más | 0 o 1 |
| ¿Qué se guarda en el marco? | Un valor | Expresión y entorno | Un *thunk* con memoria |
| `ignora (1 / 0)` | Error | 42 | 42 |
| Lenguajes típicos | C, Java, OCaml, Python, Ceiba 0.3 | ALGOL (*Algorithmic Language*) 60 con su paso por nombre, macros | Haskell, `lazy` de OCaml |

> **Laboratorio interactivo: Cambia la estrategia del intérprete de Ceiba y cuenta cuántas veces se evalúa cada argumento**
>
> Elige un programa de ejemplo o edita el tuyo: por omisión está `primos.ceiba`. La figura muestra, en tres colores, cuántas veces se evaluó cada argumento compuesto con cada estrategia. Pulsa los botones para leer la descripción de una estrategia. Empieza con `doble (2 * 3)`: 1, 2 y 1. Sigue con los cuatro `doble` anidados y observa las potencias de 2. Con `ignora (1 / 0)` mira cómo la misma llamada da error o 42. Y con `primos.ceiba` fíjate en que por necesidad la cuenta coincide con la estricta, pero por nombre `a + 1` se evalúa miles de veces.
>
> La figura cuenta cuántas veces se evaluó la expresión de cada argumento compuesto (los literales y los nombres no hacen trabajo). Por valor, una vez por llamada, aunque el argumento no se use. Por nombre, una vez por cada uso. Por necesidad, a lo sumo una vez y solo si se usa. Una barra marcada con ✗ pertenece a una estrategia que no terminó.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/08-evaluacion-estricta-y-perezosa.html#08-lab-1

Una pregunta natural es por qué casi todos los lenguajes eligen valor. Hay dos razones prácticas. Con valor es fácil saber **cuándo** ocurre cada efecto y cuánta memoria ocupa un programa, porque el orden de evaluación es el orden en que se lee. Y es la estrategia más barata de implementar, sin estructuras adicionales. La pereza, en cambio, compra expresividad al precio de ese razonamiento, como veremos en la quinta sección.

Pero ningún lenguaje estricto es estricto en todo. `&&`, `||` y `if` evalúan solo el operando o la rama que necesitan: `n >= 2 && sin_divisor 2` en `es_primo` no llama a `sin_divisor` si `n < 2`. En Ceiba `a && b` es azúcar de `if a then b else false`, y por eso su segundo argumento no puede ser un argumento de función común: una función estricta lo evaluaría siempre. Estas «formas especiales» son pereza dentro de un lenguaje estricto. No se pueden escribir como funciones comunes, y esa limitación es justamente lo que un lenguaje perezoso levanta: allí `y` y `o` sí son funciones.

## Orden aplicativo y orden normal en el cálculo lambda

En el [capítulo 6](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html) la reducción $\beta$ no decía **cuál** redex reducir cuando hay varios. Las dos estrategias clásicas lo eligen así:

- **Orden normal** (*normal order*): siempre el redex (*reducible expression*, subtérmino de la forma $(\lambda x.\,M)\,N$) **más externo y más a la izquierda**. Sustituye el argumento sin tocarlo, como por nombre.
- **Orden aplicativo** (*applicative order*): siempre el redex **más interno y más a la izquierda**. Reduce los argumentos antes de la aplicación, como por valor.

Una diferencia sutil: ambos, tal como se escriben en el cálculo lambda, reducen también **dentro** de un $\lambda$, mientras que un intérprete como el de Ceiba se detiene al llegar a una clausura, y no evalúa el cuerpo de una función hasta que se la llama. Se dice que el intérprete llega a una **forma normal débil de cabeza** (*weak head normal form*), un valor listo, y no a una **forma normal** (*normal form*) completa, un término sin ningún redex. Para los argumentos de este capítulo la diferencia no importa; importa dónde se evalúa el argumento.

*Diagrama: **Dos órdenes sobre el mismo término.** El término $(\lambda x.\,\lambda y.\,y)\,\Omega$ aplica una función que ignora su primer argumento a $\Omega = (\lambda z.\,z\,z)(\lambda z.\,z\,z)$, que se reduce a sí mismo para siempre. A la izquierda, el orden normal reduce el redex externo, sin mirar a $\Omega$, y en un paso llega a $\lambda y.\,y$. A la derecha, el orden aplicativo empieza por el redex interno, $\Omega$, y se queda reduciéndolo sin llegar a ninguna forma normal.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/08-evaluacion-estricta-y-perezosa.html#08-diagrama-2))

La figura es la versión de cálculo lambda del `ignora (1 / 0)` de la sección anterior, con el error de división cambiado por un bucle. Y plantea la pregunta de fondo: si dos estrategias pueden diferir en si terminan, ¿pueden diferir en **qué** resultado dan? La respuesta es no, y sale del capítulo anterior.

**Teorema 8.2** (unicidad de la forma normal). Si $M \to_\beta^* N_1$ y $M \to_\beta^* N_2$ y tanto $N_1$ como $N_2$ están en forma normal, entonces $N_1 =_\alpha N_2$.

**Demostración · [Teorema 8.2](https://aaramirez.github.io/lenguajes-de-programacion/08-evaluacion-estricta-y-perezosa.html#c8-teo-unicidad).** Por el teorema de Church-Rosser del [capítulo 6](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html), existe un término $P$ con $N_1 \to_\beta^* P$ y $N_2 \to_\beta^* P$. Una forma normal no tiene ningún redex, así que de $N_1$ no se puede reducir nada: la única secuencia de reducciones que sale de él es la de longitud cero y $P =_\alpha N_1$. Con el mismo argumento, $P =_\alpha N_2$. Entonces $N_1 =_\alpha N_2$. $\blacksquare$

∎

Todos los caminos que terminan terminan en lo mismo. Falta saber **quién** termina. Para eso hace falta un resultado más fuerte, de Curry y Feys (1958), que aquí se enuncia sin demostrar porque la prueba pasa por «secuencias estándar» que escapan de este curso (se encuentra en Barendregt, *The Lambda Calculus*, 1984, §13.2).

**Teorema 8.3** (de normalización (Curry y Feys)). Si $M$ tiene una forma normal, la secuencia de reducciones que elige siempre el redex más externo y más a la izquierda (orden normal) termina en ella.

**Teorema 8.4** (el orden aplicativo no encuentra más). Si el orden aplicativo lleva $M$ a una forma normal $N$, el orden normal también termina, y llega a la misma $N$. Lo recíproco es falso.

**Demostración · [Teorema 8.4](https://aaramirez.github.io/lenguajes-de-programacion/08-evaluacion-estricta-y-perezosa.html#c8-cor-aplicativo).** Si el orden aplicativo termina en $N$, entonces $M \to_\beta^* N$ con $N$ en forma normal, o sea que $M$ **tiene** forma normal. Por el teorema [Teorema 8.3](https://aaramirez.github.io/lenguajes-de-programacion/08-evaluacion-estricta-y-perezosa.html#c8-teo-normalizacion), el orden normal termina en alguna forma normal $N'$. Como $N$ y $N'$ son formas normales de $M$, el teorema [Teorema 8.2](https://aaramirez.github.io/lenguajes-de-programacion/08-evaluacion-estricta-y-perezosa.html#c8-teo-unicidad) da $N =_\alpha N'$. Para la afirmación recíproca basta el término de la figura: $(\lambda x.\,\lambda y.\,y)\,\Omega$ tiene forma normal $\lambda y.\,y$, que el orden normal alcanza en un paso, y el aplicativo no termina. $\blacksquare$

∎

Resumido en una frase: **el orden normal termina en todos los casos en que algún orden termina, y el aplicativo es más barato pero se puede perder**. En Ceiba esto se traduce en el patrón del capítulo: la estrategia cambia qué programas terminan, no lo que calculan los que terminan. Una advertencia sobre lo que sí cambia al pasar al lenguaje real: ese teorema habla de cálculo lambda puro, sin errores ni efectos. Con un error como la división por cero o con un `imprimir`, «lo que calculan» deja de ser solo el valor.

Plotkin (1975) mostró que el cálculo lambda «por valor» y «por nombre» son en realidad dos cálculos distintos, cada uno con su propia teoría de ecuaciones: el de valor restringe la regla $\beta$ a argumentos que ya son valores, y el de nombre la deja sin restricción, tal como la definió Church.

## *Thunks* y memorización: cómo se implementa la pereza

El par $\langle e_2, \rho \rangle$ de `E-AppN` ya existe en el intérprete: es una clausura sin parámetro, un trozo de código que espera su entorno. A una clausura así, creada para **retrasar** un cálculo, se le llama **thunk** (la palabra nace en las implementaciones de ALGOL 60, hacia 1960, donde los argumentos por nombre se compilaban como pequeños fragmentos de código; la anécdota habitual es que es un pasado juguetón de *think*, «pensar»).

El paso de nombre a necesidad es un solo campo más: guardar el resultado. A eso se llama **memorización** (*memoization*, o *sharing*, compartir): el thunk **recuerda** su valor. Un thunk tiene tres estados.

*Diagrama: **El ciclo de vida de un thunk.** Pendiente guarda la expresión y el entorno. Al forzarlo por primera vez pasa a «forzando» mientras se evalúa la expresión, y al terminar queda «listo» con el valor guardado. Los forzados siguientes devuelven ese valor sin evaluar nada. Si dentro de su propia evaluación alguien lo fuerza otra vez, el programa depende de sí mismo y se informa un bucle. Abajo, el efecto del sharing: dos nombres que apuntan al mismo thunk comparten el trabajo.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/08-evaluacion-estricta-y-perezosa.html#08-diagrama-3))

El intérprete de referencia en TypeScript necesita tres cambios. Primero, lo que se guarda en un marco o en una celda de lista deja de ser un `Valor` y pasa a ser un `Diferido`: un valor o un thunk.

```
type Diferido = Valor | Thunk;
type Thunk = {
  clase: "thunk";
  estado: "pendiente" | "forzando" | "listo";
  expr: Expr;
  entorno: Entorno;
  valor?: Valor;
};

function crearThunk(expr: Expr, entorno: Entorno): Thunk {
  return { clase: "thunk", estado: "pendiente", expr, entorno };
}

function forzar(d: Diferido): Valor {
  if (typeof d !== "object" || d.clase !== "thunk") return d as Valor;
  if (d.estado === "listo") return d.valor!;
  if (d.estado === "forzando") throw new Error("Error: el valor depende de sí mismo (bucle)");
  d.estado = "forzando";
  const v = evaluar(d.expr, d.entorno);
  d.valor = v;
  d.estado = "listo";
  return v;
}
```

Segundo, la variable, que ahora **fuerza** al usarse. Tercero, la aplicación, que deja de evaluar el argumento. El resto de `evaluar` no cambia:

```
case "Var": return forzar(buscar(entorno, e.nombre));
case "App": {
  const f = evaluar(e.fn, entorno) as Clausura;
  const arg = crearThunk(e.arg, entorno);        // antes: evaluar(e.arg, entorno)
  return evaluar(f.cuerpo, { nombre: f.param, valor: arg, padre: f.entorno });
}
```

Para obtener **nombre** en lugar de **necesidad** bastaría no escribir `d.valor = v` ni cambiar el estado: cada `forzar` volvería a evaluar `d.expr`. Es la diferencia de dos líneas entre las dos estrategias, y es lo que hace el interruptor del laboratorio.

El estado «forzando» sirve para algo más que para ser prolijo. En modo perezoso (0.4), `let rec` admite cualquier expresión a la derecha, no solo una función, como en Haskell; en modo estricto sigue valiendo el error del capítulo 5, `Error: let rec solo admite una función a la derecha`. Entonces, en `let rec x = x + 1 in x`, el valor de `x` depende de `x`. Por nombre, el intérprete se llamaría a sí mismo sin parar. Por necesidad, el segundo `forzar` encuentra al thunk en «forzando» y puede decir exactamente lo que pasa. Haskell hace lo mismo y lo llama, en el compilador de GHC (*Glasgow Haskell Compiler*), *black hole* (agujero negro): imprime `<<loop>>`.

¿Cuánto cuesta no memorizar? Lo podemos contar con un ejemplo exacto. Sea $d_0 = 1$ y $d_{k+1} = \texttt{doble}\ d_k$ (que es $d_k + d_k$ con `doble x = x + x`), de modo que $d_n$ vale $2^n$.

**Teorema 8.5** (el costo de no recordar). Para evaluar $d_n$ con $n \ge 1$, la expresión $d_k$ (con $1 \le k < n$) que aparece como argumento se evalúa **$2^{n-k}$ veces** por nombre, y **una vez** por valor y por necesidad. En total se hacen $2^n - 1$ sumas por nombre y $n$ por valor o por necesidad.

**Demostración · [Teorema 8.5](https://aaramirez.github.io/lenguajes-de-programacion/08-evaluacion-estricta-y-perezosa.html#c8-prop-doble).** Sea $c_k$ el número de veces que se evalúa la expresión $d_k$. Evaluar $d_n$ lo hacemos una vez: $c_n = 1$. Evaluar $d_k = \texttt{doble}\ d_{k-1}$, para $k \ge 1$, ejecuta el cuerpo `x + x`, con dos usos de `x`; por nombre cada uso evalúa $d_{k-1}$ de nuevo. Así, cada evaluación de $d_k$ produce exactamente dos de $d_{k-1}$, y $c_{k-1} = 2c_k$. Por inducción descendente, $c_k = 2^{n-k}$. Cada evaluación de $d_k$ con $k \ge 1$ hace una suma, y el total es $\sum_{k=1}^{n} 2^{n-k} = 2^n - 1$. Por valor, el argumento se evalúa una vez al llamar, y por necesidad una vez al primer uso, y la segunda lectura devuelve el valor guardado: $c_k = 1$ y hay $n$ sumas. $\blacksquare$

∎

Con $n = 4$, los cuatro `doble` anidados del laboratorio: por nombre, $d_3$, $d_2$ y $d_1$ se evalúan 2, 4 y 8 veces y se hacen 15 sumas; por valor o necesidad, 1 vez cada una y 4 sumas. Con 30 `doble` anidados, por nombre se harían más de mil millones de sumas. Por eso casi nadie ofrece paso por nombre «puro» (ALGOL 60 lo tenía, con la consecuencia de cálculos repetidos) y los lenguajes perezosos usan necesidad.

## Estructuras infinitas: la lista de todos los primos en Ceiba perezoso

Ceiba 0.4 no agrega sintaxis: agrega un **modo** del intérprete. Se invoca con `ceiba --perezoso`, y en los laboratorios hay un interruptor. En modo perezoso, por necesidad:

- el argumento de una función es un thunk, y `let x = e in …` también liga `x` a un thunk;
- los dos campos de `x :: xs` son thunks: construir una celda **no evalúa** la cabeza ni la cola;
- siguen siendo estrictos la condición del `if`, los operandos de `+ - * / %`, de las comparaciones y `not`, y las primitivas `cabeza`, `cola` y `es_vacia`, que necesitan ver la celda para responder.

Ese último punto es lo que mueve el cálculo: nada se evalúa hasta que una operación estricta **lo pide**. Con esa única regla ya escribimos lo que antes era imposible, una lista de todos los números a partir de $n$:

```
let rec desde n = n :: desde (n + 1)
```

En un lenguaje estricto esa definición no sirve para nada: `desde 2` calcula `desde 3` antes de devolver nada, y `desde 3` calcula `desde 4`, sin terminar nunca (el laboratorio de la sección 1 lo muestra con la lista de todos los enteros). En modo perezoso, `desde 2` es una celda con el 2 y un thunk pendiente, `⟨desde (n + 1)⟩`, que se queda ahí hasta que alguien pida la cola. Para sacar un trozo se necesita un **consumidor** (*consumer*), el código que pide los elementos, y que **pare**:

```
let rec tomar k xs =
  if k == 0 then [] else cabeza xs :: tomar (k - 1) (cola xs)
```

Y con el `filter` y el `es_primo` de siempre queda `primos.ceiba` sin el límite fijo de 30:

```
tomar 10 (filter es_primo (desde 2))
```

La lista inicial era `rango 1 30`; el 30 era una decisión del **productor** (*producer*), el código que genera los elementos: había que adivinar hasta dónde generar. Con `desde`, el productor es infinito y el **consumidor**, `tomar`, decide cuánto. John Hughes defendió en «Why Functional Programming Matters» (1989) que esa separación entre generar y consumir es la ganancia de modularidad más importante de la pereza.

*Diagrama: **Quién le pide qué a quién en `tomar 2 (filter es_primo (desde 2))`.** El tiempo corre hacia abajo. Las flechas azules son peticiones, y las verdes, respuestas. `tomar` pide el primer elemento a `filter`, que se lo pide a `desde`; `desde` responde con una celda: el 2 y un thunk. `filter` comprueba que 2 es primo y responde. Para el segundo elemento, `filter` fuerza el thunk de la cola, `desde 3` aparece, es primo, y `tomar` ya tiene los 2 elementos. Pide 0 más, así que el thunk de `desde 4` nunca se fuerza.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/08-evaluacion-estricta-y-perezosa.html#08-diagrama-4))

El diagrama hace visible el hecho central: **la ejecución la dirige la demanda**. Cada celda de `desde` existe porque el filtro la necesitó, y el filtro corre porque `tomar` lo pidió. La cuenta es exacta y se puede demostrar.

**Teorema 8.6** (cuántas celdas fuerza el consumidor). Sea $p$ un predicado que se cumple para infinitos números, y sea $m_j$ el $j$-ésimo número $\ge 2$ que cumple $p$. Con evaluación por necesidad, `tomar k (filter p (desde 2))` fuerza **exactamente** las celdas de `desde` para $2, 3, \dots, m_k$, cada una una vez, y deja sin forzar el thunk de la cola de la celda $m_k$.

**Demostración · [Teorema 8.6](https://aaramirez.github.io/lenguajes-de-programacion/08-evaluacion-estricta-y-perezosa.html#c8-prop-celdas).** **Lema.** Evaluar `filter p (desde a)` hasta la primera celda, con $b = \min\{n \ge a : p(n)\}$, fuerza exactamente las celdas $a, a+1, \dots, b$, una vez cada una, y devuelve $b$ :: ⟨`filter p (cola xs)`⟩. Por inducción en $b - a$. `filter` pregunta `es_vacia xs`, que fuerza la celda $a$. Si $p(a)$ (caso $b = a$), devuelve la celda con $a$ sin tocar `cola xs`: solo se forzó la celda $a$. Si no, evalúa `filter p (cola xs)`: forzar `cola xs` fuerza la celda $a+1$ (su thunk se creó al construir la celda $a$), y como el thunk memoriza, nada se calcula dos veces. Por hipótesis de inducción con $a+1$ y la misma $b$, se fuerzan las celdas $a+1, \dots, b$.

**Teorema.** Por inducción en $k$. Para $k = 1$, `cabeza xs` fuerza la lista filtrada: por el lema, las celdas $2, \dots, m_1$. Para $k > 1$, la cola `tomar (k - 1) (cola xs)` fuerza `cola xs`, que es el thunk `filter p (cola xs')` de la celda devuelta por el lema, con $a = m_{k-1} + 1$: fuerza las celdas $m_{k-1}+1, \dots, m_k$. Y para $k = 0$ el `if` devuelve `[]` antes de usar su segundo argumento, así que `cola xs` nunca se pide: la cola de la celda $m_k$ queda sin forzar. $\blacksquare$

∎

Con $p$ = `es_primo`, los primos son $m_1 = 2$, $m_5 = 11$ y $m_{10} = 29$, y la proposición predice **1**, **10** y **28** celdas. Es exactamente lo que cuenta el laboratorio: para los 10 primos, las celdas del 2 al 29, y el thunk de la celda 30 sin forzar.

> **Laboratorio interactivo: Pide los primeros n primos de una lista infinita y mira qué thunks se fuerzan y cuáles quedan sin evaluar**
>
> Mueve el deslizador de n y mira cuántas celdas de `desde 2` se fuerzan: con n = 1, una; con n = 5, diez; con n = 10, veintiocho. Cambia el filtro: con los pares, `tomar 10` fuerza las celdas del 2 al 20. Después elige «Por nombre»: el resultado es el mismo y las celdas tocadas también, pero cada una se recalcula muchas veces, y la lectura cuenta cuántas. Y «Por valor»: `desde 2` no entrega ninguna celda porque se empeña en construir las siguientes.
>
> Cada casilla es una celda de `desde 2`. El filtro la pide solo cuando necesita el siguiente candidato, y `tomar` deja de pedir apenas junta *n* elementos. Prueba **Por nombre**: da el mismo resultado, pero sin memoria cada celda se recalcula decenas o cientos de veces. Y **Por valor**: `desde` intenta construir la lista entera antes de entregarla.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/08-evaluacion-estricta-y-perezosa.html#08-lab-2

### Práctica (en la terminal): Un filtro perezoso con generadores de Python

Vas a ver el mismo comportamiento que en el laboratorio en un lenguaje real, con los iteradores perezosos de Python (se necesita Python 3.8 o posterior). El guion cuenta cuántos números examina `es_primo` cuando se piden 10 primos de la lista infinita `count(2)`.

Guarda este archivo como `primos_perezosos.py`:

```
from itertools import count, islice

examinados = []

def es_primo(n):
    examinados.append(n)
    return n >= 2 and all(n % d for d in range(2, int(n ** 0.5) + 1))

primos = filter(es_primo, count(2))   # todavía no calcula nada
print("antes de pedir nada, examinados:", len(examinados))
diez = list(islice(primos, 10))
print(diez)
print("examinados:", len(examinados), "del", examinados[0], "al", examinados[-1])
```

Ejecútalo:

```
# Windows (PowerShell)
python primos_perezosos.py

# macOS y Linux
python3 primos_perezosos.py
```

1. Anota el primer número que imprime (los examinados antes de pedir nada).
2. Reemplaza la línea `diez = list(islice(primos, 10))` por la versión estricta, `diez = [n for n in range(2, 100) if es_primo(n)][:10]`, y vuelve a ejecutar.

**Qué observar:** con el filtro perezoso se imprime `antes de pedir nada, examinados: 0`, los 10 primos y `examinados: 28 del 2 al 29`, las mismas 28 celdas que cuenta el laboratorio para $n = 10$. Con la versión estricta se examinan los 98 números del rango aunque solo se usen los primeros 10: la lista se calculó entera antes de recortarla.

## El costo de la pereza: fugas de espacio y efectos que no se sabe cuándo ocurren

La pereza no es gratis, y los costos son de dos clases.

**Espacio.** Cada thunk es un objeto con la expresión, el entorno y el estado, y retiene todo lo que esos apuntan. Peor, un thunk sin forzar puede mantener vivo un montón de datos que un cálculo estricto habría soltado hace rato. El caso clásico es el acumulador. Con el `fold` del preludio de Ceiba,

```
let rec fold f acc xs =
  if es_vacia xs then acc else fold f (f acc (cabeza xs)) (cola xs)
```

el argumento `f acc (cabeza xs)` es un thunk que apunta al `acc` anterior. Por valor, `acc` es un número que se actualiza a cada paso. Por necesidad, nadie lo necesita hasta el final, así que lo que se acumula es una **cadena** de $n$ thunks, y al forzar el último la pila crece $n$ marcos antes de poder hacer la primera suma.

*Diagrama: **La fuga de espacio de un acumulador perezoso.** Arriba, `fold (fun a x -> a + x) 0 [1, 2, 3, 4, 5]` con acumulador estricto: un solo número, de 0 a 15, en memoria constante. En medio, con acumulador perezoso, cada paso crea un thunk que apunta al anterior: `t1 = 0 + 1`, `t2 = t1 + 2`, hasta `t5 = t4 + 5`. Abajo, al forzar `t5` se apilan cinco marcos que esperan a sus predecesores. Con un millón de sumandos, serían un millón de marcos.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/08-evaluacion-estricta-y-perezosa.html#08-diagrama-5))

Este fenómeno, una **fuga de espacio** (*space leak*), es el que hizo famoso el `foldl` perezoso de Haskell frente a `foldl'`, su variante estricta. Los compiladores lo mitigan con **análisis de estrictez** (*strictness analysis*): si se puede demostrar que `f` siempre usa su argumento, evaluar antes es seguro y más barato. Y el programador puede forzar con `seq`. Otra forma de retener memoria es dejar una referencia a la cabeza de una lista infinita: `let primos = filter es_primo (desde 2)` memoriza **todas** las celdas que alguna vez se forzaron, así que una lista de primos recorrida durante horas ocupa memoria sin fin.

**Efectos.** El orden de evaluación pasa de ser el orden del texto a ser el orden de la demanda, y lo que pase en ese orden se vuelve difícil de saber. Con las referencias del [capítulo 12](https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html), esta pregunta tiene respuestas distintas:

```
let c = ref 0 in
let x = (c := !c + 1; 10) in
x + x
```

El resultado es 20 en las tres estrategias, pero el contador `c` no queda igual. Por valor, el efecto ocurre una vez y `!c` vale 1. Por nombre, `x` se evalúa dos veces y `!c` vale 2. Por necesidad, el efecto ocurre una vez, en el primer uso, y `!c` vale 1. Y si el cuerpo fuera `5` en lugar de `x + x`, por valor `!c` seguiría valiendo 1, pero por nombre y por necesidad valdría 0: el efecto nunca ocurriría. Con `imprimir` sería peor: las líneas saldrían en el orden en que los resultados se piden, no en el orden en que se escribieron.

Por eso los lenguajes perezosos con efectos los separan del cálculo puro. Haskell los lleva al tipo (las mónadas, que el capítulo 12 presenta en una sección): una acción de entrada y salida es un valor que **describe** un efecto, y el orden lo fija la estructura de la acción, no la evaluación. Esto también ocurre con los errores: si dos argumentos fallan, ¿cuál error se informa? En Haskell se dice que los errores son **imprecisos** y el programa puede informar cualquiera.

> **Un caso real.** El equipo de datos de una tienda en línea procesa cada noche el archivo de pedidos del día, con decenas de millones de líneas. El primer guion leía todo el archivo a una lista, filtraba y contaba: en cuanto el archivo creció, el servidor se quedaba sin memoria. La versión nueva encadena iteradores perezosos (leer una línea, descartar las que no interesan, contar) y solo tiene una línea en memoria a la vez. Es la lista infinita de Ceiba en pequeño: el consumidor decide cuánto se calcula, y el productor nunca construye de más. La contrapartida apareció en las pruebas: un contador de errores que se incrementaba como efecto secundario dentro del filtro dio resultados distintos según cuándo se consumía el flujo, y hubo que moverlo a un lugar explícito.

## Lenguajes estrictos con pereza opcional y lenguajes perezosos (Haskell)

Hay dos diseños, y los lenguajes reales se reparten entre ellos.

**Perezoso por defecto, estricto a pedido.** Haskell (cuyo primer informe es de 1990) y su antecesor Miranda (David Turner, 1985) son perezosos por necesidad. Todo argumento es un thunk, y se fuerza con `seq`, con patrones de exclamación (`!x`) o con funciones estrictas como `foldl'`. Su compilador, GHC, hace la mayor parte del trabajo de volver estricto lo que puede demostrar que es seguro. Se paga la complejidad de razonar sobre espacio y la imposibilidad de usar efectos libremente, y se gana composición: `take 10 (filter esPrimo [2..])` es el `primos.ceiba` perezoso, sin escribir `desde` ni `tomar`.

**Estricto por defecto, perezoso a pedido.** La mayoría de los lenguajes. OCaml tiene `lazy e`, que crea un thunk con memoria, y `Lazy.force`. Scheme tiene `delay` y `force`. Los lenguajes mainstream ofrecen la pereza donde más sirve, en las **secuencias**, con la misma idea de un productor que solo avanza cuando se le pide.

| Lenguaje | Cómo se escribe la pereza | Equivalente de `tomar 10 (filter es_primo (desde 2))` |  |  |
|---|---|---|---|---|
| Haskell | Por defecto | `take 10 (filter esPrimo [2..])` |  |  |
| OCaml | `lazy e`, `Lazy.force`, el módulo `Seq` | Un `Seq` infinito y `Seq.take` |  |  |
| Python | Generadores e iteradores | `islice(filter(es_primo, count(2)), 10)` |  |  |
| JavaScript y TypeScript | Funciones generadoras (`function*`) | Un generador `desde` y una `tomar` |  |  |
| Rust | Iteradores: los adaptadores no calculan hasta consumirse | `(2..).filter( | &n | es_primo(n)).take(10)` |
| Java | `Stream` (operaciones intermedias perezosas) | `Stream.iterate(2, n -> n + 1).filter(...).limit(10)` |  |  |

El detalle fino es **dónde** se fuerza. Si `tomar` pidiera el siguiente elemento antes de comprobar que ya tiene los suficientes, forzaría celdas de más. En la práctica de TypeScript de abajo mides esa diferencia: depende del orden de dos líneas.

### Práctica (en el navegador): Generadores en el *playground* de TypeScript

Abre https://www.typescriptlang.org/play, borra el contenido y pega este programa. Pulsa «Run» (arriba a la derecha) y abre la pestaña «Logs» para ver la salida.

```
function* desde(n: number): Generator<number> {
  while (true) {
    console.log("celda", n);
    yield n;
    n++;
  }
}
function esPrimo(n: number): boolean {
  for (let d = 2; d * d <= n; d++) if (n % d === 0) return false;
  return n >= 2;
}
function* filtrar<T>(p: (x: T) => boolean, xs: Iterable<T>): Generator<T> {
  for (const x of xs) if (p(x)) yield x;
}
function* tomar<T>(k: number, xs: Iterable<T>): Generator<T> {
  if (k === 0) return;
  for (const x of xs) {
    yield x;
    if (--k === 0) return;
  }
}
console.log([...tomar(10, filtrar(esPrimo, desde(2)))]);
```

1. Cuenta las líneas «celda n» que aparecen antes del arreglo.
2. Cambia las dos líneas del cuerpo de `tomar` por `if (k-- === 0) return;` seguido de `yield x;`, es decir, comprobar **después** de pedir el siguiente. Ejecuta de nuevo.

**Qué observar:** con el programa original salen 28 líneas «celda», de la 2 a la 29, igual que las 28 celdas de `desde` del laboratorio. Con la comprobación al revés salen 30: al pedir el siguiente después de haber juntado los diez, el filtro tuvo que buscar el próximo primo (31) y forzó las celdas 30 y 31. En Ceiba perezoso, `tomar` evita ese error porque pregunta `k == 0` antes de usar `xs`.

> **En la práctica.** **Dónde vive esto.** El compilador de Haskell, GHC, representa cada argumento diferido como un thunk que, una vez forzado, se reemplaza por un puntero a su valor, y aplica el análisis de estrictez para evitar thunks que sabe que se forzarán. En el resto de los lenguajes, los iteradores de Rust, los `Stream` de Java, `IEnumerable` de C#, las secuencias de Kotlin, las expresiones generadoras de Python y las transformaciones de Apache Spark son la misma estructura: un cálculo que no corre hasta que alguien consume. Las consultas de una base de datos funcionan igual: el plan solo se ejecuta cuando se piden filas.

## Ejercicios

**Ejercicio 8.1** ★☆☆. Para `let doble x = x + x in doble (doble 3)`, cuenta cuántas veces se evalúa el argumento `doble 3` y cuántas sumas se hacen en total, por valor, por nombre y por necesidad.

**Pista.** El argumento de la llamada externa es `doble 3`. Por nombre, ¿cuántas veces se evalúa el cuerpo `x + x`, y cuántas veces vuelve a evaluarse `doble 3`?

**Solución.** Por valor, `doble 3` se evalúa una vez al llamar (una suma, $3 + 3$) y luego `6 + 6` (otra suma): 1 evaluación del argumento y 2 sumas. Por nombre, `x + x` evalúa `doble 3` dos veces (una suma cada vez) y después suma: 2 evaluaciones del argumento y 3 sumas. Por necesidad, la segunda lectura reutiliza el 6: 1 evaluación y 2 sumas. Es el caso $n = 2$ de la proposición [Teorema 8.5](https://aaramirez.github.io/lenguajes-de-programacion/08-evaluacion-estricta-y-perezosa.html#c8-prop-doble) ($2^2 - 1 = 3$ sumas por nombre).

**Ejercicio 8.2** ★☆☆. Decide cuáles de las tres estrategias terminan en $(\lambda x.\,\lambda y.\,y)\,((\lambda z.\,z\,z)\,(\lambda z.\,z\,z))$ y qué devuelven las que terminan. Después cambia $(\lambda x.\,\lambda y.\,y)$ por $(\lambda x.\,x\,x\,x)$ y repite.

**Pista.** En el primer término, ¿usa la función su argumento? En el segundo, ¿qué pasa cuando $x$ se usa tres veces?

**Solución.** En el primero, por nombre y por necesidad el argumento se descarta y el resultado es $\lambda y.\,y$. Por valor se intenta evaluar $\Omega$ antes de llamar y no termina. En el segundo, la función usa $x$, así que el argumento se necesita y las tres estrategias hacen lo mismo: ninguna termina, porque $\Omega\,\Omega\,\Omega$ se reduce a sí mismo, sin fin. Es lo que anticipa el teorema [Teorema 8.3](https://aaramirez.github.io/lenguajes-de-programacion/08-evaluacion-estricta-y-perezosa.html#c8-teo-normalizacion): el orden normal solo termina si el término tiene forma normal, y este no la tiene.

**Ejercicio 8.3** ★★☆. ¿Qué hace `let rec x = x + 1 in x` en Ceiba perezoso (donde `let rec` admite cualquier expresión), por necesidad y por nombre? ¿Y en modo estricto?

**Pista.** Por necesidad, ¿en qué estado está el thunk de `x` cuando su propio cálculo vuelve a pedir `x`?

**Solución.** Por necesidad, el primer uso de `x` pone el thunk en «forzando» y evalúa `x + 1`, que pide `x` otra vez: el estado es «forzando» y el intérprete informa `Error: el valor depende de sí mismo (bucle)`. Por nombre no hay estado, y cada evaluación de `x` pide otra evaluación de `x`: no termina (se desborda la pila). En modo estricto, `let rec` solo liga funciones, así que el programa se rechaza con `Error: let rec solo admite una función a la derecha`.

**Ejercicio 8.4** ★★☆. Usa la proposición [Teorema 8.6](https://aaramirez.github.io/lenguajes-de-programacion/08-evaluacion-estricta-y-perezosa.html#c8-prop-celdas) para calcular cuántas celdas de `desde` fuerza `tomar 3 (filter par (desde 2))` y `tomar 2 (filter es_primo (desde 14))`. Compruébalo en el laboratorio cambiando el programa.

**Pista.** Busca el tercer número par $\ge 2$ y el segundo primo $\ge 14$; las celdas forzadas van desde el primer número hasta ese.

**Solución.** Los pares son 2, 4, 6: $m_3 = 6$, y se fuerzan las celdas 2 a 6, es decir 5 celdas. Los primos $\ge 14$ son 17 y 19: con `desde 14`, $m_2 = 19$ y se fuerzan las celdas 14 a 19, es decir 6. La proposición se enunció con `desde 2`, pero la prueba solo usa el punto de partida $a$, así que vale cambiando el primer número.

**Ejercicio 8.5** ★★★. Demuestra que, por necesidad, `fold` con el acumulador perezoso crea una cadena de $n$ thunks antes de forzar ninguno al recorrer una lista de $n$ elementos con `fold (fun a x -> a + x) 0`, y que la profundidad de forzado del resultado es $n$.

**Pista.** Por inducción en la longitud de la lista: ¿qué contiene el argumento `acc` en la llamada recursiva $j$-ésima?

**Solución.** Sea $t_0 = 0$ y $t_j$ el thunk que contiene `f acc (cabeza xs)` en la llamada $j$, con `acc` ligado a $t_{j-1}$: $t_j = t_{j-1} + x_j$. Para pasar de la llamada $j$ a la $j+1$, `fold` solo evalúa `es_vacia xs` (estricta) y `if`; el argumento `f acc (cabeza xs)` se pasa como thunk sin evaluar. Así, tras recorrer los $n$ elementos hay exactamente $t_1, \dots, t_n$ sin forzar, cada uno referido al anterior. Al forzar $t_n$, la suma pide $t_{n-1}$, que pide $t_{n-2}$, y así hasta $t_1$, que pide $t_0 = 0$ (un valor). Esos son $n$ forzados anidados antes de la primera suma que se completa: profundidad $n$. Por valor, cada $t_j$ se evalúa antes de la llamada siguiente y la profundidad máxima es constante.

**Ejercicio 8.6** ★★★. Muestra con un ejemplo que la pereza no garantiza terminar. Escribe en Ceiba perezoso una expresión `tomar k (filter p (desde 2))` que termine para $k = 3$ y no para $k = 4$, y explica por qué el consumidor no puede evitarlo.

**Pista.** Elige un predicado `p` que se cumpla solo para unos pocos números.

**Solución.** Con `p = fun n -> n < 5`, `tomar 3 (filter p (desde 2))` fuerza las celdas 2, 3 y 4 y da `[2, 3, 4]`. Con $k = 4$, el cuarto elemento exige que `filter` encuentre otro $n < 5$, pero busca para siempre en 5, 6, 7, … sin hallarlo: no hay una celda que entregar. La proposición [Teorema 8.6](https://aaramirez.github.io/lenguajes-de-programacion/08-evaluacion-estricta-y-perezosa.html#c8-prop-celdas) suponía que $p$ se cumple para infinitos números; aquí no, y no existe $m_4$. La pereza acorta lo que se calcula, no lo que se busca.

## La idea clave

Un argumento se puede evaluar antes de la llamada (por valor), en cada uso (por nombre) o en el primer uso y guardado (por necesidad). Las tres dan el mismo resultado cuando todas terminan, porque dos formas normales de un término son iguales (Church-Rosser); pero el orden normal, que es el de la pereza, termina siempre que algún orden termine, mientras el aplicativo puede perderse en un argumento que ni se iba a usar. Se implementa con **thunks**, clausuras sin parámetro con un estado que recuerda el valor, y eso permite estructuras infinitas: `desde 2` solo existe hasta donde el consumidor pide, y `tomar 10 (filter es_primo (desde 2))` fuerza exactamente 28 celdas. El precio es el espacio, porque un thunk retiene lo que apunta y puede encadenar $n$ cálculos pendientes, y el orden de los efectos, que pasa a depender de la demanda. La estrategia de evaluación cambia qué programas terminan, no lo que calculan los que terminan.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre el paso por nombre y el paso por necesidad?**
  Respuesta: Ambos retrasan la evaluación del argumento hasta que se usa. Por nombre, cada uso lo vuelve a evaluar. Por necesidad, el resultado del primer uso se guarda en el thunk y los demás usos lo reutilizan, de modo que se evalúa a lo más una vez.
- **¿Qué es un thunk y qué estados tiene?**
  Respuesta: Una clausura sin parámetro creada para retrasar un cálculo: guarda una expresión y su entorno. Está pendiente hasta el primer forzado, forzando mientras se evalúa y lista cuando guardó el valor. Si se fuerza en «forzando», hay un bucle.
- **¿Por qué `&&` y `if` son perezosos incluso en un lenguaje estricto?**
  Respuesta: Porque evalúan solo el operando o la rama que necesitan. No se pueden escribir como funciones comunes en un lenguaje estricto, porque una función evalúa todos sus argumentos antes de entrar.
- **¿Por qué el orden normal termina cuando el aplicativo no?**
  Respuesta: El orden normal sustituye los argumentos sin evaluarlos, así que un argumento que no se usa nunca se toca. El aplicativo los evalúa primero, y si ese argumento no termina, tampoco lo hace el programa. El teorema de normalización asegura que el orden normal encuentra la forma normal siempre que existe.
- **¿Cuántas celdas de `desde` fuerza `tomar 10 (filter es_primo (desde 2))`?**
  Respuesta: 28: las celdas del 2 al 29, porque 29 es el décimo primo. El thunk de la celda 30 queda sin forzar.
- **¿Por qué un acumulador perezoso puede producir una fuga de espacio?**
  Respuesta: Porque cada paso crea un thunk que apunta al acumulador anterior y nadie lo fuerza hasta el final. Se acumula una cadena de $n$ thunks, y forzar el último apila $n$ marcos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo decide el análisis de estrictez que `f` siempre usa su argumento, y qué tiene que ver con la interpretación abstracta?
   Pista: busca «strictness analysis abstract interpretation Mycroft».
2. ¿Qué es la reducción de grafos (*graph reduction*) y cómo se relaciona con la máquina STG (*Spineless Tagless G-machine*) de Haskell?
   Pista: busca «spineless tagless G-machine Peyton Jones».
3. ¿Qué diferencia hay entre el «tamiz de Turner» y el tamiz genuino de Eratóstenes, y por qué el primero es mucho más lento?
   Pista: busca «The Genuine Sieve of Eratosthenes O'Neill».
4. ¿Cómo se define formalmente la necesidad con un almacén de thunks, en una semántica operacional?
   Pista: busca «A natural semantics for lazy evaluation Launchbury».
5. ¿Qué es *call-by-push-value* y cómo reúne valor y nombre en un solo cálculo?
   Pista: busca «call-by-push-value Paul Blain Levy».

## Para saber más

### Para saber más

- [Evaluation strategy en Wikipedia](https://en.wikipedia.org/wiki/Evaluation_strategy) · el catálogo de estrategias, con paso por referencia, por compartición y por macro, en inglés
- [Lazy evaluation en el wiki de Haskell](https://wiki.haskell.org/Lazy_evaluation) · qué hace GHC con los thunks y las trampas del foldl, en inglés
- [Why Functional Programming Matters, de John Hughes](https://www.cs.kent.ac.uk/people/staff/dat/miranda/whyfp90.pdf) · el artículo clásico sobre la pereza como ganancia de modularidad, en inglés
- [Foldr, Foldl y Foldl' en el wiki de Haskell](https://wiki.haskell.org/Foldr_Foldl_Foldl%27) · la fuga de espacio del acumulador perezoso, con trazas de evaluación, en inglés
- [Programming Languages, de Krishnamurthi](https://plai.org/) · el libro libre «Programming Languages: Application and Interpretation», con intérpretes de distintas estrategias de evaluación, en inglés

---

# Sistemas de tipos: reglas y seguridad

*Hasta aquí Ceiba descubre sus errores de tipo cuando ya está ejecutando: `1 + true` explota a la mitad del programa. Este capítulo le agrega un verificador que lee el programa sin correrlo y lo rechaza si alguna operación va a recibir un valor que no entiende. La pregunta seria no es cómo programarlo, que es corto, sino por qué se puede confiar en él. La respuesta es un teorema con dos mitades, progreso y preservación, que aquí se demuestra completo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lenguajes-de-programacion/09-sistemas-de-tipos.html.

El material de Computación está en proceso de curado: puede tener errores.

## Qué es un error de tipo: el programa que se atasca

Una receta dice «suma 200 gramos de harina a 3 huevos». Cada palabra está bien escrita y la oración tiene la forma correcta, pero no significa nada: no se pueden sumar gramos con huevos. Un cocinero se detiene y pregunta; una máquina hace lo que su mecanismo permite.

En el [capítulo 3](https://aaramirez.github.io/lenguajes-de-programacion/03-primer-interprete.html) el intérprete de Ceiba ya se topó con eso. Al evaluar `1 + true` el evaluador pide el valor de cada operando, recibe un entero y un booleano, y no tiene regla para sumarlos: responde `Error de tipo: se esperaba int y llegó bool`. El error existe, pero llega **tarde**, cuando el programa ya corre, y solo en los caminos que recorre: si la suma mala estuviera en una rama que se ejecuta una vez al año, el defecto dormiría hasta entonces.

Para precisar qué le pasa a ese programa, conviene mirarlo con la semántica de paso pequeño (*small-step semantics*, del capítulo [7](https://aaramirez.github.io/lenguajes-de-programacion/07-semantica-formal.html)), que reescribe el programa un paso a la vez. Se parte de $(\mathbf{fun}\ (x : \mathsf{int}) \to x + 1)\ \mathsf{true}$. La regla de la aplicación sustituye $x$ por $\mathsf{true}$ y deja $\mathsf{true} + 1$. Y ahí no hay más: ninguna regla de la semántica dice cómo reducir una suma de un booleano y un entero, y el término tampoco es un valor, un resultado ya terminado. Un término así se llama **atascado** (*stuck*). Es la definición matemática de «error de tipo».

*Diagrama: **El programa que se atasca, y el verificador que lo evita.** Arriba, sin verificador: el programa `(fun (x : int) -> x + 1) true` da un paso con `P-App` y queda en `true + 1`, un término que no es un valor y al que ninguna regla reduce, marcado como atascado. Abajo, con verificador: el mismo texto pasa por una caja que calcula $\Gamma \vdash e : \tau$. Si no tipa, sale `Error de tipo: se esperaba int y llegó bool` y el programa nunca se ejecuta; si tipa, sigue hacia la ejecución y termina en un valor.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/09-sistemas-de-tipos.html#09-diagrama-1))

Cada lenguaje responde distinto a un atasco:

| Lenguaje | Qué pasa al mezclar tipos, por ejemplo `1 + "a"` | Cuándo lo detecta |
|---|---|---|
| C | convierte sin avisar (`1 + 'a'` suma 98), y con un *cast* mentiroso entra en comportamiento indefinido (*undefined behavior*) | casi nunca |
| JavaScript | convierte y sigue: `1 + "a"` da `"1a"` y `1 + true` da `2` | nunca falla: le da significado a todo |
| Python | `TypeError` | al ejecutar esa línea |
| Haskell, OCaml, Rust, Ceiba 0.5 | rechaza el programa | antes de ejecutar |

La tabla separa dos ideas que se confunden. Una es **cuándo** se revisan los tipos: antes de ejecutar, tipado **estático** (*static typing*), o durante, tipado **dinámico** (*dynamic typing*). La otra es si el lenguaje es **seguro** (*type safe*): si garantiza que ningún programa se queda en un estado sin significado. Python es dinámico y seguro; C es estático y no es seguro. «Fuerte» y «débil» no tienen definición precisa; la seguridad sí, y se demuestra.

La frase que resume el objetivo es de Robin Milner, de 1978: «los programas bien tipados no pueden salir mal» (*well-typed programs can't go wrong*). «Salir mal» es atascarse. Lo que sigue define «bien tipado», construye el verificador de Ceiba 0.5 y demuestra la frase en dos mitades: el **progreso** (*progress*), un programa bien tipado nunca se atasca, y la **preservación** (*preservation*), un paso de ejecución conserva el tipo.

## Juicios y reglas de tipado

Un **sistema de tipos** (*type system*) es una colección de reglas que decide qué programas están bien tipados. Su objeto central es el **juicio de tipado** (*typing judgment*):

$$
\Gamma \vdash e : \tau
$$

que se lee «en el contexto $\Gamma$, la expresión $e$ tiene el tipo $\tau$». El **contexto** (*typing context*) $\Gamma$ es una lista de pares $x : \tau$ que dice qué tipo tiene cada variable libre; $\Gamma, x : \tau$ agrega un par, y si $x$ ya estaba, el nuevo lo tapa, igual que el alcance estático del [capítulo 4](https://aaramirez.github.io/lenguajes-de-programacion/04-ligaduras-y-alcance.html). Es el análogo, para los tipos, del entorno $\rho$ de los valores: $\rho$ dice qué *vale* cada nombre y $\Gamma$ dice qué *tipo* tiene. Un programa es una expresión **cerrada**, sin variables libres, y está bien tipado si se deriva $\varnothing \vdash e : \tau$ para algún $\tau$.

Los tipos de Ceiba 0.5 son cuatro formas:

$$
\tau ::= \mathsf{int} \mid \mathsf{bool} \mid \tau\ \mathsf{list} \mid \tau \to \tau
$$

La flecha asocia a la derecha: $\mathsf{int} \to \mathsf{int} \to \mathsf{bool}$ es $\mathsf{int} \to (\mathsf{int} \to \mathsf{bool})$, la función que recibe un entero y devuelve una función, como la currificación del [capítulo 5](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html).

Las **reglas de tipado** (*typing rules*) tienen la misma forma que las reglas de la semántica de paso grande del capítulo 3: premisas arriba, conclusión abajo, nombre a un lado. Para la parte del lenguaje que ya conoces, son estas:

$$
\dfrac{}{\Gamma \vdash n : \mathsf{int}}\;\textsf{T-Num} \qquad \dfrac{}{\Gamma \vdash b : \mathsf{bool}}\;\textsf{T-Bool} \qquad \dfrac{x : \tau \in \Gamma}{\Gamma \vdash x : \tau}\;\textsf{T-Var} \qquad \dfrac{}{\Gamma \vdash \mathsf{error} : \tau}\;\textsf{T-Error}
$$

`T-Error` da a la constante $\mathsf{error}$ cualquier tipo: no la escribe el programador, aparece al ejecutar (se explica en la sección de seguridad) y hace falta para que las demostraciones la cubran.

$$
\dfrac{\Gamma \vdash e_1 : \tau_1 \qquad \Gamma \vdash e_2 : \tau_2 \qquad \oplus : \tau_1 \times \tau_2 \to \tau}{\Gamma \vdash e_1 \oplus e_2 : \tau}\;\textsf{T-Op}
$$

$$
\dfrac{\Gamma \vdash e_1 : \mathsf{bool} \qquad \Gamma \vdash e_2 : \tau \qquad \Gamma \vdash e_3 : \tau}{\Gamma \vdash \mathbf{if}\ e_1\ \mathbf{then}\ e_2\ \mathbf{else}\ e_3 : \tau}\;\textsf{T-If} \qquad \dfrac{\Gamma \vdash e_1 : \tau_1 \qquad \Gamma, x : \tau_1 \vdash e_2 : \tau_2}{\Gamma \vdash \mathbf{let}\ x = e_1\ \mathbf{in}\ e_2 : \tau_2}\;\textsf{T-Let}
$$

En `T-Op` el operador $\oplus$ trae su firma: $+, -, *, /, \%$ son $\mathsf{int} \times \mathsf{int} \to \mathsf{int}$; $<, \le, >, \ge$ son $\mathsf{int} \times \mathsf{int} \to \mathsf{bool}$; y $==$ y $\ne$, como en el [capítulo 3](https://aaramirez.github.io/lenguajes-de-programacion/03-primer-interprete.html), comparan dos valores **del mismo tipo**, $\mathsf{int}$ o $\mathsf{bool}$: $\mathsf{int} \times \mathsf{int} \to \mathsf{bool}$ y $\mathsf{bool} \times \mathsf{bool} \to \mathsf{bool}$. Así `true == false` tipa y `1 == true` no. Las dos ramas de un `if` deben tener **el mismo** tipo $\tau$, porque el tipo del `if` entero no puede depender de cuál rama se elija en tiempo de ejecución, que es justo lo que el verificador no sabe.

El `let` tipa $e_2$ en un contexto ampliado, y las funciones lo hacen igual. Aquí aparece la novedad de la versión 0.5: el parámetro **lleva su tipo escrito**.

$$
\dfrac{\Gamma, x : \tau_1 \vdash e : \tau_2}{\Gamma \vdash \mathbf{fun}\ (x : \tau_1) \to e : \tau_1 \to \tau_2}\;\textsf{T-Fun} \qquad \dfrac{\Gamma \vdash e_1 : \tau_1 \to \tau_2 \qquad \Gamma \vdash e_2 : \tau_1}{\Gamma \vdash e_1\ e_2 : \tau_2}\;\textsf{T-App}
$$

La aplicación exige que el argumento tenga justo el tipo que la función espera. La recursión necesita una regla que haga visible la función **dentro de su propio cuerpo**, con el tipo que se anunció:

$$
\dfrac{\Gamma, f : \tau_1 \to \tau_2,\ x : \tau_1 \vdash e_1 : \tau_2 \qquad \Gamma, f : \tau_1 \to \tau_2 \vdash e_2 : \tau}{\Gamma \vdash \mathbf{let\ rec}\ f\ (x : \tau_1) : \tau_2 = e_1\ \mathbf{in}\ e_2 : \tau}\;\textsf{T-LetRec}
$$

Por eso `let rec` pide anotar también el tipo de retorno $\tau_2$: el verificador necesita suponer el tipo de $f$ para revisar el cuerpo que lo usa, y esa suposición es la anotación. Las listas agregan cinco reglas, tan mecánicas como las anteriores:

$$
\dfrac{}{\Gamma \vdash ([] : \tau\ \mathsf{list}) : \tau\ \mathsf{list}}\;\textsf{T-Nil} \qquad \dfrac{\Gamma \vdash e_1 : \tau \qquad \Gamma \vdash e_2 : \tau\ \mathsf{list}}{\Gamma \vdash e_1 :: e_2 : \tau\ \mathsf{list}}\;\textsf{T-Cons}
$$

$$
\dfrac{\Gamma \vdash e : \tau\ \mathsf{list}}{\Gamma \vdash \mathtt{cabeza}\ e : \tau}\;\textsf{T-Cabeza} \qquad \dfrac{\Gamma \vdash e : \tau\ \mathsf{list}}{\Gamma \vdash \mathtt{cola}\ e : \tau\ \mathsf{list}}\;\textsf{T-Cola} \qquad \dfrac{\Gamma \vdash e : \tau\ \mathsf{list}}{\Gamma \vdash \mathtt{es\_vacia}\ e : \mathsf{bool}}\;\textsf{T-EsVacia}
$$

La lista vacía se escribe `([] : int list)`: sola, `[]` no dice de qué es la lista, y en esta versión el verificador no adivina. El literal `[1, 2, 3]` y el `x :: []` sí toman el tipo del primer elemento. Las primitivas `cabeza`, `cola` y `es_vacia` son formas especiales; que se puedan pasar como valores llega con el polimorfismo del [capítulo 10](https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html). Las operaciones `&&`, `||`, `not` y `-` unario son azúcar de `if` y de la resta (`a && b` es `if a then b else false`, `not a` es `if a then false else true`, `-a` es `0 - a`), y el núcleo de las demostraciones no las trae. El laboratorio, para mostrar derivaciones y ejecuciones más cortas, usa reglas derivadas equivalentes, atajos: `T-Not` y `T-Neg` al tipar, y `P-AndV`, `P-AndF`, `P-OrV`, `P-OrF`, `P-Not` y `P-Neg` al ejecutar; `&&` y `||` tipan con `T-Op` y firma $\mathsf{bool} \times \mathsf{bool} \to \mathsf{bool}$.

Una **derivación** (*derivation*) de tipos es un árbol de instancias de estas reglas que termina en un juicio. Se arma igual que las derivaciones del capítulo 3. Este es el árbol de $\mathbf{let}\ f = \mathbf{fun}\ (x : \mathsf{int}) \to x + 1\ \mathbf{in}\ f\ 2$:

*Diagrama: **Derivación de tipos de `let f = fun (x : int) -> x + 1 in f 2`.** La raíz, abajo, es `T-Let` y concluye `int`. Su premisa de la izquierda, con contexto vacío, es `T-Fun`: da a la función el tipo `int → int` a partir de `T-Op` sobre `x + 1`, cuyas hojas son `T-Var` y `T-Num`. Su premisa de la derecha, con $f : \mathsf{int} \to \mathsf{int}$ en el contexto, es `T-App` con las hojas `T-Var` y `T-Num`. Cada raya es una regla y su nombre queda a la derecha.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/09-sistemas-de-tipos.html#09-diagrama-2))

> **Laboratorio interactivo: El verificador de Ceiba 0.5: la derivación de tipos como árbol de reglas**
>
> Elige un programa o escribe el tuyo, con anotaciones. El árbol muestra una fila por regla, con su conclusión; pliega y despliega subárboles y sube o baja la profundidad. Con `primos.ceiba` anotado aparece un árbol de 80 reglas, contando esos atajos. Prueba los ejemplos que no tipan y mira la fila en rojo: es la regla que no pudo concluir. Después pulsa una fila para ver el contexto $\Gamma$ de ese punto y la regla completa.
>
> Cada fila es una regla de tipado aplicada; los hijos son sus premisas. En verde, las reglas que concluyeron; en rojo, la que no pudo. Pulsa una fila para ver su contexto Γ y la regla completa, y el signo + o − para plegar un subárbol. Las expresiones largas se acortan con «…».
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/09-sistemas-de-tipos.html#09-lab-1

## El cálculo lambda simplemente tipado y su verificador para Ceiba

Las reglas anteriores son un cálculo lambda con tipos. En 1940 Alonzo Church, el del [capítulo 6](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html), publicó una versión con tipos para esquivar las paradojas lógicas del cálculo sin tipos: el **cálculo lambda simplemente tipado** (*simply typed lambda calculus*, $\lambda^{\to}$). Sus términos son variables, abstracciones con el tipo del parámetro, $\lambda x{:}\tau.\,e$, y aplicaciones; sus tipos, unos tipos base y la flecha. Con `T-Var`, `T-Fun` y `T-App` está todo; Ceiba 0.5 le suma números, booleanos, `if`, `let`, listas y recursión.

La clave del diseño es que las reglas **siguen la sintaxis** (*syntax-directed*): cada forma de expresión tiene exactamente una regla cuya conclusión coincide con ella. Entonces el verificador no adivina qué regla usar: lee la expresión de las hojas a la raíz y calcula el tipo de cada nodo a partir del de sus hijos. La firma de la función, `tipar(e: Expr, gamma: Contexto): Tipo`, es la que anunciaba el intérprete de referencia, con `Fun`, `LetRec` y `Nil` ahora anotados:

```
type Tipo =
  | { t: "int" } | { t: "bool" } | { t: "unit" } | { t: "string" }
  | { t: "lista"; elem: Tipo } | { t: "fun"; dom: Tipo; cod: Tipo } | { t: "var"; nombre: string };
type Contexto = Map<string, Tipo>;            // Γ: nombre -> tipo
const INT: Tipo = { t: "int" }, BOOL: Tipo = { t: "bool" };
class ErrorDeTipo extends Error {}

function exige(esperado: Tipo, real: Tipo): void {
  if (!igual(esperado, real))
    throw new ErrorDeTipo(`Error de tipo: se esperaba ${mostrar(esperado)} y llegó ${mostrar(real)}`);
}

function tipar(e: Expr, g: Contexto): Tipo {
  switch (e.nodo) {
    case "Num": return INT;                                   // T-Num
    case "Var": {                                             // T-Var
      const t = g.get(e.nombre);
      if (!t) throw new ErrorDeTipo(`Error: variable no ligada: ${e.nombre}`);
      return t;
    }
    case "If": {                                              // T-If
      exige(BOOL, tipar(e.cond, g));
      const t = tipar(e.entonces, g);
      exige(t, tipar(e.sino, g));
      return t;
    }
    case "Fun": {                                             // T-Fun
      const t2 = tipar(e.cuerpo, new Map(g).set(e.param, e.tipoParam));
      return { t: "fun", dom: e.tipoParam, cod: t2 };
    }
    case "App": {                                             // T-App
      const tf = tipar(e.fn, g);
      if (tf.t !== "fun") throw new ErrorDeTipo(`Error de tipo: se esperaba una función y llegó ${mostrar(tf)}`);
      exige(tf.dom, tipar(e.arg, g));
      return tf.cod;
    }
    case "LetRec": {                                          // T-LetRec
      const g1 = new Map(g).set(e.nombre, { t: "fun", dom: e.tipoParam, cod: e.tipoRet });
      exige(e.tipoRet, tipar(e.valor, new Map(g1).set(e.param, e.tipoParam)));
      return tipar(e.cuerpo, g1);
    }
    // … Bool, Op, Let, Nil y Cons son iguales de cortos
  }
}
```

Cada `case` es una regla y cada `exige` una premisa. Con el programa del diagrama anterior devuelve `int`, y con `let f = fun (x : int) -> x + 1 in f true` lanza `Error de tipo: se esperaba int y llegó bool`, porque `T-App` no puede concluir. El árbol que dibuja el laboratorio es el árbol de llamadas de esta función.

Con anotaciones, `primos.ceiba` queda así en Ceiba 0.5:

```
-- primos.ceiba, versión 0.5 (con anotaciones)
let rec filter (p : int -> bool) (xs : int list) : int list =
  if es_vacia xs then ([] : int list)
  else if p (cabeza xs) then cabeza xs :: filter p (cola xs)
  else filter p (cola xs)

let rec rango (a : int) (b : int) : int list =
  if a > b then ([] : int list) else a :: rango (a + 1) b

let es_primo (n : int) =
  let rec sin_divisor (d : int) : bool =
    if d * d > n then true
    else if n % d == 0 then false
    else sin_divisor (d + 1)
  in n >= 2 && sin_divisor 2

filter es_primo (rango 1 30)
```

La anotación de varios parámetros es azúcar: `let rec filter (p : int -> bool) (xs : int list) : int list = …` es `let rec filter (p : int -> bool) : (int list -> int list) = fun (xs : int list) -> …`. El programa tiene tipo `int list`; el precio de 0.5 es que `filter` solo sirve para enteros, y ese dolor es el tema del capítulo 10.

Hay otra consecuencia. El término $\lambda x.\,x\,x$, que en el capítulo 6 construía $\Omega$, **no tiene tipo** aquí: para que $x\,x$ tipe haría falta $\tau = \tau \to \sigma$, y ningún tipo finito cumple eso. Tampoco tiene tipo el combinador $Y$. Sin $\Omega$ ni $Y$ no se escriben programas que no terminan, salvo con `let rec`, la pieza que se agregó a mano. Más abajo se ve que eso no es un detalle.

## Seguridad de tipos: progreso y preservación, con la demostración completa

Hay que decir primero a qué programas se les demuestra algo. Trabajamos con el **núcleo** de Ceiba 0.5: el que acabamos de tipar. Las expresiones, los valores y los marcos de la semántica son:

$$
\begin{array}{lcl} e & ::= & n \mid b \mid x \mid e \oplus e \mid \mathbf{if}\ e\ \mathbf{then}\ e\ \mathbf{else}\ e \mid \mathbf{let}\ x = e\ \mathbf{in}\ e \mid \mathbf{fun}\ (x : \tau) \to e \mid e\ e \\ & \mid & \mathbf{let\ rec}\ f\ (x : \tau) : \tau = e\ \mathbf{in}\ e \mid \mathsf{nil}[\tau] \mid e :: e \mid \mathtt{cabeza}\ e \mid \mathtt{cola}\ e \mid \mathtt{es\_vacia}\ e \mid \mathsf{error} \\[4pt] v & ::= & n \mid b \mid \mathbf{fun}\ (x : \tau) \to e \mid \mathsf{nil}[\tau] \mid v :: v \end{array}
$$

La constante $\mathsf{error}$ no se escribe en los programas: aparece al ejecutar, cuando una división por cero o `cabeza` de una lista vacía no tienen resultado. Es la forma de distinguir un **error controlado** (*controlled error*; el lenguaje sabe qué hacer: terminar con `error`) de un atasco (no sabe). Un programa bien tipado puede terminar en `error`; lo que no puede es atascarse. Por eso `T-Error` le da cualquier tipo: el programa sigue tipando aunque en algún punto su valor sea un `error`.

La semántica reduce de izquierda a derecha, con paso por valor. Un **marco** (*frame*) $F$ es un contexto con un hueco $\square$ en la posición que se evalúa primero:

$$
F ::= \square \oplus e \mid v \oplus \square \mid \mathbf{if}\ \square\ \mathbf{then}\ e\ \mathbf{else}\ e \mid \mathbf{let}\ x = \square\ \mathbf{in}\ e \mid \square\ e \mid v\ \square \mid \square :: e \mid v :: \square \mid \mathtt{cabeza}\ \square \mid \mathtt{cola}\ \square \mid \mathtt{es\_vacia}\ \square
$$

Son los mismos marcos `arg`, `fun`, `if`, `op-izq`, `op-der` y `let` que usa la máquina CEK (control, entorno y continuación) del capítulo 7. Las reglas de paso $e \to e'$ son:

$$
\dfrac{e \to e'}{F[e] \to F[e']}\;\textsf{P-Marco} \qquad \dfrac{}{F[\mathsf{error}] \to \mathsf{error}}\;\textsf{P-Error}
$$

$$
\dfrac{\oplus\,(c_1, c_2) = c}{c_1 \oplus c_2 \to c}\;\textsf{P-Op} \qquad \dfrac{}{n \mathbin{/} 0 \to \mathsf{error}\ \ \text{y}\ \ n \,\%\, 0 \to \mathsf{error}}\;\textsf{P-Div0}
$$

$$
\dfrac{}{\mathbf{if}\ \mathsf{true}\ \mathbf{then}\ e_2\ \mathbf{else}\ e_3 \to e_2}\;\textsf{P-IfV} \qquad \dfrac{}{\mathbf{if}\ \mathsf{false}\ \mathbf{then}\ e_2\ \mathbf{else}\ e_3 \to e_3}\;\textsf{P-IfF}
$$

$$
\dfrac{}{\mathbf{let}\ x = v\ \mathbf{in}\ e \to e[x := v]}\;\textsf{P-Let} \qquad \dfrac{}{(\mathbf{fun}\ (x : \tau) \to e)\ v \to e[x := v]}\;\textsf{P-App}
$$

$$
\dfrac{\mu = \mathbf{fun}\ (x : \tau_1) \to \mathbf{let\ rec}\ f\ (x : \tau_1) : \tau_2 = e_1\ \mathbf{in}\ e_1}{\mathbf{let\ rec}\ f\ (x : \tau_1) : \tau_2 = e_1\ \mathbf{in}\ e_2 \to e_2[f := \mu]}\;\textsf{P-LetRec}
$$

$$
\dfrac{}{\mathtt{cabeza}\ (v_1 :: v_2) \to v_1}\;\textsf{P-Cabeza} \qquad \dfrac{}{\mathtt{cola}\ (v_1 :: v_2) \to v_2}\;\textsf{P-Cola} \qquad \dfrac{}{\mathtt{es\_vacia}\ \mathsf{nil}[\tau] \to \mathsf{true}\ \ \text{y}\ \ \mathtt{es\_vacia}\ (v_1 :: v_2) \to \mathsf{false}}\;\textsf{P-EsVacia}
$$

$$
\dfrac{}{\mathtt{cabeza}\ \mathsf{nil}[\tau] \to \mathsf{error}}\;\textsf{P-Cabeza0} \qquad \dfrac{}{\mathtt{cola}\ \mathsf{nil}[\tau] \to \mathsf{error}}\;\textsf{P-Cola0}
$$

Aquí $c$ recorre las constantes, números y booleanos, y $\oplus(c_1, c_2) = c$ es la tabla de cada operador según su firma.

`P-LetRec` desenrolla la recursión una vez: $f$ se reemplaza por una función $\mu$ que, al aplicarse, vuelve a abrir el mismo `let rec`. Es la versión por sustitución del entorno circular del capítulo 5. Aquí solo se sustituyen valores **cerrados**, así que la sustitución no puede capturar variables. Los marcos con $v$ a la izquierda fijan el orden: de izquierda a derecha, y solo se mira un operando cuando el anterior ya es valor.

**Definición 9.1** (término atascado). Un término $e$ está **atascado** si no es un valor, no es $\mathsf{error}$ y no existe ningún $e'$ con $e \to e'$.

Como ejemplos, $\mathsf{true} + 1$, $3\ 4$ y $\mathbf{if}\ 1\ \mathbf{then}\ 2\ \mathbf{else}\ 3$ están atascados. El diagrama siguiente es el contrato que se va a demostrar:

*Diagrama: **Progreso y preservación.** Cuatro términos de `let f = fun (x : int) -> x + 1 in f 2` en fila, unidos por flechas de paso con `P-Let`, `P-App` y `P-Op`: el programa, `(fun (x : int) -> x + 1) 2`, `2 + 1` y el valor `3`. Debajo de cada uno, su tipo `int`: la preservación. De cada término que no es valor sale una flecha: el progreso. Abajo, una caja punteada con los términos atascados, a la que no llega ninguna flecha.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/09-sistemas-de-tipos.html#09-diagrama-3))

La demostración necesita cuatro lemas preparatorios: **inversión** (*inversion*), **formas canónicas** (*canonical forms*), **debilitamiento** (*weakening*) y **sustitución** (*substitution*). El diagrama dice qué usa qué:

*Diagrama: **Mapa de la demostración.** A la izquierda, cuatro lemas: inversión, formas canónicas, debilitamiento y sustitución. En el centro, progreso y preservación. A la derecha, el corolario de seguridad. Progreso usa inversión y formas canónicas; preservación usa inversión y sustitución, y sustitución usa debilitamiento.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/09-sistemas-de-tipos.html#09-diagrama-4))

Un contexto $\Gamma$ es una función de variables a tipos con dominio finito. Escribimos $\Gamma \subseteq \Gamma'$ si $\Gamma'$ da el mismo tipo que $\Gamma$ en todas las variables que $\Gamma$ define.

**Lema 9.2** (inversión). Si $\Gamma \vdash e : \tau$ y $e$ no es $\mathsf{error}$, entonces según la forma de $e$:

1. $e = n$ implica $\tau = \mathsf{int}$; $e = b$ implica $\tau = \mathsf{bool}$; $e = x$ implica $x : \tau \in \Gamma$.
2. $e = e_1 \oplus e_2$ implica que hay $\tau_1, \tau_2$ con $\oplus : \tau_1 \times \tau_2 \to \tau$, $\Gamma \vdash e_1 : \tau_1$ y $\Gamma \vdash e_2 : \tau_2$.
3. $e = \mathbf{if}\ e_1\ \mathbf{then}\ e_2\ \mathbf{else}\ e_3$ implica $\Gamma \vdash e_1 : \mathsf{bool}$, $\Gamma \vdash e_2 : \tau$ y $\Gamma \vdash e_3 : \tau$.
4. $e = \mathbf{let}\ x = e_1\ \mathbf{in}\ e_2$ implica que hay $\tau_1$ con $\Gamma \vdash e_1 : \tau_1$ y $\Gamma, x : \tau_1 \vdash e_2 : \tau$.
5. $e = \mathbf{fun}\ (x : \tau_1) \to e_1$ implica que hay $\tau_2$ con $\tau = \tau_1 \to \tau_2$ y $\Gamma, x : \tau_1 \vdash e_1 : \tau_2$.
6. $e = e_1\ e_2$ implica que hay $\tau_1$ con $\Gamma \vdash e_1 : \tau_1 \to \tau$ y $\Gamma \vdash e_2 : \tau_1$.
7. $e = \mathbf{let\ rec}\ f\ (x : \tau_1) : \tau_2 = e_1\ \mathbf{in}\ e_2$ implica $\Gamma, f : \tau_1 \to \tau_2, x : \tau_1 \vdash e_1 : \tau_2$ y $\Gamma, f : \tau_1 \to \tau_2 \vdash e_2 : \tau$.
8. $e = \mathsf{nil}[\tau']$ implica $\tau = \tau'\ \mathsf{list}$; $e = e_1 :: e_2$ implica $\tau = \tau'\ \mathsf{list}$ con $\Gamma \vdash e_1 : \tau'$ y $\Gamma \vdash e_2 : \tau'\ \mathsf{list}$.
9. $e = \mathtt{cabeza}\ e_1$ implica $\Gamma \vdash e_1 : \tau\ \mathsf{list}$; $e = \mathtt{cola}\ e_1$ implica $\tau = \tau'\ \mathsf{list}$ y $\Gamma \vdash e_1 : \tau'\ \mathsf{list}$; $e = \mathtt{es\_vacia}\ e_1$ implica $\tau = \mathsf{bool}$ y $\Gamma \vdash e_1 : \tau'\ \mathsf{list}$ para algún $\tau'$.

**Demostración · [Lema 9.2](https://aaramirez.github.io/lenguajes-de-programacion/09-sistemas-de-tipos.html#c9-lema-inversion).** Para cada forma sintáctica hay una sola regla de tipado cuya conclusión tiene esa forma (salvo $\mathsf{error}$, que se excluye). La última regla de cualquier derivación de $\Gamma \vdash e : \tau$ es por tanto esa regla, y sus premisas y su conclusión son exactamente lo que dice el enunciado. $\blacksquare$

∎

**Lema 9.3** (formas canónicas). Si $v$ es un valor y $\Gamma \vdash v : \tau$, entonces: si $\tau = \mathsf{int}$, $v$ es un número $n$; si $\tau = \mathsf{bool}$, $v$ es $\mathsf{true}$ o $\mathsf{false}$; si $\tau = \tau_1 \to \tau_2$, $v = \mathbf{fun}\ (x : \tau_1) \to e$ para algún $x$ y $e$; si $\tau = \tau'\ \mathsf{list}$, $v = \mathsf{nil}[\tau']$ o $v = v_1 :: v_2$.

**Demostración · [Lema 9.3](https://aaramirez.github.io/lenguajes-de-programacion/09-sistemas-de-tipos.html#c9-lema-canonicas).** Los valores son $n$, $b$, una función, $\mathsf{nil}[\tau']$ o $v_1 :: v_2$. Por el lema de inversión, $n$ solo tiene tipo $\mathsf{int}$, $b$ solo $\mathsf{bool}$, una función $\mathbf{fun}\ (x : \tau_1) \to e$ solo tipos de la forma $\tau_1 \to \tau_2$, y $\mathsf{nil}[\tau']$ y $v_1 :: v_2$ solo tipos de la forma $\tau'\ \mathsf{list}$. Leído al revés, es el enunciado. $\blacksquare$

∎

**Lema 9.4** (debilitamiento). Si $\Gamma \vdash e : \tau$ y $\Gamma \subseteq \Gamma'$, entonces $\Gamma' \vdash e : \tau$.

**Demostración · [Lema 9.4](https://aaramirez.github.io/lenguajes-de-programacion/09-sistemas-de-tipos.html#c9-lema-debil).** Por inducción sobre la derivación. En `T-Var`, $\Gamma'$ da a $x$ el mismo tipo que $\Gamma$. En las reglas sin ligadores se aplica la hipótesis de inducción a cada premisa, con el mismo $\Gamma'$, y se rearma con la misma regla. En las reglas con ligadores, si $\Gamma \subseteq \Gamma'$ entonces $\Gamma, x : \tau_1 \subseteq \Gamma', x : \tau_1$ (y lo mismo con $f$ y $x$): se aplica la hipótesis con ese contexto y se rearma. $\blacksquare$

∎

**Lema 9.5** (sustitución). Si $\Gamma, x : \sigma \vdash e : \tau$ y $\varnothing \vdash v : \sigma$ con $v$ cerrado, entonces $\Gamma \vdash e[x := v] : \tau$.

**Demostración · [Lema 9.5](https://aaramirez.github.io/lenguajes-de-programacion/09-sistemas-de-tipos.html#c9-lema-sust).** Por inducción sobre la derivación de $\Gamma, x : \sigma \vdash e : \tau$, con un caso por regla.

*`T-Var`.* Si $e = y$ con $y \ne x$, entonces $e[x := v] = y$ y $y : \tau \in \Gamma$: la misma regla concluye. Si $e = x$, entonces $\tau = \sigma$ y $e[x := v] = v$. Como $\varnothing \vdash v : \sigma$ y $\varnothing \subseteq \Gamma$, el lema de debilitamiento da $\Gamma \vdash v : \sigma$.

*`T-Fun`.* $e = \mathbf{fun}\ (y : \tau_1) \to e_1$ y $\tau = \tau_1 \to \tau_2$ con $\Gamma, x : \sigma, y : \tau_1 \vdash e_1 : \tau_2$. Si $y = x$, la sustitución no entra al cuerpo, $e[x := v] = e$, y como $(\Gamma, x : \sigma), x : \tau_1$ y $\Gamma, x : \tau_1$ son la misma función, $\Gamma \vdash e : \tau$ vale por la misma derivación. Si $y \ne x$, los contextos $(\Gamma, x : \sigma), y : \tau_1$ y $(\Gamma, y : \tau_1), x : \sigma$ son la misma función. La hipótesis de inducción da $\Gamma, y : \tau_1 \vdash e_1[x := v] : \tau_2$, y `T-Fun` concluye $\Gamma \vdash \mathbf{fun}\ (y : \tau_1) \to e_1[x := v] : \tau_1 \to \tau_2$. No hay captura de $y$ porque $v$ es cerrado.

*`T-Let`.* Para $e = \mathbf{let}\ y = e_1\ \mathbf{in}\ e_2$, la hipótesis se aplica a $e_1$ en $\Gamma$; para $e_2$, igual que en `T-Fun`: si $y = x$ la sustitución no entra a $e_2$, y si $y \ne x$ se permutan $x$ e $y$.

*`T-LetRec`.* Igual que `T-Let`, con los ligadores $f$ y $y$: cada uno que coincida con $x$ tapa la sustitución, y los demás se permutan con $x : \sigma$.

*El resto.* En `T-Num`, `T-Bool` y `T-Nil` no hay nada que sustituir. En `T-Op`, `T-If`, `T-App`, `T-Cons`, `T-Cabeza`, `T-Cola` y `T-EsVacia` se aplica la hipótesis de inducción a cada premisa, que usan el mismo contexto $\Gamma, x : \sigma$, y se rearma con la misma regla. $\blacksquare$

∎

Con estos cuatro lemas se demuestran los teoremas. Para el progreso, la observación clave es esta: en una expresión, algunas subexpresiones se evalúan antes que el resto, las que están en el hueco de un marco. Si alguna de ellas **no es un valor**, la expresión entera avanza.

**Teorema 9.6** (progreso). Si $\varnothing \vdash e : \tau$, entonces $e$ es un valor, o $e = \mathsf{error}$, o existe $e'$ con $e \to e'$.

**Demostración · [Teorema 9.6](https://aaramirez.github.io/lenguajes-de-programacion/09-sistemas-de-tipos.html#c9-teo-progreso).** Por inducción sobre la derivación de $\varnothing \vdash e : \tau$. Un caso común a todas las reglas con subexpresiones que se evalúan: sean $e_1, \dots, e_k$ esas subexpresiones, en el orden de los marcos (de izquierda a derecha). Por hipótesis de inducción cada una es un valor, es $\mathsf{error}$ o da un paso. Si alguna **no** es un valor, tomamos la primera que no lo es, $e_i$; todas las anteriores son valores, así que existe un marco $F$ con $e = F[e_i]$. Si $e_i = \mathsf{error}$, `P-Error` da $e \to \mathsf{error}$. Si $e_i \to e_i'$, `P-Marco` da $e \to F[e_i']$. En los dos casos $e$ avanza. Resta el caso en que **todas son valores**.

*`T-Num`, `T-Bool`, `T-Fun`, `T-Nil`.* $e$ es un valor.

*`T-Var`.* Imposible: $\varnothing$ no tiene variables.

*`T-Op`.* $e = e_1 \oplus e_2$ con $\varnothing \vdash e_1 : \tau_1$, $\varnothing \vdash e_2 : \tau_2$ y $\oplus : \tau_1 \times \tau_2 \to \tau$. Si falla el caso común, $e$ avanza. Si $e_1$ y $e_2$ son valores, en todas las firmas $\tau_1 = \tau_2$ y ese tipo es $\mathsf{int}$ o $\mathsf{bool}$ (este último solo para $==$ y $\ne$). El lema de formas canónicas da $e_1 = c_1$ y $e_2 = c_2$, números en el primer caso y booleanos en el segundo. Si $\oplus$ es $/$ o $\%$ y $c_2 = 0$, `P-Div0` da $e \to \mathsf{error}$; en otro caso `P-Op` da el resultado.

*`T-If`.* La única subexpresión que se evalúa es $e_1$. Si es un valor y $\varnothing \vdash e_1 : \mathsf{bool}$, es $\mathsf{true}$ o $\mathsf{false}$ (formas canónicas), y `P-IfV` o `P-IfF` aplican.

*`T-Let`.* La que se evalúa es $e_1$. Si es un valor, `P-Let` aplica.

*`T-App`.* Se evalúan $e_1$ y luego $e_2$. Si ambos son valores, como $\varnothing \vdash e_1 : \tau_1 \to \tau_2$, las formas canónicas dan $e_1 = \mathbf{fun}\ (x : \tau_1) \to e_0$, y `P-App` aplica.

*`T-LetRec`.* `P-LetRec` aplica siempre: no hace falta mirar nada.

*`T-Cons`.* Se evalúan $e_1$ y $e_2$. Si ambos son valores, $e_1 :: e_2$ es un valor.

*`T-Cabeza`, `T-Cola`, `T-EsVacia`.* La que se evalúa es $e_1$ con $\varnothing \vdash e_1 : \tau\ \mathsf{list}$. Si es un valor, es $\mathsf{nil}[\tau]$ o $v_1 :: v_2$ (formas canónicas), y la regla correspondiente de listas aplica; para `cabeza nil` y `cola nil` la que aplica da $\mathsf{error}$.

*`T-Error`.* $e = \mathsf{error}$. $\blacksquare$

∎

**Teorema 9.7** (preservación). Si $\varnothing \vdash e : \tau$ y $e \to e'$, entonces $\varnothing \vdash e' : \tau$.

**Demostración · [Teorema 9.7](https://aaramirez.github.io/lenguajes-de-programacion/09-sistemas-de-tipos.html#c9-teo-preservacion).** Por inducción sobre la derivación de $e \to e'$, un caso por regla de paso.

*`P-Marco`.* $e = F[e_1]$, $e' = F[e_1']$ y $e_1 \to e_1'$. Por inversión según la forma del marco, $e_1$ tiene un tipo $\sigma$ con $\varnothing \vdash e_1 : \sigma$, en el **mismo contexto vacío**, porque el hueco de un marco nunca está bajo un ligador. La hipótesis de inducción da $\varnothing \vdash e_1' : \sigma$. Las demás premisas de la regla de tipado de $F[e_1]$ no cambian, así que la misma regla concluye $\varnothing \vdash F[e_1'] : \tau$.

*`P-Error`, `P-Div0`, `P-Cabeza0` y `P-Cola0`.* $e' = \mathsf{error}$ y `T-Error` le da cualquier tipo, en particular $\tau$.

*`P-Op`.* $e = c_1 \oplus c_2$ y, por inversión, $\oplus : \tau_1 \times \tau_2 \to \tau$ con $\tau$ el tipo que la firma da al resultado. Si $\oplus$ es aritmético, $\tau = \mathsf{int}$ y el resultado es un número; si es una comparación o una igualdad, $\tau = \mathsf{bool}$ y el resultado es un booleano. `T-Num` o `T-Bool` concluyen.

*`P-IfV`, `P-IfF`.* Por inversión $\varnothing \vdash e_2 : \tau$ y $\varnothing \vdash e_3 : \tau$: la rama elegida tiene el tipo del `if`. Aquí se ve por qué `T-If` exige el mismo $\tau$ en las dos ramas.

*`P-Let`.* $e = \mathbf{let}\ x = v\ \mathbf{in}\ e_2$. Por inversión, $\varnothing \vdash v : \tau_1$ y $x : \tau_1 \vdash e_2 : \tau$. Como $v$ es cerrado, el lema de sustitución con $\Gamma = \varnothing$ da $\varnothing \vdash e_2[x := v] : \tau$.

*`P-App`.* $e = (\mathbf{fun}\ (x : \tau_1) \to e_0)\ v$. Por inversión de la aplicación, $\varnothing \vdash \mathbf{fun}\ (x : \tau_1) \to e_0 : \tau_1' \to \tau$ y $\varnothing \vdash v : \tau_1'$; por inversión de la función, $\tau_1' = \tau_1$ y $x : \tau_1 \vdash e_0 : \tau$. El lema de sustitución da $\varnothing \vdash e_0[x := v] : \tau$.

*`P-LetRec`.* $e = \mathbf{let\ rec}\ f\ (x : \tau_1) : \tau_2 = e_1\ \mathbf{in}\ e_2$. Por inversión, (a) $f : \tau_1 \to \tau_2, x : \tau_1 \vdash e_1 : \tau_2$ y (b) $f : \tau_1 \to \tau_2 \vdash e_2 : \tau$. Suponemos, como siempre, que $f$ y $x$ son nombres distintos. Hay que ver que $\mu = \mathbf{fun}\ (x : \tau_1) \to \mathbf{let\ rec}\ f\ (x : \tau_1) : \tau_2 = e_1\ \mathbf{in}\ e_1$ es cerrado y tiene tipo $\tau_1 \to \tau_2$. Para `T-Fun` hace falta $x : \tau_1 \vdash \mathbf{let\ rec}\ f\ (x : \tau_1) : \tau_2 = e_1\ \mathbf{in}\ e_1 : \tau_2$; la regla `T-LetRec` pide dos premisas, en el contexto $x : \tau_1$: $f : \tau_1 \to \tau_2, x : \tau_1 \vdash e_1 : \tau_2$ (es (a), con $x$ repetido, que no cambia el contexto) y $x : \tau_1, f : \tau_1 \to \tau_2 \vdash e_1 : \tau_2$ (es (a) también, con el mismo contexto en otro orden). Entonces $\varnothing \vdash \mu : \tau_1 \to \tau_2$. El lema de sustitución aplicado a (b) con $v = \mu$ da $\varnothing \vdash e_2[f := \mu] : \tau$.

*`P-Cabeza`, `P-Cola`.* Por inversión, $\varnothing \vdash v_1 :: v_2 : \tau'\ \mathsf{list}$ da $\varnothing \vdash v_1 : \tau'$ y $\varnothing \vdash v_2 : \tau'\ \mathsf{list}$, que son los tipos de `cabeza` y de `cola`. En `P-Cabeza` con $\tau = \tau'$ y en `P-Cola` con $\tau = \tau'\ \mathsf{list}$.

*`P-EsVacia`.* El resultado es un booleano, y el tipo de `es_vacia` es $\mathsf{bool}$. $\blacksquare$

∎

**Corolario 9.8** (seguridad de tipos). Si $\varnothing \vdash e : \tau$ y $e \to^* e'$, entonces $e'$ no está atascado.

**Demostración · [Corolario 9.8](https://aaramirez.github.io/lenguajes-de-programacion/09-sistemas-de-tipos.html#c9-cor-seguridad).** Se demuestra, por inducción sobre el número de pasos de $e \to^* e'$, la afirmación «$e'$ tiene tipo $\tau$ y no está atascado». Con cero pasos, $e' = e$: tiene tipo $\tau$ por hipótesis, y el progreso da que es un valor, $\mathsf{error}$ o da un paso, es decir, no está atascado. Si $e \to^* e'' \to e'$, la hipótesis de inducción dice que $\varnothing \vdash e'' : \tau$. La preservación aplicada al paso $e'' \to e'$ da $\varnothing \vdash e' : \tau$, y el progreso aplicado a $e'$ da que no está atascado. $\blacksquare$

∎

Ninguna mitad basta sola: sin preservación, un paso podría llevar a un término sin tipo; sin progreso, uno con tipo podría no tener paso. La técnica de «progreso más preservación» es de Wright y Felleisen (1994) y es el método estándar para demostrar la seguridad de los lenguajes.

> **Laboratorio interactivo: Ejecutar sin verificador: en qué paso se atasca un programa mal tipado**
>
> Elige un programa. Con el verificador desactivado, el laboratorio lo ejecuta por sustitución, un paso a la vez, y marca en la tira cuáles términos conservan el tipo del programa. Con `let f = fun (x : int) -> x + 1 in f true` el programa llega a `true + 1` en dos pasos y se atasca. Cambia a un programa bien tipado, por ejemplo `primos.ceiba`, y mira que los 1.000 términos (999 pasos) siguen teniendo tipo `int list`. Los ejemplos de división por cero y de `cabeza` de una lista vacía terminan en `error`, que no es un atasco.
>
> Cada celda de la tira es un término de la ejecución (la semántica de paso pequeño por sustitución). Verde: el término tiene el mismo tipo que el programa, que es lo que promete la preservación. Rojo: el término atascado, que ya no tiene tipo ni regla. Con el verificador activado, un programa mal tipado ni siquiera empieza. Pruébalo con el cuarto ejemplo: lo rechaza el verificador aunque la rama mala no se ejecute nunca.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/09-sistemas-de-tipos.html#09-lab-2

## Lo que se gana y lo que se pierde

La seguridad dice que lo que el verificador acepta no se atasca. La pregunta inversa es si acepta **todo** lo que no se atasca. No. El programa `if true then 1 else 1 + true` nunca se atasca: la condición es `true`, y la rama mala no se ejecuta. Pero `T-If` exige dos ramas con el mismo tipo, y `1 + true` no tiene tipo, así que el verificador lo rechaza: no ejecuta nada y no sabe cuál rama se elegirá.

*Diagrama: **Lo que el verificador acepta y lo que no se atasca.** Tres rectángulos anidados. El más grande son todos los programas; fuera del siguiente quedan `1 + true` y `3 4`, que se atascan. El del medio son los programas que no se atascan nunca. Dentro de él, el verde: los programas que el verificador acepta, como `1 + 2`, `fun (x : int) -> x + 1` y el factorial. Entre el verde y el medio queda `if true then 1 else 1 + true`: no se atasca y el verificador lo rechaza. A la derecha, el teorema de Rice dice que ningún verificador puede ocupar exactamente el rectángulo del medio.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/09-sistemas-de-tipos.html#09-diagrama-5))

Esa distancia no es un defecto de `T-If`, sino un hecho matemático. «No se atasca» es una propiedad de **lo que hace** el programa, no de cómo está escrito: una propiedad semántica no trivial (algunos programas la cumplen y otros no). El **teorema de Rice** (*Rice's theorem*, 1953, [Teoría de la computación, capítulo 9](https://aaramirez.github.io/teoria-de-la-computacion/09-indecidibilidad.html)) dice que ninguna propiedad semántica no trivial de los programas es decidible. La reducción desde el problema de la parada es corta: dada una máquina $M$, el programa `if M termina then 1 + true else 0` (donde «`M termina`» ejecuta $M$ y devuelve `true` si para) se atasca si y solo si $M$ para, porque si no para el programa simplemente no termina. Un verificador exacto de «no se atasca» decidiría la parada. Entonces no hay un verificador que acepte exactamente los programas que no se atascan y siempre termine. Un verificador seguro y decidible tiene que dejar fuera programas buenos. Es lo que se pierde, y no hay forma de evitarlo: solo se mueve la frontera, con reglas más complicadas o anotaciones más pesadas.

Lo que se gana: los errores aparecen al escribir y no en producción; el tipo de `es_primo` es documentación que no miente; refactorizar tiene red, porque el verificador lista cada sitio que se rompe; y el compilador puede omitir comprobaciones en ejecución.

Los lenguajes reales negocian esa frontera. TypeScript deja `any`, que apaga el verificador en un punto; el **tipado gradual** (*gradual typing*, Siek y Taha, 2006) formaliza esa mezcla. Rust ofrece `unsafe`, y Python, anotaciones opcionales con verificadores externos, como mypy.

### Práctica (en la terminal): Un verificador de tipos externo para Python: errores antes de ejecutar

Vas a revisar un programa de Python con anotaciones usando mypy, un verificador de tipos estático, y después a ejecutarlo. Necesitas Python 3 y conexión para instalar mypy una vez.

```
# Windows (PowerShell)
python -m venv tipos
tipos\Scripts\python -m pip install mypy

# macOS y Linux
python3 -m venv tipos
tipos/bin/python -m pip install mypy
```

1. Guarda este programa como `ejemplo_tipos.py`:

```
def siguiente(n: int) -> int:
    return n + 1

def clasifica(n: int) -> int:
    return n if n > 0 else "negativo"

print(siguiente(3))
print(clasifica(5))
print(siguiente("a"))
```

2. Revísalo sin ejecutarlo:

```
# Windows (PowerShell)
tipos\Scripts\python -m mypy ejemplo_tipos.py

# macOS y Linux
tipos/bin/python -m mypy ejemplo_tipos.py
```

3. Ahora ejecútalo:

```
# Windows (PowerShell)
tipos\Scripts\python ejemplo_tipos.py

# macOS y Linux
tipos/bin/python ejemplo_tipos.py
```

**Qué observar:** mypy reporta dos errores sin correr nada: en la línea 5 (`Incompatible return value type (got "int | str", expected "int")`) y en la línea 9 (`Argument 1 to "siguiente" has incompatible type "str"; expected "int"`). Al ejecutar, `siguiente(3)` imprime 4 y `clasifica(5)` imprime 5: la línea 5 es un error para mypy pero no falla con el 5, igual que `if true then 1 else 1 + true` en Ceiba. Solo la última línea explota, con un `TypeError`: Python detecta el error tarde, mypy lo detectó temprano.

## Normalización fuerte y la correspondencia de Curry-Howard

Todo lo anterior habla de atascarse. Hay una segunda propiedad, que no es de Ceiba 0.5 pero sí de su núcleo sin `let rec`: **todo programa bien tipado termina**. Es el teorema de **normalización fuerte** (*strong normalization*). Lo demostró William Tait en 1967 para el cálculo lambda simplemente tipado.

**Teorema 9.9** (de normalización fuerte, Tait (1967)). En el cálculo lambda simplemente tipado, sin `let rec`, si $\varnothing \vdash e : \tau$, entonces toda secuencia de reducciones $e \to e_1 \to e_2 \to \cdots$ es finita.

La demostración no es una inducción directa, porque tipar $e_1\ e_2$ no dice nada sobre $e_1[x := e_2]$ después de la sustitución. El truco de Tait es fortalecer la hipótesis con una **relación lógica** (*logical relation*), un predicado $R_\tau$ definido por inducción sobre el tipo: $R_{\mathsf{int}}(e)$ es «$e$ termina», y $R_{\tau_1 \to \tau_2}(e)$ es «$e$ termina y, para todo $e_1$ con $R_{\tau_1}(e_1)$, vale $R_{\tau_2}(e\ e_1)$». Todo término con $R_\tau$ termina, y todo término bien tipado cumple $R$. Pierce la desarrolla en el capítulo 12 de su libro; aquí solo se esboza.

La consecuencia: en $\lambda^{\to}$ no se puede escribir $\Omega$ ni $Y$, y todos los programas terminan. El costo: tampoco se puede escribir un programa que busque sin cota. Por eso Ceiba agrega `let rec` como pieza primitiva: con `T-LetRec` se tipa `let rec bucle (n : int) : int = bucle n in bucle 0`, que tiene tipo `int` y no termina. Se pierde la terminación y se conserva la seguridad, que es lo que se demostró. Es una decisión de diseño: **terminar siempre** o **poder expresar todo**.

Queda una observación que cierra el capítulo con un puente. Mira de nuevo la derivación de tipos de `fun (x : A) -> fun (y : B) -> x`:

*Diagrama: **Curry-Howard.** A la izquierda, la derivación de tipos de `fun (x : A) -> fun (y : B) -> x`: dos veces `T-Fun` y una `T-Var`, y el tipo $A \to B \to A$. A la derecha, la demostración en deducción natural de la proposición $A \to B \to A$: dos veces la introducción de la implicación y una hipótesis. Los dos árboles tienen la misma forma. Abajo, la tabla de correspondencias: tipo con proposición, programa con demostración, función con implicación, aplicación con modus ponens, ejecutar un paso con simplificar la demostración, tipo sin habitantes con proposición falsa.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/09-sistemas-de-tipos.html#09-diagrama-6))

Las dos columnas son el mismo árbol. Es la **correspondencia de Curry-Howard** (*Curry-Howard correspondence*): Haskell Curry (1934) y William Howard (1969, publicado en 1980) la precisaron para la deducción natural. Cada tipo es una proposición y cada programa de ese tipo es una demostración de ella; la flecha $\to$ es la implicación; aplicar una función es el modus ponens; ejecutar el programa es simplificar la demostración. La normalización fuerte de $\lambda^{\to}$ dice entonces que las demostraciones se pueden simplificar siempre hasta una forma normal, base de la consistencia de la lógica. Las reglas de tipado de este capítulo son, símbolo por símbolo, las reglas de la [deducción natural](https://aaramirez.github.io/logica-simbolica/03-deduccion-natural.html), y los tipos que dependen de valores son el mundo de Lean y de Coq: [Lógica simbólica, capítulo 13](https://aaramirez.github.io/logica-simbolica/13-asistentes-de-demostracion.html) los usa para escribir programas que son demostraciones verificadas.

> **Un caso real.** Un banco mediano de la región migró una herramienta interna de un lenguaje dinámico a uno con tipos verificados. El verificador señaló decenas de funciones que mezclaban montos en enteros con montos en texto. Ninguna había fallado todavía: estaban en ramas casi nunca ejecutadas, que ninguna prueba habría recorrido, y las encontró leyendo el código, como `T-App` encuentra `f true`.

> **En la práctica.** **Dónde vive esto.** TypeScript, Rust, OCaml y Haskell tienen un verificador que es, en lo esencial, el de este capítulo. La seguridad de tipos se ha demostrado para Standard ML (mecanizada por Lee, Crary y Harper en 2007) y para modelos de Rust como RustBelt. TypeScript, en cambio, no es seguro a propósito, para ser compatible con JavaScript (ver [TypeScript, capítulo 4](https://aaramirez.github.io/typescript/04-tipado-estructural.html)). El compilador de Ceiba se estudia en [Compiladores](https://aaramirez.github.io/compiladores/temario.html).

## Ejercicios

**Ejercicio 9.1** ★☆☆. Escribe la derivación de tipos de `let doble = fun (x : int) -> x + x in doble 21` y di cuántas reglas usa.

**Pista.** Es parecida al árbol del diagrama 2. Cuenta una regla por nodo del árbol, hojas incluidas.

**Solución.** La raíz es `T-Let` con tipo `int`. Su primera premisa, `T-Fun`, usa `T-Op` con dos hojas `T-Var` (con $x : \mathsf{int}$) y concluye $\mathsf{int} \to \mathsf{int}$. Su segunda premisa, con $\mathtt{doble} : \mathsf{int} \to \mathsf{int}$, es `T-App` con una hoja `T-Var` y una `T-Num`. Son 8 reglas: `T-Let`, `T-Fun`, `T-Op`, dos `T-Var` (las dos de $x$), `T-App` y las hojas `T-Var` (de `doble`) y `T-Num`.

**Ejercicio 9.2** ★☆☆. Para cada programa, di si tipa y, si no, qué regla falla y con qué mensaje: (a) `if 1 < 2 then 3 else 4`; (b) `fun (x : bool) -> x + 1`; (c) `[1, 2] :: ([] : int list)`.

**Pista.** En (c), la cabeza de un `::` debe ser un elemento y la cola, una lista de **esos** elementos.

**Solución.** (a) Tipa: `1 < 2` es `bool`, las ramas son `int`, el `if` es `int`. (b) No tipa: `T-Op` espera `int` en el operando izquierdo y $x : \mathsf{bool}$; el mensaje es `Error de tipo: se esperaba int y llegó bool`. (c) No tipa: la cabeza `[1, 2]` es `int list`, así que la cola debería ser `int list list`; `T-Cons` falla con `Error de tipo: se esperaba int list list y llegó int list`.

**Ejercicio 9.3** ★★☆. Cambia `T-If` por una regla que permite ramas con tipos distintos: $\Gamma \vdash e_1 : \mathsf{bool}$, $\Gamma \vdash e_2 : \tau_2$ y $\Gamma \vdash e_3 : \tau_3$ dan $\Gamma \vdash \mathbf{if}\ e_1\ \mathbf{then}\ e_2\ \mathbf{else}\ e_3 : \tau_2$. Demuestra que la preservación deja de valer.

**Pista.** Busca un `if` cuya condición sea `false` y cuyas ramas tengan tipos distintos.

**Solución.** Con la regla cambiada, $\mathbf{if}\ \mathsf{false}\ \mathbf{then}\ 1\ \mathbf{else}\ \mathsf{true}$ tiene tipo $\mathsf{int}$, pero `P-IfF` lo reduce a $\mathsf{true}$, de tipo $\mathsf{bool}$. Se rompe el caso `P-IfF`, que usaba que la rama elegida tenía el tipo $\tau$ del `if`.

**Ejercicio 9.4** ★★☆. Quita de la semántica la regla `P-IfF`, pero deja `T-If` como estaba. Demuestra que el progreso deja de valer, y di en qué caso de la demostración se rompe.

**Pista.** Mira el caso `T-If` de la demostración de progreso.

**Solución.** El término $\mathbf{if}\ \mathsf{false}\ \mathbf{then}\ 1\ \mathbf{else}\ 2$ tiene tipo $\mathsf{int}$ y, sin `P-IfF`, no es un valor, no es $\mathsf{error}$ y no da ningún paso: está atascado. En el caso `T-If` de la demostración, las formas canónicas dan $\mathsf{true}$ o $\mathsf{false}$, y el caso de $\mathsf{false}$ queda sin regla que lo cubra.

**Ejercicio 9.5** ★★☆. Demuestra la **unicidad de tipos**: si $\Gamma \vdash e : \tau$ y $\Gamma \vdash e : \tau'$ y $e$ no contiene $\mathsf{error}$, entonces $\tau = \tau'$.

**Pista.** Inducción sobre la estructura de $e$, usando el lema de inversión: cada forma tiene una sola regla.

**Solución.** Por inducción sobre $e$. Para $n$ y $b$, el lema de inversión da un único tipo; para $x$, el que $\Gamma$ le da, único porque $\Gamma$ es una función. Para $e_1\ e_2$: por inversión, $\Gamma \vdash e_1 : \tau_1 \to \tau$ y $\Gamma \vdash e_1 : \tau_1' \to \tau'$; por inducción en $e_1$, $\tau_1 \to \tau = \tau_1' \to \tau'$, luego $\tau = \tau'$. Para $\mathbf{fun}\ (x : \tau_1) \to e_1$: $\tau_2 = \tau_2'$ por inducción en $e_1$. Los demás casos son iguales: el tipo de la conclusión queda determinado por los de las premisas. La anotación de los parámetros es lo que hace que $\mathbf{fun}$ y $\mathsf{nil}$ no tengan dos tipos.

**Ejercicio 9.6** ★★★. Agrega pares a Ceiba 0.5: tipos $\tau_1 \times \tau_2$, expresiones $(e_1, e_2)$, $\mathtt{fst}\ e$ y $\mathtt{snd}\ e$, valores $(v_1, v_2)$. Da las reglas de tipado y de paso, y di qué casos nuevos aparecen en las demostraciones de progreso y preservación.

**Pista**

`T-Par`, `T-Fst` y `T-Snd`; marcos para evaluar de izquierda a derecha; y un caso nuevo en formas canónicas para el tipo producto.

**Solución.** Tipado: de $\Gamma \vdash e_1 : \tau_1$ y $\Gamma \vdash e_2 : \tau_2$ sale $\Gamma \vdash (e_1, e_2) : \tau_1 \times \tau_2$; de $\Gamma \vdash e : \tau_1 \times \tau_2$ salen $\mathtt{fst}\ e : \tau_1$ y $\mathtt{snd}\ e : \tau_2$. Paso: $\mathtt{fst}\ (v_1, v_2) \to v_1$ y $\mathtt{snd}\ (v_1, v_2) \to v_2$, con los marcos $(\square, e)$, $(v, \square)$, $\mathtt{fst}\ \square$ y $\mathtt{snd}\ \square$. Canónicas: un valor de tipo $\tau_1 \times \tau_2$ es $(v_1, v_2)$. Progreso y preservación suman un caso por regla, por inversión del par y con las formas canónicas; no hay ligadores nuevos, y la sustitución solo suma casos.

**Ejercicio 9.7** ★☆☆. Escribe un término de Ceiba 0.5 cuyo tipo sea $(\mathsf{int} \to \mathsf{bool}) \to (\mathsf{bool} \to \mathsf{int}) \to \mathsf{int} \to \mathsf{int}$, y di qué proposición demuestra por Curry-Howard.

**Pista.** Es la composición: $A \to B$, $B \to C$ y $A$ dan $C$. Elige $A = \mathsf{int}$, $B = \mathsf{bool}$, $C = \mathsf{int}$ y ordena los argumentos como pide el tipo.

**Solución**

`fun (f : int -> bool) -> fun (g : bool -> int) -> fun (x : int) -> g (f x)`. Por Curry-Howard demuestra $(A \to B) \to (B \to C) \to A \to C$ con $A = C = \mathsf{int}$ y $B = \mathsf{bool}$: el silogismo hipotético, que de «si $A$ entonces $B$» y «si $B$ entonces $C$» concluye «si $A$ entonces $C$». Los pasos del término son modus ponens: $f\ x : B$ y luego $g\ (f\ x) : C$.

## La idea clave

Un error de tipo es un término atascado: no es un valor y ninguna regla lo reduce. Un sistema de tipos es un conjunto de reglas $\Gamma \vdash e : \tau$, guiadas por la sintaxis, que se comprueban sin ejecutar y rechazan los programas que podrían atascarse; el verificador de Ceiba 0.5 es una recursión sobre el árbol, una función por regla. Su corrección es un teorema de dos mitades, progreso y preservación, que se demuestra con cuatro lemas. Como decidir qué programas se atascan es imposible, el verificador rechaza algunos buenos, y esa frontera es lo que cada lenguaje negocia. Sin `let rec` todo programa bien tipado termina, y las reglas de tipado son las de la deducción natural: tipos como proposiciones, programas como demostraciones. Bien tipado no se atasca: progreso y preservación son el contrato de cualquier sistema de tipos.

## Pruébate

### Pruébate

- **¿Qué es un término atascado?**
  Respuesta: Un término que no es un valor, no es el error controlado y al que ninguna regla de paso reduce, como `true + 1` o `3 4`. Es la definición formal de error de tipo.
- **¿Qué dicen el progreso y la preservación?**
  Respuesta: Progreso: un programa cerrado con tipo es un valor, un error controlado o da un paso. Preservación: si da un paso, el resultado conserva el tipo. Juntos, ningún estado alcanzable se atasca.
- **¿Por qué `let rec` exige anotar el tipo de retorno?**
  Respuesta: Porque el verificador necesita suponer el tipo de la función para revisar el cuerpo, que la usa; esa suposición es la anotación, y después comprueba que el cuerpo la cumple.
- **¿Por qué un verificador seguro rechaza programas que no se atascan?**
  Respuesta: Por el teorema de Rice, decidir exactamente cuáles no se atascan es imposible; un verificador seguro que siempre termina deja fuera algunos buenos, como `if true then 1 else 1 + true`.
- **¿Por qué se pierde la normalización al agregar `let rec`?**
  Respuesta: Porque `T-LetRec` tipa programas como `let rec bucle (n : int) : int = bucle n in bucle 0`, que no terminan.
- **¿Qué relación hay entre una derivación de tipos y una demostración?**
  Respuesta: Son el mismo árbol: es la correspondencia de Curry-Howard. Los tipos son proposiciones, los programas son demostraciones, y aplicar una función es modus ponens.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los contextos de evaluación de Felleisen y Hieb y por qué sustituyeron a las reglas de congruencia en muchas semánticas?
   Pista: busca «evaluation contexts Felleisen Hieb».
2. ¿Qué comprobaciones inserta un lenguaje gradual al pasar un valor de tipo `any` a un tipo concreto, y quién tiene la culpa cuando fallan?
   Pista: busca «blame calculus Wadler Findler».
3. ¿Por qué `never` en TypeScript es el tipo que está debajo de todos los demás, y cómo lo usa el verificador para comprobar que un `switch` cubre todos los casos?
   Pista: busca «TypeScript never exhaustiveness checking bottom type».
4. ¿Cómo se escribe en Lean o Agda un vector cuyo tipo incluye la longitud, y por qué `cabeza` de un vector no vacío no necesita el caso de la lista vacía?
   Pista: busca «dependent types length-indexed vector Agda».
5. ¿Qué relaciones lógicas se usan para demostrar que dos programas son equivalentes y no solo que terminan?
   Pista: busca «logical relations parametricity Reynolds».

## Para saber más

### Para saber más

- [Types and Programming Languages, de Benjamin Pierce](https://www.cis.upenn.edu/~bcpierce/tapl/) · el libro de referencia: los capítulos 8 a 11 y 12 siguen este capítulo, en inglés
- [Programming Languages: Application and Interpretation, de Shriram Krishnamurthi](https://www.plai.org/) · libro libre con verificadores de tipos escritos en un intérprete, en inglés
- [Simply typed lambda calculus en Wikipedia](https://en.wikipedia.org/wiki/Simply_typed_lambda_calculus) · definición, normalización y relación con la lógica, en inglés
- [La correspondencia de Curry-Howard en Wikipedia](https://es.wikipedia.org/wiki/Correspondencia_de_Curry-Howard) · tipos como proposiciones, en castellano
- [Programming Language Foundations, de Software Foundations](https://softwarefoundations.cis.upenn.edu/plf-current/Stlc.html) · progreso y preservación del cálculo lambda simplemente tipado, verificados en Coq, en inglés

---

# Polimorfismo e inferencia de Hindley-Milner

*En la versión 0.5 cada parámetro lleva su tipo escrito, y un `filter` para enteros no sirve para textos. Este capítulo quita las anotaciones y a la vez hace genéricas las funciones: Ceiba 0.6 calcula los tipos sin que nadie los escriba, y el mismo `filter` sirve para listas de cualquier cosa. El mecanismo es plantear ecuaciones entre tipos y resolverlas con la unificación de Robinson. La solidez del algoritmo W, que infiere tipos correctos, se demuestra aquí; que el tipo que da es el más general posible (completitud y tipo principal) se enuncia y se esboza.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html.

El material de Computación está en proceso de curado: puede tener errores.

## Polimorfismo paramétrico: un `map` para todos los tipos

En `primos.ceiba` la función `filter` recibe un predicado y una lista, y devuelve los elementos que cumplen el predicado. Nada en su cuerpo mira qué clase de elementos son: se los pasa al predicado y los mueve de una lista a otra. Con las reglas del [capítulo 9](https://aaramirez.github.io/lenguajes-de-programacion/09-sistemas-de-tipos.html) habría que anotarla, y la anotación obliga a escoger:

```
let rec filter (p : int -> bool) (xs : int list) : int list = …
```

Esa versión sirve para enteros. Para una lista de textos hay que escribir otra con el mismo cuerpo y otras anotaciones, y otra para booleanos. Es la situación del diagrama siguiente: una copia por tipo, el mismo código escrito varias veces.

*Diagrama: **Una copia por tipo, o una función para todos.** A la izquierda, sin polimorfismo: `map_int`, `map_bool` y `map_texto`, el mismo código con distinto tipo. A la derecha, el polimorfismo paramétrico: una sola `map` con tipo `('a -> 'b) -> 'a list -> 'b list`, de la que salen tres usos, cada uno con su elección de `'a` y `'b`. Abajo, tres clases de polimorfismo: paramétrico (*parametric*, un código que no mira el tipo), ad hoc (*ad hoc*, un código distinto por tipo, como la sobrecarga de `+`) y por subtipos (*subtyping*, un código para un tipo y sus derivados).* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html#10-diagrama-1))

La solución es dejar un hueco en el tipo. Un **tipo variable** (*type variable*), escrito `'a` (se lee «alfa»), representa «cualquier tipo, el mismo en todos los sitios donde aparece». Con él, `filter` tiene el tipo

```
filter : ('a -> bool) -> 'a list -> 'a list
```

que se lee «para todo `'a`, recibe un predicado sobre `'a` y una lista de `'a`, y devuelve una lista de `'a`». A esto se le llama **polimorfismo paramétrico** (*parametric polymorphism*): una definición, muchos tipos, y el mismo código para todos. Es el que Christopher Strachey distinguió en 1967 del **polimorfismo ad hoc** (*ad hoc polymorphism*), donde cada tipo tiene su propio código, y es el que llaman *generics* TypeScript y Rust. «Paramétrico» tiene una consecuencia fuerte, que Philip Wadler llamó en 1989 «teoremas gratis» (*theorems for free*): una función de tipo `'a list -> 'a list` no puede mirar los elementos, así que solo puede reordenarlos, quitarlos o repetirlos. El tipo dice mucho del comportamiento.

Una pieza más: el polimorfismo explícito de un lenguaje con anotaciones. El **Sistema F** (Jean-Yves Girard, 1972; John Reynolds, 1974) agrega al cálculo lambda tipado un cuantificador en los tipos, $\forall\alpha.\,\alpha \to \alpha$, y términos que reciben tipos como argumentos: la identidad es $\Lambda\alpha.\,\lambda x{:}\alpha.\,x$ y se usa como $\mathit{id}[\mathsf{int}]\ 1$. Permite hasta pasar una función polimórfica como argumento. El precio es que el programador escribe todo: Joe Wells demostró en 1999 que inferir los tipos del Sistema F sin anotaciones es **indecidible**. El resto del capítulo trata del fragmento que sí se puede inferir: el de ML (*Meta Language*, el lenguaje de la familia de Ceiba).

## Variables de tipo y restricciones

Para inferir, el algoritmo hace lo que haría una persona con lápiz. Pone una variable de tipo nueva en cada nodo cuyo tipo no conoce, lee cada operación como una **ecuación** entre tipos y resuelve el sistema. Con `fun f -> fun x -> f (f x)`:

*Diagrama: **Restricciones de `fun f -> fun x -> f (f x)`.** A la izquierda, el árbol del programa con una variable en cada nodo: `f : α`, `x : β`, `f x : γ`, `f (f x) : δ`. En el centro, las ecuaciones que salen de las dos aplicaciones: `α = β → γ` y `α = γ → δ`. A la derecha, la solución: de `β → γ = γ → δ` sale `β = γ` y `γ = δ`, y el tipo es `(β → β) → β → β`.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html#10-diagrama-2))

Una aplicación $e_1\ e_2$ dice que el tipo de $e_1$ es una flecha cuyo origen es el tipo de $e_2$. Aquí la primera aplicación $f\ x$ da $\alpha = \beta \to \gamma$, y la segunda, $f\ (f\ x)$, da $\alpha = \gamma \to \delta$. Como $\alpha$ es una sola variable, $\beta \to \gamma$ y $\gamma \to \delta$ deben ser el mismo tipo, y eso obliga a $\beta = \gamma = \delta$. Resolver esas ecuaciones es **unificar** (*to unify*), y el procedimiento es la **unificación** (*unification*). Primero, el vocabulario:

**Definición 10.1** (sustitución, unificador y unificador más general). Una **sustitución** (*substitution*) $S$ es una función de variables de tipo a tipos, igual a la identidad salvo en un número finito de variables; se escribe $[\alpha_1 := \tau_1, \ldots, \alpha_n := \tau_n]$ y se extiende a tipos reemplazando todas las variables a la vez. La composición $S_2 \circ S_1$ aplica primero $S_1$ y después $S_2$. Sobre un contexto, $S\Gamma$ aplica $S$ a cada tipo de $\Gamma$. Un **unificador** de $\tau_1$ y $\tau_2$ es una sustitución $S$ con $S\tau_1 = S\tau_2$. Es **más general** (*most general unifier*, mgu) si todo otro unificador $S'$ se puede escribir $S' = R \circ S$ para alguna $R$.

Por ejemplo, $[\alpha := \mathsf{int}, \beta := \mathsf{int}]$ y $[\alpha := \beta]$ unifican $\alpha$ con $\beta$, pero solo el segundo es más general: el primero se obtiene de él con $R = [\beta := \mathsf{int}]$.

## Unificación de Robinson y la comprobación de ocurrencia

John Alan Robinson publicó en 1965 el algoritmo que, dados dos tipos, devuelve su unificador más general o dice que no existe. Es la misma unificación de la resolución del curso de [Lógica simbólica, capítulo 7](https://aaramirez.github.io/logica-simbolica/07-resolucion-y-unificacion.html), aquí sobre árboles de tipos. Se define $U(\tau_1, \tau_2)$ por casos:

1. $U(\alpha, \alpha) = \mathrm{id}$, y $U(\mathsf{int}, \mathsf{int}) = U(\mathsf{bool}, \mathsf{bool}) = \mathrm{id}$.
2. $U(\alpha, \tau) = [\alpha := \tau]$ si $\alpha$ no aparece en $\tau$, y lo mismo con los argumentos al revés. Si $\alpha$ aparece en $\tau \neq \alpha$, **falla**: es la comprobación de ocurrencia.
3. $U(\tau_1\ \mathsf{list}, \tau_2\ \mathsf{list}) = U(\tau_1, \tau_2)$.
4. $U(\tau_1 \to \tau_2,\ \tau_3 \to \tau_4) = S_2 \circ S_1$, con $S_1 = U(\tau_1, \tau_3)$ y $S_2 = U(S_1\tau_2, S_1\tau_4)$.
5. En cualquier otro caso falla (`int` contra `bool`, una lista contra una flecha).

La **comprobación de ocurrencia** (*occurs check*) del caso 2 es lo único sutil. Intentar igualar $\alpha$ con $\alpha\ \mathsf{list}$ pediría un tipo que contenga a una lista de sí mismo, una lista de listas de listas sin fin. Ningún tipo finito cumple eso, y por eso Ceiba lo rechaza con `Error de tipo: tipo infinito 'a = 'a list`. Es el error que da `fun x -> x :: x`, y el de `fun x -> x x`, donde `x` tendría que ser una función que se recibe a sí misma como argumento.

*Diagrama: **Unificación como árbol contra árbol.** A la izquierda, el tipo `('a -> 'b) -> 'a list -> 'b list`; a la derecha, `(int -> bool) -> 'c -> 'd`. Líneas punteadas unen las partes que deben coincidir. El resultado es la sustitución `'a := int`, `'b := bool`, `'c := int list`, `'d := bool list`. Abajo, la comprobación de ocurrencia: igualar `'a` con `'a list` exigiría un tipo infinito, y se rechaza.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html#10-diagrama-3))

**Teorema 10.2** (de Robinson, 1965). Para todo par de tipos $\tau_1, \tau_2$, el cálculo de $U(\tau_1, \tau_2)$ termina. Si $\tau_1$ y $\tau_2$ tienen un unificador, $U$ devuelve uno más general $S$ cuyo dominio y cuyas variables en la imagen están entre las de $\tau_1$ y $\tau_2$, y ninguna variable del dominio de $S$ aparece en su imagen. Si no lo tienen, $U$ falla.

**Demostración · [Teorema 10.2](https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html#c10-teo-robinson).** Por inducción lexicográfica sobre el par ($n$, $m$), con $n$ el número de variables distintas de $\tau_1$ y $\tau_2$ y $m$ el número total de nodos. Se recorren los casos.

*Caso 1.* La identidad unifica, y es la más general.

*Caso 2, $\alpha \notin \tau$.* $[\alpha := \tau]$ unifica porque $[\alpha := \tau]\alpha = \tau = [\alpha := \tau]\tau$. Si $S'$ es otro unificador, $S'\alpha = S'\tau$, luego $S' = S' \circ [\alpha := \tau]$: coinciden en $\alpha$ por esa igualdad y en las demás variables trivialmente. Como $\alpha \notin \tau$, el dominio no aparece en la imagen.

*Caso 2, $\alpha \in \tau \neq \alpha$.* Si $S\alpha = S\tau$, el tipo $S\tau$ contiene a $S\alpha$ como parte propia, y un tipo finito no es igual a una de sus partes propias. No hay unificador y $U$ falla, como debe.

*Casos 5 y 3.* Dos constructores distintos no se igualan con ninguna sustitución, y $U$ falla. Dos listas se unifican exactamente cuando se unifican sus elementos, que son más pequeños con a lo más las mismas variables.

*Caso 4.* Todo unificador $S'$ de las flechas lo es de $(\tau_1, \tau_3)$. Por hipótesis de inducción (menos nodos, a lo más las mismas variables), $S_1 = U(\tau_1, \tau_3)$ es un mgu y $S' = R_1 \circ S_1$. Entonces $R_1 S_1 \tau_2 = S'\tau_2 = S'\tau_4 = R_1 S_1 \tau_4$: $R_1$ unifica $S_1\tau_2$ y $S_1\tau_4$. La segunda llamada es legítima: si $S_1 = \mathrm{id}$, el par $(\tau_2, \tau_4)$ tiene menos nodos; si no, cada variable del dominio de $S_1$ sale de $\tau_1$ o $\tau_3$ y no aparece en $S_1\tau_2$ ni en $S_1\tau_4$, así que el par tiene menos variables. Por inducción, $S_2$ es un mgu con $R_1 = R_2 \circ S_2$, y $S' = R_2 \circ (S_2 \circ S_1)$. Además, $S_2 \circ S_1$ unifica las flechas: $S_2 S_1 \tau_1 = S_2 S_1 \tau_3$ porque $S_1$ unifica $\tau_1$ y $\tau_3$, y $S_2 S_1 \tau_2 = S_2 S_1 \tau_4$ por definición de $S_2$. Falta la propiedad sobre el dominio y la imagen. $S_2$ elimina de cualquier tipo las variables de su dominio, y las variables que introduce (las de su imagen) salen de $S_1\tau_2$ y $S_1\tau_4$, que por la hipótesis de inducción sobre $S_1$ no contienen variables de $\mathrm{dom}(S_1)$. Así, después de aplicar $S_2 \circ S_1$ no queda ninguna variable de $\mathrm{dom}(S_1)$ ni de $\mathrm{dom}(S_2)$: ninguna variable del dominio de $S_2 \circ S_1$ aparece en su imagen.

Si algún paso falla, ninguna sustitución unifica el par, por las equivalencias de arriba. $\blacksquare$

∎

Con el par del diagrama, `('a -> 'b) -> 'a list -> 'b list` contra `(int -> bool) -> 'c -> 'd`, el caso de las flechas llama primero a $U(\alpha \to \beta,\ \mathsf{int} \to \mathsf{bool})$, que da $S_1 = [\alpha := \mathsf{int}, \beta := \mathsf{bool}]$. Después aplica $S_1$ a lo que queda, `'a list -> 'b list` se vuelve `int list -> bool list`, y $U(\mathsf{int\ list} \to \mathsf{bool\ list},\ \gamma \to \delta)$ da $[\gamma := \mathsf{int\ list}, \delta := \mathsf{bool\ list}]$. La composición es la sustitución del diagrama. Esto es la función de Ceiba 0.6, casi línea a línea, en TypeScript:

```
// Unificación de Robinson: la sustitución más general S con S t1 = S t2
function unificar(t1: Tipo, t2: Tipo): Sustitucion {
  if (t1.t === "var") {
    if (t2.t === "var" && t2.nombre === t1.nombre) return new Map();
    if (libres(t2).has(t1.nombre))                          // comprobación de ocurrencia
      throw new ErrorDeTipo(`Error de tipo: tipo infinito ${mostrar(t1)} = ${mostrar(t2)}`);
    return new Map([[t1.nombre, t2]]);
  }
  if (t2.t === "var") return unificar(t2, t1);
  if (t1.t === "fun" && t2.t === "fun") {
    const s1 = unificar(t1.dom, t2.dom);
    const s2 = unificar(aplicar(s1, t1.cod), aplicar(s1, t2.cod));
    return componer(s2, s1);
  }
  if (t1.t === "lista" && t2.t === "lista") return unificar(t1.elem, t2.elem);
  if (t1.t === t2.t && t1.t !== "fun" && t1.t !== "lista") return new Map();   // int con int, bool con bool
  throw new ErrorDeTipo(`Error de tipo: no se puede unificar ${mostrar(t1)} con ${mostrar(t2)}`);
}
```

> **Laboratorio interactivo: Unificación paso a paso: dos tipos con variables y la sustitución que se va armando**
>
> Elige un par de tipos o escribe los tuyos, con variables como `'a`. El laboratorio usa la forma con lista de ecuaciones pendientes, equivalente a la recursión de arriba: cada paso saca una ecuación y muestra qué regla se aplicó y cómo crece la sustitución. Prueba «Un tipo igual a su propia lista» y mira la comprobación de ocurrencia detener el cálculo; prueba «Choque», que falla por constructores distintos. Con «componer aplicado a dos funciones» ves cómo una variable resuelta se propaga a las que faltan.
>
> Escribe los tipos con la sintaxis de Ceiba: `int`, `bool`, `'a`, `t list` y `t1 -> t2`. Arriba va la lista de ecuaciones por resolver (la primera es la que se procesa) y abajo la sustitución que se va armando. Cada paso aplica una sola regla. Prueba con el segundo ejemplo, que pide un tipo igual a su propia lista, y con el tercero, donde dos constructores chocan.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html#10-lab-1

## El algoritmo W de Damas y Milner

Unificar resuelve las ecuaciones, pero falta generarlas en el orden correcto y decidir cuántas variables son «para todo». Roger Hindley las describió en 1969 para la lógica combinatoria, Robin Milner las redescubrió en 1978 para ML, y Luis Damas y Milner dieron en 1982 el algoritmo **W** y su demostración de corrección. Hay que fijar primero qué se quiere inferir. Un **esquema de tipo** (*type scheme*) es un tipo con variables ligadas por $\forall$ solo al frente, $\sigma ::= \tau \mid \forall\alpha.\,\sigma$; el contexto $\Gamma$ asigna esquemas. Una **instancia** (*instance*) de $\forall\bar\alpha.\,\tau_0$ es cualquier $[\bar\alpha := \bar\tau]\tau_0$, y se escribe $\tau \le \sigma$. La **generalización** (*generalization*) de $\tau$ en $\Gamma$ cuantifica las variables de $\tau$ que $\Gamma$ no menciona:

$$
\mathrm{gen}(\Gamma, \tau) = \forall\bar\alpha.\,\tau \qquad \bar\alpha = \mathrm{ftv}(\tau) \setminus \mathrm{ftv}(\Gamma)
$$

con $\mathrm{ftv}$ las variables de tipo libres. Las reglas de tipado de Ceiba 0.6 son las del capítulo 9 con estos cambios: desaparecen las anotaciones (la del parámetro de `fun`, las de `let rec` y la de `[]`), `T-Var` toma una **instancia** del esquema, `T-Let` **generaliza** y `T-LetRec` se reescribe sin anotaciones y con `gen`.

$$
\dfrac{x : \sigma \in \Gamma \qquad \tau \le \sigma}{\Gamma \vdash x : \tau}\;\textsf{T-Var} \qquad \dfrac{\Gamma, x : \tau_1 \vdash e : \tau_2}{\Gamma \vdash \mathbf{fun}\ x \to e : \tau_1 \to \tau_2}\;\textsf{T-Fun}
$$

$$
\dfrac{\Gamma \vdash e_1 : \tau_1 \qquad \Gamma, x : \mathrm{gen}(\Gamma, \tau_1) \vdash e_2 : \tau_2}{\Gamma \vdash \mathbf{let}\ x = e_1\ \mathbf{in}\ e_2 : \tau_2}\;\textsf{T-Let}
$$

`T-App`, `T-If`, `T-Num`, `T-Bool` y `T-Op` no cambian. Las listas dejan de ser reglas especiales: `[]`, `::`, `cabeza`, `cola` y `es_vacia` entran al contexto inicial $\Gamma_0$ con esquemas, como `cabeza : ∀a. 'a list -> 'a` y `[] : ∀a. 'a list`, y se tipan con `T-Var`. Eso responde la promesa del capítulo 9: ahora se pueden pasar como valores. `T-Fun` es la regla que no se sabe aplicar a mano: ¿qué $\tau_1$ tiene el parámetro? W lo resuelve con una variable nueva, y el resto es unificar. Su especificación, por casos:

- $W(\Gamma, n) = (\mathrm{id}, \mathsf{int})$, y lo mismo con $\mathsf{true}$ y $\mathsf{false}$ en `bool`.
- $W(\Gamma, x)$, con $x : \forall\bar\alpha.\,\tau_0 \in \Gamma$, es $(\mathrm{id}, [\bar\alpha := \bar\beta]\tau_0)$ con $\bar\beta$ variables nuevas.
- $W(\Gamma, \mathbf{fun}\ x \to e)$: $\alpha$ nueva, $(S_1, \tau_1) = W((\Gamma, x : \alpha), e)$; devuelve $(S_1,\ S_1\alpha \to \tau_1)$.
- $W(\Gamma, e_1\ e_2)$: $(S_1, \tau_1) = W(\Gamma, e_1)$; $(S_2, \tau_2) = W(S_1\Gamma, e_2)$; $\beta$ nueva, $S_3 = U(S_2\tau_1,\ \tau_2 \to \beta)$; devuelve $(S_3 S_2 S_1,\ S_3\beta)$.
- $W(\Gamma, \mathbf{let}\ x = e_1\ \mathbf{in}\ e_2)$: $(S_1, \tau_1) = W(\Gamma, e_1)$; $(S_2, \tau_2) = W((S_1\Gamma, x : \mathrm{gen}(S_1\Gamma, \tau_1)),\ e_2)$; devuelve $(S_2 S_1,\ \tau_2)$.
- $W(\Gamma, \mathbf{if}\ e_1\ \mathbf{then}\ e_2\ \mathbf{else}\ e_3)$ infiere $e_1$, unifica su tipo con $\mathsf{bool}$, infiere las dos ramas encadenando sustituciones y unifica sus tipos.

Un `let rec f x = e1 in e2` se trata como un `let` en el que `f` entra al contexto con una variable nueva, sin generalizar, mientras se infiere $e_1$: dentro de su propio cuerpo una función es monomórfica. Como regla de tipado:

$$
\dfrac{\Gamma, f : \tau_1 \to \tau_2,\ x : \tau_1 \vdash e_1 : \tau_2 \qquad \Gamma, f : \mathrm{gen}(\Gamma, \tau_1 \to \tau_2) \vdash e_2 : \tau}{\Gamma \vdash \mathbf{let\ rec}\ f\ x = e_1\ \mathbf{in}\ e_2 : \tau}\;\textsf{T-LetRec}
$$

La primera premisa tipa $e_1$ con $f$ monomórfica; la segunda usa $f$ ya generalizada. El código es esa especificación:

```
// Algoritmo W: devuelve [S, t] con S Γ ⊢ e : t
function inferir(e: Expr, g: Contexto): [Sustitucion, Tipo] {
  switch (e.nodo) {
    case "Num": return [new Map(), INT];
    case "Var": {
      const esq = g.get(e.nombre);
      if (!esq) throw new ErrorDeTipo(`Error: variable no ligada: ${e.nombre}`);
      return [new Map(), instanciar(esq)];                  // una instancia con variables frescas
    }
    case "Fun": {
      const a = fresca();
      const [s1, t1] = inferir(e.cuerpo, new Map(g).set(e.param, { vars: [], tipo: a }));
      return [s1, flecha(aplicar(s1, a), t1)];
    }
    case "App": {
      const [s1, t1] = inferir(e.fn, g);
      const [s2, t2] = inferir(e.arg, aplicarCtx(s1, g));
      const b = fresca();
      const s3 = unificar(aplicar(s2, t1), flecha(t2, b));
      return [componer(s3, componer(s2, s1)), aplicar(s3, b)];
    }
    case "Let": {
      const [s1, t1] = inferir(e.valor, g);
      const g1 = aplicarCtx(s1, g);
      const [s2, t2] = inferir(e.cuerpo, new Map(g1).set(e.nombre, generalizar(g1, t1)));
      return [componer(s2, s1), t2];
    }
    // … If encadena cinco sustituciones del mismo modo
  }
}
```

Hay otra manera de presentar lo mismo, que no es W y es la del diagrama 2: recorrer el programa **sin** unificar, juntar todas las ecuaciones y resolverlas al final. W las resuelve a medida que las encuentra, y por eso arrastra una sustitución; ambas dan el mismo tipo, y la segunda es la que se usa cuando la inferencia crece con más reglas. Así sale el tipo de `componer`. Cada fila es una llamada de W de adentro hacia afuera, y las filas rojas son las dos unificaciones:

*Diagrama: **W sobre `let componer f g x = f (g x)`.** Cuatro filas. Fila 1: entran `f : t1`, `g : t2` y `x : t3`, sin unificar nada. Fila 2: `g x` pide `U(t2, t3 → t4)`, sustitución `t2 := t3 → t4`, devuelve `t4`. Fila 3: `f (g x)` pide `U(t1, t4 → t5)`, sustitución `t1 := t4 → t5`, devuelve `t5`. Fila 4: al salir de las tres funciones, el tipo es `(t4 → t5) → (t3 → t4) → t3 → t5`; renombrado por orden de aparición, `('a -> 'b) -> ('c -> 'a) -> 'c -> 'b`.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html#10-diagrama-4))

### Práctica (en el navegador): Comprueba la inferencia en el playground de OCaml

OCaml es de la misma familia que Ceiba y su verificador infiere con este mismo algoritmo. Necesitas un navegador y conexión; no hay que registrarse.

1. Abre `https://ocaml.org/play`.
2. Borra el programa de ejemplo del editor y escribe, sin anotar ningún tipo:

```
let componer f g x = f (g x)
let par = (componer, componer)
let id = fun x -> x
let r = (id 1, id true)
```

3. Pulsa **Run** y lee la salida.
4. Cambia el programa por esta sola línea y pulsa **Run** otra vez:

```
let f = fun x -> x x
```

**Qué observar:** en el paso 3, OCaml imprime algo como `val componer : ('a -> 'b) -> ('c -> 'a) -> 'c -> 'b = <fun>`, el mismo tipo que calcula el diagrama 4. `par` sale con dos copias del tipo, con las variables renombradas (`'a 'b 'c` en la primera y `'d 'e 'f` en la segunda): cada uso de `componer` toma una instancia nueva. `id` sale como `'a -> 'a` y `r` como `int * bool`, porque `id` se usó con `1` y con `true`. En el paso 4 hay un error, con un texto como `The value x has type 'a -> 'b but an expression was expected of type 'a`, seguido de algo como `The type variable 'a occurs inside 'a -> 'b`. Es la comprobación de ocurrencia con otras palabras, el `tipo infinito 'a = 'a -> 'b` de Ceiba. El texto exacto de los mensajes depende de la versión del playground.

### La solidez de W

Falta demostrar que lo que W devuelve es un tipo correcto, la **solidez** (*soundness*). Se necesitan tres lemas, que dicen cómo se comportan las sustituciones con los esquemas. Un esquema $\sigma'$ es **al menos tan general** como $\sigma$ si toda instancia de $\sigma$ lo es de $\sigma'$.

**Lema 10.3** (un esquema más general sirve donde sirve el menos general). Si $\sigma'$ es al menos tan general como $\sigma$ y $\Gamma, x : \sigma \vdash e : \tau$, entonces $\Gamma, x : \sigma' \vdash e : \tau$.

**Demostración · [Lema 10.3](https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html#c10-lema-masgeneral).** Por inducción sobre la derivación. `T-Var` mira el esquema de $x$ y pide $\tau \le \sigma$; como $\tau \le \sigma'$ también, la regla sigue valiendo. `T-Let` también lo mira, de forma indirecta, porque $\mathrm{gen}$ usa $\mathrm{ftv}(\Gamma)$ y el contexto contiene a $x : \sigma$. Como $\sigma'$ es al menos tan general, $\mathrm{ftv}(\sigma') \subseteq \mathrm{ftv}(\sigma)$ (una variable libre de $\sigma'$ estaría en todas sus instancias, y las de $\sigma$ no la tienen si no es libre en $\sigma$), así que con $\sigma'$ el contexto tiene menos variables libres y $\mathrm{gen}$ solo cuantifica más: el esquema de la variable ligada por el `let` es al menos tan general como el anterior. La premisa de $e_1$ sale directo de la hipótesis de inducción; la de $e_2$, aplicándola dos veces, una para el esquema de la variable del `let` y otra para $x$. Las demás reglas pasan la hipótesis sin tocarla. $\blacksquare$

∎

**Lema 10.4** (generalizar y sustituir). Para toda sustitución $S$, el esquema $S\,\mathrm{gen}(\Gamma, \tau)$ es a lo más tan general como $\mathrm{gen}(S\Gamma, S\tau)$.

**Demostración · [Lema 10.4](https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html#c10-lema-gensust).** Sea $\mathrm{gen}(\Gamma, \tau) = \forall\bar\alpha.\,\tau$. Se puede renombrar $\bar\alpha$ a variables que $S$ no toca (renombrar variables ligadas no cambia un esquema), de modo que $S$ da $\forall\bar\alpha.\,S\tau$. Las variables $\bar\alpha$ no están en $\mathrm{ftv}(S\Gamma)$: una variable libre de $S\Gamma$ es una de $\Gamma$ que $S$ no mueve, y $\bar\alpha$ no está en $\Gamma$, o una de la imagen de $S$, y $\bar\alpha$ no está ahí. Como sí están en $S\tau$, $\mathrm{gen}(S\Gamma, S\tau)$ cuantifica al menos $\bar\alpha$, y toda instancia de $\forall\bar\alpha.\,S\tau$ es instancia suya. $\blacksquare$

∎

**Lema 10.5** (estabilidad bajo sustitución). Si $\Gamma \vdash e : \tau$, entonces $S\Gamma \vdash e : S\tau$ para toda sustitución $S$.

**Demostración · [Lema 10.5](https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html#c10-lema-estabilidad).** Por inducción sobre la derivación. En `T-Fun`, `T-App`, `T-If` y los literales, $S$ conmuta con $\to$ y con los tipos base, y se aplica la hipótesis. En `T-Var`, con $x : \forall\bar\alpha.\,\tau_0 \in \Gamma$ y $\tau = [\bar\alpha := \bar\tau]\tau_0$, se renombra $\bar\alpha$ fuera de $S$; entonces $S\sigma = \forall\bar\alpha.\,S\tau_0 \in S\Gamma$ y $S\tau = [\bar\alpha := S\bar\tau](S\tau_0)$ es una instancia suya. En `T-Let`, la hipótesis da $S\Gamma \vdash e_1 : S\tau_1$ y $S\Gamma, x : S\,\mathrm{gen}(\Gamma, \tau_1) \vdash e_2 : S\tau_2$. Por el lema «generalizar y sustituir» y el lema «más general», el segundo juicio vale con $\mathrm{gen}(S\Gamma, S\tau_1)$ en vez de $S\,\mathrm{gen}(\Gamma, \tau_1)$, y `T-Let` concluye. $\blacksquare$

∎

**Teorema 10.6** (de solidez de W). Si $W(\Gamma, e) = (S, \tau)$, entonces $S\Gamma \vdash e : \tau$.

**Demostración · [Teorema 10.6](https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html#c10-teo-solidez).** Por inducción sobre $e$, que es la estructura de la recursión de W.

*Literales.* $S = \mathrm{id}$ y la regla correspondiente.

*Variable.* $\tau = [\bar\alpha := \bar\beta]\tau_0$ es una instancia del esquema de $x$ en $\Gamma$: es `T-Var`.

*Función.* Por hipótesis, $S_1(\Gamma, x : \alpha) \vdash e : \tau_1$, o sea $S_1\Gamma, x : S_1\alpha \vdash e : \tau_1$. `T-Fun` da $S_1\Gamma \vdash \mathbf{fun}\ x \to e : S_1\alpha \to \tau_1$.

*Aplicación.* Hipótesis: $S_1\Gamma \vdash e_1 : \tau_1$ y $S_2S_1\Gamma \vdash e_2 : \tau_2$. Por estabilidad con $S_3S_2$, $S_3S_2S_1\Gamma \vdash e_1 : S_3S_2\tau_1$, y con $S_3$, $S_3S_2S_1\Gamma \vdash e_2 : S_3\tau_2$. Como $S_3$ unifica $S_2\tau_1$ con $\tau_2 \to \beta$, se tiene $S_3S_2\tau_1 = S_3\tau_2 \to S_3\beta$, y `T-App` da el tipo $S_3\beta$.

*Let.* Hipótesis: $S_1\Gamma \vdash e_1 : \tau_1$ y $S_2S_1\Gamma,\ x : S_2\,\mathrm{gen}(S_1\Gamma, \tau_1) \vdash e_2 : \tau_2$. Por estabilidad, $S_2S_1\Gamma \vdash e_1 : S_2\tau_1$. Por los lemas «generalizar y sustituir» y «más general», el segundo juicio vale con $\mathrm{gen}(S_2S_1\Gamma, S_2\tau_1)$, y `T-Let` concluye $S_2S_1\Gamma \vdash \mathbf{let}\ x = e_1\ \mathbf{in}\ e_2 : \tau_2$.

*If.* Igual que la aplicación: se llevan los cinco juicios al mismo contexto con estabilidad y se usa que $S_2$ unifica $\mathsf{bool}$ y que $S_5$ iguala los tipos de las ramas. $\blacksquare$

∎

La solidez dice que W nunca acepta un programa que no tipe. La otra mitad, la **completitud** (*completeness*), dice que W no rechaza uno que sí tipa, y que su tipo es el mejor posible; se enuncia y se esboza, no se demuestra aquí.

**Teorema 10.7** (de completitud de W y tipo principal (Damas y Milner, 1982)). Si $\Gamma$ no tiene variables de tipo libres y existe $\tau'$ con $\Gamma \vdash e : \tau'$, entonces $W(\Gamma, e)$ termina con éxito, devuelve $(S, \tau)$, y existe una sustitución $R$ con $\tau' = R\tau$. En particular, todo programa cerrado con tipo tiene un **tipo principal** (*principal type*): uno del que todos los demás tipos son instancias.

No se demuestra completo aquí. La idea es reforzar el enunciado a contextos con variables, «si un contexto $\Gamma'$ es una instancia de $S\Gamma$ y $\Gamma' \vdash e : \tau'$, entonces…», y hacer inducción sobre $e$. En el caso de la aplicación $e_1\ e_2$, la inversión da $\Gamma' \vdash e_1 : \tau_2 \to \tau'$ y $\Gamma' \vdash e_2 : \tau_2$; la hipótesis de inducción da las llamadas de W y sustituciones $R_1, R_2$ que ajustan sus resultados a esos tipos. Se arma $R_3 = R_2 \cup [\beta := \tau']$, que unifica $S_2\tau_1$ con $\tau_2 \to \beta$. Por el teorema de Robinson, $U$ tiene éxito y devuelve un mgu $S_3$ con $R_3 = R_4 \circ S_3$, y $R_4$ es la $R$ buscada. El caso difícil es `let`, porque hay que comparar la generalización de un tipo con la de una instancia suya. Ese caso, y todo el enunciado reforzado, están en el artículo de 1982 y en Lee y Yi (1998), que lo demuestran con detalle. La consecuencia es la que usa el verificador de Ceiba 0.6: el programador no necesita anotar nada, porque el tipo que W calcula es **el** tipo del programa, y todos los demás se obtienen de él por sustitución.

## Polimorfismo de `let` y la generalización

La definición de `gen` esconde la decisión de diseño más importante de Hindley-Milner: **solo `let` generaliza**. Estos dos programas significan lo mismo, porque `let x = e1 in e2` es lo mismo que `(fun x -> e2) e1`, pero se tipan distinto:

*Diagrama: **`let` generaliza, `fun` no.** A la izquierda, `let id = fun x -> x in if id true then id 1 else id 2`: la función se tipa `t1 → t1`, se generaliza a `id : ∀a. a → a` porque `t1` no aparece en el contexto, y cada uso toma una instancia nueva (`bool → bool`, `int → int`): tipa. A la derecha, `(fun id -> if id true then id 1 else id 2) (fun x -> x)`: el parámetro `id` entra con un tipo único `t1`, el primer uso obliga a `t1 := bool → t2` y el segundo pide `int → t3`: `Error de tipo: no se puede unificar bool con int`.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html#10-diagrama-5))

En el `let`, W infiere primero el valor, y cuando lo usa ya sabe su tipo completo: puede generalizarlo. En el `fun`, el parámetro se usa dentro del cuerpo antes de saber nada de él, y solo hay una variable para todos los usos. Dejar que los parámetros también sean polimórficos sería subir al **rango 2** (*rank 2*): un $\forall$ a la izquierda de una flecha. La inferencia es decidible hasta rango 2 e indecidible desde rango 3 (Kfoury y Wells, 1994), y también en el Sistema F completo (Wells, 1999). Hindley-Milner se queda en el rango 1, con el $\forall$ solo al frente, donde el algoritmo es sencillo y hay tipo principal.

La condición $\mathrm{ftv}(\Gamma)$ de la generalización tampoco es adorno. En `fun y -> let c = y in if not c then c + 1 else 0`, el tipo de `y` es una variable $\alpha$ que está en el contexto. Si `c` se generalizara a `∀a. 'a`, podría usarse como `bool` y como `int` a la vez, aunque `c` es siempre el mismo valor que `y`. Como $\alpha \in \mathrm{ftv}(\Gamma)$, no se generaliza, `c` queda con el tipo `'a` de `y`, y el programa se rechaza con `Error de tipo: no se puede unificar int con bool`.

> **Laboratorio interactivo: Inferencia en vivo: `primos.ceiba` sin anotaciones y el tipo de cada nombre**
>
> Aquí no hay una sola anotación. El laboratorio infiere el programa con W y muestra el esquema de cada nombre ligado con `let` y el tipo de cada nodo del árbol. Con `primos.ceiba` verás `filter : ('a -> bool) -> 'a list -> 'a list`, `es_primo : int -> bool` y el programa entero en `int list`. Cambia a «let monomórfico» y prueba el ejemplo de `id` con `bool` y `int`: el error aparece. Abre el registro de unificaciones para ver las que hizo W, en orden.
>
> Aquí no hay una sola anotación: los tipos salen de unificar. La tabla da el esquema de cada nombre ligado con `let`, y el árbol, el tipo de cada subexpresión después de aplicar la sustitución final (las variables se rotulan `'a`, `'b`… por tipo). Cambia a «let monomórfico» y mira qué pasa con `filter` y con el ejemplo de `id`. Un nombre que vale para varios tipos aparece con `'a`: es un esquema generalizado.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html#10-lab-2

Con W en la mano, los tipos de `primos.ceiba` salen de las ecuaciones, sin anotar nada:

| Nombre | Tipo inferido | De dónde sale |
|---|---|---|
| `filter` | `('a -> bool) -> 'a list -> 'a list` | `es_vacia xs` obliga a `xs` a ser una lista, `p` se aplica a `cabeza xs` y el resultado de `p` es un `bool` (condición de `if`); de nada más se sabe, así que `'a` se generaliza |
| `rango` | `int -> int -> int list` | `a > b` obliga a `int`, y `a :: …` a una lista de ese tipo |
| `sin_divisor` | `int -> bool` | `d * d > n` y `n % d == 0` obligan a `d` y a `n` a ser `int` |
| `es_primo` | `int -> bool` | `n >= 2 && …` da `bool` |
| el programa | `int list` | `filter es_primo (rango 1 30)`: `'a` toma la instancia `int` |

El tipo de `filter` es polimórfico porque `filter` está ligada con `let rec` en el nivel de arriba, con el contexto sin variables libres, y se generaliza antes de que `filter es_primo …` la use. La última fila es una instancia: el `'a` de `filter` se reemplaza por `int` porque `es_primo` es de `int -> bool`. Hay que recordar que dentro de su propio cuerpo una función recursiva es monomórfica: usarse con otro tipo en la llamada recursiva exigiría anotarla (**recursión polimórfica**, *polymorphic recursion*, que Alan Mycroft estudió en 1984).

## Dónde se usa

*Diagrama: **Tres sistemas de tipos, de menor a mayor poder.** Abajo, el cálculo lambda simplemente tipado (Church 1940, Ceiba 0.5): sin variables de tipo, con anotaciones. En medio, Hindley-Milner (Hindley 1969, Milner 1978; ML, OCaml, Haskell 98, Ceiba 0.6): `∀` solo al frente y en nombres ligados con `let`, inferencia completa y decidible con tipo principal. Arriba, el Sistema F (Girard 1972, Reynolds 1974): `∀` en cualquier lugar, expresivo, pero la inferencia sin anotaciones es indecidible (Wells 1999).* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html#10-diagrama-6))

ML, OCaml y, en lo esencial, Haskell y F# usan Hindley-Milner con extensiones. Rust infiere por funciones, dentro de cada una, y pide los tipos de las firmas: es inferencia local sobre una base de unificación. TypeScript infiere los tipos de las variables y de los parámetros de las funciones anónimas a partir del contexto, y sus genéricos son polimorfismo paramétrico con anotaciones (el [capítulo 6 de TypeScript](https://aaramirez.github.io/typescript/06-genericos.html) los presenta). Haskell ofrece `RankNTypes` para el polimorfismo de rango mayor, con anotaciones obligatorias, el trueque del diagrama 6. La eficiencia es una nota al pie: Harry Mairson demostró en 1990 que la inferencia de ML es DEXPTIME-completa, por tipos que crecen exponencialmente con `let` anidados, pero los compiladores usan variables mutables y niveles de generalización, y en programas reales el costo es casi lineal. Cómo un compilador usa los tipos inferidos para generar código es parte de [Compiladores](https://aaramirez.github.io/compiladores/temario.html).

> **Un caso real.** Un equipo de una empresa de logística tenía tres funciones casi idénticas para filtrar la lista de envíos, la de clientes y la de rutas, una por tipo de dato. Al pasar a un lenguaje con inferencia las reemplazaron por un solo `filtrar` cuyo tipo, `('a -> bool) -> 'a list -> 'a list`, nadie escribió: lo calculó el compilador. Un cambio en la manera de recorrer la lista quedó en un solo sitio.

> **En la práctica.** **Dónde vive esto.** El verificador de OCaml, el de Haskell y el de Rust empiezan donde termina este capítulo: variables de tipo nuevas, ecuaciones y unificación con comprobación de ocurrencia. Los mensajes `occurs check` y «tipo infinito» son tan comunes que merecen reconocerse: casi siempre, una función se aplicó a sí misma o una lista se metió dentro de sí misma. Para aplicar la inferencia a un lenguaje con objetos y subtipos, el [capítulo 11](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html) agrega las piezas que faltan.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Infiere a mano, escribiendo las ecuaciones y resolviéndolas, el tipo de `fun f -> fun g -> fun x -> g (f x)`.

**Pista.** Pon `f : t1`, `g : t2`, `x : t3`. La aplicación `f x` da una ecuación sobre `t1` y la de `g (f x)` otra sobre `t2`.

**Solución**

`f x` pide $t_1 = t_3 \to t_4$, y `g (f x)` pide $t_2 = t_4 \to t_5$. El tipo es $(t_3 \to t_4) \to (t_4 \to t_5) \to t_3 \to t_5$, que renombrado es `('a -> 'b) -> ('b -> 'c) -> 'a -> 'c`: la composición con los argumentos en el otro orden.

**Ejercicio 10.2** ★☆☆. Calcula $U$ en cada caso y di si hay unificador: (a) `'a -> 'a` con `int -> 'b`; (b) `'a -> 'b` con `'b -> 'a list`; (c) `int list` con `'a -> 'b`.

**Pista.** En (b), la primera llamada del caso de las flechas deja una sustitución que se aplica a lo que sigue.

**Solución.** (a) $U(\alpha, \mathsf{int}) = [\alpha := \mathsf{int}]$ y después $U(\mathsf{int}, \beta) = [\beta := \mathsf{int}]$: el mgu es $[\alpha := \mathsf{int}, \beta := \mathsf{int}]$. (b) $U(\alpha, \beta) = [\alpha := \beta]$, y después $U(\beta, \beta\ \mathsf{list})$ falla por la comprobación de ocurrencia: `Error de tipo: tipo infinito 'b = 'b list`. (c) Una lista contra una flecha: `Error de tipo: no se puede unificar int list con 'a -> 'b`.

**Ejercicio 10.3** ★★☆. Quita la comprobación de ocurrencia del caso 2 y deja $U(\alpha, \alpha\ \mathsf{list}) = [\alpha := \alpha\ \mathsf{list}]$. Muestra que ya no devuelve un unificador, y di qué parte de la demostración del teorema de Robinson se rompe.

**Pista.** Aplica la sustitución a los dos lados y compara.

**Solución.** $S\alpha = \alpha\ \mathsf{list}$, pero $S(\alpha\ \mathsf{list}) = (\alpha\ \mathsf{list})\ \mathsf{list}$, que es otro tipo. Se rompe el caso 2 de la demostración: ahí se usa $\alpha \notin \tau$ para concluir $[\alpha := \tau]\tau = \tau$, y sin eso $[\alpha := \tau]$ ya no unifica. Se rompe también la propiedad de que el dominio no aparece en la imagen.

**Ejercicio 10.4** ★★☆. Explica por qué `let f = fun x -> x in if f true then f 1 else 2` tipa pero `fun f -> if f true then f 1 else 2` no, y qué tipo infiere W para cada uno de los parámetros que alcanza a asignar.

**Pista.** Cuenta cuántas instancias de `f` hay en cada programa.

**Solución.** En el primero, `let` generaliza `f : ∀a. 'a -> 'a`, y cada uso toma una instancia (`bool -> bool`, `int -> int`). En el segundo, `f : t1` es un solo tipo: `f true` da $t_1 = \mathsf{bool} \to t_2$ y `f 1` pide $t_1 = \mathsf{int} \to t_3$. Al unificar sale el choque `Error de tipo: no se puede unificar bool con int`.

**Ejercicio 10.5** ★★☆. ¿Cuántas funciones totales de tipo `'a -> 'a` hay en Ceiba 0.6, y cuántas de tipo `'a -> 'b -> 'a`? Justifica con lo que se dijo de los «teoremas gratis».

**Pista.** Una función paramétrica no puede inspeccionar un valor de tipo `'a`: ¿qué puede hacer con él?

**Solución.** Una de cada una: `fun x -> x` y `fun x -> fun y -> x`. Como la función trabaja para cualquier `'a` y no puede examinarlo, el único valor de tipo `'a` que tiene a mano es su argumento, y solo puede devolverlo. Las que no terminan no son totales y quedan fuera.

**Ejercicio 10.6** ★★★. Da el caso de $W$ para $\mathbf{let\ rec}\ f\ x = e_1\ \mathbf{in}\ e_2$ y el caso correspondiente de la demostración de solidez.

**Pista.** Mientras se infiere $e_1$, `f` entra al contexto con una variable nueva y sin generalizar; el tipo del cuerpo se unifica con lo que la llamada recursiva supuso.

**Solución.** Sean $\alpha, \beta$ nuevas; $(S_1, \tau) = W((\Gamma, f : \alpha \to \beta, x : \alpha),\ e_1)$; $S_2 = U(\tau, S_1\beta)$; $S = S_2S_1$; $(S_3, \tau') = W((S\Gamma, f : \mathrm{gen}(S\Gamma, S\alpha \to S\beta)),\ e_2)$. Devuelve $(S_3S,\ \tau')$. Solidez: por hipótesis $S_1\Gamma, f : S_1\alpha \to S_1\beta, x : S_1\alpha \vdash e_1 : \tau$; por estabilidad con $S_2$ y porque $S_2\tau = S\beta$, queda $S\Gamma, f : S\alpha \to S\beta, x : S\alpha \vdash e_1 : S\beta$, la primera premisa de `T-LetRec`. La segunda sale de la hipótesis sobre $e_2$ con los lemas «generalizar y sustituir» y «más general», como en el caso del `let`.

## La idea clave

Los tipos se pueden calcular: unificar restricciones da el tipo más general sin que el programador lo escriba. Un tipo con variables, `('a -> bool) -> 'a list -> 'a list`, es polimorfismo paramétrico: una definición, el mismo código para todos los tipos. El algoritmo W recorre el programa, pone una variable nueva en cada incógnita, la iguala con la unificación de Robinson y se detiene con un error si la ecuación pide un tipo infinito. Es **sólido**: lo que infiere tiene tipo en las reglas del capítulo 9, y es **completo**: el tipo es el principal, del que salen todos los demás. Solo `let` generaliza, y esa raya es la que mantiene la inferencia decidible.

## Pruébate

### Pruébate

- **¿Qué significa que `filter` tenga tipo `('a -> bool) -> 'a list -> 'a list`?**
  Respuesta: Que sirve para cualquier tipo de elemento, el mismo en los tres sitios donde aparece `'a`. Es polimorfismo paramétrico: un solo código para todos los tipos.
- **¿Para qué sirve la comprobación de ocurrencia?**
  Respuesta: Para rechazar ecuaciones como `'a = 'a list`, que exigirían un tipo infinito. Sin ella, la unificación devolvería una sustitución que no unifica.
- **¿Qué devuelve la unificación de Robinson?**
  Respuesta: El unificador más general de dos tipos, del que se obtiene cualquier otro por una sustitución, o un error si no existe.
- **¿Qué dicen la solidez y la completitud de W?**
  Respuesta: Solidez: si W devuelve un tipo, el programa tiene ese tipo. Completitud: si el programa tiene algún tipo, W lo infiere, y su tipo es el principal.
- **¿Por qué `let` generaliza y `fun` no?**
  Respuesta: Porque en el `let` se conoce el tipo del valor antes de usarlo, y en el parámetro no. Generalizar parámetros exigiría subir al rango 2 o más: la inferencia es decidible hasta rango 2 pero indecidible desde rango 3, y Hindley-Milner se queda en rango 1.
- **¿Por qué no se generalizan las variables que están en el contexto?**
  Respuesta: Porque pertenecen a un valor ya fijado: generalizarlas permitiría usarlo con dos tipos a la vez.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la restricción de valor (*value restriction*) y por qué OCaml no generaliza `let r = ref []`?
   Pista: busca «value restriction ML weak type variables».
2. ¿Cómo se consigue unificar en tiempo casi lineal con la estructura de datos de conjuntos disjuntos (*union-find*)?
   Pista: busca «unification union-find almost linear Huet».
3. ¿Qué son las clases de tipos de Haskell y cómo resuelven el polimorfismo ad hoc sin salirse de la inferencia?
   Pista: busca «type classes Wadler Blott 1989».
4. ¿Qué es el tipado bidireccional y por qué lo usan los lenguajes con subtipos?
   Pista: busca «bidirectional type checking Pierce Turner local type inference».
5. ¿Cómo se demuestra con relaciones lógicas (parametricidad de Reynolds) un teorema gratis de `map`, como que mapear con `f` y después con `g` es mapear con `g ∘ f`?
   Pista: busca «Reynolds parametricity relations free theorem map».

## Para saber más

### Para saber más

- [Types and Programming Languages, de Benjamin Pierce](https://www.cis.upenn.edu/~bcpierce/tapl/) · los capítulos 22 (reconstrucción de tipos) y 23 (tipos universales) siguen este capítulo, en inglés
- [El sistema de tipos de Hindley-Milner en Wikipedia](https://en.wikipedia.org/wiki/Hindley%E2%80%93Milner_type_system) · reglas, algoritmo W y ejemplos, en inglés
- [Inferencia de tipos en Wikipedia](https://es.wikipedia.org/wiki/Inferencia_de_tipos) · el problema general y los lenguajes que lo resuelven, en castellano
- [Playground de OCaml](https://ocaml.org/play) · para probar tipos inferidos sin instalar nada
- [Theorems for free!, de Philip Wadler](https://people.mpi-sws.org/~dreyer/tor/papers/wadler.pdf) · qué dicen los tipos paramétricos del comportamiento de una función, en inglés

---

# Tipos algebraicos, coincidencia de patrones y subtipos

*Con enteros, booleanos y funciones no se modela casi nada: una forma geométrica puede ser un círculo o un rectángulo, y un resultado puede ser un valor o un fallo. Este capítulo agrega a Ceiba las dos maneras de combinar tipos, el «y» y el «o», la coincidencia de patrones con una prueba de que no se olvidó ningún caso, y la teoría de los subtipos: cuándo un tipo puede usarse donde se pide otro, y por qué una función de perros no es una función de animales.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html.

El material de Computación está en proceso de curado: puede tener errores.

Hasta el [capítulo 10](https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html) los datos de Ceiba eran enteros, booleanos, listas y funciones, y el verificador de tipos sabía inferir el tipo más general de cualquier programa. Falta poder describir datos propios. Este capítulo sube Ceiba a la **versión 0.7**: declaraciones `type`, constructores, tuplas, `match` y registros. A cambio de esa sintaxis, el verificador gana una capacidad nueva y valiosa: demostrar que un `match` cubre todos los casos posibles.

## Productos y sumas: por qué se llaman algebraicos

> **Imagínalo así.** Imagina dos maneras de empacar. La primera es una **bandeja con compartimientos**: un tornillo, una tuerca y una arandela, los tres a la vez. Para describir el contenido hay que decir qué hay en cada compartimiento. La segunda es una **caja con etiqueta**: dentro hay un solo objeto, y la etiqueta dice de qué clase es («paquete recogido en tienda» o «paquete enviado a domicilio»). Para describir el contenido hay que mirar la etiqueta primero y después el objeto. La bandeja es un **producto** (el «y») y la caja con etiqueta es una **suma** (el «o»). Con esas dos piezas se arma casi cualquier estructura de datos.

Un **tipo producto** (*product type*) agrupa varios valores a la vez. En Ceiba, el producto básico es la **tupla** (*tuple*): `(3, true)` tiene tipo `int * bool`, y una tupla de tres elementos tiene tipo `int * bool * string`. Un **registro** (*record*) es un producto con nombres en vez de posiciones. Un **tipo suma** (*sum type*; también *variant*, *tagged union* o «unión etiquetada») ofrece alternativas, y cada alternativa lleva una etiqueta que se llama **constructor** (*constructor*). Se declara con `type`:

```
type forma = Circulo of int | Rect of int * int
type color = Rojo | Verde | Azul
type 'a opcion = Nada | Algo of 'a
type punto = { x : int, y : int }
```

La primera línea dice: un valor de tipo `forma` es o bien `Circulo` con un entero (el radio), o bien `Rect` con un par de enteros (ancho y alto). Cada constructor lleva a lo sumo **una** carga útil (*payload*); si hay varios datos, la carga es una tupla, y `Rect of int * int` significa que `Rect` se aplica a un par: `Rect (3, 5)`. `Rojo`, `Verde` y `Azul` no llevan nada: son constantes. `'a opcion` es una suma **paramétrica**, con una variable de tipo como en el capítulo 10: puede llevar cualquier cosa o nada. El nombre de los constructores empieza con mayúscula, y el de los campos y variables con minúscula.

¿Por qué «algebraicos»? Porque los tipos se pueden **contar**, y el conteo se comporta como la aritmética. Un tipo con $n$ valores posibles tiene **cardinalidad** (*cardinality*) $n$, y se cumple lo siguiente.

**Definición 11.1** (cardinalidad de los tipos compuestos). Escribimos $|\tau|$ para el número de valores de un tipo $\tau$. Entonces $|\texttt{unit}| = 1$, $|\texttt{bool}| = 2$, y para tipos $A$ y $B$:

- el producto $A \times B$ (la tupla `A * B`) tiene $|A| \cdot |B|$ valores: hay que elegir un valor de $A$ **y** uno de $B$;
- la suma $A + B$ (dos constructores, uno con carga $A$ y otro con carga $B$) tiene $|A| + |B|$ valores: hay que elegir **uno u otro**;
- el tipo de las funciones $A \to B$ tiene $|B|^{|A|}$ valores observables: cada valor de $A$ puede ir a cualquiera de los de $B$.

Por ejemplo, `bool * bool` tiene $2 \cdot 2 = 4$ valores, `color` tiene 3, y `color * bool` tiene 6. Un tipo con dos constructores, `A of bool | B of bool * color`, tiene $2 + 6 = 8$. La función `bool -> bool` tiene $2^2 = 4$ posibilidades: la identidad, `not`, la que devuelve siempre `true` y la que devuelve siempre `false`. Y `color -> bool` tiene $2^3 = 8$. Un tipo **sin constructores** tiene 0 valores: no se puede construir ninguno, y por eso sirve para marcar lo imposible. `unit` hace de 1 en el producto: `A * unit` tiene los mismos $|A|$ valores que `A`, y la suma con el tipo vacío tampoco cambia nada. Son las leyes de la aritmética, y valen como **isomorfismos de tipos**: hay una conversión en cada dirección que no pierde información. Por ejemplo, $(A + B) \times C$ y $A \times C + B \times C$ son isomorfos, es la distributividad.

*Diagrama: **Una suma de productos.** El tipo `forma` es una suma: dos cajas con etiqueta (`Circulo` y `Rect`) de las que existe una sola a la vez. La caja `Circulo` guarda un entero. La caja `Rect` es un producto: una bandeja con dos compartimientos, ancho y alto, que existen juntos. Debajo, el conteo con un tipo pequeño: si el entero fuera un `bool`, `Circulo` tendría 2 valores, `Rect` tendría $2 \cdot 2 = 4$ y la suma tendría $2 + 4 = 6$.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html#11-diagrama-1))

La lista de Ceiba es la suma más famosa. `'a list` es `[]` **o** `x :: resto`, es decir, $L(a) = 1 + a \cdot L(a)$. Si se resuelve esa ecuación como si fuera álgebra, $L = 1/(1 - a) = 1 + a + a^2 + a^3 + \cdots$, que se lee: una lista es vacía, o tiene un elemento, o dos, o tres... Con un resultado serio: la **derivada** de un tipo (McBride) describe un recorrido con «cursor», y está en las preguntas para investigar.

Las reglas de tipos de la versión 0.7 para tuplas y constructores son las que la intuición pide. Para cada constructor $K$ declarado en `type ... T = ... | K of τ | ...`, el entorno de declaraciones $\Sigma$ recuerda que $K$ toma un $\tau$ y produce un $T$:

$$
\dfrac{\Gamma \vdash e_1 : \tau_1 \qquad \cdots \qquad \Gamma \vdash e_n : \tau_n}{\Gamma \vdash (e_1, \dots, e_n) : \tau_1 * \cdots * \tau_n}\;\textsf{T-Tupla} \qquad\qquad \dfrac{\Sigma(K) = \forall \bar\alpha.\ \tau \to T\,\bar\alpha \qquad \Gamma \vdash e : \tau[\bar\alpha := \bar\sigma]}{\Gamma \vdash K\ e : T\,\bar\sigma}\;\textsf{T-Con}
$$

La semántica de paso grande no cambia de forma: se evalúa la carga y se envuelve en el constructor, tal como se evalúan los elementos de una tupla.

$$
\dfrac{\rho \vdash e_1 \Downarrow v_1 \qquad \cdots \qquad \rho \vdash e_n \Downarrow v_n}{\rho \vdash (e_1, \dots, e_n) \Downarrow (v_1, \dots, v_n)}\;\textsf{E-Tupla} \qquad\qquad \dfrac{\rho \vdash e \Downarrow v}{\rho \vdash K\ e \Downarrow K\ v}\;\textsf{E-Con}
$$

Un valor `K v` es un valor y no se reduce más: el constructor no es una función que calcula, es una **marca**. En la sintaxis abstracta del capítulo 2 se agregan los nodos `Tupla` y `Con`, y el intérprete de TypeScript los evalúa en dos líneas (el fragmento completo está en la sección siguiente).

Un detalle de diseño: la declaración `type` es **generativa**. Si se escriben dos declaraciones con la misma forma, `type a = P | Q` y `type b = P | Q`, resultan dos tipos distintos, y el segundo oculta los constructores del primero. Un valor `P` creado después de la segunda declaración tiene tipo `b`, y pasarlo a una función que pide un `a` es un error de tipo.

## Coincidencia de patrones y la verificación de exhaustividad

Un valor de un tipo suma solo se usa **mirando su etiqueta**. La herramienta para eso es el **`match`**, la **coincidencia de patrones** (*pattern matching*): se compara un valor con una lista de **patrones**, el primero que encaja gana, y las variables del patrón quedan ligadas a las partes del valor.

```
type forma = Circulo of int | Rect of int * int

let area f =
  match f with
  | Circulo r -> 3 * r * r
  | Rect (a, b) -> a * b

area (Rect (3, 5))
```

Como Ceiba solo tiene enteros, el área del círculo usa 3 en vez de $\pi$. `area (Rect (3, 5))` da 15. Los patrones de la versión 0.7 son estos:

$$
p \;::=\; \_ \;\mid\; x \;\mid\; n \;\mid\; \texttt{true} \;\mid\; \texttt{false} \;\mid\; \texttt{()} \;\mid\; (p, \dots, p) \;\mid\; K \;\mid\; K\ p \;\mid\; \texttt{[]} \;\mid\; p\ \texttt{::}\ p
$$

El comodín `_` encaja con todo y no liga nada; una variable $x$ encaja con todo y se liga; un literal solo encaja consigo mismo; un patrón con constructor encaja si el valor tiene ese constructor **y** la carga encaja con el subpatrón. Los patrones se anidan a la profundidad que se quiera: `Nodo (Hoja, x, Hoja)` reconoce un árbol con un solo elemento.

La semántica separa dos cosas. La primera es el juicio $v \triangleright p \rightsquigarrow \rho'$, «el valor $v$ encaja con el patrón $p$ y produce las ligaduras $\rho'$»:

$$
\dfrac{}{v \triangleright x \rightsquigarrow [x \mapsto v]}\;\textsf{M-Var} \qquad \dfrac{}{v \triangleright \_ \rightsquigarrow \emptyset}\;\textsf{M-Comodín} \qquad \dfrac{v \triangleright p \rightsquigarrow \rho'}{K\ v \triangleright K\ p \rightsquigarrow \rho'}\;\textsf{M-Con} \qquad \dfrac{v_1 \triangleright p_1 \rightsquigarrow \rho_1 \quad \cdots \quad v_n \triangleright p_n \rightsquigarrow \rho_n}{(v_1, \dots, v_n) \triangleright (p_1, \dots, p_n) \rightsquigarrow \rho_1 \cup \cdots \cup \rho_n}\;\textsf{M-Tupla}
$$

La segunda es la regla del `match`, que prueba los casos **en orden**:

$$
\dfrac{\rho \vdash e \Downarrow v \qquad v \triangleright p_i \rightsquigarrow \rho_i \qquad \forall j < i.\ v \not\triangleright p_j \qquad \rho, \rho_i \vdash e_i \Downarrow v'}{\rho \vdash \texttt{match}\ e\ \texttt{with}\ |\ p_1 \to e_1 \ |\ \cdots\ |\ p_n \to e_n \Downarrow v'}\;\textsf{E-Match}
$$

Si ningún patrón encaja, ninguna regla aplica: el programa se **atasca**, igual que `1 + true` en el capítulo 9. Los intérpretes lo muestran como un error en ejecución (en Ceiba, `Error: ningún caso del match acepta el valor …`). El fragmento de TypeScript que implementa lo anterior es corto. Hay un detalle de ingeniería: el entorno vacío es `null`, así que el fallo de la coincidencia no puede ser `null`, y se usa `undefined`.

```
// Ceiba 0.7 agrega dos clases de valor a las del capítulo 3
type Valor = number | boolean | Clausura | Lista
  | { clase: "tupla"; elems: Valor[] }
  | { clase: "con"; k: string; arg: Valor | null };

// Patrones de Ceiba 0.7
type Pat =
  | { p: "Comodin" }
  | { p: "Var"; nombre: string }
  | { p: "Num"; n: number }
  | { p: "Nil" }
  | { p: "Cons"; cabeza: Pat; cola: Pat }
  | { p: "Tupla"; elems: Pat[] }
  | { p: "Con"; k: string; arg: Pat | null };

// v ⊳ p ⇝ ρ': el entorno ampliado con las variables del patrón, o undefined si no coincide
// (el entorno vacío es null, así que el fallo no puede ser null)
function coincide(p: Pat, v: Valor, entorno: Entorno): Entorno | undefined {
  switch (p.p) {
    case "Comodin": return entorno;
    case "Var": return { nombre: p.nombre, valor: v, padre: entorno };
    case "Num": return v === p.n ? entorno : undefined;
    case "Nil": return typeof v === "object" && v.clase === "nil" ? entorno : undefined;
    case "Cons": {
      if (typeof v !== "object" || v.clase !== "cons") return undefined;
      const e1 = coincide(p.cabeza, v.cabeza, entorno);
      return e1 === undefined ? undefined : coincide(p.cola, v.cola, e1);
    }
    case "Tupla": {
      if (typeof v !== "object" || v.clase !== "tupla") return undefined;
      let e: Entorno | undefined = entorno;
      for (let i = 0; i < p.elems.length && e !== undefined; i++) e = coincide(p.elems[i], v.elems[i], e);
      return e;
    }
    case "Con":
      if (typeof v !== "object" || v.clase !== "con" || v.k !== p.k) return undefined;
      return p.arg === null ? entorno : coincide(p.arg, v.arg!, entorno);
  }
}

// en evaluar(e, entorno), los casos nuevos (los demás son los de los capítulos 3 a 5):
//   Tupla: { clase: "tupla", elems: e.elems.map(x => evaluar(x, entorno)) }
//   Con:   { clase: "con", k: e.k, arg: e.arg === null ? null : evaluar(e.arg, entorno) }
case "Match": {
  const v = evaluar(e.escrutinio, entorno);
  for (const caso of e.casos) {
    const ext = coincide(caso.pat, v, entorno);
    if (ext !== undefined) return evaluar(caso.cuerpo, ext);
  }
  throw new Error("Error: ningún caso del match acepta el valor " + mostrar(v)); // mostrar escribe un valor como texto
}
```

Con `match`, `primos.ceiba` llega a su **versión 1.0**. El único cambio es `filter`, que deja de preguntar `es_vacia`, `cabeza` y `cola` por separado y lo hace todo con un patrón:

```
-- primos.ceiba, versión 1.0
let rec filter p xs =
  match xs with
  | [] -> []
  | x :: resto -> if p x then x :: filter p resto else filter p resto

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

El resultado es el mismo, `[2, 3, 5, 7, 11, 13, 17, 19, 23, 29]`: 10 primos, 31 llamadas a `filter`, 31 a `rango`, 30 a `es_primo` y 55 a `sin_divisor`. El tipo inferido de `filter` también es el mismo, `('a -> bool) -> 'a list -> 'a list`. Lo que cambió es la **seguridad**: en la versión 0.3, `cabeza xs` sobre una lista vacía era un error en ejecución que dependía de acordarse de preguntar `es_vacia` antes. Con el patrón `x :: resto`, las variables `x` y `resto` solo existen en el caso en que la lista **no** es vacía, así que el error no se puede escribir.

Queda la pregunta incómoda: ¿y si el programador olvida un caso? Si en `filter` se borrara la línea `| [] -> []`, la primera llamada con una lista vacía se atascaría, y solo en esa ejecución. Se quiere un verificador que lo avise **antes**, y eso es la **verificación de exhaustividad** (*exhaustiveness check*): un `match` es **exhaustivo** si todo valor posible de su tipo encaja con algún patrón. La versión práctica la publicó Luc Maranget en 2007 («Warnings for pattern matching») y es la que usan OCaml y, con variantes, Rust y muchos otros.

La idea es la misma que el análisis por casos. Se organizan los patrones de los casos en una **matriz** $P$, una fila por caso y una columna por componente del valor (para una tupla, una columna por elemento; para una carga con constructor, las columnas se ensanchan al «abrir» el constructor). Un vector de patrones $q$ es **útil** respecto a $P$ si existe un valor que encaja con $q$ y con **ninguna** fila de $P$. Con eso:

- el `match` es exhaustivo si y solo si el comodín $(\_)$ **no** es útil respecto a la matriz de sus casos;
- el caso $i$ es **redundante** (nunca se ejecuta) si $p_i$ **no** es útil respecto a las filas anteriores.

La función $\mathrm{util}(P, q)$ se calcula por casos sobre el primer patrón de $q$. Se necesita la **especialización** $S(c, P)$: las filas de $P$ que aplican cuando el primer valor empieza con el constructor $c$, con el constructor «abierto» (sus argumentos pasan a ser columnas) y las filas con comodín en el primer lugar expandidas con tantos comodines como argumentos tenga $c$.

1. Si $q$ no tiene columnas: $\mathrm{util}(P, ()) = (P \text{ no tiene filas})$. Un vector vacío encaja con el valor vacío, y encaja con alguna fila si hay filas.
2. Si $q_1 = c(r_1, \dots, r_a)$: $\mathrm{util}(P, q) = \mathrm{util}(S(c, P),\ (r_1, \dots, r_a, q_2, \dots))$.
3. Si $q_1 = \_$ y los constructores que aparecen en la primera columna de $P$ forman la **firma completa** del tipo (todos los constructores): $\mathrm{util}(P, q) = \bigvee_c \mathrm{util}(S(c, P),\ (\_^a, q_2, \dots))$, donde $a$ es la aridad de $c$.
4. Si $q_1 = \_$ y la firma **no** está completa: $\mathrm{util}(P, q) = \mathrm{util}(D(P),\ (q_2, \dots))$, con la **matriz por defecto** $D(P)$: las filas con comodín en la primera columna, sin esa columna.

**Teorema 11.2** (corrección de la prueba de utilidad). Para toda matriz $P$ y vector $q$ de patrones del mismo tipo, $\mathrm{util}(P, q)$ es verdadero si y solo si existe un vector de valores que encaja con $q$ y con ninguna fila de $P$. En particular, $\mathrm{util}(P, (\_))$ es falso exactamente cuando el `match` de matriz $P$ es exhaustivo.

**Demostración · [Teorema 11.2](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html#c11-teo-util).** Por inducción sobre la medida $\mu(P, q) = (s, n)$ con el orden lexicográfico, donde $s$ es la suma de los tamaños de todos los patrones de $P$ y de $q$ (el comodín y las variables miden 0, y $c(p_1, \dots, p_a)$ mide $1 + \sum_i |p_i|$) y $n$ es el número de columnas de $q$. Es un orden bien fundado, y en cada llamada recursiva la medida decrece, como se comprueba en cada caso.

*Caso 1.* Sin llamadas recursivas. Con cero columnas hay un único vector de valores, el vacío, que encaja con $q = ()$. Encaja con alguna fila si y solo si $P$ tiene al menos una, así que existe un valor sin fila si y solo si $P$ no tiene filas.

*Caso 2.* Un vector de valores $(c(w_1, \dots, w_a), v_2, \dots)$ encaja con $q$ si y solo si $(w_1, \dots, w_a, v_2, \dots)$ encaja con $(r_1, \dots, r_a, q_2, \dots)$. Encaja con una fila $f$ de $P$ si y solo si $f$ tiene $c(s_1, \dots, s_a)$ en el primer lugar y $(w, v_2, \dots)$ encaja con $(s, f_2, \dots)$, o $f$ tiene $\_$ en el primer lugar y $(v_2, \dots)$ encaja con $(f_2, \dots)$, lo que equivale a que $(w, v_2, \dots)$ encaje con $(\_^a, f_2, \dots)$. Esas son exactamente las filas de $S(c, P)$. Un valor sin fila para $(P, q)$ es entonces un valor sin fila para $(S(c, P), q')$. La medida decrece: $q$ pierde el constructor $c$ (1 menos en $s$), y $S(c, P)$ no tiene patrones de más, porque las filas con comodín se expanden con comodines, que miden 0, y las demás pierden su $c$ o se descartan. Se aplica la hipótesis de inducción.

*Caso 3.* Un valor que encaja con $q = (\_, q_2, \dots)$ empieza con algún constructor $c$ de la firma. Por el caso 2 aplicado a cada $c$, existe un valor sin fila si y solo si existe para algún $c$. La disyunción recorre toda la firma, así que no se pierde ninguno. La medida decrece en cada llamada: $q$ no cambia de tamaño ($\_$ mide 0, igual que los $a$ comodines), pero como la firma está completa, cada constructor $c$ aparece en alguna fila de la primera columna, y esa fila pierde su $c$ al especializar; las demás filas no crecen. Así $s$ baja en 1 como mínimo.

*Caso 4.* Sea $\Sigma$ el conjunto de constructores de la primera columna de $P$, que no cubre la firma: hay un constructor $c_0 \notin \Sigma$. (Si el tipo tiene infinitos valores, como los enteros, la firma nunca está completa.) Una fila de $P$ con constructor en la primera columna no puede encajar con un valor que empiece con $c_0$; solo encajan las filas con comodín, que son las de $D(P)$. Si existe un vector $(v_2, \dots)$ sin fila de $D(P)$ que encaje con $(q_2, \dots)$, entonces $(c_0(\dots), v_2, \dots)$ encaja con $q$ y con ninguna fila de $P$. Recíprocamente, si existe un valor sin fila para $(P, q)$, sus componentes $(v_2, \dots)$ no encajan con ninguna fila de $D(P)$ (si encajaran con una, esa fila, con su comodín, habría encajado con el valor completo) y encajan con $(q_2, \dots)$. La medida decrece: $q$ pierde una columna (que medía 0), y $D(P)$ descarta filas y la primera columna, que solo tenía comodines, así que $s$ no crece y $n$ baja en 1. $\blacksquare$

∎

Un ejemplo con dos columnas. El `match` sobre un par de booleanos `match (a, b) with | (true, _) -> 1 | (_, true) -> 2` tiene la matriz $P$ de dos filas, $(\texttt{true}, \_)$ y $(\_, \texttt{true})$. Se pregunta si $q = (\_, \_)$ es útil. La primera columna de $P$ menciona solo $\texttt{true}$, que no cubre la firma $\{\texttt{true}, \texttt{false}\}$: caso 4. La matriz por defecto $D(P)$ conserva las filas con comodín en la primera columna, quitándola: queda la sola fila $(\texttt{true})$, la segunda original. Ahora se pregunta $\mathrm{util}([(\texttt{true})], (\_))$: otra vez la columna menciona solo $\texttt{true}$, firma incompleta, y la matriz por defecto no tiene filas, porque ninguna empieza con comodín. El caso 1 dice que $\mathrm{util}([\,], ())$ es verdadero: no hay filas. Así que el comodín es útil: existe un valor sin cubrir, y se lee del camino, tomando en cada columna el constructor que faltaba: $(\texttt{false}, \texttt{false})$. Un verificador real imprime justo eso: «falta `(false, false)`».

*Diagrama: **La prueba de utilidad sobre `(true, _)` y `(_, true)`.** A la izquierda, los cuatro valores posibles del par (`true,true`, `true,false`, `false,true`, `false,false`) y qué fila cubre cada uno: la primera fila cubre los dos que empiezan con `true`, la segunda cubre los dos que terminan con `true`, y el valor `false,false` queda sin cubrir (en rojo). A la derecha, el camino de la recursión: la primera columna solo menciona `true` (firma incompleta), se pasa a la matriz por defecto, que otra vez deja el caso `false` sin filas, y el vector vacío sin filas es útil.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html#11-diagrama-2))

La implementación es corta; los patrones llevan, junto a cada constructor, la **firma** de su tipo (la lista de todos los constructores con su aridad).

```
type Firma = { nombre: string; aridad: number }[]; // todos los constructores del tipo
type P = "_" | { con: string; args: P[]; firma: Firma };

const comodines = (n: number): P[] => Array.from({ length: n }, () => "_" as P);

// S(c, filas): las filas que aplican cuando el primer valor empieza con el constructor c
function especializar(filas: P[][], c: string, aridad: number): P[][] {
  const salida: P[][] = [];
  for (const [cabeza, ...resto] of filas) {
    if (cabeza === "_") salida.push([...comodines(aridad), ...resto]);
    else if (cabeza.con === c) salida.push([...cabeza.args, ...resto]);
  }
  return salida;
}

// ¿existe un valor que encaje con q y con ninguna fila?
function util(filas: P[][], q: P[]): boolean {
  if (q.length === 0) return filas.length === 0;
  const [cabeza, ...resto] = q;
  if (cabeza !== "_") return util(especializar(filas, cabeza.con, cabeza.args.length), [...cabeza.args, ...resto]);
  const vistos = filas.map(f => f[0]).filter((p): p is Exclude<P, "_"> => p !== "_");
  const firma = vistos.length > 0 ? vistos[0].firma : null;
  if (firma !== null && firma.every(s => vistos.some(p => p.con === s.nombre)))
    return firma.some(s => util(especializar(filas, s.nombre, s.aridad), [...comodines(s.aridad), ...resto]));
  const sinCabeza = filas.filter(f => f[0] === "_").map(f => f.slice(1)); // matriz por defecto
  return util(sinCabeza, resto);
}

const exhaustivo = (filas: P[][]): boolean => !util(filas, filas[0].map(() => "_" as P)); // un comodín por columna
```

Con la firma `forma` de tres constructores, un `match` que solo menciona `Circulo` y `Rect` da `exhaustivo(...) === false`, y al agregar `Triangulo` da `true`. En el peor caso es exponencial en el número de columnas, porque la rama 3 abre un camino por constructor, pero los programas reales no lo provocan.

> **Laboratorio interactivo: Agrega un caso a un tipo suma de Ceiba y mira qué `match` el verificador marca como incompletos**
>
> Elige un programa de ejemplo o escribe el tuyo: el laboratorio aplica la prueba de utilidad a cada `match` y dibuja los constructores del tipo, en verde si los casos los cubren, en ámbar si solo los cubren con una condición más fina en la carga y en rojo si faltan. Abajo salen los casos redundantes y un valor que ningún caso cubre. Empieza con `forma`, agrega un constructor `Triangulo of int * int * int` a la declaración y mira cómo `area` se marca como incompleto; después agrega el caso y vuelve a verde. Al final se ejecuta la expresión: con un caso faltante, el programa se atasca con el valor que nadie previó.
>
> El verificador aplica la prueba de utilidad de Maranget a cada `match`: si existe un valor que ningún caso cubre, el `match` es incompleto y se muestra uno. Los casos marcados «de sobra» nunca se ejecutan. Al final se ejecuta el programa de verdad: un caso que falta se convierte en un error cuando llega el valor que nadie previó.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html#11-lab-1

### Práctica (en el navegador): Un `match` incompleto, en OCaml y en Rust

Vas a ver dos compiladores reales detectar el caso que falta, sin instalar nada.

1. Abre el *playground* de OCaml, [ocaml.org/play](https://ocaml.org/play), y pega este programa:

```
type forma = Circulo of int | Rect of int * int | Triangulo of int * int * int

let area f =
  match f with
  | Circulo r -> 3 * r * r
  | Rect (a, b) -> a * b
```

2. Ejecútalo y lee el mensaje que aparece en la consola. Agrega la línea `| Triangulo (a, b, c) -> a + b + c` y vuelve a ejecutarlo.
3. Abre el *playground* de Rust, [play.rust-lang.org](https://play.rust-lang.org/), y pega el programa equivalente:

```
enum Forma { Circulo(i32), Rect(i32, i32), Triangulo(i32, i32, i32) }

fn area(f: Forma) -> i32 {
    match f {
        Forma::Circulo(r) => 3 * r * r,
        Forma::Rect(a, b) => a * b,
    }
}

fn main() {
    println!("{}", area(Forma::Rect(3, 5)));
}
```

4. Pulsa «Run», lee el error y agrega el caso `Forma::Triangulo(a, b, c) => a + b + c,`.

**Qué observar:** OCaml no rechaza el programa: lo acepta con una advertencia (*warning 8*, «este patrón no es exhaustivo») que además muestra un ejemplo de lo que no se cubre, algo como `Triangulo (_, _, _)`, que es el valor que construye la prueba de utilidad. Rust es más estricto: el `match` no exhaustivo es un **error** de compilación (E0004) y el programa no corre hasta cubrir el caso. En los dos, con el caso agregado el mensaje desaparece.

## Tipos recursivos: listas y árboles en Ceiba

Un tipo suma puede mencionarse a sí mismo en la carga de sus constructores. Es un **tipo recursivo** (*recursive type*). La lista es el primero que se vio; los árboles son el siguiente.

```
type 'a arbol = Hoja | Nodo of 'a arbol * 'a * 'a arbol

let maximo a b = if a > b then a else b

let rec tamano t =
  match t with
  | Hoja -> 0
  | Nodo (izq, _, der) -> 1 + tamano izq + tamano der

let rec altura t =
  match t with
  | Hoja -> 0
  | Nodo (izq, _, der) -> 1 + maximo (altura izq) (altura der)

let rec insertar x t =
  match t with
  | Hoja -> Nodo (Hoja, x, Hoja)
  | Nodo (izq, y, der) ->
      if x < y then Nodo (insertar x izq, y, der)
      else if x > y then Nodo (izq, y, insertar x der)
      else t

let rec anexar a b =
  match a with
  | [] -> b
  | x :: xs -> x :: anexar xs b

let rec en_orden t =
  match t with
  | Hoja -> []
  | Nodo (izq, x, der) -> anexar (en_orden izq) (x :: en_orden der)

en_orden (insertar 2 (insertar 3 (insertar 1 Hoja)))
```

El último programa da `[1, 2, 3]`: `insertar` mantiene el árbol ordenado (los menores a la izquierda, los mayores a la derecha) y `en_orden` lo recorre de izquierda a derecha. Fíjate en que cada función tiene **un caso por constructor**, y que el caso recursivo llama a la función sobre las partes que son del mismo tipo. Es la **recursión estructural** del capítulo 3: la forma del programa copia la forma del tipo. Los tipos que infiere el capítulo 10 son `tamano : 'a arbol -> int`, `altura : 'a arbol -> int`, `en_orden : 'a arbol -> 'a list` e `insertar : int -> int arbol -> int arbol`, porque `<` compara enteros.

*Diagrama: **Un árbol de Ceiba y su tipo.** A la izquierda, el valor `Nodo (Nodo (Hoja, 1, Hoja), 2, Nodo (Hoja, 3, Hoja))` dibujado como árbol: los constructores `Nodo` son círculos con su valor y las `Hoja` son cuadritos. Debajo, sus medidas: `tamano` = 3, `altura` = 2. A la derecha, el tipo como ecuación: $T(a) = 1 + T(a) \cdot a \cdot T(a)$, con los tres factores del producto marcados en el mismo color que las tres ramas del nodo.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html#11-diagrama-3))

¿Qué hace posible que el tipo se mencione a sí mismo, si en el capítulo 10 el verificador rechazaba `'a = 'a list` con «tipo infinito»? La diferencia es el **constructor**. Un tipo sin constructor que fuera igual a una lista de sí mismo sería un tipo infinito: $\alpha = \alpha\ \texttt{list}$ no tiene solución finita, y la comprobación de ocurrencia lo detecta. Pero en `type 'a arbol = Hoja | Nodo of ...`, la ecuación se resuelve **con una marca**: un valor de tipo `arbol` es siempre un `Hoja` o un `Nodo`, y para ver su contenido hay que «abrirlo» con `match`. La teoría llama **isorecursivos** (*iso-recursive*) a los tipos en que el paso entre $\mu\alpha.\,T$ y su despliegue $T[\alpha := \mu\alpha.\,T]$ es una operación explícita (el constructor *dobla* y el `match` *desdobla*), y **equirrecursivos** (*equi-recursive*) a los que consideran los dos iguales sin marca. ML (*Meta Language*, la familia de OCaml y Standard ML), Haskell y Rust usan la primera, porque se infiere y se verifica sin complicaciones; los tipos estructurales de TypeScript se acercan más a la segunda.

Como los valores se construyen por una cantidad finita de constructores, se razona sobre ellos por **inducción estructural** (el capítulo 3 la usó sobre expresiones, y la [inducción y recursión de Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html) la presenta en general): para probar algo de todo árbol, basta probarlo para `Hoja` y, suponiendo que vale para los dos subárboles, probarlo para `Nodo`. Con eso se prueba una propiedad útil, la que dice que un árbol de altura $h$ no puede tener más de $2^h - 1$ elementos.

**Teorema 11.3** (el tamaño de un árbol está acotado por su altura). Para todo árbol $t$, $\texttt{tamano}(t) \le 2^{\texttt{altura}(t)} - 1$.

**Demostración · [Teorema 11.3](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html#c11-teo-arbol).** Por inducción estructural sobre $t$. Para `Hoja`: $\texttt{tamano} = 0$ y $2^0 - 1 = 0$, así que $0 \le 0$. Para $t = \texttt{Nodo}(l, x, r)$ suponemos, por hipótesis de inducción, que $\texttt{tamano}(l) \le 2^{h_l} - 1$ y $\texttt{tamano}(r) \le 2^{h_r} - 1$, donde $h_l$ y $h_r$ son las alturas. Sea $m = \max(h_l, h_r)$, de modo que $\texttt{altura}(t) = 1 + m$ y $2^{h_l}, 2^{h_r} \le 2^m$. Entonces

$$
\texttt{tamano}(t) = 1 + \texttt{tamano}(l) + \texttt{tamano}(r) \le 1 + (2^{h_l} - 1) + (2^{h_r} - 1) \le 1 + 2 \cdot 2^m - 2 = 2^{m+1} - 1 = 2^{\texttt{altura}(t)} - 1. \qquad \blacksquare
$$

∎

La cota es exacta en un árbol completo, y por eso un árbol de búsqueda balanceado con $n$ elementos tiene altura del orden de $\log_2 n$.

## Registros y subtipos por anchura y por profundidad

Un **registro** es un producto con nombres. En Ceiba 0.7 se declara con `type` y se usa con llaves y punto:

```
type punto = { x : int, y : int }

let origen = { x = 0, y = 0 }
let a = { x = 3, y = 4 }

a.x * a.x + a.y * a.y
```

Eso da 25, el cuadrado de la distancia de `a` al origen. Las reglas son las de la tupla con nombres. En Ceiba cada nombre de campo pertenece a **un solo** tipo registro (como en OCaml), de modo que `a.x` le dice a la inferencia del capítulo 10 que `a` es un `punto`, sin necesidad de más maquinaria. A cambio, Ceiba **no tiene subtipos**: un registro con un campo `z` de más no tiene tipo `punto`, y Ceiba no lo acepta donde se pide uno. Eso es una decisión de diseño, y para entender lo que Ceiba renuncia hay que mirar los lenguajes que sí tienen subtipos: Java, C#, TypeScript, Go, Kotlin o Scala.

Un tipo $S$ es **subtipo** (*subtype*) de $T$, escrito $S <: T$, si todo valor de $S$ puede usarse en cualquier lugar donde se espera un $T$. Es el **principio de sustitución de Liskov** (Barbara Liskov, 1987): si $S$ es subtipo de $T$, un programa que funciona con $T$ debe seguir funcionando cuando recibe un $S$. En las reglas de tipos aparece como una sola regla, la **subsunción** (*subsumption*):

$$
\dfrac{\Gamma \vdash e : S \qquad S <: T}{\Gamma \vdash e : T}\;\textsf{T-Sub}
$$

Esa regla no mira la forma de la expresión: se puede aplicar en cualquier lugar, y por eso la verificación se hace «dirigida por la sintaxis», con la subsunción incorporada en las reglas de aplicación. La relación $<:$ misma se define con sus reglas. Las primeras dos hacen que sea un **preorden** (*preorder*: reflexivo y transitivo, con lo que se vio en [órdenes parciales](https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html)):

$$
\dfrac{}{S <: S}\;\textsf{S-Refl} \qquad\qquad \dfrac{S <: U \qquad U <: T}{S <: T}\;\textsf{S-Trans}
$$

Para los registros hay tres maneras de ser más específico. Con un ejemplo que usa los nombres `animal`, `perro` y `gato` como tipos base, con `perro <: animal` y `gato <: animal` declarados de antemano:

- **Anchura** (*width*): un registro con más campos es subtipo del que tiene menos. `{ nombre : string, edad : int, ciudad : string } <: { nombre : string, edad : int }`. Quien espera un registro con `nombre` y `edad` no se queja de que haya un campo de más.
- **Profundidad** (*depth*): si cada campo del primero es subtipo del campo correspondiente del segundo, el registro es subtipo. `{ mascota : perro } <: { mascota : animal }`.
- **Permutación**: el orden de los campos no importa.

$$
\dfrac{\{l_i\}_{i \in 1..n} \subseteq \{k_j\}_{j \in 1..m} \qquad k_j = l_i \Rightarrow S_j <: T_i}{\{k_j : S_j\}_{j \in 1..m} <: \{l_i : T_i\}_{i \in 1..n}}\;\textsf{S-Reg}
$$

Las tres juntas caben en una sola regla: el supertipo $\{l_i : T_i\}$ pide ciertos campos, el subtipo tiene al menos esos (anchura, en cualquier orden) y cada campo compartido es subtipo del pedido (profundidad). Hay un extremo: el registro **vacío** `{ }` es supertipo de todos los registros (es el tipo `Top` de los registros), y muchos lenguajes tienen un `Top` general (`Object` en Java, `unknown` en TypeScript). Y el extremo opuesto, el tipo **vacío** `Bottom`, que es subtipo de todo, tiene su propia historia (está en las preguntas para investigar).

*Diagrama: **Subtipos de registros por anchura y por profundidad.** Tres rectángulos anidados como en una muñeca rusa: `{nombre, edad, ciudad}` dentro de `{nombre, edad}` dentro de `{nombre}`; las flechas de subtipo apuntan hacia afuera, hacia el tipo con menos exigencias (anchura). A la derecha, la profundidad: `{mascota: perro}` es subtipo de `{mascota: animal}` porque `perro <: animal`. Abajo, un contraejemplo marcado con una cruz roja: `{mascota: animal}` **no** es subtipo de `{mascota: perro}`, porque un animal cualquiera no es un perro.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html#11-diagrama-4))

Todas estas reglas parecen razonables mientras solo se **lee** de los registros. La profundidad es correcta solo porque los campos son inmutables: si se pudiera escribir en `mascota`, un registro `{ mascota : perro }` usado como `{ mascota : animal }` aceptaría un gato. Es el mismo problema de las referencias de la siguiente sección.

Las reglas de subtipos se pueden leer también con conjuntos. Si un tipo describe un conjunto de valores, $S <: T$ pide $\llbracket S \rrbracket \subseteq \llbracket T \rrbracket$, y de esa idea se obtiene la regla para las funciones, la más interesante de todas.

## Varianza: covarianza, contravarianza y el problema de los arreglos de Java

Si $S <: T$, ¿qué relación hay entre los tipos construidos con ellos, como `S list` y `T list`, o `S -> int` y `T -> int`? La **varianza** (*variance*) de un constructor de tipos describe cómo se propaga el subtipado:

- $F$ es **covariante** (*covariant*) si $S <: T$ implica $F\,S <: F\,T$: el orden se conserva.
- $F$ es **contravariante** (*contravariant*) si $S <: T$ implica $F\,T <: F\,S$: el orden se invierte.
- $F$ es **invariante** (*invariant*) si no implica ninguna de las dos: solo $F\,S$ y $F\,T$ iguales son compatibles.

Las listas inmutables son covariantes: una lista de perros se puede usar como una lista de animales, porque solo se leen elementos. Las funciones son las que sorprenden. Para que `f : S1 -> S2` se pueda usar donde se pide `T1 -> T2`, lo que `f` **recibe** debe poder aceptar todo lo que se le va a dar, y lo que `f` **devuelve** debe servir para todo lo que se espera:

$$
\dfrac{T_1 <: S_1 \qquad S_2 <: T_2}{S_1 \to S_2 <: T_1 \to T_2}\;\textsf{S-Flecha}
$$

El tipo del argumento se invierte (contravariante) y el del resultado se conserva (covariante). Por ejemplo, una función `animal -> perro`, que acepta cualquier animal y siempre devuelve un perro, **sirve** donde se pide `perro -> animal`: se le dará un perro (que es un animal, y ella lo acepta) y su resultado, un perro, es un animal. La inversa no funciona: una función `perro -> animal` no sirve donde se pide `animal -> perro`, porque se le podría dar un gato y no sabría qué hacer con él, y además devuelve un animal cuando se esperaba un perro.

**Teorema 11.4** (la regla S-Flecha es correcta). Si cada tipo denota el conjunto de sus valores, con $\llbracket A \to B \rrbracket = \{ f \mid \forall v \in \llbracket A \rrbracket.\ f\,v \in \llbracket B \rrbracket \}$, entonces $T_1 <: S_1$ y $S_2 <: T_2$ implican $\llbracket S_1 \to S_2 \rrbracket \subseteq \llbracket T_1 \to T_2 \rrbracket$.

**Demostración · [Teorema 11.4](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html#c11-teo-flecha).** Sea $f \in \llbracket S_1 \to S_2 \rrbracket$ y sea $v \in \llbracket T_1 \rrbracket$. Como $T_1 <: S_1$, $\llbracket T_1 \rrbracket \subseteq \llbracket S_1 \rrbracket$, así que $v \in \llbracket S_1 \rrbracket$. Por la definición de $f$, $f\,v \in \llbracket S_2 \rrbracket$. Como $S_2 <: T_2$, $f\,v \in \llbracket T_2 \rrbracket$. Como $v$ era cualquiera, $f \in \llbracket T_1 \to T_2 \rrbracket$. $\blacksquare$

∎

Hay una manera mecánica de calcular la varianza: contar **polaridades** (*polarities*). Un tipo $A$ aparece en posición positiva (covariante) o negativa (contravariante) dentro de un tipo mayor, y la polaridad se multiplica como los signos: cada vez que $A$ pasa al lado izquierdo de una flecha, la polaridad se invierte. En `A -> B`, $A$ es negativo. En `B -> A`, es positivo. En `(A -> B) -> C`, $A$ está a la izquierda de una flecha que a su vez está a la izquierda de otra: $(-)(-) = +$, covariante. Es lo que muestra la figura.

*Diagrama: **La polaridad de `A` en cuatro tipos.** Cuatro tipos en fila con la posición de `A` resaltada y su signo: `A list` (+, covariante), `A -> int` (−, contravariante), `int -> A` (+, covariante) y `(A -> int) -> int` (+, porque dos inversiones se cancelan). Debajo, un quinto caso en rojo: `A ref` (una celda en la que se puede leer y escribir) aparece con los dos signos a la vez, así que es **invariante**.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html#11-diagrama-5))

Ahora el caso de la celda mutable. Una referencia `A ref` se puede **leer** (produce un `A`, posición positiva) y **escribir** (recibe un `A`, posición negativa): tiene las dos polaridades y por tanto debe ser **invariante**. Si no, se rompe la seguridad. Java 1.0 (1996) hizo covariantes sus arreglos, y el costo es este:

```
String[] cs = new String[1];
Object[] os = cs;     // permitido: String[] <: Object[]
os[0] = 42;           // compila; falla al ejecutar con ArrayStoreException
```

El verificador acepta todo el programa. La seguridad se recupera con una **comprobación en ejecución** en cada escritura en un arreglo: el arreglo recuerda su tipo real (`String`) y rechaza el entero. En vez de un error de tipos antes de correr, hay una excepción durante la ejecución, y un costo constante en cada escritura. Los genéricos de Java (versión 5, 2004) son **invariantes**: una `List<String>` no es una `List<Object>`, y se recupera algo de flexibilidad con comodines (*wildcards*): `List<? extends Animal>` es covariante en el sitio de uso (se puede leer, no escribir) y `List<? super Perro>` es contravariante (se puede escribir, no leer). C#, Kotlin y Scala prefieren declarar la varianza en el **sitio de definición**: `out T` y `in T` en C# y Kotlin, `+T` y `-T` en Scala. TypeScript hace covariantes sus arreglos como Java (el mismo hueco, que se ve en la práctica) y desde la versión 4.7 permite escribir `in` y `out` en un tipo genérico; el capítulo de [genéricos de TypeScript](https://aaramirez.github.io/typescript/06-genericos.html) lo muestra en uso.

> **Laboratorio interactivo: El juego de la varianza: decide si un tipo de función es subtipo de otro y comprueba la respuesta con un contraejemplo**
>
> Elige un reto: ¿es `S` subtipo de `T`? Contesta sí o no y el laboratorio muestra la derivación con las reglas `S-Flecha`, `S-Reg` y las demás, nodo por nodo. También puedes escribir tus propios tipos con `animal`, `perro`, `gato`, `cachorro`, registros, `list`, `ref` y flechas. Con las casillas se prueban reglas equivocadas a propósito (los arreglos covariantes de Java, los parámetros covariantes): cuando una regla falsa dice «sí» donde la correcta dice «no», sale el programa corto que se rompe en ejecución.
>
> Se escriben tipos con `animal`, `perro`, `gato`, `cachorro`, `int`, `string`, `bool`, flechas `->`, registros `{ nombre : string, edad : int }`, `list` y `ref` (una celda mutable), con paréntesis. La derivación usa las reglas S-Refl, S-Reg, S-Flecha y las de `list` y `ref`. Marca una regla falsa y el verificador aceptará programas que se rompen: mira el contraejemplo.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html#11-lab-2

### Práctica (en el navegador): Los arreglos covariantes de TypeScript y el parámetro que sí es contravariante

Vas a ver en el *playground* público de TypeScript un hueco de seguridad y una regla que sí se respeta.

1. Abre [typescriptlang.org/play](https://www.typescriptlang.org/play) y pega:

```
const textos: string[] = ["hola"];
const mezcla: (string | number)[] = textos;
mezcla.push(42);
console.log(textos[0].toUpperCase());
console.log(textos[1].toUpperCase());
```

2. Mira que no haya errores subrayados y pulsa «Run» (o «Ejecutar») para ver la consola.
3. Borra todo y pega este segundo programa, con la opción `strict` activada (en «TS Config»):

```
type Animal = { nombre: string };
type Perro = { nombre: string; ladra: () => void };

const f: (p: Perro) => void = (p) => p.ladra();
const g: (a: Animal) => void = f;
```

4. Cambia `f` y `g` por una versión con la sintaxis de método, `type Caja = { m(a: Animal): void }`, y asigna `const h: Caja = { m(p: Perro) { p.ladra(); } };`.

**Qué observar:** en el primer programa TypeScript no marca ningún error y la segunda línea de salida falla con un `TypeError`, porque `textos[1]` es el número 42: el mismo hueco que `ArrayStoreException` en Java, sin siquiera la comprobación en ejecución. En el segundo programa, con `strict`, el verificador rechaza la asignación de `g` («Property 'ladra' is missing in type 'Animal'»): los parámetros de las funciones son contravariantes, como dice `S-Flecha`. Con la sintaxis de método del paso 4 el error **desaparece**: TypeScript trata los métodos de forma bivariante, por compatibilidad con código antiguo.

## Nominal o estructural, en teoría (la práctica está en TypeScript)

Queda por decidir **cuándo** $S <: T$ es verdadero a partir de los tipos, y hay dos respuestas.

En el **subtipado nominal** (*nominal subtyping*), $S <: T$ es verdadero solo si el programador lo **declaró**: `class Perro extends Animal`, `impl Trait for Tipo`, `struct S: Protocolo`. La relación es un grafo (normalmente un árbol o un **DAG**, *directed acyclic graph*: grafo dirigido sin ciclos) de nombres, y decidir $S <: T$ es buscar un camino en ese grafo. En el **subtipado estructural** (*structural subtyping*), $S <: T$ se decide mirando la **forma** de los dos tipos con reglas como `S-Reg` y `S-Flecha`, sin que nadie lo haya declarado. TypeScript, Go (con sus interfaces), OCaml (en sus objetos) y los registros de la teoría de esta sección son estructurales.

El ejemplo clásico de la desventaja estructural son las unidades: `{ valor : number }` sirve igual para centímetros que para pulgadas, y si un programa confunde unas con otras, el verificador de tipos no se queja. Nominalmente, `Centimetros` y `Pulgadas` son tipos distintos aunque ambos envuelvan un número. Muchos lenguajes estructurales ofrecen una salida, los tipos «de marca» (*branded types*) de TypeScript, que añaden un campo falso para volver nominal lo que se quiera.

La declaración `type` de Ceiba es nominal en la práctica: el programa `type a = P | Q` seguido de `type b = P | Q` define dos tipos distintos, aunque tengan los mismos constructores. Lo que Ceiba tiene de estructural son las **tuplas**: `int * bool` es el mismo tipo en cualquier parte del programa, sin necesidad de declararlo. La comparación completa, con código, está en el capítulo de [tipado estructural de TypeScript](https://aaramirez.github.io/typescript/04-tipado-estructural.html).

## Tipos abstractos y existenciales

En este capítulo «tipo de datos algebraico» y «tipo abstracto de datos» (*abstract data type*) son cosas distintas, y conviene separarlas bien. El tipo **algebraico** deja la representación **a la vista**: quien recibe un `forma` puede mirar adentro con `match`. Un **tipo abstracto** (*abstract type*) la **esconde**: quien recibe un contador no sabe si por dentro es un entero, una lista de marcas o una celda mutable, y solo puede usarlo con las operaciones que el autor ofrece.

Hay una manera de decirlo con tipos: la interfaz de un contador es un registro de operaciones sobre un tipo $\alpha$ que **alguien** eligió pero que nadie más ve.

$$
\exists \alpha.\ \{\ \texttt{nuevo} : \alpha,\ \ \texttt{incrementar} : \alpha \to \alpha,\ \ \texttt{valor} : \alpha \to \texttt{int}\ \}
$$

Es un **tipo existencial** (*existential type*): «existe un tipo $\alpha$ tal que se tienen estas operaciones sobre él». Se crea un valor del tipo existencial **empacando** una representación concreta con sus operaciones, y se usa **desempacando** el paquete, con un nombre fresco para $\alpha$ que no se puede igualar a ningún tipo conocido:

$$
\dfrac{\Gamma \vdash e : \tau[\alpha := \sigma]}{\Gamma \vdash \mathsf{pack}\ \langle \sigma, e \rangle\ \mathsf{as}\ \exists\alpha.\tau\ :\ \exists\alpha.\tau}\;\textsf{T-Empacar} \qquad\quad \dfrac{\Gamma \vdash e_1 : \exists\alpha.\tau \qquad \Gamma,\ \alpha,\ x{:}\tau \vdash e_2 : \rho \qquad \alpha \notin \mathrm{FV}(\rho)}{\Gamma \vdash \mathsf{unpack}\ \langle \alpha, x \rangle = e_1\ \mathsf{in}\ e_2 : \rho}\;\textsf{T-Desempacar}
$$

La condición $\alpha \notin \mathrm{FV}(\rho)$ es la que **impide que la representación se escape**: el tipo del resultado no puede mencionar $\alpha$. Quien desempaca un contador puede incrementarlo tres veces y pedir su `valor`, que es un `int`; no puede sacar el $\alpha$ y tratarlo como un entero, porque el verificador no sabe que lo es. La consecuencia es poderosa: se puede cambiar la representación del contador (de un entero a una lista de marcas) y ningún programa cliente deja de funcionar. Es la **independencia de la representación** (*representation independence*), formulada por John Reynolds en 1983 con su teorema de parametricidad, y que explica por qué los tipos abstractos son la base de la modularidad. La observación de que los tipos abstractos **son** tipos existenciales es de John Mitchell y Gordon Plotkin (1988).

*Diagrama: **Un paquete existencial.** A la izquierda, el autor del contador: dos implementaciones distintas, una con un `int` y otra con una lista de marcas, cada una con sus tres operaciones. En el centro, la interfaz que las dos exponen, $\exists\alpha.\{\texttt{nuevo}, \texttt{incrementar}, \texttt{valor}\}$, dibujada como una caja opaca con tres perillas. A la derecha, el cliente: solo ve las perillas, no el contenido de la caja. Las flechas del cliente hacia la caja son las únicas que existen; la representación interna no se puede nombrar desde afuera.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html#11-diagrama-6))

Los existenciales aparecen con otros nombres en todas partes. Los módulos de ML (la familia de OCaml) con tipos abstractos (`module type CONTADOR = sig type t ... end`), que Ceiba 1.0 tendrá en el [capítulo 14](https://aaramirez.github.io/lenguajes-de-programacion/14-objetos-modulos-y-macros.html), son existenciales: `type t` sin definición es el $\alpha$. Los objetos y las interfaces de Java y C# lo son (el tipo de la clase concreta se oculta tras la interfaz), igual que los `dyn Trait` de Rust y los tipos `impl Trait` en la posición de retorno. Y, como en la correspondencia de Curry-Howard del capítulo 9, el tipo existencial es el $\exists$ de las proposiciones.

> **Un caso real.** Un equipo de una tienda en línea modelaba el estado de un pedido con una cadena de texto: `"pendiente"`, `"pagado"`, `"enviado"`. Cada función que miraba el estado comparaba cadenas, y una errata como `"pagdo"` pasaba el verificador y solo se descubría cuando un pedido quedaba atascado. Lo reescribieron como una suma, `Pendiente | Pagado | Enviado of guia | Cancelado of motivo`. La primera vez que se agregó un estado nuevo, `Devuelto`, el compilador marcó todos los `match` que no lo cubrían: una lista de lugares que revisar, entregada antes de ejecutar nada.

> **En la práctica.** **Dónde vive esto.** Las sumas con exhaustividad están en los `enum` de Rust y Swift (con carga asociada), en las clases `sealed` de Kotlin y Scala, en las interfaces `sealed` con `switch` por patrones de Java (finalizado en Java 21) y en las uniones discriminadas de TypeScript, donde se logra el mismo efecto con un caso final que asigna el valor a `never`. Python tiene `match` desde la 3.10, pero no comprueba la exhaustividad. La varianza se declara en el sitio de definición en C#, Kotlin y Scala, y en el sitio de uso con los comodines de Java.

## Ejercicios

**Ejercicio 11.1** ★☆☆. Cuenta los valores del tipo `type t = A | B of bool | C of bool * bool`, y los de la función `t -> bool`.

**Pista.** Cada constructor aporta la cardinalidad de su carga: 1 si no lleva carga, 2 si lleva un `bool`, el producto si lleva una tupla. La función tiene $|B|^{|A|}$ posibilidades.

**Solución.** $|t| = 1 + 2 + 2 \cdot 2 = 7$. La función `t -> bool` tiene $2^7 = 128$ posibilidades.

**Ejercicio 11.2** ★☆☆. Dado `type 'a opcion = Nada | Algo of 'a`, el programa `match (o, b) with | (Algo _, true) -> 1 | (Nada, _) -> 2` para `o : int opcion` y `b : bool`, ¿es exhaustivo? Si no, da un valor que no cubre.

**Pista.** Arma la matriz con dos filas y dos columnas, y aplica la prueba de utilidad empezando por la primera columna.

**Solución.** No lo es. La primera columna menciona `Algo` y `Nada`, la firma completa, así que se prueba cada constructor. Con `Nada` la segunda fila cubre todo. Con `Algo`, la especialización conserva solo la primera fila, que queda como $(\_, \texttt{true})$, y a la segunda columna le falta `false`: no se cubre `(Algo 0, false)`, ni ningún `(Algo _, false)`.

**Ejercicio 11.3** ★★☆. Demuestra por inducción estructural que $\texttt{altura}(t) \le \texttt{tamano}(t)$ para todo árbol $t$.

**Pista.** En el caso `Nodo`, la altura usa el máximo de las alturas de los subárboles; compara el máximo con la suma de los tamaños.

**Solución.** Para `Hoja`: $0 \le 0$. Para $\texttt{Nodo}(l, x, r)$, por hipótesis $h_l \le \texttt{tamano}(l)$ y $h_r \le \texttt{tamano}(r)$. Entonces $\max(h_l, h_r) \le \max(\texttt{tamano}(l), \texttt{tamano}(r)) \le \texttt{tamano}(l) + \texttt{tamano}(r)$, y por tanto $\texttt{altura} = 1 + \max(h_l, h_r) \le 1 + \texttt{tamano}(l) + \texttt{tamano}(r) = \texttt{tamano}$.

**Ejercicio 11.4** ★★☆. Con `perro <: animal`, decide cuáles de estos son verdaderos: (a) `animal -> perro <: perro -> animal`; (b) `perro -> animal <: animal -> perro`; (c) `{ a : perro, b : int } <: { a : animal }`; (d) `(perro -> int) -> int <: (animal -> int) -> int`.

**Pista.** Aplica `S-Flecha` de afuera hacia adentro, invirtiendo el orden del dominio cada vez que bajes por la izquierda de una flecha.

**Solución.** (a) Verdadero: `S-Flecha` pide `perro <: animal` en el dominio (invertido) y `perro <: animal` en el resultado. (b) Falso: pediría `animal <: perro`. (c) Verdadero: anchura (sobra `b`) y profundidad (`perro <: animal`). (d) Verdadero: `S-Flecha` pide `animal -> int <: perro -> int` en el dominio (invertido), y eso a su vez pide `perro <: animal` (otra inversión). Dos inversiones se cancelan: `perro` está en posición positiva, y el tipo es covariante en él.

**Ejercicio 11.5** ★★☆. Explica por qué `A ref` no puede ser covariante: escribe, en Ceiba 0.8 y con una regla `S-Ref` covariante imaginaria, un programa que el verificador aceptaría y que se atasca.

**Pista.** Usa un `perro ref`, tómalo como un `animal ref`, escribe un `gato` y luego lee como si fuera un perro.

**Solución.** Con `perro <: animal`, `gato <: animal` y la regla falsa `perro ref <: animal ref`: `let r = ref un_perro in let a = r in a := un_gato; ladrar !r`. El verificador acepta `a := un_gato` porque `a : animal ref` y `un_gato : animal`, y acepta `ladrar !r` porque `r : perro ref`. En ejecución, `!r` es ahora un gato y `ladrar` se atasca. La escritura necesita $\text{animal} <: \text{perro}$ y la lectura necesita $\text{perro} <: \text{animal}$: solo la igualdad sirve.

**Ejercicio 11.6** ★★★. Modifica la función `util` para que, cuando el `match` no sea exhaustivo, devuelva un valor concreto que no cubre. Muestra el cambio en los casos 1, 3 y 4 del algoritmo.

**Pista.** El resultado ya no es un booleano: es un vector de patrones o «ninguno». En el caso 4, el valor que falta empieza con un constructor que no está en la columna.

**Solución.** La función devuelve `P[] | null`. Caso 1: con $q$ vacío, devuelve `[]` si no hay filas, y `null` si las hay. Caso 3: para cada constructor $c$ de la firma, si la llamada sobre $S(c, P)$ devuelve un vector $r$, el resultado es $c(r_1, \dots, r_a)$ seguido del resto de $r$; si ninguna devuelve algo, `null`. Caso 4: si la llamada sobre $D(P)$ devuelve $r$, el resultado es un constructor que no está en la columna (con comodines en sus argumentos), o el comodín si la columna está vacía, seguido de $r$. Con eso la prueba de utilidad produce los mensajes de los compiladores («falta `Triangulo _`»).

## La idea clave

Un tipo algebraico combina datos con dos operaciones: el producto (tuplas y registros, todos los campos a la vez) y la suma (constructores, una alternativa a la vez). Se llaman algebraicos porque sus cardinalidades se suman y se multiplican, y porque los tipos recursivos, como las listas y los árboles, son soluciones de ecuaciones entre ellos. El `match` los consume, y la prueba de utilidad de Maranget garantiza, antes de ejecutar, que no se olvidó ningún caso. Los subtipos agregan una relación de sustitución: los registros son subtipos por anchura y profundidad, las funciones invierten el orden en el argumento, y las celdas mutables solo toleran la igualdad. La estructura de un tipo dice qué se puede hacer con sus valores, y el verificador la hace valer.

## Pruébate

### Pruébate

- **¿Por qué se llaman «algebraicos» los productos y las sumas?**
  Respuesta: Porque el número de valores de un producto es el producto de los de sus componentes y el de una suma es la suma de los de sus alternativas.
- **¿Cuándo es exhaustivo un `match`?**
  Respuesta: Cuando todo valor del tipo encaja con algún caso. Es equivalente a que el patrón comodín no sea útil respecto a la matriz de los casos: no existe un valor que ninguna fila cubra.
- **¿Qué pasa con un `match` no exhaustivo cuando llega un valor sin caso?**
  Respuesta: Ninguna regla de la semántica aplica y el programa se atasca (un error en ejecución).
- **¿Por qué `String[]` es subtipo de `Object[]` en Java y por qué es un problema?**
  Respuesta: Por la covarianza de los arreglos. Es un problema porque un arreglo se lee y se escribe: se puede escribir un `Integer` por una referencia `Object[]` en un arreglo que en realidad es de `String`, y Java lo detecta solo en ejecución, con `ArrayStoreException`.
- **¿Cómo es la varianza de `A -> B`?**
  Respuesta: Contravariante en `A` (el argumento) y covariante en `B` (el resultado): `S1 -> S2 <: T1 -> T2` cuando `T1 <: S1` y `S2 <: T2`.
- **¿Cuál es la diferencia entre subtipado nominal y estructural?**
  Respuesta: En el nominal, $S <: T$ vale solo si se declaró; en el estructural, vale si la forma de $S$ cumple la de $T$, sin declaración.
- **¿Por qué un tipo existencial garantiza la independencia de la representación?**
  Respuesta: Porque quien lo desempaca recibe un tipo fresco que no puede igualar a ninguno, y el tipo del resultado no puede mencionarlo. La representación se puede cambiar sin romper al cliente.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la derivada de un tipo algebraico y qué tiene que ver con el *zipper* de Huet?
   Pista: busca «The Derivative of a Regular Type is its Type of One-Hole Contexts McBride».
2. ¿Qué es un tipo de datos algebraico generalizado (GADT) y qué agrega a las sumas que se vieron aquí?
   Pista: busca «GADT OCaml Haskell tipos indexados».
3. ¿Qué son los tipos `Top` y `Bottom` de un lenguaje y por qué `Bottom` (`never` en TypeScript, `Nothing` en Scala) es subtipo de todos los tipos?
   Pista: busca «bottom type never TypeScript subtype of every type».
4. ¿Por qué el subtipado con cuantificación acotada (Sistema F-sub) es indecidible?
   Pista: busca «Bounded quantification is undecidable Pierce 1994».
5. ¿Qué son los tipos unión e intersección y cómo se relacionan con la suma y el producto de este capítulo?
   Pista: busca «union types intersection types TypeScript Ceylon».

## Para saber más

### Para saber más

- [Warnings for pattern matching, de Luc Maranget](http://moscova.inria.fr/~maranget/papers/warn/index.html) · el algoritmo de utilidad, en inglés
- [Types and Programming Languages, de Benjamin Pierce](https://www.cis.upenn.edu/~bcpierce/tapl/) · los capítulos de subtipos, tipos recursivos y existenciales, en inglés
- [Practical Foundations for Programming Languages, de Robert Harper](https://www.cs.cmu.edu/~rwh/pfpl.html) · tipos y subtipos, en inglés
- [Programming Languages: Application and Interpretation, de Shriram Krishnamurthi](https://www.plai.org/) · tipos y subtipos con intérpretes, libro libre en inglés
- [Enums and Pattern Matching, en The Rust Book](https://doc.rust-lang.org/book/ch06-00-enums.html) · sumas, en inglés
- [Subtyping and generics, en el tutorial de Java](https://docs.oracle.com/javase/tutorial/java/generics/subtyping.html) · genéricos y subtipos, en inglés
- [Variance Annotations, en el manual de TypeScript](https://www.typescriptlang.org/docs/handbook/2/generics.html#variance-annotations) · in y out en tipos genéricos, en inglés

---

# Estado mutable y efectos

*Hasta ahora Ceiba era pura: la misma expresión daba siempre el mismo valor, y se podía reemplazar un nombre por su definición sin cambiar nada. Este capítulo rompe esa promesa a propósito, con celdas que se leen y se escriben, y mide el precio: hay que agregar un almacén a las reglas de la semántica, aparecen los alias, el polimorfismo de `let` deja de ser seguro y el orden de evaluación pasa a importar. Después muestra las dos salidas que ofrece la teoría: llevar los efectos en los tipos con mónadas, o tratarlos como peticiones que un manejador atiende.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html.

El material de Computación está en proceso de curado: puede tener errores.

Hasta el [capítulo 11](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html) cada expresión de Ceiba valía lo mismo cada vez que se evaluaba. Esa propiedad se llama **transparencia referencial** (*referential transparency*): se puede reemplazar cualquier expresión por su valor sin cambiar el programa. Gracias a ella, el entorno del capítulo 4 nunca se modificaba y el verificador del capítulo 10 generalizaba cualquier `let`. Los programas reales no viven así: un contador cuenta, una caché recuerda. Un **efecto** (*effect*) es todo lo que una expresión hace además de calcular su valor: escribir en memoria, imprimir, fallar, leer de un archivo. Este capítulo sube Ceiba a la **versión 0.8** y estudia qué cuesta cada efecto en la semántica y en los tipos.

## Referencias y asignación: el almacén en las reglas de la semántica

> **Imagínalo así.** Imagina una consigna de casilleros. Un **nombre** es una etiqueta pegada a una llave; la etiqueta no cambia nunca (es una ligadura del `let`). Un **casillero** es una celda: hay un número finito de ellos y cada uno guarda una cosa a la vez. `ref 0` alquila un casillero nuevo, guarda un 0 y entrega la **llave**. `!llave` abre el casillero y mira lo que hay. `llave := 5` lo abre y cambia el contenido. Dos personas con copias de la misma llave comparten el casillero. Lo que no cambia es qué llave tiene cada etiqueta; lo que cambia es lo que hay dentro.

Ceiba 0.8 agrega seis piezas de sintaxis, y cada una tiene su tipo:

| Forma | Se lee | Tipo | Qué hace |
|---|---|---|---|
| `()` | «unit» | `unit` | el único valor de `unit`; es el resultado de lo que solo tiene efectos |
| `ref e` | «una celda con `e`» | `t ref` si `e : t` | alquila una celda nueva con el valor de `e` y devuelve su dirección |
| `!e` | «el contenido de `e`» | `t` si `e : t ref` | lee la celda |
| `e1 := e2` | «asigna» | `unit` | escribe el valor de `e2` en la celda `e1` |
| `e1; e2` | «luego» | el de `e2` | evalúa `e1`, descarta su valor, evalúa `e2` |
| `"…"`, `^`, `imprimir e` | cadenas | `string`, `unit` | texto, concatenación, salida |

Con eso, el contador del capítulo 5, que antes era una función disfrazada, se convierte en un contador con memoria:

```
let crear_contador () =
  let c = ref 0 in
  fun () -> c := !c + 1; !c

let a = crear_contador ()
let b = crear_contador ()

a (); a (); b (); a ()
```

El programa da 3: `a` cuenta 1, 2; `b` cuenta su propio 1, y `a` sigue en 3. Cada llamada a `crear_contador` alquila **su** celda, y la clausura que devuelve captura la llave de esa celda. En `fun () -> c := !c + 1; !c`, el cuerpo es toda la secuencia, y `()` es el parámetro de tipo `unit`: una función que no recibe nada.

Para dar semántica formal a esto, el juicio de paso grande ya no alcanza. El resultado de una expresión depende del contenido de las celdas, y evaluarla puede cambiarlo, así que el estado de la memoria tiene que entrar y salir del juicio. Los **valores** ahora incluyen **direcciones** (*locations*) $\ell \in \mathrm{Loc}$, y el **almacén** (*store*) $\sigma$ es una función parcial de direcciones a valores. El juicio queda:

$$
\rho \vdash \langle e, \sigma \rangle \Downarrow \langle v, \sigma' \rangle
$$

«En el entorno $\rho$ y con la memoria $\sigma$, la expresión $e$ evalúa al valor $v$ y deja la memoria $\sigma'$». El entorno $\rho$ sigue siendo inmutable: liga nombres a valores, y esos valores pueden ser direcciones. Lo mutable vive solo en $\sigma$. Las reglas de las que se compone el cálculo ya no son independientes: **hilan** el almacén de izquierda a derecha, como un testigo en una carrera de relevos.

$$
\dfrac{}{\rho \vdash \langle n, \sigma \rangle \Downarrow \langle n, \sigma \rangle}\;\textsf{E-Num} \qquad \dfrac{\rho \vdash \langle e_1, \sigma \rangle \Downarrow \langle v_1, \sigma_1 \rangle \qquad \rho, x{:}v_1 \vdash \langle e_2, \sigma_1 \rangle \Downarrow \langle v_2, \sigma_2 \rangle}{\rho \vdash \langle \texttt{let}\ x = e_1\ \texttt{in}\ e_2, \sigma \rangle \Downarrow \langle v_2, \sigma_2 \rangle}\;\textsf{E-Let}
$$

$$
\dfrac{\rho \vdash \langle e_1, \sigma \rangle \Downarrow \langle \langle \lambda x.\,e, \rho' \rangle, \sigma_1 \rangle \quad \rho \vdash \langle e_2, \sigma_1 \rangle \Downarrow \langle v, \sigma_2 \rangle \quad \rho', x{:}v \vdash \langle e, \sigma_2 \rangle \Downarrow \langle v', \sigma_3 \rangle}{\rho \vdash \langle e_1\ e_2, \sigma \rangle \Downarrow \langle v', \sigma_3 \rangle}\;\textsf{E-App}
$$

Las reglas que **tocan** el almacén son las cuatro nuevas:

$$
\dfrac{\rho \vdash \langle e, \sigma \rangle \Downarrow \langle v, \sigma' \rangle \qquad \ell \notin \mathrm{dom}(\sigma')}{\rho \vdash \langle \texttt{ref}\ e, \sigma \rangle \Downarrow \langle \ell,\ \sigma'[\ell \mapsto v] \rangle}\;\textsf{E-Ref} \qquad \dfrac{\rho \vdash \langle e, \sigma \rangle \Downarrow \langle \ell, \sigma' \rangle}{\rho \vdash \langle {!}e, \sigma \rangle \Downarrow \langle \sigma'(\ell), \sigma' \rangle}\;\textsf{E-Deref}
$$

$$
\dfrac{\rho \vdash \langle e_1, \sigma \rangle \Downarrow \langle \ell, \sigma_1 \rangle \qquad \rho \vdash \langle e_2, \sigma_1 \rangle \Downarrow \langle v, \sigma_2 \rangle}{\rho \vdash \langle e_1 := e_2, \sigma \rangle \Downarrow \langle \texttt{()},\ \sigma_2[\ell \mapsto v] \rangle}\;\textsf{E-Asig} \qquad \dfrac{\rho \vdash \langle e_1, \sigma \rangle \Downarrow \langle v_1, \sigma_1 \rangle \qquad \rho \vdash \langle e_2, \sigma_1 \rangle \Downarrow \langle v_2, \sigma_2 \rangle}{\rho \vdash \langle e_1; e_2, \sigma \rangle \Downarrow \langle v_2, \sigma_2 \rangle}\;\textsf{E-Seq}
$$

Hay tres consecuencias. La primera: **el orden de evaluación entra en el significado**. En la regla `E-Seq` se evalúa $e_1$ antes que $e_2$ porque $\sigma_1$, lo que $e_1$ dejó, es lo que recibe $e_2$. El programa `let r = ref 0 in (r := !r + 1; !r) - (r := !r * 10; !r)` da $1 - 10 = -9$ evaluando de izquierda a derecha, como hace Ceiba, y daría $1 - 0 = 1$ si se evaluara el operando derecho primero. La segunda: `E-Ref` pide una dirección **fresca**, así que el determinismo del capítulo 3 se debilita a «determinista salvo renombrar direcciones». La tercera es un hecho útil.

**Lema 12.1** (el almacén solo crece). Si $\rho \vdash \langle e, \sigma \rangle \Downarrow \langle v, \sigma' \rangle$, entonces $\mathrm{dom}(\sigma) \subseteq \mathrm{dom}(\sigma')$.

**Demostración · [Lema 12.1](https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html#c12-lema-crece).** Por inducción sobre la derivación. En `E-Num` y `E-Var` el almacén no cambia. En `E-Let`, `E-App` y `E-Seq` los almacenes se encadenan: por hipótesis de inducción $\mathrm{dom}(\sigma) \subseteq \mathrm{dom}(\sigma_1) \subseteq \mathrm{dom}(\sigma_2)$ (y $\sigma_3$ en la aplicación), y la inclusión es transitiva. En `E-Deref` no cambia. En `E-Asig`, el resultado es $\sigma_2[\ell \mapsto v]$, cuyo dominio es $\mathrm{dom}(\sigma_2) \cup \{\ell\}$, así que $\mathrm{dom}(\sigma_2[\ell \mapsto v]) \supseteq \mathrm{dom}(\sigma_2)$; por hipótesis de inducción $\mathrm{dom}(\sigma) \subseteq \mathrm{dom}(\sigma_1) \subseteq \mathrm{dom}(\sigma_2)$, y se encadena la inclusión. En `E-Ref`, el dominio de $\sigma'[\ell \mapsto v]$ es $\mathrm{dom}(\sigma') \cup \{\ell\}$, que contiene a $\mathrm{dom}(\sigma')$, y por hipótesis $\mathrm{dom}(\sigma) \subseteq \mathrm{dom}(\sigma')$. $\blacksquare$

∎

Que el almacén nunca se encoja es una decisión del modelo. Un recolector de basura decide después qué celdas ya nadie alcanza ([Compiladores](https://aaramirez.github.io/compiladores/temario.html)). La máquina CEK del capítulo 7 gana una pieza: pasa de $\langle c, \rho, \kappa \rangle$ a $\langle c, \rho, \sigma, \kappa \rangle$, y el almacén **no** forma parte de la continuación: capturar una continuación no deshace lo que el programa ya escribió.

El intérprete de TypeScript lleva el almacén como un `Map` que se pasa a todas las llamadas. No hace falta devolverlo, porque se muta:

```
// Ceiba 0.8 agrega direcciones y unit a los valores
type Loc = { clase: "loc"; l: number };
type Valor = number | boolean | string | Clausura | Lista | Loc | { clase: "unit" }
  | { clase: "tupla"; elems: Valor[] } | { clase: "con"; k: string; arg: Valor | null };
// y cuatro nodos a Expr: Ref { e }, Deref { e }, Asig { ref, valor } y Seq { a, b }

type Almacen = Map<number, Valor>;

function evaluar(e: Expr, entorno: Entorno, almacen: Almacen): Valor {
  switch (e.nodo) {
    // ... los casos de los capítulos 3 a 5, ahora pasando `almacen` a cada llamada
    case "Ref": {                                  // E-Ref
      const v = evaluar(e.e, entorno, almacen);
      const l = almacen.size;                      // una dirección fresca: el almacén nunca se encoge
      almacen.set(l, v);
      return { clase: "loc", l };
    }
    case "Deref": {                                // E-Deref
      const r = evaluar(e.e, entorno, almacen) as Loc;
      return almacen.get(r.l)!;
    }
    case "Asig": {                                 // E-Asig
      const r = evaluar(e.ref, entorno, almacen) as Loc;
      const v = evaluar(e.valor, entorno, almacen);
      almacen.set(r.l, v);
      return { clase: "unit" };
    }
    case "Seq":                                    // E-Seq
      evaluar(e.a, entorno, almacen);
      return evaluar(e.b, entorno, almacen);
  }
}
```

La regla de tipos de cada pieza es la esperada: `ref e : t ref` si `e : t`, `!e : t` si `e : t ref`, y `e1 := e2 : unit` si `e1 : t ref` y `e2 : t`. Para demostrar que los programas bien tipados no se atascan con almacén, el capítulo 9 necesita una pieza más: un **tipado del almacén** (*store typing*) $\Sigma$ que dice qué tipo guarda cada dirección, con la regla $\Gamma \mid \Sigma \vdash \ell : \Sigma(\ell)\ \texttt{ref}$. La preservación pasa a decir que, si un paso crea o modifica celdas, existe un $\Sigma' \supseteq \Sigma$ con el que el programa resultante sigue bien tipado. Que el almacén solo crezca es lo que hace posible ese $\Sigma'$ (Pierce, *Types and Programming Languages*, capítulo 13).

*Diagrama: **Entorno y almacén.** A la izquierda, el entorno $\rho$ del programa del contador, con los nombres `crear_contador`, `a` y `b`. A la derecha, el almacén $\sigma$ con dos celdas: $\ell_0$ contiene 3 y $\ell_1$ contiene 1. Las flechas salen de las clausuras `a` y `b`, que guardan en su entorno capturado la dirección de su celda (`c`). Cada clausura apunta a una celda distinta, así que los contadores son independientes. Los nombres son inmutables; las celdas cambian de contenido.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html#12-diagrama-1))

> **Laboratorio interactivo: El almacén a la vista: ejecuta un programa con referencias y mira las celdas y los nombres que apuntan a cada una**
>
> Elige un programa de ejemplo o escribe el tuyo, y avanza operación por operación con el deslizador o con los botones. A la izquierda se dibujan los nombres del entorno, y a la derecha las celdas del almacén; la celda que acaba de leerse o escribirse se resalta. Prueba el ejemplo «alias» y cuenta cuántas flechas llegan a la celda de `a`. Después cambia `let b = a` por `let b = ref !a` y vuelve a mirar: la copia tiene su propia celda. Con «la misma celda dos veces» y «dos celdas distintas» la misma función da 4 y 2.
>
> A la izquierda, el entorno ρ: nombres que no cambian de significado. A la derecha, el almacén σ: celdas ℓ0, ℓ1… que sí cambian. Cada flecha dice «este nombre, o esta clausura, guarda la dirección de esa celda». Dos flechas a la misma celda son un alias. Prueba cambiar el programa: agrega un `let c = ref !a in` y mira cómo la copia tiene su propia celda.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html#12-lab-1

## Aliasing: dos nombres para la misma celda

Cuando dos expresiones del programa pueden referirse a la misma celda hay un **alias** (*aliasing*). Pasa en cuanto una dirección se copia: `let b = a` copia la **llave**, no el casillero.

```
let a = ref 1
let b = a
let c = ref !a

b := 5;
  (!a, !b, !c)
```

El resultado es `(5, 5, 1)`. `a` y `b` son dos nombres de la celda $\ell_0$; `c` tiene su propia celda $\ell_1$, con una copia del **contenido** de `a`. Copiar la llave y copiar el contenido son operaciones distintas, y confundirlas es un error muy común.

El alias rompe algo valioso: la posibilidad de razonar sobre una función mirando solo su texto. Esta función incrementa dos celdas y devuelve la suma de sus contenidos:

```
let f x y =
  x := !x + 1;
  y := !y + 1;
  !x + !y
```

Con dos celdas distintas, `r` y `s`, ambas en 0, `f r s` devuelve 2. Con la misma celda dos veces, `f r r` devuelve **4**: el primer incremento deja un 1, el segundo un 2, y se suma $2 + 2$. La función es la misma y el texto de la llamada es casi el mismo; lo que cambia es una propiedad del almacén, si las dos llaves coinciden, que no se ve en ninguna parte. Por eso optimizar código con punteros es difícil.

Las defensas son tres: **Copiar** al recibir (copia defensiva, *defensive copy*), que cuesta tiempo y memoria; la **inmutabilidad**, porque si nadie escribe un alias es inofensivo; y que el lenguaje **prohíba** los alias que escriben, el camino de Rust.

## Paso por referencia, por valor y por compartición

Los alias nacen en la llamada a una función, y los lenguajes los resuelven de maneras distintas que se describen con el modelo del almacén. Llamemos «variable» a un nombre ligado a una celda que se puede cambiar (en Ceiba, una `ref`), y veamos qué recibe la función `f` cuando se la llama con un argumento `x`.

- **Por valor** (*call by value*): se evalúa `x` y se pasa **una copia** del valor, en una celda nueva del almacén para el parámetro. Lo que `f` haga con el parámetro no cambia la celda de `x` en quien llamó. Es el modo de C (siempre), de Go y, con las matizaciones de abajo, de Java.
- **Por referencia** (*call by reference*): el parámetro es un **alias de la variable** de quien llama: ambos nombres designan la misma celda. Lo que `f` escriba lo ve quien llamó. Es el modo de Fortran, de `var` en Pascal y de `&` en C++.
- **Por compartición** (*call by sharing*, o «por objeto»): los valores compuestos viven en una zona común (el montículo, *heap*), y las variables guardan referencias a ellos. Se pasa **una copia de la referencia**: `f` puede modificar el objeto, y lo ve quien llamó, pero si reasigna su parámetro a otro objeto, solo cambia el nombre local. Es el modo de Python, JavaScript, Ruby y de los objetos en Java.

En Ceiba, como las variables no se pueden reasignar, lo único que se pasa es un **valor**, y ese valor puede ser una dirección. Para obtener un efecto como el de la referencia, se pasa la `ref`.

```
let intercambiar a b =
  let t = !a in
  a := !b;
  b := t

let x = ref 1
let y = ref 2

intercambiar x y;
  (!x, !y)
```

Da `(2, 1)`. Sin referencias, una función con dos enteros solo puede devolver el par al revés.

*Diagrama: **Tres maneras de pasar un argumento.** Tres paneles que ejecutan la misma llamada `f(x)` con `x` en la celda $\ell_0$. Por valor: la función recibe una celda nueva $\ell_1$ con copia del valor; escribir en ella no toca $\ell_0$. Por referencia: el parámetro y `x` apuntan a la misma celda $\ell_0$; escribir cambia a `x`. Por compartición: la variable `x` guarda la dirección de un objeto $\ell_0$ en el montículo y la función recibe una copia de esa dirección; puede mutar el objeto (se ve desde `x`), pero reasignar el parámetro a otro objeto no cambia a `x`.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html#12-diagrama-2))

### Práctica (en la terminal): Paso por compartición en Python

Vas a comprobar con Python que una función puede mutar el objeto que recibe pero no cambiar a qué objeto apunta el nombre de quien llama. Necesitas Python 3, que ya trae el sistema o se instala desde python.org.

1. Guarda este programa como `comparticion.py`:

```
def f(lista, n):
    lista.append(99)   # muta el objeto compartido
    lista = [0]        # solo cambia el nombre local
    n = n + 1          # los enteros no se pueden mutar

a = [1]
m = 10
f(a, m)
print(a, m)

x = [1]
y = x
y.append(2)
print(x, x is y)

z = list(x)
z.append(3)
print(x, z)
```

2. Ejecútalo con el comando de tu sistema.

```
# Windows (PowerShell)
python comparticion.py

# macOS y Linux
python3 comparticion.py
```

3. Cambia `lista.append(99)` por `lista += [99]` y vuelve a correrlo. Después deja `lista.append(99)` y cambia `lista = [0]` por `lista[:] = [0]`.

**Qué observar:** la primera línea es `[1, 99] 10`: la lista cambió (por compartición, `f` la mutó) y el entero no. La segunda, `[1, 2] True`: `x` e `y` son el mismo objeto, un alias; `is` pregunta si son la misma celda. La tercera, `[1, 2] [1, 2, 3]`: `list(x)` es una copia. En el paso 3, `+=` muta el objeto y nada cambia; con `lista[:] = [0]` la primera línea pasa a `[0] 10`.

## Referencias y polimorfismo: la restricción de valores de ML

La familia **ML** (*Meta Language*, de la que vienen Standard ML y OCaml) fue la primera en toparse con este problema. En el capítulo 10 la regla del `let` generaliza: si `e1` tiene tipo $\tau$, el nombre se liga al esquema $\forall \bar\alpha.\,\tau$ con las variables que no aparecen en el entorno, y cada uso del nombre puede instanciarlas distinto. Con celdas eso se vuelve inseguro. Considera esta secuencia:

```
let r = ref []
r := [1];
cabeza !r ^ "!"
```

`ref []` tiene tipo `'a list ref`, con `'a` libre. Si el `let` generaliza, `r` recibe el esquema $\forall \alpha.\ \alpha\ \texttt{list ref}$ y cada uso instancia $\alpha$ por separado. En `r := [1]` es `int`: se guarda una lista de enteros. En `cabeza !r ^ "!"` es `string`: se lee la **misma celda** como una lista de cadenas y se concatena. El verificador aceptaría el programa y la ejecución sumaría un entero como texto: la seguridad de tipos del capítulo 9 se rompe. Una variable de tipo libre promete que el valor sirve para cualquier tipo, y una celda mutable no puede cumplirlo.

La solución clásica es la **restricción de valores** (*value restriction*, Wright 1995; antes Tofte 1990 con variables «imperativas»). Solo se generaliza el `let` cuando el lado derecho es un **valor sintáctico** (*syntactic value*), una expresión que no puede crear celdas ni ejecutar efectos al evaluarse: constantes, variables, funciones (`fun x -> e`), constructores y tuplas aplicados a valores, `[]` y `v :: vs`. La aplicación de función y `ref e` **no** son valores sintácticos (podrían hacer cualquier cosa). La regla de `let` se parte en dos:

$$
\dfrac{\Gamma \vdash e_1 : \tau_1 \quad e_1\ \text{es un valor sintáctico} \quad \Gamma,\ x : \mathrm{gen}(\Gamma, \tau_1) \vdash e_2 : \tau_2}{\Gamma \vdash \texttt{let}\ x = e_1\ \texttt{in}\ e_2 : \tau_2}\;\textsf{T-LetGen}
$$

$$
\dfrac{\Gamma \vdash e_1 : \tau_1 \quad e_1\ \text{no es un valor sintáctico} \quad \Gamma,\ x : \tau_1 \vdash e_2 : \tau_2}{\Gamma \vdash \texttt{let}\ x = e_1\ \texttt{in}\ e_2 : \tau_2}\;\textsf{T-LetMono}
$$

Con `T-LetMono`, las variables de $\tau_1$ no se cuantifican: quedan **débiles** (*weak type variables*), y el primer uso las fija. `let r = ref []` da `r : '_weak1 list ref` en OCaml (en Standard ML, `'_a`), y tras `r := [1]` la variable queda fijada en `int`: leer la celda como lista de cadenas ya es un error de tipo. A cambio rechaza algunos programas buenos, sobre todo las **aplicaciones parciales**: `let f = map (fun x -> x)` no se generaliza. La salida habitual es **expandir η** (*eta-expansion*): `fun xs -> map (fun x -> x) xs` es una función y sí se generaliza.

**Teorema 12.2** (la restricción de valores es segura). En Ceiba 0.8, con `T-LetGen` solo para valores sintácticos y `T-LetMono` en los demás casos, todo programa cerrado bien tipado nunca se atasca: cada configuración alcanzable es un valor, es `error` (una división por cero, `cabeza []`, un `perform` sin manejador o un `match` incompleto, como en el [capítulo 9](https://aaramirez.github.io/lenguajes-de-programacion/09-sistemas-de-tipos.html)) o puede dar un paso.

La demostración completa es la de progreso y preservación con tipado del almacén (Wright y Felleisen, 1994). El esquema de los dos casos que importan es este:

- **`let x = e1 in e2` con `T-LetGen`.** Como $e_1$ es un valor sintáctico, evaluarlo no toca el almacén ni crea celdas. Entonces el lema de sustitución polimórfica vale: cada uso de `x` en $e_2$ se reemplaza por una copia de $e_1$ con el tipo que ese uso instancia, y las copias no comparten nada, porque ninguna contiene una celda.
- **`let x = e1 in e2` con `T-LetMono`.** Aquí $\tau_1$ no se generaliza, así que `x` tiene **un solo** tipo en todo $e_2$. Si $e_1$ se evalúa a una dirección $\ell$, la preservación da un $\Sigma'$ con $\Sigma'(\ell) = \tau$ (el tipado del almacén es monomórfico: una celda, un tipo), y todos los usos de `x` ven $\ell : \tau\ \texttt{ref}$. Escribir por un uso y leer por otro siempre coincide en $\tau$: el caso de `ref []` del principio no tiene derivación.

El progreso sale de que un valor bien tipado de tipo `t ref` es una dirección del dominio de $\Sigma$.

OCaml usa una restricción **relajada** (Garrigue, 2004) que generaliza las variables que aparecen solo en posiciones covariantes, la varianza del capítulo 11. Haskell no tiene este problema porque las celdas viven en `IO`: el siguiente tema.

*Diagrama: **Por qué `ref []` no se puede generalizar.** Arriba, el programa en tres pasos. Debajo, dos columnas. A la izquierda, el `let` generalizando (en rojo): la celda $\ell_0$ está única, pero el nombre `r` tiene tipo $\forall\alpha.\,\alpha\ \texttt{list}\ \texttt{ref}$, y dos usos lo ven como `int list ref` y `string list ref` a la vez: las dos flechas llegan a la misma celda con tipos incompatibles. A la derecha, la restricción de valores (en verde): `r` conserva un solo tipo débil, el primer uso fija `int`, y el segundo uso, que pide `string`, es un error de tipo antes de ejecutar.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html#12-diagrama-3))

### Práctica (en el navegador): Variables de tipo débiles en OCaml

Vas a ver el verificador de OCaml aplicar la restricción de valores. No necesitas instalar nada.

1. Abre el *playground* de OCaml, [ocaml.org/play](https://ocaml.org/play).
2. Ejecuta `let r = ref []` y mira el tipo que muestra.
3. Ejecuta `r := [1]` y vuelve a pedir el tipo con `r` en otra línea.
4. Ejecuta `let id = fun x -> x`, `let id2 = id id` y `let id3 = fun x -> id id x`, y compara los tres tipos.
5. Prueba `"a" :: !r` y mira el error.

**Qué observar:** en el paso 2, `r : '_weak1 list ref`: la variable débil es la señal de que el verificador no generalizó, y en el paso 3 el tipo cambió a `int list ref`: el primer uso fijó la variable. En el paso 4, `id : 'a -> 'a` se generaliza por ser una función; `id id` es una aplicación, así que `id2` queda con una variable débil; y `id3`, expandida en η, vuelve a ser polimórfica. El paso 5 da un error de tipo: la lista de enteros y la de cadenas ya no se pueden mezclar, que es la protección que no existiría sin la restricción.

## Efectos como tipos: mónadas en una sección

Hay una segunda manera de convivir con los efectos: **no tenerlos** en el lenguaje, y representarlos como datos. Un efecto es un **cómputo** (*computation*) que, cuando se ejecute, hace cosas; el tipo del cómputo lo dice. Así Haskell es puro: una acción que imprime tiene otro tipo, `IO a`, «un programa que, al ejecutarse, produce un `a`». La estructura matemática detrás es la **mónada** (*monad*), que Eugenio Moggi (1991) propuso como modelo de los efectos y Philip Wadler (década de 1990) llevó a la programación.

Una mónada es un constructor de tipos $M$ con dos operaciones:

- $\mathrm{retornar} : a \to M\,a$, que convierte un valor puro en un cómputo que no hace nada y lo devuelve;
- $\mathrm{ligar} : M\,a \to (a \to M\,b) \to M\,b$ (en Haskell, `>>=`, *bind*), que **encadena** un cómputo con lo que sigue, pasándole su resultado.

Que cumplan tres leyes: $\mathrm{ligar}\ (\mathrm{retornar}\ x)\ f = f\ x$ (identidad por la izquierda), $\mathrm{ligar}\ m\ \mathrm{retornar} = m$ (identidad por la derecha) y $\mathrm{ligar}\ (\mathrm{ligar}\ m\ f)\ g = \mathrm{ligar}\ m\ (\lambda x.\,\mathrm{ligar}\ (f\ x)\ g)$ (asociatividad). Con Ceiba 0.8 se puede escribir la mónada de **estado**: un cómputo con estado es una función que recibe el estado y devuelve el par (valor, estado nuevo).

```
let retornar x = fun s -> (x, s)

let ligar m f = fun s ->
  match m s with
  | (a, s1) -> f a s1

let obtener = fun s -> (s, s)
let poner n = fun s -> ((), n)

let incrementar = ligar obtener (fun n -> poner (n + 1))
let dos_veces = ligar incrementar (fun u -> incrementar)

match dos_veces 5 with
  | (v, s) -> s
```

Da 7: `dos_veces` es un cómputo que, aplicado al estado inicial 5, lo incrementa dos veces. No hay celdas ni asignaciones: el estado es el segundo componente del par, y `ligar` lo hila de un cómputo al siguiente, que es exactamente lo que las reglas `E-Seq` y `E-Let` hacían con $\sigma$. La identidad por la derecha es el ejercicio 4.

El precio es la comodidad: todo código con estado se escribe en esa forma, o con una notación que la disfraza (`do` en Haskell). Y los efectos distintos se componen mal: combinar estado, fallos y registro exige apilar mónadas con **transformadores de mónadas** (*monad transformers*).

## Efectos algebraicos y manejadores: excepciones, estado y generadores con una sola idea

Las mónadas tienen un inconveniente: ligan el **significado** del efecto a la forma en que se encadena. Los **efectos algebraicos** (Plotkin y Power, 2001-2003) separan las dos cosas: el programa solo **pide** el efecto (una *operación*), y otro código, el **manejador** (*handler*, Plotkin y Pretnar, 2009), decide qué significa. Es como lanzar una excepción, pero el que atiende puede **devolver una respuesta** y dejar que el programa siga donde se quedó.

> **Imagínalo así.** Un empleado necesita una firma. En vez de salir a buscarla, deja una nota en la bandeja y espera. Un asistente (el manejador) la recoge y decide: trae la firma (y el empleado sigue desde el mismo punto), dice «la gerente no está» y cancela el trámite, o prueba con tres firmantes distintos. El empleado solo sabe que pidió algo. La nota es el **efecto**; lo que hace el asistente es el **manejador**.

Ceiba 0.8 agrega tres formas, con esta sintaxis exacta (el [capítulo 13](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html) la reutiliza para los generadores):

```
effect Leer : unit -> int                  -- declara un efecto: nombre, tipo del argumento y del resultado

perform Leer ()                            -- pide el efecto Leer con el argumento (): el programa se suspende aquí

handle e with
| return x -> e1                           -- si e termina con el valor x, el resultado es e1
| Leer () k -> e2                          -- si e pide Leer (), corre e2 con k = «el resto de e»; k v reanuda con v
```

Un efecto se declara con `effect` y un nombre que empieza con mayúscula, como un constructor, y con un tipo `a -> b`: recibe un `a` y su respuesta es un `b`. `perform Op v` es una expresión de tipo `b`. `handle e with …` evalúa `e`; si `e` termina con un valor, entra la cláusula `return x ->`. Si `e` hace `perform Op v` para una operación que el manejador conoce, se **interrumpe** `e`, y se corre la cláusula `Op patrón k -> …`, donde `k` es la **continuación**: una función que representa «lo que le faltaba hacer a `e` desde el `perform` hasta el final del `handle`». Llamar `k w` **reanuda** a `e`, y el `perform` que lo suspendió vale `w`. Las reglas de tipos no llevan anotaciones de efectos:

$$
\dfrac{\texttt{effect}\ \mathsf{Op} : \tau_1 \to \tau_2 \qquad \Gamma \vdash e : \tau_1}{\Gamma \vdash \texttt{perform}\ \mathsf{Op}\ e : \tau_2}\;\textsf{T-Perform}
$$

$$
\dfrac{\Gamma \vdash e : \tau \qquad \Gamma,\ x{:}\tau \vdash e_r : \sigma \qquad \forall i.\ \texttt{effect}\ \mathsf{Op}_i : \tau_i \to \tau_i' \quad \Gamma,\ p_i{:}\tau_i,\ k{:}\tau_i' \to \sigma \vdash e_i : \sigma}{\Gamma \vdash \texttt{handle}\ e\ \texttt{with}\ |\ \texttt{return}\ x \to e_r\ |\ \mathsf{Op}_i\ p_i\ k \to e_i : \sigma}\;\textsf{T-Handle}
$$

Fíjate en el tipo de `k`: va de `τ'` (lo que responde el `perform`) a `σ`, el tipo del **resultado de toda la expresión** `handle`. La semántica de paso pequeño usa **contextos de evaluación** (*evaluation contexts*) $E$ (el «hueco» donde ocurre el siguiente paso, como en el capítulo 7). Con $h$ el manejador completo:

$$
\texttt{handle}\ v\ \texttt{with}\ h \;\to\; e_r[x := v] \qquad\textsf{P-Return}
$$

$$
\texttt{handle}\ E[\texttt{perform}\ \mathsf{Op}\ v]\ \texttt{with}\ h \;\to\; e_{\mathsf{Op}}[p := v,\ k := \lambda y.\ \texttt{handle}\ E[y]\ \texttt{with}\ h] \qquad\textsf{P-Op}
$$

La segunda regla vale cuando $E$ no contiene otro `handle` que maneje $\mathsf{Op}$ (el más cercano gana). Dice todo: se corta el programa en el punto del `perform`, y **lo que quedaba**, $E$, se convierte en la función $\lambda y.\ \texttt{handle}\ E[y]\ \texttt{with}\ h$, que vuelve a envolver el trozo reanudado en el mismo manejador (un manejador «profundo», *deep handler*). En la máquina CEK, $E$ es el trozo de $\kappa$ entre el marco del `perform` y el del `handle` que lo maneja: capturar es cortar la lista de marcos, y reanudar es volver a ponerlos donde se llama a `k`.

```
type Marco = { f: string; next: Marco | null; [campo: string]: unknown };
type Continuacion = { trozo: Marco[]; manejador: Marco }; // los marcos entre el perform y el handle, y el handle

// k v: pone el trozo, otra vez con su manejador, sobre la continuación del lugar donde se llama a k
function reanudar(k: Continuacion, actual: Marco | null): Marco | null {
  let kont: Marco | null = { ...k.manejador, next: actual };
  for (let i = k.trozo.length - 1; i >= 0; i--) kont = { ...k.trozo[i], next: kont };
  return kont;
}
```

Con esa sola idea se escriben, como bibliotecas, cosas que otros lenguajes tienen como características separadas. Los tres usos clásicos se distinguen por **cuántas veces se llama a `k`**.

**Cero veces: una excepción.** Si la cláusula no llama a `k`, el programa suspendido no se reanuda nunca: se descarta, y el resultado del `handle` es lo que diga la cláusula.

```
effect Fallar : string -> int
type 'a resultado = Ok of 'a | Falla of string

let con_excepcion prog =
  handle prog () with
  | return x -> Ok x
  | Fallar m k -> Falla m
```

**Una vez: estado.** Un manejador de estado hace que cada cláusula devuelva una **función del estado**, y reanuda con la respuesta y el estado actualizado. Con dos efectos, `Obtener : unit -> int` y `Poner : int -> unit`:

```
effect Obtener : unit -> int
effect Poner : int -> unit

let con_estado inicial prog =
  (handle prog () with
   | return x -> (fun s -> (x, s))
   | Obtener () k -> (fun s -> k s s)
   | Poner n k -> (fun s -> k () n)) inicial
```

En `Obtener () k -> (fun s -> k s s)`, la cláusula devuelve una función que, dado el estado `s`, reanuda el programa con `s` como respuesta de `Obtener` (primer `s`) y sigue con el mismo estado (segundo `s`). En `Poner n k`, reanuda con `()` y con el estado nuevo `n`. El `return` devuelve el par (valor, estado final). Con `programa () = perform Poner (perform Obtener () + 1); perform Poner (perform Obtener () * 2); perform Obtener ()`, el estado 5 se vuelve 6, luego 12, y `con_estado 5 programa` da `(12, 12)`. **Hace lo mismo que la mónada de estado de la sección anterior, pero el programa no está escrito en forma monádica**: usa `perform` como si fuera una llamada normal.

**Muchas veces: no determinismo.** Si la cláusula llama a `k` dos veces, el resto del programa corre **una vez por cada respuesta**. Con `effect Elegir : unit -> bool`:

```
effect Elegir : unit -> bool

let rec anexar a b =
  match a with
  | [] -> b
  | x :: xs -> x :: anexar xs b

let todos prog =
  handle prog () with
  | return x -> [x]
  | Elegir () k -> anexar (k true) (k false)

todos (fun () -> let a = perform Elegir () in let b = perform Elegir () in (a, b))
```

El resultado es `[(true, true), (true, false), (false, true), (false, false)]`: las cuatro combinaciones, porque `k` se llamó dos veces en cada `Elegir`. En Ceiba las continuaciones se pueden **reusar**; en OCaml 5 (2022) cada una se reanuda **una sola vez**, por rendimiento.

El poder de los manejadores se ve al **combinarlos**. El mismo programa, con efectos de registro (`Log`), estado, y falla (`Fallar`), cambia de significado según qué manejadores se pongan, y en qué orden:

```
let programa () =
  perform Log "empiezo";
  let x = perform Obtener () in
  perform Poner (x + 1);
  perform Log "sumo uno";
  if x > 3 then perform Fallar "x es muy grande" else x * 10
```

Con el estado inicial 5, `x > 3` y el programa falla. Con `con_registro (fun () -> con_estado 5 (fun () -> con_excepcion programa))` el resultado es `((Falla "x es muy grande", 6), "empiezo;sumo uno;")`: la excepción es la capa de **adentro**, así que se desecha solo lo que quedaba del programa, y el estado (6) y el registro sobreviven. Con `con_registro (fun () -> con_excepcion (fun () -> con_estado 5 programa))` el resultado es `(Falla "x es muy grande", "empiezo;sumo uno;")`: ahora la excepción está **fuera** del estado, y descartar la continuación descarta también el manejador de estado: el 6 se pierde. Con la excepción en la capa de más afuera, hasta el registro se pierde y el resultado es solo `Falla "x es muy grande"`. Con manejadores esto se decide al **instalarlos**, sin tocar el programa.

*Diagrama: **El camino de un `perform`.** Diagrama de secuencia con tres participantes: el programa, el manejador de estado y el manejador de excepción, uno dentro del otro. ① El programa ejecuta `perform Poner 6`. ② El efecto sube: el manejador de excepción no maneja `Poner`, lo deja pasar. ③ El manejador de estado sí lo maneja: recibe la continuación `k` (la que incluye al manejador de excepción) y corre su cláusula. ④ La cláusula llama `k ()` con el estado nuevo y el programa se reanuda justo después del `perform`. ⑤ Más tarde, `perform Fallar` sube, es manejado por el de excepción, y como esa cláusula no llama a `k`, el programa no se reanuda: el resultado de ese `handle` es `Falla`.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html#12-diagrama-4))

*Diagrama: **El orden de los manejadores cambia el resultado.** Dos columnas con el mismo programa. A la izquierda, estado afuera y excepción adentro: la falla descarta solo el programa, el estado 6 se conserva y el resultado es `(Falla, 6)`. A la derecha, excepción afuera y estado adentro: la falla descarta la continuación que incluía al manejador de estado, el 6 se pierde y el resultado es `Falla`. Cada columna dibuja las capas como cajas anidadas y la zona que se descarta en rosa.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html#12-diagrama-5))

> **Laboratorio interactivo: Un manejador de efectos en Ceiba: el mismo código produce un registro, un estado o una excepción según el manejador**
>
> El programa de arriba (editable) se envuelve en hasta tres capas: registro, estado y excepción. Elige las capas y su orden con las tres listas, y cambia el estado inicial. El deslizador recorre cada `perform`, cada reanudación `k v` y cada `return`: la figura dibuja la capa que atiende y las capas que se saltan. Prueba el orden «excepción afuera, estado adentro» y compara el resultado con «estado afuera, excepción adentro», y quita la capa de excepción con el estado inicial en 5 para ver el error de un efecto sin manejador.
>
> El programa es el mismo; cambia lo que lo rodea. Cada capa es un `handle`: **registro** junta los mensajes de `Log`, **estado** responde `Obtener` y `Poner`, **excepción** contesta `Fallar` sin reanudar. Cambia el orden de las capas (¿se pierde el estado o el registro cuando ocurre la falla?), quita una (¿qué pasa con un efecto que nadie maneja?) o cambia el estado inicial a 2 para que el programa no falle.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html#12-lab-2

## La propiedad y los préstamos de Rust como respuesta al aliasing (a fondo en Rust)

Rust ataca el problema de raíz con una regla que el verificador comprueba antes de ejecutar: en cada momento, un valor tiene **un dueño** y se puede tener o bien varias referencias de solo lectura (`&T`) o bien **una** referencia de escritura (`&mut T`), nunca las dos. Con eso no hay alias que escriban, y la función `f` de arriba con `f(&mut r, &mut r)` no compila. El detalle está en el temario de [Rust](https://aaramirez.github.io/rust/temario.html).

> **Un caso real.** Un equipo de una plataforma de reservas tenía una caché compartida: un diccionario que varios módulos usaban para guardar el resultado de consultas. Un módulo recibía un objeto de la caché, lo modificaba para dar formato a un informe y lo devolvía; semanas después otro módulo mostraba datos con formato extraño. El objeto modificado era el mismo de la caché: dos nombres, un solo objeto, y nadie había copiado. La corrección fue copiar al sacar el objeto y, después, volverlo inmutable.

> **En la práctica.** **Dónde vive esto.** Los manejadores de efectos están en OCaml 5 (módulo `Effect`, 2022), en el lenguaje Koka (Daan Leijen) que los lleva en el tipo y en Eff. Las mónadas son la norma en Haskell (`IO`, `State`).

## Ejercicios

**Ejercicio 12.1** ★☆☆. ¿Qué valor da `let r = ref 1 in let s = r in r := 2; !s`? ¿Y `let r = ref 1 in let s = ref !r in r := 2; !s`? Explica la diferencia con los casilleros.

**Pista.** En el primero `s` copia la llave; en el segundo, el contenido.

**Solución.** El primero da 2: `r` y `s` son dos nombres de la misma celda. El segundo da 1: `ref !r` alquila un casillero nuevo con una copia del contenido de `r`, y `r := 2` solo cambia el casillero viejo.

**Ejercicio 12.2** ★☆☆. Calcula `let r = ref 0 in (r := !r + 1; !r) - (r := !r * 10; !r)` evaluando de izquierda a derecha y de derecha a izquierda.

**Pista.** Lleva el contenido de `r` paso a paso en cada orden.

**Solución.** De izquierda a derecha: el operando izquierdo deja `r = 1` y vale 1; el derecho deja `r = 10` y vale 10; el resultado es $1 - 10 = -9$. De derecha a izquierda: el derecho deja $r = 0 \cdot 10 = 0$ y vale 0; el izquierdo deja `r = 1` y vale 1; el resultado es $1 - 0 = 1$. Con efectos, el orden de evaluación es parte del significado.

**Ejercicio 12.3** ★★☆. Con la restricción de valores, ¿cuáles de estos `let` se generalizan? (a) `let id = fun x -> x`; (b) `let r = ref []`; (c) `let p = ([], [])`; (d) `let f = map (fun x -> x)`; (e) `let n = (fun x -> x) 5`.

**Pista.** Un `let` se generaliza solo si el lado derecho es un valor sintáctico: variable, constante, `fun`, constructor o tupla de valores. Una aplicación nunca lo es.

**Solución.** (a) Sí: es una función. (b) No: `ref []` es una aplicación de `ref`, y es justamente el caso peligroso. (c) Sí: es una tupla de valores (`[]` es un valor). (d) No: es una aplicación parcial, y su tipo `'a list -> 'a list` quedaría débil; se arregla con `fun xs -> map (fun x -> x) xs`. (e) No es un valor, pero su tipo es `int` y no tiene variables que generalizar: no se pierde nada.

**Ejercicio 12.4** ★★☆. Demuestra la identidad por la derecha de la mónada de estado: `ligar m retornar = m`, para todo cómputo `m` (una función que recibe un estado y devuelve un par).

**Pista.** Dos funciones son iguales si dan el mismo resultado para todo `s`. Desarrolla `ligar m retornar` sobre un `s` cualquiera.

**Solución**

`ligar m retornar` es `fun s -> match m s with (a, s1) -> retornar a s1`. Como `retornar a s1 = (a, s1)`, queda `fun s -> match m s with (a, s1) -> (a, s1)`. Como `m s` es un par, hacer `match` y reconstruirlo es lo mismo que `m s`, y entonces la función es `fun s -> m s`, que es `m` por extensionalidad.

**Ejercicio 12.5** ★★★. Escribe un manejador `contar` para `effect Elegir : unit -> bool` que devuelva **cuántos caminos** tiene un programa, es decir, cuántas veces llega al final cuando se toman todas las combinaciones de respuestas. ¿Cuántos son con tres `perform Elegir ()` seguidos?

**Pista.** El `return` cuenta 1; cada `Elegir` suma lo que da reanudar con `true` y con `false`.

**Solución**

`let contar prog = handle prog () with | return x -> 1 | Elegir () k -> k true + k false`. Con tres `Elegir` el resultado es 8: cada `Elegir` duplica los caminos ($2^3$). Es un manejador que llama a `k` dos veces, y por eso necesita continuaciones que se puedan reanudar más de una vez (en OCaml 5 esto no se puede, y se resolvería de otra manera).

## La idea clave

El estado mutable rompe la transparencia referencial y obliga a ampliar la semántica con un almacén que se hila de una subexpresión a la siguiente; con él, el orden de evaluación pasa a importar, aparecen los alias y la generalización del `let` solo es segura para valores sintácticos. Hay dos maneras de gobernar los efectos: llevarlos en los tipos como mónadas, o separar la petición (`perform`) de su significado (el manejador), que recibe como `k` lo que le faltaba al programa y decide si reanudarlo cero, una o muchas veces: excepciones, estado y no determinismo son tres manejadores de la misma idea. Hacer explícito el estado en la semántica es lo que permite razonar sobre programas con efectos.

## Pruébate

### Pruébate

- **¿Qué tiene que agregar la semántica de paso grande para dar significado a `ref`, `!` y `:=`?**
  Respuesta: Un almacén $\sigma$, función parcial de direcciones a valores, que entra y sale de cada juicio: $\rho \vdash \langle e, \sigma \rangle \Downarrow \langle v, \sigma' \rangle$. Las reglas hilan el almacén de izquierda a derecha, y el orden de evaluación pasa a importar.
- **¿Qué es un alias y por qué complica el razonamiento?**
  Respuesta: Dos nombres para la misma celda: una escritura por uno se ve por el otro, y `f x y` se comporta distinto si `x` e `y` coinciden, algo que el texto de la llamada no muestra.
- **¿En qué se diferencian el paso por referencia y el de compartición?**
  Respuesta: En el primero el parámetro es un alias de la variable de quien llama. En el segundo se copia la referencia a un objeto: se puede mutar el objeto, pero reasignar el parámetro solo cambia el nombre local.
- **¿Por qué no se puede generalizar `let r = ref []`?**
  Respuesta: Porque `r : ∀'a. 'a list ref` permitiría escribir una lista de enteros y leerla como lista de cadenas por la misma celda. La restricción de valores solo generaliza si el lado derecho es un valor sintáctico, y `ref []` no lo es.
- **¿Qué hace la continuación `k` en un manejador de efectos?**
  Respuesta: Representa el resto del programa desde el `perform` hasta el `handle`. Llamar `k v` reanuda el programa con `v` como respuesta del `perform`; no llamarla lo descarta (una excepción); llamarla varias veces repite el resto (no determinismo).
- **¿Por qué importa el orden de los manejadores?**
  Respuesta: Al descartar una continuación se descartan los manejadores que contenía: con la excepción afuera del estado, el estado se pierde; con el estado afuera, sobrevive.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la lógica de separación y cómo razona sobre programas con punteros y alias?
   Pista: busca «separation logic Reynolds O'Hearn».
2. ¿Cambia el resultado según se apile `StateT` sobre `ExceptT` o al revés, y cómo se compara con el orden de los manejadores de este capítulo?
   Pista: busca «StateT over ExceptT vs ExceptT over StateT».
3. ¿Qué es el tipado de efectos con filas (*effect rows*) en Koka?
   Pista: busca «Koka row-polymorphic effect types».
4. ¿Cómo se comparan los *lenses*, las estructuras de datos persistentes y la inmutabilidad como alternativas al estado mutable?
   Pista: busca «persistent data structures Okasaki».
5. ¿Qué es un manejador «superficial» (*shallow handler*) y en qué se distingue del profundo?
   Pista: busca «shallow versus deep handlers Hillerström Lindley».

## Para saber más

### Para saber más

- [Handlers of Algebraic Effects, de Plotkin y Pretnar](https://homepages.inf.ed.ac.uk/gdp/publications/Effect_Handlers.pdf) · el artículo que introdujo los manejadores, en inglés
- [Effect handlers, en el manual de OCaml](https://ocaml.org/manual/effects.html) · el módulo Effect de OCaml 5, en inglés
- [Koka, el lenguaje con tipos de efectos](https://koka-lang.github.io/koka/doc/book.html) · una guía con ejemplos de manejadores, en inglés
- [Monads for functional programming, de Philip Wadler](https://homepages.inf.ed.ac.uk/wadler/papers/marktoberdorf/baastad.pdf) · la introducción clásica a las mónadas, en inglés
- [Relaxing the value restriction, de Jacques Garrigue](https://www.math.nagoya-u.ac.jp/~garrigue/papers/morepoly-long.pdf) · la restricción de valores de OCaml, en inglés
- [Understanding Ownership, en The Rust Book](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html) · propiedad y préstamos, en inglés
- [Types and Programming Languages, de Pierce](https://www.cis.upenn.edu/~bcpierce/tapl/) · el capítulo 13 sobre referencias y tipado del almacén, en inglés

---

# Continuaciones, control y concurrencia en el lenguaje

*Cada vez que un programa está a mitad de un cálculo, hay algo que «falta por hacer» con el resultado: sumarlo, devolverlo, pasarlo a la siguiente línea. Ese resto del cómputo es una **continuación**, y la máquina de control, entorno y continuación (CEK, por *control, environment, kontinuation*) del capítulo 7 ya la tenía, escondida en su pila de marcos. Este capítulo la saca a la luz y la trata como un valor: se puede pasar a una función (CPS, por *continuation-passing style*), guardar (`callcc`), reanudar más tarde (generadores) o repartir entre procesos (actores, *actors*, y canales, *channels*). Con una sola idea se explican excepciones, generadores, `async` y `await`, y los procesos de Erlang y de Go. Ceiba sube a la versión 0.9.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html.

El material de Computación está en proceso de curado: puede tener errores.

## La continuación: lo que falta por hacer

> **Imagínalo así.** Estás leyendo un libro y suena el teléfono. Antes de contestar pones un señalador en la página y una nota: «iba a subrayar este párrafo y luego pasar al capítulo siguiente». Esa nota es el **resto de tu tarea**. Cuando cuelgas, la lees y sigues exactamente donde ibas. Ahora imagina que pudieras fotocopiar la nota, entregarla a otra persona, guardarla en un cajón o usarla dos veces. Eso es una continuación: la nota de «lo que falta» convertida en un objeto que el programa puede manejar.

En `1 + 2 * 3`, cuando la máquina está calculando `2 * 3`, falta algo: sumarle 1 al resultado y entregarlo. Ese «falta» se escribe, con la notación de contextos del [capítulo 7](https://aaramirez.github.io/lenguajes-de-programacion/07-semantica-formal.html), como $1 + [\ ]$, donde $[\ ]$ es el hueco en el que llegará el valor.

**Definición 13.1** (continuación). La **continuación** (*continuation*) de una subexpresión $e$ dentro del programa $E[e]$ es la función $\lambda v.\,E[v]$: lo que el programa hace con el valor de $e$ hasta terminar. En la máquina CEK es la pila de marcos $\kappa$ que termina en $\textsf{mt}$, la continuación vacía.

La CEK ya construía continuaciones sin darles ese nombre: cada marco (`arg`, `fun`, `if`, `op-izq`, `op-der`, `let`) recuerda un trozo de «lo que falta», y el marco $\textsf{mt}$ dice «no falta nada: entrega el resultado». Lo nuevo de este capítulo es **mirar** esa pila y, después, **tocarla**.

*Diagrama: **El foco y lo que falta.** A la izquierda, en `1 + 2 * 3` el foco es `2 * 3`; lo que falta es sumarle el 1 ya calculado, y la pila CEK lo guarda en un marco `op-der(+, 1)` sobre `mt`. A la derecha, en un `fact 3` recursivo, la pila en el punto más profundo (`fact 0`) tiene tres marcos `op-der(*, ·)`: multiplicar por 1, por 2 y por 3. La continuación de `fact 0` es esa pila entera, y vaciarla es lo que hace el programa al volver de la recursión.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html#13-diagrama-1))

Tres ideas salen de aquí.

**La pila de llamadas es una continuación.** Cuando un programa llama una función recursiva, cada llamada pendiente deja un marco que dice «cuando vuelvas, multiplícame por $n$». No hay nada especial en la pila del procesador: es la continuación del programa, guardada con la disciplina de una pila porque casi siempre se usa una vez y en orden inverso.

**Una continuación se puede copiar sin costo.** En la CEK los marcos son inmutables y cada uno apunta al siguiente. «Guardar la continuación» es guardar **un puntero** al marco de arriba; los demás se comparten. Capturarla cuesta $O(1)$, y es lo que hace razonable todo lo que sigue.

**Quien tiene la continuación controla el flujo.** Si en lugar de «devolver» al marco de arriba un programa puede **elegir** qué continuación usar (la actual, una guardada, ninguna), tiene en las manos el `goto` del que hablaba Dijkstra, pero con las variables de cada punto de retorno intactas. Las excepciones, los generadores, `async` y los procesos cooperativos son esa elección con distintos nombres.

El capítulo recorre el camino en tres etapas, cada una más explícita que la anterior: pasar la continuación como argumento (CPS), capturarla (`callcc`), y repartirla entre varios procesos con un planificador (*scheduler*).

## Estilo de paso de continuaciones (CPS) y la transformación CPS

Un programa está en **estilo de paso de continuaciones** (*continuation-passing style*, CPS) si ninguna función **devuelve**: cada función recibe un parámetro más, la continuación $k$, y en lugar de retornar un valor $v$ llama a $k\ v$. Es lo que hace un mensajero que, en vez de volver a tu oficina con la respuesta, la lleva directamente a la persona que la necesita porque tú le dejaste su dirección.

El factorial, en directo y en CPS:

```
-- directo
let rec fact n = if n == 0 then 1 else n * fact (n - 1)
fact 3

-- en CPS (la salida del laboratorio de abajo)
let rec fact n k =
  if n == 0 then k 1 else fact (n - 1) (fun r -> k (n * r))

fact 3 (fun r1 -> r1)
```

Fíjate en qué pasó con la multiplicación pendiente. En el programa directo, `n * fact (n - 1)` deja un marco `op-der(*, n)` en la pila. En CPS, esa multiplicación es el cuerpo de la función `fun r -> k (n * r)`: «cuando llegue el resultado `r` de la llamada, multiplícalo por `n` y entrégaselo a `k`». El marco se convirtió en una **clausura** del capítulo 5, que vive en el montículo.

La transformación se define sobre el programa completo, una vez, y deja un programa equivalente. Sobre el cálculo lambda, con $[\![e]\!]\,k$ para «el código que calcula $e$ y entrega el valor a $k$», es (Plotkin, 1975):

$$
[\![x]\!]\,k = k\ x \qquad [\![\lambda x.\,e]\!]\,k = k\ (\lambda x.\,\lambda k'.\,[\![e]\!]\,k')
$$

$$
[\![e_1\ e_2]\!]\,k = [\![e_1]\!]\,(\lambda f.\,[\![e_2]\!]\,(\lambda v.\,f\ v\ k))
$$

Se lee así. Un valor se entrega a $k$ de una vez. Una función gana el parámetro $k'$ y su cuerpo se transforma con $k'$. En una aplicación hay que fijar un **orden de evaluación**: primero $e_1$, cuyo valor $f$ se pasa a la continuación que evalúa $e_2$, cuyo valor $v$ se pasa a la continuación que llama $f\ v\ k$. El orden quedó escrito en el programa; ya no depende de la estrategia del intérprete. Esa es una de las razones de que el CPS sea una herramienta de **semántica**: Reynolds (1972, 1993) lo usó para definir un lenguaje de orden superior con otro de primer orden, y Plotkin (1975) demostró que el CPS por valor simula la evaluación por valor y que el por nombre hace lo propio con la evaluación por nombre.

El `cpsPrograma` del laboratorio usa la variante «de una pasada» de Danvy y Filinski (1992, «Representing control»): no genera las clausuras administrativas (`fun x -> k x`), reparte los nombres `r`, `r1`, … para los resultados intermedios y, en un `if` con continuación grande, crea una función auxiliar para no duplicar el código de $k$ en las dos ramas.

*Diagrama: **La pila y la cadena de clausuras.** A la izquierda, el `fact 3` directo, con la pila de la CEK al llegar a `fact 0`: tres marcos `op-der(*, ·)` y `mt`. A la derecha, el mismo `fact 3` en CPS: ninguna llamada espera un resultado, así que no hay marcos. Las multiplicaciones pendientes están en cuatro clausuras en el montículo, `k0` a `k3`, cada una recordando a la anterior. Al llegar al caso base se llama `k3 1`, que llama `k2 (1 * 1)`, `k1 (2 * 1)` y `k0 (3 * 2)`, y entrega 6. Es la misma información con otro nombre.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html#13-diagrama-2))

La figura anticipa un resultado preciso. En un programa en CPS, **toda llamada de función está en posición de cola** (*tail position*): es lo último que hace la función que la contiene, porque lo que falta por hacer ya viajó dentro de $k$.

**Teorema 13.2** (el CPS no apila marcos). Sea $P$ el resultado de la transformación CPS de un programa de Ceiba. Entonces en cualquier ejecución de $P$ en la máquina CEK, la pila $\kappa$ tiene como máximo $c_P$ marcos, donde $c_P$ depende solo del **texto** de $P$ (de la profundidad de sus expresiones), no de la entrada ni del número de llamadas.

**Demostración · [Teorema 13.2](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html#c13-prop-cola).** En $P$, el cuerpo de cada función y cada rama de un `if` es una **llamada** `f a k`, una aplicación de la continuación `k v`, o un `if`; los argumentos son **átomos**: variables, literales, funciones `fun …`, u operaciones entre átomos como `n - 1` y `n * r`. Sea $a$ la profundidad máxima de anidamiento de operaciones en un átomo de $P$. Evaluar un átomo empuja a lo más $a$ marcos (de operaciones o de llamadas a primitivas, como `op-izq` o `arg`) y los saca todos antes de seguir: no queda ninguno cuando llega el valor. Evaluar `f a k`, con `f` currificada (*curried*: recibe sus argumentos de uno en uno), mantiene a lo más 2 marcos (`arg` y `fun`) mientras se evalúa un átomo, hasta llegar a la regla `Beta`, que saca el último y entra al cuerpo con la **misma** $\kappa$ con la que empezó la llamada (por eso se llama llamada de cola: no deja nada atrás). El `if` empuja un marco que su regla `IfV` saca antes de entrar a la rama. Por inducción en los pasos, antes de cada llamada la pila es la misma con que empezó el programa, $\textsf{mt}$, y durante cada paso crece como máximo $a + 2$ marcos sobre ella. Entonces $c_P = a + 3$, contando $\textsf{mt}$. $\blacksquare$

∎

Con `fact 1000`, el programa directo alcanza una pila de 1002 marcos en la CEK del laboratorio y el CPS se queda en 3 (el valor desborda, porque los números de JavaScript son exactos solo hasta $2^{53}$, pero las pilas no dependen del valor). **Lo que no se ahorró** es la memoria: las 1000 clausuras `fun r -> k (n * r)` existen todas a la vez en el montículo, como se ve en la tercera curva del laboratorio. CPS no hace más barata la recursión: la **muda** de la pila al montículo, donde puede crecer hasta agotar la memoria en lugar de desbordar un límite fijo de la pila del lenguaje. Es el mismo argumento por el que los lenguajes con recursión de cola eliminada (Scheme lo exige en su estándar) no se desbordan con un bucle recursivo.

> **Laboratorio interactivo: Escribe una función de Ceiba y mira su versión con continuaciones explícitas**
>
> Elige un ejemplo o escribe el tuyo. A la izquierda queda el programa directo; a la derecha, su transformación CPS. Debajo, una figura con la altura de la pila de la CEK en cada paso: la pila del programa directo (azul), la del CPS (verde) y cuántas clausuras de continuación están vivas (naranja). Con `fact` la curva azul sube hasta $n$ y vuelve a bajar; la verde se queda en 3; y la naranja reproduce la azul. Con `cuenta` (recursión de cola) las tres son planas. La lectura de abajo confirma que los dos programas dan el mismo valor y cuenta los pasos y las clausuras creadas.
>
> Cada función recibe un parámetro más, la continuación (`k`, `k1`, …), y en lugar de devolver llama a `k`. Las variables `r`, `r1`, … son los resultados intermedios: cada `fun r -> …` es el trozo «lo que falta» de una llamada que dejó de estar en la pila. En la figura, la línea azul es la pila de marcos de la máquina CEK del programa directo; la verde, la del programa en CPS (siempre baja); la naranja, las clausuras de continuación vivas en el montículo, que reproducen la curva azul. Los números son los de JavaScript, exactos solo hasta 2^53: con `fact` de un *n* grande el valor sale `Infinity`, pero las pilas son las mismas.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html#13-lab-1

## `call/cc` en Scheme y las continuaciones delimitadas

El CPS es una transformación que **tú** haces, o que hace un compilador. Scheme (Sussman y Steele, 1975) ofrece otra cosa: una función primitiva que **entrega la continuación actual** a un programa que no está en CPS. Se llama `call-with-current-continuation`, abreviada `call/cc`. En Ceiba 0.9 es `callcc`.

**Definición 13.3** (callcc)

`callcc f` llama a `f` con un argumento $k$, la **continuación actual** del `callcc`, empaquetada como una función de un argumento. Si $f$ devuelve un valor $v$ sin llamar a $k$, `callcc f` vale $v$. Si en algún momento se llama $k\ w$, la computación en curso **se abandona** y el programa sigue como si `callcc f` hubiera valido $w$.

En la CEK es casi gratuito. Con $\langle\kappa\rangle$ para el valor «continuación capturada» que guarda un puntero a una pila, las dos reglas nuevas son:

$$
\langle \texttt{callcc}\ f,\ \rho,\ \kappa \rangle \;\to\; \langle f\ \langle\kappa\rangle,\ \rho,\ \kappa \rangle \qquad\textsf{CallCC}
$$

$$
\langle w,\ \rho,\ \textsf{fun}(\langle\kappa'\rangle,\ \kappa) \rangle \;\to\; \langle w,\ \rho,\ \kappa' \rangle \qquad\textsf{Salta}
$$

`CallCC` toma la $\kappa$ actual **sin copiarla** (el puntero basta, porque los marcos son inmutables) y se la entrega a $f$ envuelta como valor. `Salta` es la regla de aplicar ese valor: **tira** la pila actual $\kappa$, con todo lo que estaba pendiente, e instala $\kappa'$. El valor $w$ llega a $\kappa'$ como si hubiera sido la respuesta del `callcc`.

*Diagrama: **`1 + callcc (fun k -> 10 + k 5)`, en tres paneles de la pila CEK.** ① Al llegar a `callcc`, la pila es `op-der(+, 1)` sobre `mt`; `callcc` guarda esa pila como $\kappa$ y se la pasa a la función como `k`. ② Dentro de la función hay un marco más, `op-der(+, 10)`, esperando el resultado de `k 5`. ③ Al llamar `k 5`, la máquina descarta la pila de ② (con su `op-der(+, 10)`) e instala $\kappa$: el 5 llega al `op-der(+, 1)` y el resultado es 6, no 16. El 10 nunca se suma. Sin la llamada a `k`, la función devolvería 10 y el resultado sería 11.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html#13-diagrama-3))

Dos usos clásicos, ambos en el laboratorio de la sección siguiente.

**Salida anticipada.** `suma_hasta_negativo` recorre una lista sumando; si ve un número negativo, quiere salir de **toda** la recursión, no solo de la llamada actual:

```
let rec suma_hasta_negativo xs salir =
  if es_vacia xs then 0
  else if cabeza xs < 0 then salir (-1)
  else cabeza xs + suma_hasta_negativo (cola xs) salir

callcc (fun salir -> suma_hasta_negativo [3, 4, -5, 6] salir)
```

El resultado es `-1`. Al llamar `salir (-1)`, la pila tenía dos marcos `op-der(+, ·)` (los de las sumas `3 + …` y `4 + …`); `Salta` los tira y entrega el `-1` directamente a la continuación del `callcc`. Sin `callcc`, habría que propagar un valor especial por cada nivel.

**Volver a entrar.** Como la continuación es un valor, se puede guardar y llamar **después** de que el `callcc` ya terminó. Un `let guardada = ref (fun x -> x)` y un `callcc (fun c -> (guardada := c; 1))` permiten que `!guardada 100` vuelva a ejecutar «lo que había después del `callcc`» con otro valor. En el laboratorio, `10 + callcc (…)` se evalúa con 1, luego 100, luego 200, y el programa termina con 210. Una continuación así se puede **reanudar muchas veces**, una propiedad que OCaml 5 sacrifica por rendimiento (el [capítulo 12](https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html) lo mencionó).

Hay una trampa. La continuación captura **dónde** va el programa, no **qué valía** el almacén. Lo que se escribió con `:=` antes de llamar a $k$ **sigue escrito** al volver. Es lo que hace útil el ejemplo de re-entrada, que cuenta las veces con una `ref`, y la fuente de errores sutiles cuando se mezclan continuaciones reanudables con estado.

### Continuaciones delimitadas

`callcc` captura **todo** lo que falta, hasta el `mt` final. Por eso, llamar a $k$ nunca «regresa»: abandona la computación. Es poderoso y difícil de componer, porque una función que usa `callcc` por dentro puede cambiar el flujo de **todo** el programa que la llama.

Una **continuación delimitada** (*delimited continuation*) captura solo hasta un **delimitador** que tú pones. Felleisen (1988) propuso `prompt` y `control`; Danvy y Filinski (1990), `reset` y `shift`. `reset e` marca el límite, `shift k. e'` captura lo que falta hasta el `reset` más cercano y, a diferencia de $k$ de `callcc`, la continuación capturada se comporta **como una función** que devuelve su resultado y se puede componer.

Ya tienes un delimitador: el `handle` del capítulo 12. `perform Op v` captura los marcos desde el `perform` hasta el `handle` más cercano, y esa es la `k` de la cláusula. Es una continuación delimitada: llamar `k w` **vuelve** con el valor final del trozo reanudado, y por eso un manejador puede escribir `x + k ()` (suma el valor cedido más el resto). Los efectos algebraicos con manejadores profundos son, en este sentido, `shift` y `reset` con una interfaz tipada.

> **Laboratorio interactivo: Dos continuaciones a la vista: un generador que se pausa y un `callcc` que salta**
>
> Elige uno de los seis ejemplos. A la izquierda se ve la pila de marcos de la CEK, de arriba (lo próximo que se hará con el valor) hacia abajo. A la derecha, la continuación que acaba de capturar un `perform` o un `callcc`. En el primer ejemplo, el laboratorio hace de consumidor de un generador de primos: cada `perform Yield` sin manejador pausa la máquina, y «Seguir hasta el próximo Yield» reinstala la continuación guardada. Prueba «callcc: salir de una recursión» y mira cómo desaparecen los dos marcos `op-der`. Con «callcc: volver a una continuación» el programa vuelve a pasar por el mismo punto.
>
> A la izquierda, la pila de marcos de la máquina CEK, de arriba (lo próximo que se hará con el valor) hacia abajo. A la derecha, la continuación que `perform` o `callcc` acaba de capturar, tal como quedó: el generador la usa para seguir donde se detuvo. En el primer ejemplo el laboratorio hace de consumidor: cada `perform Yield` sin manejador pausa la máquina. En los demás, el propio programa trae el `handle`.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html#13-lab-2

## Excepciones, generadores y corrutinas construidos con continuaciones

Con la continuación como valor, tres mecanismos que parecen distintos son el mismo.

**Excepciones.** `try e with h` es un `callcc` que guarda la continuación del `try`, y `raise v` es llamar a esa continuación con el manejador aplicado a $v$. El ejemplo de la salida anticipada ya es una excepción. Con una función auxiliar queda como un `try` normal:

```
let intentar cuerpo manejador =
  callcc (fun salir -> cuerpo (fun e -> salir (manejador e)))

intentar (fun lanzar -> 1 + lanzar 7) (fun e -> e * 2)     -- da 14
intentar (fun lanzar -> 1 + 2)        (fun e -> e * 2)     -- da 3
```

Si el cuerpo nunca llama a `lanzar`, vale lo que devuelva; si la llama con 7, se tira la suma pendiente `1 + …` y el resultado es `manejador 7`, o sea 14. La diferencia con las excepciones del [capítulo 12](https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html) es que ahí el manejador **no** reanudaba el cuerpo; con efectos, puede hacerlo.

**Generadores.** Un generador es una función que **produce una sucesión de valores** y se detiene entre uno y otro, esperando que le pidan el siguiente. Python lo escribe con `yield`; en Ceiba 0.9 es el efecto `Yield` del capítulo 12:

```
effect Yield : int -> unit

let rec primos_desde n limite =
  if n > limite then ()
  else ((if es_primo n then perform Yield n else ()); primos_desde (n + 1) limite)
```

`primos_desde 2 30` sin manejador no produce una lista: cada vez que encuentra un primo hace `perform Yield n`, que **suspende** la función. Un manejador decide qué hacer con cada valor. Para recoger todos, `handle … with | return x -> 0 | Yield x k -> x + k ()` suma los primos hasta 30 y da 129. Para quedarse con el primero que pase de 20, `Yield x k -> if x > 20 then x else k ()` da 23: al no llamar a `k` se **abandona** el generador.

Lo más interesante es el estilo «dame el siguiente» (*pull*). El manejador guarda `k` en una `ref` y devuelve el valor **sin** reanudar; la siguiente vez que se le pide, reanuda con la `k` guardada:

```
let pendiente = ref (fun () -> (primos_desde 2 30; 0 - 1))

let siguiente () =
  handle !pendiente () with
  | return v -> v
  | Yield x k -> (pendiente := (fun () -> k ()); x)

let a = siguiente () in
  let b = siguiente () in
  let c = siguiente () in
  a + b * 10 + c * 100
```

Da 532: los tres primeros primos, 2, 3 y 5, con `a = 2`, `b = 3` y `c = 5`. Para que tipe, `siguiente ()` devuelve siempre un `int`: por eso el generador termina con `0 - 1`, una marca de «no hay más» (como `StopIteration` en Python). Cada `siguiente ()` instala un `handle` nuevo, llama a la continuación pendiente, que vuelve a poner los marcos del generador **dentro** de ese `handle`, y corre hasta el siguiente `Yield`. Como el `handle` es profundo, el valor que sale de una cláusula pasa también por el `return` de los `handle` anteriores; por eso es la identidad. Todo el «estado» del generador (en qué `n` va, qué falta hacer) es la continuación $k$.

*Diagrama: **Dos llamadas a `siguiente ()`, en un diagrama de secuencia.** Tres participantes: el consumidor, el `handle` (que vive dentro de `siguiente`) y el generador `primos_desde`. ① El consumidor llama a `siguiente ()`. ② El `handle` se instala y corre el generador. ③ El generador llega a `perform Yield 2`: la máquina captura los marcos hasta el `handle` y la cláusula guarda `k` en `pendiente`. ④ Se devuelve 2 al consumidor; el generador queda congelado, y su estado completo es `k`. ⑤ La segunda llamada instala otro `handle`. ⑥ Llama a `k ()`: vuelven los marcos y el generador sigue con `n = 3` (primo), 4 (no) y 5 (primo). ⑦ Llega a `perform Yield 5`, que se captura igual. ⑧ Se devuelve 5.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html#13-diagrama-4))

**Corrutinas.** Si dos funciones se ceden el control una a la otra, cada una guarda en una `ref` la continuación de la otra y la llama para pasar el turno, se tiene un par de **corrutinas** (*coroutines*), la forma simétrica de lo mismo. Es lo que ofrecen `yield` y `send` de Python, las funciones `function*` de JavaScript, las *fibers* de Ruby y las corrutinas de Kotlin. Un generador es una corrutina que solo cede hacia quien la llamó.

La proposición del capítulo, expresada en lo que acabas de ver: **excepciones, generadores y corrutinas son tres usos de capturar una continuación y llamarla (o no) más tarde**. Una excepción la llama una vez hacia afuera. Un generador la guarda y la llama una vez cuando se le pide. Una corrutina simétrica la llama cada una hacia la otra.

### Práctica (en la terminal): Un generador que se detiene y recuerda dónde iba

Vas a ver con Python que un generador **no** calcula todo de una vez: se detiene en cada `yield` y, cuando se le pide el siguiente, sigue exactamente donde iba. Se necesita Python 3.

Guarda este archivo como `gen.py`:

```
def primos(limite):
    for n in range(2, limite + 1):
        if all(n % d for d in range(2, int(n ** 0.5) + 1)):
            print("  genera", n)
            yield n

g = primos(30)
print("pido el primero")
print("recibí", next(g))
print("el consumidor hace otra cosa")
print("pido el segundo")
print("recibí", next(g))
```

Ejecútalo:

```
# Windows (PowerShell)
python gen.py

# macOS y Linux
python3 gen.py
```

1. Anota en qué orden aparecen «genera» y «recibí».
2. Agrega al final `print(list(g))` y ejecuta de nuevo.

**Qué observar:** ` genera 2` sale antes de `recibí 2`, y ` genera 3` solo aparece después de «pido el segundo»: entre las dos peticiones el generador no corrió, estaba congelado con su estado (el valor de `n` y el punto del bucle donde iba) guardado, lo mismo que el `k` guardado en `pendiente` de Ceiba. Con `print(list(g))` salen los primos que faltan, de 5 en adelante, porque el generador **siguió** en el 3 y no empezó de cero.

## `async` y `await` como transformación del lenguaje

Una operación lenta (leer un archivo, esperar la respuesta de un servidor) no debería detener todo el programa mientras tarda. La solución de JavaScript, de C#, de Python y de Rust es una **promesa** (*promise*, *future* o *task*): un valor que representa «un resultado que llegará» y que guarda la lista de continuaciones a ejecutar cuando llegue. Con promesas, la espera se escribe encadenando continuaciones:

```
function suma(): Promise<number> {
  return leer(1).then((a) =>
    leer(2).then((b) => a + b));
}
```

Cada `.then(k)` es CPS: «cuando la promesa tenga su valor, llama a `k`». Funciona, pero el programa se lee de adentro hacia afuera. `async` y `await` dejan escribirlo en estilo directo:

```
async function suma(): Promise<number> {
  const a = await leer(1);
  const b = await leer(2);
  return a + b;
}
```

**Definición 13.4** (await como transformación). El compilador reescribe cada función `async` a CPS sobre promesas: en un bloque, `await e; resto` se traduce a `e.then(v => resto)`, con `v` ligada a donde se usaba el valor de `await e`, y el resto de la función se mueve dentro de la continuación. El valor de la función es la promesa que resulta de toda la cadena.

*Diagrama: **De `async`/`await` a promesas y a una máquina de estados.** A la izquierda, la función con dos `await`. A la derecha, su traducción a `then` encadenados: cada `await` abre una continuación con el resto de la función, y `a` es una variable libre de la segunda. Abajo, los cuatro estados de la función: empieza y pide `leer(1)`, queda suspendida, se reanuda cuando la promesa 1 se cumple, se suspende de nuevo y termina con `a + b`. Lo que cada suspensión guarda es la continuación, como clausura con las variables locales.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html#13-diagrama-5))

La transformación es la misma que en CPS, con una ganancia práctica y una restricción. La ganancia: mientras `suma` espera, no hay ningún hilo bloqueado, y el bucle de eventos (*event loop*: el ciclo que atiende los resultados que van llegando) atiende otras cosas. La restricción: `await` solo puede aparecer dentro de una función `async`, porque solo ellas se compilan a CPS, y por eso la «contagia»: la función que llama a una `async` y quiere esperar su resultado debe ser, a su vez, `async`.

Un programa de TypeScript de 25 líneas muestra las dos versiones corriendo y **el orden** en que ocurren las cosas. Con `espera(ms, v)` que devuelve una promesa que se cumple con `v` tras `ms` milisegundos:

```
console.log("antes");
suma().then((r) => console.log("suma dio", r));
console.log("después");
```

imprime `antes`, luego `suma: empieza`, luego `después`: la función `async` corre **sincrónicamente hasta su primer `await`** y solo entonces devuelve el control. El resto (`suma: reanuda con a = 1`) llega más tarde, cuando se cumple la promesa. Es la continuación guardada y reanudada, como el `siguiente ()` de la sección anterior, con el bucle de eventos haciendo de manejador.

### Práctica (en la terminal): `await` y su traducción a promesas

Vas a correr una función `async` y su traducción a mano con `then`, y ver que hacen lo mismo y en el mismo orden. Necesitas Node.js 23.6 o posterior (en 22.6 a 23.5 agrega `--experimental-strip-types`; en versiones anteriores, pega el programa en el *playground* de TypeScript).

Guarda este archivo como `async_demo.ts`:

```
const espera = (ms: number, v: number): Promise<number> =>
  new Promise((res) => setTimeout(() => res(v), ms));

async function suma(): Promise<number> {
  console.log("  suma: empieza");
  const a = await espera(20, 1);
  console.log("  suma: reanuda con a =", a);
  const b = await espera(10, 2);
  console.log("  suma: reanuda con b =", b);
  return a + b;
}

function sumaCPS(): Promise<number> {
  console.log("  sumaCPS: empieza");
  return espera(20, 1).then((a) => {
    console.log("  sumaCPS: reanuda con a =", a);
    return espera(10, 2).then((b) => {
      console.log("  sumaCPS: reanuda con b =", b);
      return a + b;
    });
  });
}

console.log("antes");
suma().then((r) => console.log("suma dio", r));
console.log("después");
sumaCPS().then((r) => console.log("sumaCPS dio", r));
```

Ejecútalo:

```
# Windows (PowerShell), macOS y Linux
node async_demo.ts
```

1. Anota el orden de las primeras cuatro líneas.
2. En `sumaCPS`, cambia `espera(20, 1)` por `espera(5, 1)` y ejecuta de nuevo.

**Qué observar:** las primeras líneas son `antes`, ` suma: empieza`, `después` y ` sumaCPS: empieza`: cada función corre hasta su primera espera y devuelve el control, y recién entonces sigue el programa principal. Las dos versiones producen el mismo valor, 3, y las mismas líneas de «reanuda», porque son la misma continuación escrita de dos maneras. Con `espera(5, 1)`, `sumaCPS` termina antes que `suma` aunque empezó después, porque su primera promesa se cumple antes: el orden de los finales lo decide el bucle de eventos, no el orden en que se escribió.

## Concurrencia como característica del lenguaje: hilos, actores (Erlang) y canales (CSP, Go)

Todo lo anterior ocurre con **un solo** hilo de control. Muchos programas necesitan varios a la vez: atender mil conexiones, calcular mientras se espera un disco. Hay tres respuestas, y la tercera sale de la continuación.

**Hilos con memoria compartida** (*threads*). Varios flujos de ejecución leen y escriben las **mismas** celdas, y el sistema operativo los interrumpe cuando quiere. Es el modelo de C, Java y los hilos del [capítulo 4 de Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/04-hilos.html). Su problema es el del capítulo 12 multiplicado: dos hilos que hacen `c := !c + 1` pueden perder una cuenta, y se resuelve con candados (*locks*, [capítulo 6 de Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html)), que a su vez producen interbloqueos.

**Actores** (Hewitt, 1973). Cada proceso tiene su **propio estado, que nadie más toca**, y se comunica solo enviando mensajes a un **buzón** (una cola). No hay celdas compartidas, y por eso no hay carreras de datos (*data races*: dos procesos que tocan la misma celda sin orden). Es el modelo de Erlang (Armstrong), que sostiene centrales telefónicas con procesos de unos cientos de bytes, y de Akka y Elixir.

**Canales** (CSP, *Communicating Sequential Processes*; Hoare, 1978). Los procesos se comunican por **canales** nombrados: `enviar c v` y `recibir c`. Si el canal **no tiene cola**, enviar y recibir se **encuentran** (*rendezvous*): el que llega primero espera al otro. Es el modelo de Go (`ch <- v` y `<-ch`), de Clojure `core.async` y de Rust con `std::sync::mpsc::sync_channel(0)`; el `channel` común de Rust es el otro modelo, asíncrono y con cola.

Ceiba 0.9 tiene las piezas de los dos últimos, con cuatro primitivas:

| Forma | Qué hace |
|---|---|
| `spawn f` | crea un **proceso** nuevo que ejecuta `f ()`, y sigue sin esperarlo |
| `canal ()` | crea un canal nuevo |
| `enviar c v` | pone `v` en el canal `c` (si el canal no tiene cola, espera a que alguien reciba) |
| `recibir c` | saca un valor de `c`; si no hay, el proceso se **bloquea** hasta que llegue uno |

Cada proceso es una **máquina CEK completa**: su control, su entorno, **su propia continuación**. `spawn` crea otra CEK que comparte el almacén. Un **planificador** guarda una cola de procesos listos; elige uno, le da un **turno** de $q$ pasos de máquina y lo devuelve al final de la cola, o lo aparta si pidió `recibir` en un canal vacío. Cuando alguien envía a ese canal, el proceso bloqueado vuelve a la cola de listos con el valor ya entregado. Y si todos están bloqueados y ninguno puede avanzar, la máquina informa **interbloqueo** (*deadlock*).

Aquí está la conexión con el resto del capítulo: **un proceso bloqueado es una continuación guardada**, igual que un generador suspendido. El planificador es el manejador de un efecto «cede el control».

*Diagrama: **Dos modelos de canal.** A la izquierda, el canal con cola (actores): el productor envía 1, 2 y 3 sin esperar; los mensajes quedan en el canal como `[1, 2, 3]`; el consumidor, cuando llega a `recibir`, los saca en ese orden. A la derecha, el canal sin cola (CSP, Go): `enviar 1` bloquea al productor, con su continuación guardada en el canal, hasta que el consumidor llega a `recibir`; entonces los dos siguen. Nada se acumula. Abajo, el planificador reparte turnos de pasos de máquina entre los procesos; el interbloqueo nace cuando un proceso espera algo que nadie va a hacer.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html#13-diagrama-6))

Un productor y un consumidor en Ceiba 0.9:

```
let c = canal ()

let productor = spawn (fun () ->
  let rec ir n =
    if n > 12 then enviar c 0
    else ((if es_primo n then enviar c n else ()); ir (n + 1))
  in ir 2)

let rec consumir suma =
  let x = recibir c in
  if x == 0 then suma else consumir (suma + x)

consumir 0
```

El productor envía los primos de 2 a 12 y un 0 de cierre; el consumidor suma lo que llega y devuelve 28 (2 + 3 + 5 + 7 + 11). La figura siguiente sigue, con un canal sin cola, un `spawn`, dos `enviar` y dos `recibir`.

*Diagrama: **El canal sin cola, en un diagrama de secuencia.** Participantes: el consumidor (`main`), el canal `c` y el productor creado con `spawn`. ① `spawn` crea al productor, que corre aparte. ② El consumidor hace `recibir c` y, como el canal está vacío, se bloquea: su continuación queda guardada en el canal. ③ El productor hace `enviar c 2`: ④ el canal entrega el 2 al consumidor y lo despierta. ⑤ El productor hace `enviar c 3` y nadie espera: se bloquea. ⑥ El consumidor hace `recibir c`, ⑦ recibe el 3 y ⑧ el canal despierta al productor. Quien llega primero espera al otro (*rendezvous*); con cola, el ⑤ no bloquearía.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html#13-diagrama-7))

**Con cualquier turno** $q$ y con cualquiera de los dos tipos de canal el resultado es 28. Lo que cambia es **cuándo** se bloquea cada uno: con $q = 1$ los procesos se alternan en cada paso y el laboratorio muestra 274 eventos, con $q = 40$ solo 26.

Con dos productores sobre el mismo canal, la cosa cambia:

```
let p1 = spawn (fun () -> (enviar c 1; enviar c 2; enviar c 3))
let p2 = spawn (fun () -> (enviar c 10; enviar c 20; enviar c 30))
```

Con canal con cola y $q = 1$, el consumidor recibe `1, 10, 2, 20, 3, 30`; con $q = 40$, `1, 2, 3, 10, 20, 30`. Dos órdenes distintos con el mismo programa: la mezcla depende del planificador (y del tipo de canal: sin cola y con $q = 40$, el laboratorio da `1, 2, 10, 3, 20, 30`). Lo que **no** cambia es el orden dentro de cada productor: en ambos casos 1 llega antes que 2, y 2 antes que 3. Eso es una propiedad del canal, no una casualidad.

**Teorema 13.5** (orden por emisor). En un canal con cola, si un mismo proceso ejecuta `enviar c a` y más tarde `enviar c b`, entonces cualquier proceso que reciba ambos valores recibe $a$ **antes** que $b$, sea cual sea el planificador y cuántos otros procesos envíen o reciban en $c$.

**Demostración · [Teorema 13.5](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html#c13-prop-fifo).** El canal es una cola: `enviar` agrega al **final** y `recibir` quita del **principio**, y las dos operaciones se hacen en un solo paso de máquina, sin que ningún otro proceso pueda intercalarse dentro de él. Un mismo proceso ejecuta sus pasos en el orden de su continuación, así que `enviar c a` ocurre antes que `enviar c b`: $a$ entra a la cola antes que $b$. Como los elementos salen en el orden en que entraron, y otros emisores solo agregan valores **detrás** de los que ya estaban, $a$ sale antes que $b$. $\blacksquare$

∎

El interbloqueo también se ve:

```
let a = canal ()
let b = canal ()

let p = spawn (fun () -> enviar b (recibir a))

recibir b
```

`main` espera algo en `b`; el proceso `p` espera algo en `a` antes de enviar a `b`. Nadie va a enviar nunca a `a`. En cuanto los dos están bloqueados, el planificador ve que la cola de listos está vacía y termina con «interbloqueo». Es el mismo problema que los candados cruzados del capítulo 6 de Sistemas operativos, visible aquí como una espera circular entre canales.

> **Laboratorio interactivo: Dos procesos de Ceiba que se pasan mensajes por un canal: avanza el planificador paso a paso**
>
> Elige un ejemplo y el tipo de canal (con cola o sin cola). El diagrama de secuencia dibuja cada `spawn`, `enviar`, `recibir`, bloqueo y despertar, en el orden en que ocurren. «Un paso del planificador» avanza un turno; «Hasta el próximo evento» salta al siguiente mensaje. Con el productor y el consumidor prueba $q = 1$ y $q = 40$: el 28 no cambia, el número de turnos sí. Con «dos productores» observa cómo cambia el orden de los mensajes con el turno y con el tipo de canal. Con el ejemplo del interbloqueo, mira cómo termina.
>
> Cada proceso es una máquina CEK con su propia pila de marcos, es decir, su propia continuación. El planificador elige quién corre, le da un número de pasos (el turno) y, si el proceso espera en `recibir` o en `enviar`, guarda su continuación y pasa a otro. Cambia los pasos por turno y el tipo de canal, y mira cómo cambia el orden de los mensajes y los momentos en que los procesos esperan. Termina todo cuando termina `main`.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html#13-lab-3

## Los modelos de concurrencia en un servidor están en Backend y APIs

El capítulo describió la concurrencia **dentro del lenguaje**: qué primitivas tiene y qué significan en la máquina. Un servidor real elige entre ellas con otras preguntas: ¿cuántos procesos?, ¿se comparte un hilo por conexión o un bucle de eventos para todas?, ¿qué pasa cuando se cae una de las partes? Eso pertenece a otro curso.

- **[Backend y APIs, capítulo 3: concurrencia](https://aaramirez.github.io/backend/03-concurrencia.html).** Hilos por petición, bucle de eventos (el de `async`/`await` de arriba), actores y colas, con sus costos en un servidor.
- **[Sistemas operativos, capítulo 4: hilos](https://aaramirez.github.io/sistemas-operativos/04-hilos.html).** Qué es un hilo para el sistema operativo, qué cuesta cambiar de uno a otro y en qué se parece al planificador de Ceiba.

> **Un caso real.** Un equipo de una aplicación de reservas de la región confirmaba cada reserva consultando, una tras otra, la disponibilidad, la tarifa y el medio de pago. Con llamadas bloqueantes, cada confirmación retenía un hilo mientras esperaba, y en las horas pico el servicio se quedaba sin hilos. La reescritura con `async` y `await` no cambió el orden de las consultas ni lo que tardaba cada una: cambió que, mientras una esperaba, el hilo atendía otra reserva. El equipo notó además que el error de una consulta aparecía lejos de la función que había empezado la operación, porque la pila de llamadas ya no la contenía: la continuación estaba en el montículo y no en la pila.

> **En la práctica.** **Dónde vive esto.** El CPS es la forma intermedia de varios compiladores de lenguajes funcionales (Appel lo usó en *Standard ML of New Jersey*, SML/NJ) y la técnica con que se implementan los `then` de las promesas. `async` y `await` en C#, JavaScript, Rust y Python se compilan a una máquina de estados que guarda las variables locales entre las esperas. Las `function*` y el `yield` de Python y JavaScript son generadores del mismo tipo. Los actores son el modelo de Erlang y de Elixir, base de sistemas de mensajería y de telefonía con millones de procesos ligeros, y los canales son el núcleo de la concurrencia de Go. En el nivel de las bibliotecas, la mayoría de los marcos de aplicaciones web de hoy mezclan los tres modelos: un bucle de eventos, tareas asíncronas y colas de mensajes.

## Ejercicios

**Ejercicio 13.1** ★☆☆. Transforma a CPS, a mano, el programa `let h x = x * 2`, `let g x = x + 1` y `h (g 4)`. ¿Qué continuación recibe `g`, y qué valor entrega al final?

**Pista.** Una función en CPS recibe un parámetro más, `k`, y en lugar de devolver `v` llama a `k v`. La llamada `h (g 4)` se hace en dos pasos: primero `g 4`, y su continuación llama a `h` con el resultado.

**Solución**

`let h x k = k (x * 2)` y `let g x k1 = k1 (x + 1)`. El programa principal es `g 4 (fun r -> h r (fun r1 -> r1))`. La continuación que recibe `g` es `fun r -> h r (fun r1 -> r1)`: «con el resultado de `g`, llama a `h` y entrega su resultado a la continuación final». La evaluación da `g 4 → 5`, luego `h 5 → 10`, y el valor entregado al final es 10, igual que el programa directo. Es exactamente lo que imprime el laboratorio.

**Ejercicio 13.2** ★☆☆. Evalúa `callcc (fun k -> 1 + k 2) * 10`. Escribe la continuación que captura `callcc` y di qué pasa con el `1 + …`.

**Pista.** El `callcc` está a la izquierda de `* 10`. ¿Qué marco de la CEK queda esperando el valor del `callcc`?

**Solución.** La continuación capturada es `op-izq(*, 10)` sobre `mt`, o sea «multiplicar por 10 y entregar». La función evalúa `1 + k 2`: primero necesita `k 2`, y al llamarlo la regla `Salta` tira el marco pendiente `op-der(+, 1)` e instala la continuación capturada con el 2: `2 * 10 = 20`. El `1 + …` nunca se hace. Por eso el resultado es 20 y no 30.

**Ejercicio 13.3** ★★☆. Traduce a mano a promesas con `then` la función `async function f() { const a = await g(); const b = await h(a); return a + b; }`. ¿Qué variable es libre en la segunda continuación?

**Pista.** Cada `await e; resto` es `e.then(v => resto)`. El `resto` del primer `await` contiene al segundo.

**Solución**

`function f() { return g().then((a) => h(a).then((b) => a + b)); }`. En la primera continuación, `(a) => …`, `a` es el parámetro. En la **segunda**, `(b) => a + b`, la `a` es una variable libre: viene de la continuación de afuera, y la clausura tiene que guardarla. Eso es lo que «recuerda» una función `async` suspendida en una máquina de estados.

**Ejercicio 13.4** ★★☆. Escribe en Ceiba 0.9 un `main` y un proceso creado con `spawn` que se interbloqueen con dos canales, porque cada uno **recibe primero** lo que el otro iba a enviar. Después arréglalo cambiando solo el orden de dos líneas del proceso, sin tocar su contenido.

**Pista.** Si `main` hace `recibir a` y después `enviar b`, y `p` hace `recibir b` y después `enviar a`, ¿quién envía primero?

**Solución**

```
let a = canal ()
let b = canal ()
let p = spawn (fun () ->
  recibir b;
  enviar a 1;
  ())
let x = recibir a in (enviar b 2; x)
```

El proceso `p` espera algo en `b` y `main` espera algo en `a`, y ninguno ha enviado todavía: el planificador informa interbloqueo. Para arreglarlo, que `p` envíe antes de recibir: se intercambian las líneas `recibir b;` y `enviar a 1;` (el `; ()` final hace que el cuerpo devuelva `unit`, como pide `spawn`). Ahora `main` recibe el 1 de `a`, envía 2 a `b`, `p` lo recibe y el programa termina con 1: se rompió la espera circular. La regla general es la de los candados: si todos esperan en el mismo orden no hay ciclo, y alguien tiene que romperlo enviando primero.

**Ejercicio 13.5** ★★★. Demuestra que, para **un** emisor y **un** receptor, el canal con cola y el canal sin cola entregan los mismos valores en el mismo orden, aunque los procesos se bloqueen en momentos distintos.

**Pista.** Usa la proposición [Teorema 13.5](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html#c13-prop-fifo) y piensa qué cambia, y qué no, cuando `enviar` espera a un receptor.

**Solución.** Con un solo emisor, la secuencia de valores enviados $v_1, v_2, \dots$ queda fijada por el programa del emisor, y no depende del planificador ni del tipo de canal. Con cola, la proposición [Teorema 13.5](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html#c13-prop-fifo) asegura que el receptor los saca en ese orden. Sin cola, el envío de $v_i$ solo termina cuando el receptor hace su $i$-ésimo `recibir`, y entrega justamente $v_i$, porque el emisor no puede empezar el envío de $v_{i+1}$ antes de terminar el de $v_i$. En ambos casos el receptor ve $v_1, v_2, \dots$. Cambian los **momentos** en que cada uno espera (con cola, el emisor puede adelantarse), no la sucesión de valores.

**Ejercicio 13.6** ★★★. Usa `intentar`, definido con `callcc`, para escribir `dividir_o` que devuelva `-1` cuando el divisor es 0, sin preguntar por 0 antes de dividir en el llamador. ¿Qué diferencia hay con una excepción de Java o de Python, y qué pasaría si se llamara a `lanzar` **después** de que `intentar` terminó?

**Pista.** La continuación se captura al entrar a `intentar` y vale mientras se guarde. ¿Qué pasa con el cuerpo si se vuelve a entrar con ella más tarde?

**Solución**

`let dividir_o a b = intentar (fun lanzar -> if b == 0 then lanzar 0 else a / b) (fun e -> -1)` devuelve `a / b` si `b` no es 0 y `-1` en otro caso (`dividir_o 10 2 + dividir_o 7 0 * 100` da $5 + (-1)(100) = -95$). Una excepción de Java o de Python es una continuación de **un solo uso**, hacia afuera y válida solo mientras el `try` esté activo. Con `callcc`, la `lanzar` es un valor que puede sobrevivir al `intentar`: si se guarda y se llama después, **vuelve a entrar** al punto donde se llamó a `intentar` y su resultado se calcula otra vez, con un valor nuevo. Es la diferencia entre una salida y un salto. La mayoría de los lenguajes recortó el poder del `callcc` a la salida, que es lo que se puede razonar.

## La idea clave

La **continuación** de una subexpresión es «lo que falta por hacer con su valor», y en la máquina CEK es la pila de marcos. Si se trata como un valor, un mismo mecanismo explica lo que parecen herramientas separadas. Pasada como argumento es el **CPS**: ninguna función devuelve, todas las llamadas son de cola y la pila queda acotada por el texto del programa, porque los marcos se mudan a clausuras en el montículo. Capturada con `callcc` es una copia de un puntero, y llamarla tira la pila actual y reinstala la guardada: excepciones, salidas anticipadas y vueltas a un punto. Capturada hasta un `handle` es una continuación delimitada: con ella un generador se congela en cada `perform Yield` y se reanuda con el `k` guardado, y `await` es lo mismo con un bucle de eventos de manejador. Y varios procesos son varias CEK con su propia continuación y un planificador que los turna; un proceso bloqueado en un canal es una continuación guardada, y los mensajes de un mismo emisor llegan en orden. Los modelos de hilos, de actores y de canales difieren en qué se comparte, no en esa mecánica.

## Pruébate

### Pruébate

- **¿Qué es la continuación de una subexpresión?**
  Respuesta: Lo que falta por hacer con su valor hasta que termina el programa: una función $\lambda v.\,E[v]$ del hueco al resultado. En la máquina CEK es la pila de marcos, que termina en la continuación vacía `mt`.
- **¿Por qué un programa en CPS no desborda la pila aunque la recursión sea profunda?**
  Respuesta: Porque todas sus llamadas están en posición de cola y lo que falta por hacer viaja en el argumento `k`, no en marcos. La pila de la CEK queda acotada por el texto del programa. La memoria no desaparece: pasa a las clausuras `k` del montículo.
- **¿Qué hace `callcc` y por qué es barato en la CEK?**
  Respuesta: Entrega al programa la continuación actual como una función. Es barato porque los marcos son inmutables y están compartidos: capturar es guardar un puntero. Llamar a esa función tira la pila actual y reinstala la guardada.
- **¿En qué se parecen y en qué se diferencian `callcc` y `handle`/`perform`?**
  Respuesta: Ambos capturan la continuación. `callcc` la captura entera, hasta `mt`, así que llamarla nunca regresa. `perform` la captura hasta el `handle` más cercano (delimitada), y llamar a `k` vuelve con el resultado del trozo reanudado.
- **¿Qué guarda una función `async` cuando se suspende en un `await`?**
  Respuesta: La continuación: el código que sigue al `await` y las variables locales que usa, como una clausura. El compilador la traduce a una cadena de `then` o a una máquina de estados; el bucle de eventos la llama cuando la promesa se cumple.
- **¿Qué garantiza un canal con cola sobre el orden de los mensajes?**
  Respuesta: Que los mensajes de un mismo emisor llegan en el orden en que los envió, sea cual sea el planificador. El orden **entre** emisores distintos no está garantizado y depende del turno de cada proceso.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo implementan OCaml 5, Racket o Scala las continuaciones delimitadas, y qué cuesta copiar o reanudar la pila al capturar?
   Pista: busca «OCaml 5 effects fibers implementation» o «Racket continuations implementation».
2. ¿Qué es la conversión CPS en un compilador y por qué la usó SML/NJ en lugar de una pila?
   Pista: busca «Compiling with Continuations Appel».
3. ¿Qué diferencia hay entre «hilos verdes», corrutinas con pila (*stackful*) y corrutinas sin pila (*stackless*), como las `async` de Rust?
   Pista: busca «stackful vs stackless coroutines».
4. ¿Qué problema tiene el modelo de actores con un buzón sin límite, y cómo lo resuelve Erlang?
   Pista: busca «Erlang mailbox backpressure supervisor».
5. ¿Qué es un interbloqueo en Go y cómo lo detecta el *runtime*?
   Pista: busca «all goroutines are asleep deadlock Go».

## Para saber más

### Para saber más

- [Continuation-passing style en Wikipedia](https://en.wikipedia.org/wiki/Continuation-passing_style) · la transformación CPS, con ejemplos en Scheme y Haskell, en inglés
- [Continuation en Wikipedia](https://en.wikipedia.org/wiki/Continuation) · call/cc, continuaciones delimitadas y generadores, en inglés
- [Communicating sequential processes en Wikipedia](https://en.wikipedia.org/wiki/Communicating_sequential_processes) · el modelo de Hoare (1978) que inspira los canales de Go, en inglés
- [La declaración async function](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Statements/async_function) · async, await y su relación con las promesas en JavaScript, en español
- [Concurrent Programming in Erlang](https://www.erlang.org/doc/system/conc_prog.html) · procesos, mensajes y buzones en la documentación de Erlang, en inglés

---

# Objetos, módulos y macros: Ceiba completo

*Una clausura con estado es un objeto, un módulo con interfaz es un tipo abstracto y una macro es una función que corre antes que el programa, sobre su árbol. Este capítulo construye las tres cosas en Ceiba, explica por qué las clases, los prototipos, los tipos abstractos y la higiene son maneras de esconder un detalle detrás de algo que no cambia, y cierra con la especificación completa de Ceiba 1.0: gramática, tipos, semántica y lista de lo que se compila en Compiladores.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lenguajes-de-programacion/14-objetos-modulos-y-macros.html.

El material de Computación está en proceso de curado: puede tener errores.

## Objetos como clausuras con estado: el despacho de mensajes

Piensa en la ventanilla de un banco. No ves la bóveda: entregas una solicitud («depositar 50») y alguien detrás del vidrio decide qué hacer. Mientras responda a las mismas solicitudes, el banco puede cambiar cómo guarda el dinero. Un **objeto** (*object*) es eso: un valor con estado privado que solo se toca mediante un conjunto fijo de operaciones.

Ceiba no necesita una construcción nueva: basta la clausura que recuerda su entorno ([capítulo 5](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html)) y la referencia mutable ([capítulo 12](https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html)).

```
type contador = { subir : unit -> unit, leer : unit -> int, reiniciar : unit -> unit }

let crear () =
  let n = ref 0 in
  { subir = fun () -> n := !n + 1,
    leer = fun () -> !n,
    reiniciar = fun () -> n := 0 }
```

Cada `crear ()` construye un entorno nuevo con su propio `n` y un registro de tres clausuras que lo comparten. Nadie fuera del registro alcanza `n`: el estado queda **encapsulado** (*encapsulated*).

**Definición 14.1** (objeto (como registro de clausuras)). Un **objeto** es un registro cuyos campos son funciones que comparten un entorno con estado mutable, creado por una función constructora. Enviarle un **mensaje** (*message*) es seleccionar un campo y aplicarlo: `a.subir ()`. El **despacho** (*dispatch*) es la decisión de qué código corre ante un mensaje: aquí es la búsqueda del campo.

*Diagrama: **Dos objetos nacidos de la misma función.** `a` y `b` son registros con tres clausuras cada uno. Las tres de `a` comparten el entorno de la primera llamada a `crear ()`, donde `n` vale 2; las de `b` comparten el de la segunda, donde `n` vale 0. El cliente solo ve el registro.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/14-objetos-modulos-y-macros.html#14-diagrama-1))

El mismo objeto admite otra forma, la que usó Smalltalk (donde todo es un mensaje): una **única función** que recibe el mensaje como dato y lo examina con `match` ([capítulo 11](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html)).

```
type mensaje = Subir | Leer | Reiniciar

let crear () =
  let n = ref 0 in
  fun m ->
    match m with
    | Subir -> n := !n + 1; !n
    | Leer -> !n
    | Reiniciar -> n := 0; 0
```

Con `let a = crear ()`, la expresión `a Subir` ejecuta el caso `Subir`. Las dos formas son equivalentes en poder: del registro se obtiene la función con un `match` sobre el nombre del campo, y de la función el registro, aplicándola a cada mensaje. Cambia lo que comprueba el verificador: un campo inexistente (`a.saltar ()`) o un constructor inexistente (`a Saltar`) son errores de tipo, pero un `match` que olvida un caso solo falla en ejecución.

*Diagrama: **El despacho de `a.subir ()` y de `a Subir`.** Arriba, con registro: el cliente pide el campo (1 y 2), aplica la clausura devuelta (3), esta modifica `n` (4) y devuelve la unidad (5). Abajo, con función: el cliente envía el mensaje (1), la clausura lo examina con `match` (2), modifica `n` (3) y devuelve el nuevo valor (4).* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/14-objetos-modulos-y-macros.html#14-diagrama-2))

> **Laboratorio interactivo: Un objeto hecho con una clausura: envíale mensajes y mira el despacho**
>
> Elige un objeto (el contador, la cuenta con el saldo protegido, el despacho por mensaje o la herencia por delegación) y envíale mensajes con los botones. El diagrama muestra los objetos con sus clausuras y el entorno que comparten, y en cada envío resalta el campo que se despacha y el valor de `n` antes y después. Crea dos objetos con la misma función y comprueba que sus entornos no se comparten. Deshaz el último mensaje o reinicia para empezar de nuevo.
>
> El objeto es un registro de clausuras: cada campo es un método y todos comparten el entorno que creó la función constructora, donde vive el estado (verde). Envía mensajes con los botones o escribe uno propio: la flecha naranja marca el método que se despachó y el recuadro verde muestra el estado después de todos los mensajes. Crea dos objetos y compara sus estados: no comparten nada. En «Despacho por mensaje» el objeto es una sola función que mira el mensaje con match; en «Herencia por delegación» el objeto nuevo reenvía a uno que ya existe. Edita el código para agregar un método y envíale un mensaje nuevo.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/14-objetos-modulos-y-macros.html#14-lab-1

Ya aparecen dos de las tres ideas de la programación orientada a objetos (*object-oriented programming*): el **encapsulamiento** (el entorno inaccesible) y el **polimorfismo por interfaz común** (dos objetos con los mismos campos son intercambiables). Falta la herencia, tema de las dos secciones siguientes.

## Clases, prototipos y herencia: Smalltalk, Self y JavaScript

Cuando hay muchos tipos de objeto parecidos, los lenguajes resolvieron el parecido de dos maneras.

La primera son las **clases** (*classes*). Una clase es una plantilla que describe cómo son los objetos de un tipo: sus campos y sus métodos. Los objetos son **instancias** de una clase, y una clase puede **heredar** (*inherit*) de otra: lo que no define, lo busca en su superclase. Simula las introdujo y Smalltalk (Kay, Ingalls y Goldberg, en Xerox PARC) las llevó al extremo: hasta las clases son objetos. Java, C++ y Python siguen esta línea.

La segunda son los **prototipos** (*prototypes*). Self (David Ungar y Randall Smith, 1987) se preguntó si hacían falta las clases: un objeto nuevo puede nacer **copiando** otro o **delegando** en él, es decir, pasando a su **prototipo** el mensaje que no sabe responder. Todo eslabón de la cadena es un objeto y se puede cambiar mientras el programa corre. JavaScript (Brendan Eich, 1995) heredó la idea, y su `class` (desde ECMAScript 2015) es azúcar sobre la cadena de prototipos.

*Diagrama: **La misma búsqueda de `comer` con clases y con prototipos.** Con clases (izquierda), `rex` es instancia de `Perro`, que hereda de `Animal`, que hereda de `Object`; `comer` no está en `rex` ni en `Perro` y se encuentra en `Animal`. Con prototipos (derecha), `rex` delega en `perro`, este en `animal` y este en `Object.prototype`: la búsqueda recorre la misma cadena, pero todos los eslabones son objetos.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/14-objetos-modulos-y-macros.html#14-diagrama-3))

En Ceiba la delegación se escribe sin ningún mecanismo nuevo: un objeto guarda a otro y reenvía los campos que no redefine.

```
let crear_doble () =
  let padre = crear () in
  { subir = fun () -> padre.subir (); padre.subir (),
    leer = padre.leer,
    reiniciar = padre.reiniciar }
```

`crear_doble` redefine `subir` (sube dos veces) y **hereda** `leer` y `reiniciar` reenviándolos a `padre`: herencia por delegación, que el laboratorio anterior muestra en su último ejemplo.

### Práctica (en la terminal): La cadena de prototipos en JavaScript

Vas a construir una cadena de tres objetos con `Object.create`, ver que el método se busca hacia arriba, cambiar el prototipo en marcha y comprobar que una clausura protege su estado. Necesitas Node 18 o más reciente.

1. Guarda este programa como `proto.js`:

```
const animal = { comer() { return "como"; } };
const perro = Object.create(animal);
perro.ladrar = function () { return "guau"; };
const rex = Object.create(perro);
rex.nombre = "Rex";

console.log(rex.comer(), rex.ladrar());
console.log(Object.getPrototypeOf(rex) === perro);
console.log(Object.hasOwn(rex, "comer"), "comer" in rex);

animal.comer = function () { return "como distinto"; };
console.log(rex.comer());

function crearContador() {
  let n = 0;
  return { subir() { n += 1; }, leer() { return n; } };
}
const c = crearContador();
c.subir(); c.subir();
console.log(c.leer(), c.n, Object.keys(c));
```

2. Ejecútalo:

```
node proto.js
```

3. Agrega `perro.comer = function () { return "como croquetas"; };` justo después de definir `perro.ladrar` y vuelve a ejecutar.

**Qué observar:** la primera línea imprime `como guau`: `rex` no tiene `comer` ni `ladrar` y los encuentra subiendo por la cadena. La tercera imprime `false true`: `Object.hasOwn` mira solo el propio objeto, y `in` recorre la cadena. Al cambiar `animal.comer`, `rex.comer()` cambia sin tocar a `rex`: delega, no copió. La última imprime `2 undefined [ 'subir', 'leer' ]`: `n` vive en el entorno de las clausuras, igual que en Ceiba. Con el paso 3 la primera línea es `como croquetas guau`: `perro.comer` oculta al de `animal`, y la búsqueda se detiene en `perro`.

## Despacho dinámico, `self` y el problema de la expresión

El **despacho dinámico** (*dynamic dispatch*) elige el código según el **objeto que recibe** el mensaje al ejecutar, no según el tipo declarado. Dentro de un método, `self` (o `this`) es el objeto que lo recibió, aunque el método esté definido en un ancestro: es la **recursión abierta** (*open recursion*). Un método de `base` que llama `self.nombre ()` ejecuta el `nombre` de quien herede.

En Ceiba, `self` se vuelve explícito: el «molde» de un objeto es una función que recibe `self` y devuelve el registro. La herencia consiste en reusar campos de otro molde pasándole **el mismo** `self`.

```
type animal = { nombre : unit -> string, saludar : unit -> string }

let base self =
  { nombre = fun () -> "animal",
    saludar = fun () -> "soy un " ^ (self ()).nombre () }

let perro self =
  { nombre = fun () -> "perro",
    saludar = (base self).saludar }

let crear gen =
  let rec self = fun () -> gen self in
  self ()
```

`(crear base).saludar ()` da `"soy un animal"` y `(crear perro).saludar ()` da `"soy un perro"`, aunque `perro` no escribió `saludar`: lo tomó de `base`, y `base` llama `nombre` a través de `self`. La función `crear` cierra el nudo: construye un `self` que, al pedirlo, vuelve a ejecutar el molde. Es el punto fijo del [capítulo 7](https://aaramirez.github.io/lenguajes-de-programacion/07-semantica-formal.html) aplicado a objetos y, según Cook y Palsberg (1989), la esencia de la herencia.

Hay dos maneras de organizar un programa, y de ahí sale un problema clásico. Con formas (círculos y rectángulos) y operaciones (área y perímetro) hay dos organizaciones.

Con **datos algebraicos y `match`** ([capítulo 11](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html)), cada operación es una función que recorre todas las formas:

```
type forma = Circulo of int | Rect of int * int

let area f =
  match f with
  | Circulo r -> 3 * r * r
  | Rect (a, b) -> a * b
```

Con **objetos**, cada forma es un objeto que sabe contestar todas las operaciones:

```
type forma_obj = { area : unit -> int, perimetro : unit -> int }

let circulo r = { area = fun () -> 3 * r * r, perimetro = fun () -> 6 * r }
let rect a b = { area = fun () -> a * b, perimetro = fun () -> 2 * (a + b) }
```

Con la primera, agregar una operación (`escalar`) es una función nueva, pero agregar una forma obliga a editar cada función. Con la segunda, agregar una forma (`triangulo`) es un objeto nuevo, pero agregar una operación obliga a editar cada objeto: una tabla de formas por operaciones, donde cada estilo agranda con facilidad un solo eje.

*Diagrama: **El problema de la expresión.** Izquierda: con `match`, cada fila es una función; una operación nueva es una fila nueva, y una forma nueva exige editar todas las filas. Derecha: con objetos, cada columna es un objeto; una forma nueva es una columna nueva, y una operación nueva exige editar todas las columnas.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/14-objetos-modulos-y-macros.html#14-diagrama-4))

**Definición 14.2** (el problema de la expresión). El **problema de la expresión** (*expression problem*), nombrado por Philip Wadler en 1998, pide extender a la vez los casos de un tipo de datos y las operaciones sobre él, **sin recompilar** el código existente y **sin perder** la comprobación estática de tipos.

Ningún estilo lo resuelve solo; hay respuestas parciales: el patrón **visitante** (*visitor*), las **clases de tipos** (*type classes*) de Haskell y los **métodos múltiples** (*multimethods*) de Clojure y Julia. Cook (2009) lo formuló como la diferencia entre un **tipo abstracto de datos** (sección 4), que esconde su representación, y un **objeto**, que solo expone comportamiento. La elección depende de qué crecerá: operaciones fijas y formas que crecen, objetos; formas fijas y operaciones que crecen (un compilador con muchos recorridos del árbol), datos y `match`.

## Módulos, interfaces y tipos abstractos: los funtores de ML

En 1972, David Parnas propuso dividir un programa en módulos por **lo que cada uno oculta**: una decisión de diseño que podría cambiar. Es la idea de la ventanilla a escala de biblioteca. Un **módulo** (*module*) agrupa tipos y valores bajo un nombre; una **interfaz** (*signature*) dice qué parte es visible.

En Ceiba 1.0 se escriben con `module type … = sig … end` y `module M : I = struct … end`:

```
module type PILA = sig
  type 'a t
  val vacia : 'a t
  val apilar : 'a -> 'a t -> 'a t
  val cima : 'a t -> 'a
end

module Pila : PILA = struct
  type 'a t = 'a list
  let vacia = []
  let apilar x p = x :: p
  let cima p = cabeza p
end
```

La interfaz declara `type 'a t` sin dar su definición: es un **tipo abstracto** (*abstract type*). Dentro de `struct`, `'a t` es una lista; **fuera**, la sigla `Pila.t` es un tipo nuevo que no se parece a ninguno. `Pila.cima (Pila.apilar 3 Pila.vacia)` da `3`, pero `cabeza (Pila.apilar 3 Pila.vacia)` es un error de tipo: una pila ya no es una lista. El verificador asigna a `Pila.t` un nombre que solo el módulo conoce. Es dual a la variable de tipo del [capítulo 10](https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html): allá quien implementa no sabe qué tipo recibe; aquí el cliente no sabe qué tipo implementa el módulo.

*Diagrama: **Un módulo con interfaz.** El cliente 1 usa `Pila` solo a través de `PILA` y obtiene 3. El cliente 2 intenta usar `cabeza` sobre una pila y el verificador lo rechaza. A la derecha, otro módulo con la misma interfaz y otra representación (un arreglo y un contador) es intercambiable.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/14-objetos-modulos-y-macros.html#14-diagrama-5))

### Práctica (en el navegador): Un tipo abstracto rechaza a quien rompe la interfaz, en OCaml

Vas a ver el error de un tipo abstracto en el *playground* de OCaml, el lenguaje del que Ceiba toma la sintaxis de módulos. No hace falta registrarse.

1. Abre [ocaml.org/play](https://ocaml.org/play).
2. Pega este programa:

```
module type PILA = sig
  type 'a t
  val vacia : 'a t
  val apilar : 'a -> 'a t -> 'a t
  val cima : 'a t -> 'a
end

module Pila : PILA = struct
  type 'a t = 'a list
  let vacia = []
  let apilar x p = x :: p
  let cima p = List.hd p
end

let _ = Pila.cima (Pila.apilar 3 Pila.vacia)
let _ = List.hd (Pila.apilar 3 Pila.vacia)
```

3. Ejecútalo. Después comenta la última línea y cambia en `struct` la definición de `t` por `type 'a t = { items : 'a list }`, ajustando `vacia`, `apilar` y `cima`.

**Qué observar:** la penúltima línea compila y la última no: OCaml dice algo como «This expression has type int Pila.t but an expression was expected of type 'a list». `int Pila.t` ya no es una lista, aunque dentro del módulo lo sea. Con el cambio del paso 3, el cliente que usa solo `Pila.cima` y `Pila.apilar` sigue compilando sin tocar una línea: es la promesa de la abstracción.

Esa promesa se puede demostrar. Sea una interfaz de contador con tipo abstracto `t` y dos implementaciones: `t = int` y `t = unit list` (una lista de marcas, cuya longitud es el conteo).

```
module type CONTADOR = sig
  type t
  val crear : unit -> t
  val subir : t -> t
  val leer : t -> int
end
```

**Teorema 14.3** (independencia de la representación). Sean `PorEntero` (con `t = int`, `crear () = 0`, `subir n = n + 1`, `leer n = n`) y `PorLista` (con `t = unit list`, `crear () = []`, `subir l = () :: l`, `leer l = longitud l`, con `longitud` la función recursiva usual: `let rec longitud l = if es_vacia l then 0 else 1 + longitud (cola l)`) dos módulos con la interfaz `CONTADOR`. Para todo programa cliente $C$ **de primer orden** (que use solo `crear`, `subir` y `leer`, enteros, booleanos y operadores, y `let` para nombrar valores, sin funciones ni estructuras que contengan valores de tipo `t`), el valor de $C$ con `PorEntero` es igual al valor de $C$ con `PorLista`.

**Demostración · [Teorema 14.3](https://aaramirez.github.io/lenguajes-de-programacion/14-objetos-modulos-y-macros.html#c14-teo-independencia).** Se define una relación $R$ entre valores de las dos representaciones: $n \mathrel{R} l$ si y solo si $n = |l|$, la longitud de $l$. Se comprueba que cada operación **conserva** $R$.

- `crear`: $0 \mathrel{R} [\,]$, porque $|[\,]| = 0$.
- `subir`: si $n \mathrel{R} l$, es decir $n = |l|$, entonces $n + 1 = |(\,) :: l|$, luego $(n + 1) \mathrel{R} ((\,) :: l)$.
- `leer`: si $n \mathrel{R} l$, entonces `leer n` $= n = |l| =$ `leer l`; los resultados, de tipo `int`, son **iguales**, no solo relacionados.

Ahora, por inducción estructural sobre el cliente $C$ (de primer orden, así que todo subtérmino y toda variable ligada con `let` tiene tipo `t`, `int` o `bool`): cada subtérmino de tipo `t` evalúa, en las dos implementaciones, a valores $x \mathrel{R} y$; cada subtérmino de tipo `int` o `bool` evalúa al mismo valor. Las constantes y los operadores sobre enteros dan lo mismo en ambos lados. Un `crear ()` da valores relacionados por el primer punto; un `subir c` toma, por hipótesis inductiva, $c_1 \mathrel{R} c_2$ y da valores relacionados por el segundo; un `leer c` da enteros iguales por el tercero. Como el cliente no puede mirar dentro de `t` (la interfaz no lo permite), no hay otra manera de construir o consumir un `t`. El valor final de $C$, de tipo `int`, es igual en ambos. $\blacksquare$

∎

La demostración es una instancia pequeña de la **independencia de la representación** (*representation independence*), de John Reynolds (1983): un tipo abstracto es un **tipo existencial** (Mitchell y Plotkin, 1988), y dos implementaciones son indistinguibles si una relación (una **simulación**) es conservada por sus operaciones. Para clientes con funciones o estructuras que contienen un `t` (una lista de contadores, una función `t -> int`) la inducción por subtérminos no alcanza: hay que extender $R$ a esos tipos con **relaciones lógicas**, y eso es el teorema de abstracción de Reynolds, que justifica también el polimorfismo del [capítulo 10](https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html).

Ceiba **no** tiene los **funtores** (*functors*) de ML: funciones de módulos a módulos. En OCaml, `module Conjunto (E : ORDEN) = struct … end` construye un conjunto ordenado para cualquier tipo de elemento que traiga su comparación: la abstracción de `fun x -> e`, pero sobre módulos, y demasiado pesada de verificar para un lenguaje de juguete.

## Macros: de la sustitución de texto de C a las macros higiénicas de Scheme y Rust

Una función corre cuando el programa corre. Una **macro** (*macro*) corre **antes**: transforma un fragmento de programa en otro y entrega el resultado al resto del lenguaje. Es como un molde de tipografía: lo que sale ya no necesita el molde. Agrega azúcar sintáctica ([capítulo 1](https://aaramirez.github.io/lenguajes-de-programacion/01-un-lenguaje-es-un-acuerdo.html)) sin cambiar el núcleo.

La macro más antigua y más usada es la del preprocesador de C, que sustituye **texto**:

```
#define POR_DOS(e) 2 * e
```

Así, `POR_DOS(n + 1)` se convierte en `2 * n + 1`, que vale otra cosa: se manipula la cadena, no la estructura. Se parchea con paréntesis en todo (`((e) * 2)`). Las macros de Lisp (Hart, 1963) transforman el **árbol**, porque el programa es una lista: no hay ambigüedad de agrupación.

Queda un problema más sutil, la **captura de variables** (*variable capture*). Sea esta macro de Ceiba:

```
macro por_dos e = let n = 2 in n * e
```

Un programa que ya tiene su propia `n` y escribe `por_dos (n + 1)` queda:

```
let n = 10 in
let n = 2 in n * (n + 1)
```

El `n` del programa, dentro de los paréntesis, queda ligado al `n = 2` de la plantilla, y el resultado es 6 y no 22. La macro **capturó** la variable del usuario. Con `let k = 2` en la plantilla habría funcionado: el resultado dependía de un nombre.

*Diagrama: **Una expansión sin higiene y otra higiénica.** Sin higiene (izquierda), el `n` del programa dentro del paréntesis queda ligado al `n = 2` de la plantilla y el resultado es 6. Con higiene (derecha), la plantilla liga un nombre fresco, `n#1`, y el `n` del programa sigue ligado a `n = 10`: el resultado es 22.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/14-objetos-modulos-y-macros.html#14-diagrama-6))

Kohlbecker, Friedman, Felleisen y Duba resolvieron el problema en 1986 con la **expansión higiénica** (*hygienic macro expansion*): los nombres que **introduce la plantilla** y los que **escribe el usuario** viven en espacios distintos, aunque se escriban igual. Scheme la incorporó en `syntax-rules`, Racket la refinó y Rust la tiene en `macro_rules!` para las variables locales. Ceiba usa la técnica más simple, **renombrar**: cada variable que la plantilla **liga** se reemplaza por un nombre fresco que nadie puede escribir (`n#1`), y los nombres del programa no se tocan.

```
macro intercambiar a b = let tmp = !a in a := !b; b := tmp
```

Con higiene, `intercambiar tmp y` funciona aunque el usuario tenga su propia `tmp`, porque la de la plantilla se expande como `tmp#1`. Sin higiene, `tmp` pasa a ser un entero y `a := !b` se vuelve `tmp := !y`, que el verificador rechaza. Ceiba tiene **higiene parcial**: protege al programa de los ligadores de la plantilla, pero no a la plantilla de los ligadores del programa. Con `let k = 1` arriba y `macro suma_k e = e + k`, el uso `let k = 100 in suma_k 5` da 105 y no 6: el `k` libre de la plantilla quedó ligado al del usuario. La higiene completa también resuelve los nombres libres de la plantilla en el lugar donde se definió la macro, lo que en Racket hacen los conjuntos de ámbitos (*sets of scopes*). En Ceiba las macros se declaran con `macro nombre p1 … pk = cuerpo`, se aplican a exactamente $k$ argumentos atómicos (un nombre, un literal o una expresión entre paréntesis) y se expanden **mientras se analiza el programa**, antes de verificar tipos.

**Proposición 14.4** (la higiene respeta la equivalencia alfa). Sea `macro m x = c` una macro y $e$ un programa que la usa. Con expansión higiénica, si se renombra una variable ligada **del programa** $e$ (de modo que $e =_\alpha e'$), las expansiones de $e$ y de $e'$ son $\alpha$-equivalentes, y por tanto tienen el mismo valor. Sin higiene, esto es falso.

**Demostración · [Proposición 14.4](https://aaramirez.github.io/lenguajes-de-programacion/14-objetos-modulos-y-macros.html#c14-prop-higiene).** Con higiene, cada ligador de la plantilla $c$ se renombra a un nombre fresco, es decir, que no ocurre en el programa ni en la macro; por tanto ningún nombre libre de los argumentos queda ligado por la plantilla, y la expansión $c[x := a]$ es una sustitución que evita captura. La sustitución que evita captura respeta $=_\alpha$ (es la propiedad de la sustitución del [capítulo 4](https://aaramirez.github.io/lenguajes-de-programacion/04-ligaduras-y-alcance.html), por inducción sobre $c$): si $a =_\alpha a'$, entonces $c[x := a] =_\alpha c[x := a']$. El renombre de un ligador del programa fuera de la macro no toca la plantilla. Se concluye por la congruencia de $=_\alpha$ con los contextos.

Sin higiene basta un contraejemplo: con `macro por_dos e = let n = 2 in n * e`, el programa `let n = 10 in por_dos (n + 1)` se expande a `let n = 10 in let n = 2 in n * (n + 1)`, que vale 6; el programa `let k = 10 in por_dos (k + 1)`, que es el mismo salvo el nombre `k`, vale 22. Son $\alpha$-equivalentes y tienen valores distintos. $\blacksquare$

∎

> **Laboratorio interactivo: Una macro sin higiene y una higiénica: el mismo uso, la variable capturada en una y no en la otra**
>
> Elige una macro (`por_dos`, `intercambiar` con una variable `tmp` del usuario, `intercambiar` sin choque, o `copia_dos`) y pulsa «Expandir y evaluar». La pantalla muestra, en dos columnas, la expansión sin higiene y la higiénica: el texto expandido con los nombres de la plantilla en un color y los del programa en otro, el árbol, el tipo y el valor. En `por_dos` la columna sin higiene da 6 y la otra 22. Cambia el nombre `n` del programa por `k` y mira cómo la primera columna también da 22: el resultado dependía del nombre.
>
> Cada ejemplo trae una macro y su uso. A la izquierda, la expansión por simple sustitución: el nombre que la plantilla liga puede chocar con uno del usuario, y el árbol muestra un solo «Let» y dos «Var» que apuntan al mismo nombre. A la derecha, la macro higiénica renombra lo que la plantilla liga (los nombres con «#», como n#1) y el choque desaparece. Edita la macro: cambia el nombre que liga la plantilla o el que usa el programa y mira cuándo coinciden los resultados. El ejemplo de copia_dos muestra algo que la higiene no arregla: la macro copia la expresión, y la copia se evalúa dos veces.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/14-objetos-modulos-y-macros.html#14-lab-2

Las macros de **Rust** generan código a partir de patrones sobre fichas (*tokens*); las de **Racket** transforman objetos de sintaxis con información de ámbito. Todas pagan lo mismo: un error dentro de una expansión se reporta sobre código que el usuario no escribió.

Otra diferencia con una función es el argumento. La macro de C `#define DOS_VECES(e) ((e) + (e))` **copia** la expresión y la evalúa dos veces: si `e` es `paso ()`, que incrementa un contador, el efecto ocurre dos veces. Lo mismo hace `macro copia_dos e = e + e` en Ceiba (el laboratorio da 3). La macro `macro dos_veces e = let r = e in r + r` la evalúa una vez, porque la plantilla la liga a `r`, y da 2.

## Ceiba 1.0: la especificación completa que se compila en Compiladores

Con módulos y macros, Ceiba 1.0 está completo. Esta sección es su **especificación**, en el sentido del [capítulo 1](https://aaramirez.github.io/lenguajes-de-programacion/01-un-lenguaje-es-un-acuerdo.html). El REPL de abajo es una implementación; el compilador de [Compiladores](https://aaramirez.github.io/compiladores/temario.html) será otra, y ambas deben dar el mismo valor y los mismos errores.

> **Laboratorio interactivo: El REPL de Ceiba 1.0: todo lo construido en el curso en un solo intérprete**
>
> Escribe un programa o elige uno de los ejemplos (el programa completo con macro, módulo y efecto, `primos.ceiba`, el objeto, el módulo roto, `callcc`, los dos procesos con un canal). Para cada programa ves el árbol, el tipo inferido, el valor y la salida de `imprimir`; con el interruptor de higiene se activa o no el renombre de las macros. Lo que no está en este REPL: el modo perezoso del capítulo 8, los funtores, y la concurrencia es cooperativa (los procesos pendientes al terminar el programa no corren).
>
> Aquí corre todo Ceiba 1.0 en un solo intérprete: objetos como registros de clausuras, módulos con interfaz, macros que se expanden antes de tipar, efectos con handle, callcc y procesos con canales. Empieza por «Ceiba 1.0 de punta a punta», apaga la casilla de higiene en «Macro higiénica: por_dos» y mira cómo cambia el valor, y rompe un módulo a propósito para ver el tipo abstracto. Límites: no hay modo perezoso (capítulo 8), no hay funtores, la concurrencia es cooperativa (un proceso corre hasta que espera en un canal) y los procesos pendientes al terminar el programa no llegan a correr.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/14-objetos-modulos-y-macros.html#14-lab-3

### Léxico

Un programa es un texto en Unicode. Los espacios y saltos de línea separan fichas; una declaración de nivel superior empieza en la columna 0. Un **comentario** va de `--` al fin de la línea. Las fichas son:

- Enteros: cifras decimales (`42`). El signo menos es un operador.
- Cadenas: entre comillas dobles, con los escapes `\n`, `\t`, `\"` y `\\`.
- Nombres de valores y de tipos: letra minúscula o `_` seguida de letras, cifras, `_` o `'` (`es_primo`); un `_` solo es el comodín de los patrones.
- Nombres de constructores, módulos y efectos: empiezan con mayúscula (`Circulo`, `Pila`, `Yield`).
- Variables de tipo: una comilla y un nombre: `'a`.
- Palabras reservadas: `let rec in fun if then else match with type of true false not ref effect perform handle return module struct end sig val macro`.
- Operadores y signos: `+ - * / % ^ == != < <= > >= && || :: := ! ; , . : -> | = ( ) [ ] { }`.

### Gramática

La gramática usa la notación **EBNF** (BNF extendida: `{ x }` es cero o más veces, `[ x ]` es opcional, `|` es alternativa, las comillas encierran fichas). Cada nivel de la sección de expresiones es un nivel de la tabla de precedencia.

```
programa     = { declaracion } , [ expr ] ;

declaracion  = "let" , [ "rec" ] , ligadura
             | "type" , [ params_tipo ] , id , [ "=" , def_tipo ]
             | "effect" , Id , ":" , tipo_tupla , "->" , tipo
             | "macro" , id , { id } , "=" , expr
             | "module" , "type" , Id , "=" , "sig" , { especif } , "end"
             | "module" , Id , [ ":" , Id ] , "=" , "struct" , { declaracion } , "end" ;

ligadura     = id , { param } , [ ":" , tipo ] , "=" , expr
             | patron , "=" , expr ;
param        = id | "(" , id , ":" , tipo , ")" | "(" , ")" | patron_atomo ;
params_tipo  = tv | "(" , tv , { "," , tv } , ")" ;
def_tipo     = "{" , id , ":" , tipo , { "," , id , ":" , tipo } , "}"
             | [ "|" ] , constructor , { "|" , constructor }
             | tipo ;
constructor  = Id , [ "of" , tipo ] ;
especif      = "type" , [ params_tipo ] , id | "val" , id , ":" , tipo ;

expr         = voraz | secuencia ;
secuencia    = asig , [ ";" , expr ] ;
asig         = disy , [ ":=" , disy ] ;
disy         = conj , [ "||" , disy ] ;
conj         = comp , [ "&&" , conj ] ;
comp         = cons , [ ( "==" | "!=" | "<" | "<=" | ">" | ">=" ) , cons ] ;
cons         = suma , [ "::" , cons ] ;
suma         = prod , { ( "+" | "-" | "^" ) , prod } ;
prod         = unario , { ( "*" | "/" | "%" ) , unario } ;
unario       = "not" , unario | "-" , unario | aplic ;
voraz        = "let" , [ "rec" ] , ligadura , "in" , expr
             | "fun" , param , { param } , "->" , expr
             | "if" , expr , "then" , expr , "else" , expr
             | "match" , expr , "with" , [ "|" ] , caso , { "|" , caso }
             | "handle" , expr , "with" , [ "|" ] , manejador , { "|" , manejador } ;
caso         = patron , "->" , expr ;
manejador    = "return" , id , "->" , expr
             | Id , ( id | "(" , ")" ) , id , "->" , expr ;
aplic        = ( post | "ref" , post | "perform" , Id , [ post ] ) , { post } ;
post         = atomo , { "." , id } ;
atomo        = entero | cadena | "true" | "false" | id | Id | Id , "." , id
             | "!" , post
             | "(" , ")" | "(" , expr , [ ":" , tipo ] , ")"
             | "(" , expr , "," , expr , { "," , expr } , ")"
             | "[" , [ expr , { "," , expr } ] , "]"
             | "{" , id , "=" , expr , { "," , id , "=" , expr } , "}" ;

patron       = patron_app , [ "::" , patron ] ;
patron_app   = Id , [ patron_atomo ] | patron_atomo ;
patron_atomo = entero | "-" , entero | cadena | "true" | "false" | id | "_"
             | "(" , ")" | "(" , patron , [ ":" , tipo ] , ")"
             | "(" , patron , "," , patron , { "," , patron } , ")"
             | "[" , [ patron , { "," , patron } ] , "]" ;

tipo         = tipo_tupla , [ "->" , tipo ] ;
tipo_tupla   = tipo_post , { "*" , tipo_post } ;
tipo_post    = ( tv | "(" , tipo , { "," , tipo } , ")" , nombre | nombre ) , { nombre } ;
nombre       = id | "ref" | Id , "." , id ;
```

Notas. `let`, `fun`, `if`, `match` y `handle` (las formas «voraces») solo pueden **empezar** una expresión: al inicio del programa o tras `then`, `else`, `in`, `=`, `->`, `;`, el `|` de un `match` o `handle`, o un paréntesis. Como operando de un operador o argumento de una aplicación van entre paréntesis: `1 + (if c then 2 else 3)`. Un `let` sin `in` es una declaración de nivel superior; con `in`, empieza la expresión final. Una macro se aplica a tantos argumentos como parámetros tiene, cada uno un `post`. `perform E` sin argumento equivale a `perform E ()`. En un `handle`, `return x -> e` es el caso del valor final y `E x k -> e` el de un efecto, con `k` la continuación.

### Precedencia y asociatividad

La tabla va de menor a mayor, y es la misma que fijó el [capítulo 2](https://aaramirez.github.io/lenguajes-de-programacion/02-sintaxis-concreta-y-abstracta.html).

| Nivel | Operadores | Asociatividad |  |  |
|---|---|---|---|---|
| 1 | `let`, `fun`, `if`, `match`, `handle` | se extienden a la derecha todo lo posible |  |  |
| 2 | `;` | a la derecha |  |  |
| 3 | `:=` | no asociativo |  |  |
| 4 y 5 | `\ | \ | ` y `&&` | a la derecha |
| 6 | `==` `!=` `<` `<=` `>` `>=` | no asociativos |  |  |
| 7 | `::` | a la derecha |  |  |
| 8 | `+` `-` `^` | a la izquierda |  |  |
| 9 | `*` `/` `%` | a la izquierda |  |  |
| 10 | `not` y `-` unario | prefijos |  |  |
| 11 | aplicación `f x y` (`ref e` y `perform E e` van aquí: son como funciones) | a la izquierda |  |  |
| 12 | `!e`, `e.campo`, átomos | postfijo |  |  |

### Tipos

Los tipos son `int`, `bool`, `unit`, `string`, `'a`, `t list`, `t ref`, `t1 -> t2`, `t1 * t2`, los introducidos por `type` (`'a opcion`) y los abstractos de los módulos (`Pila.t`). Las primitivas:

| Primitiva | Tipo |
|---|---|
| `cabeza`, `cola`, `es_vacia` | `'a list -> 'a`, `'a list -> 'a list`, `'a list -> bool` |
| `imprimir`, `cadena_de_int` | `string -> unit`, `int -> string` |
| `callcc` | `(('a -> 'b) -> 'a) -> 'a` |
| `spawn`, `canal`, `enviar`, `recibir` | `(unit -> unit) -> unit`, `unit -> 'a canal`, `'a canal -> 'a -> unit`, `'a canal -> 'a` |

Las reglas de tipado extienden las de [Hindley-Milner](https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html). Las del núcleo (`T-Num` a `T-App`) no cambian; el `let` generaliza **solo** si el valor ligado no es expansivo (restricción de valores). Las demás:

$$
\dfrac{\Gamma \vdash e_i : \tau_i \quad (i = 1 \ldots n)}{\Gamma \vdash \{ c_1 = e_1, \ldots, c_n = e_n \} : R} \;\textsf{T-Rec}
$$

(con $R$ el único registro declarado con esos campos y tipos $\tau_i$)

$$
\dfrac{\Gamma \vdash e : R \quad R \text{ tiene el campo } c : \tau}{\Gamma \vdash e.c : \tau} \;\textsf{T-Campo}
$$

$$
\dfrac{\Gamma \vdash e : \tau}{\Gamma \vdash \texttt{ref}\ e : \tau\ \texttt{ref}} \;\textsf{T-Ref} \qquad \dfrac{\Gamma \vdash e : \tau\ \texttt{ref}}{\Gamma \vdash {!}e : \tau} \;\textsf{T-Deref}
$$

$$
\dfrac{\Gamma \vdash e_1 : \tau\ \texttt{ref} \quad \Gamma \vdash e_2 : \tau}{\Gamma \vdash e_1 := e_2 : \texttt{unit}} \;\textsf{T-Asig} \qquad \dfrac{\Gamma \vdash e_1 : \tau_1 \quad \Gamma \vdash e_2 : \tau_2}{\Gamma \vdash e_1 ; e_2 : \tau_2} \;\textsf{T-Seq}
$$

$$
\dfrac{\Gamma \vdash e : \tau \quad \Gamma \vdash p_i : \tau \Rightarrow \Gamma_i \quad \Gamma, \Gamma_i \vdash e_i : \sigma \quad (i = 1 \ldots n)}{\Gamma \vdash \texttt{match}\ e\ \texttt{with}\ p_1 \to e_1 \mid \ldots \mid p_n \to e_n : \sigma} \;\textsf{T-Match}
$$

$$
\dfrac{\texttt{effect}\ E : \alpha \to \beta \quad \Gamma \vdash e : \alpha}{\Gamma \vdash \texttt{perform}\ E\ e : \beta} \;\textsf{T-Perform}
$$

$$
\dfrac{\Gamma \vdash e : \tau \quad \Gamma, x : \tau \vdash e_r : \sigma \quad \texttt{effect}\ E_j : \alpha_j \to \beta_j \quad \Gamma, x_j : \alpha_j,\, k_j : \beta_j \to \sigma \vdash e_j : \sigma}{\Gamma \vdash \texttt{handle}\ e\ \texttt{with return}\ x \to e_r \mid E_j\ x_j\ k_j \to e_j : \sigma} \;\textsf{T-Handle}
$$

Sin cláusula `return`, el valor del cuerpo pasa tal cual y $\sigma = \tau$. Los efectos **no** se registran en los tipos, y un efecto sin manejador es un error de ejecución. Para los módulos, la regla de **opacidad**: si `module M : I = struct … end` cumple `I`, cada `type t` de `I` sin definición se vuelve en el exterior el tipo `M.t`, distinto de cualquier otro, y solo los `val` de `I` son visibles. Un módulo que no cumple su interfaz se rechaza al declararlo.

### Semántica

La evaluación es **estricta** y de izquierda a derecha: en `f x` se evalúa `f` y luego `x`, y los elementos de una tupla, registro o lista, en el orden en que se escriben. `&&` y `||` hacen cortocircuito. La semántica operacional es la de la **máquina CEK** del [capítulo 7](https://aaramirez.github.io/lenguajes-de-programacion/07-semantica-formal.html) con un almacén, ampliada con marcos para `match`, `handle` y campos; las **continuaciones** son listas de marcos, y por eso `callcc` y los efectos las capturan ([capítulo 13](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html)). El `handle` es **profundo**: el manejador sigue instalado al reanudar con `k`. Las macros se expanden al analizar y no existen en ejecución. La división entera trunca hacia cero. Los enteros son de 63 bits con aritmética modular, como en OCaml; el REPL usa números de JavaScript y difiere más allá de $2^{53}$.

### Errores

| Etapa | Mensaje |
|---|---|
| Sintaxis | `Error de sintaxis: se esperaba … y llegó … (línea N)`; «en Ceiba el `if` siempre lleva `else`»; «`if` no puede ser un operando suelto: ponlo entre paréntesis» |
| Tipos | `Error de tipo: se esperaba int y llegó bool`; `no se puede unificar int con bool`; `tipo infinito 'a = 'a list` |
| Ejecución | `Error: división por cero`; `Error: variable no ligada: x`; `Error: cabeza de la lista vacía`; `Error: ningún caso del match acepta el valor …`; `Error: efecto sin manejador: E`; `Error: interbloqueo: todos los procesos esperan un mensaje` |

### Versiones

| Versión | Cap. | Agrega |
|---|---|---|
| 0.1 | 3 | enteros, booleanos, operadores, `if` |
| 0.2 | 4 | `let`, variables |
| 0.3 | 5 | `fun`, aplicación, `let rec`, listas, declaraciones |
| 0.4 | 8 | modo perezoso |
| 0.5 | 9 | tipos simples con anotaciones |
| 0.6 | 10 | inferencia de Hindley-Milner |
| 0.7 | 11 | `type`, `match`, tuplas, registros |
| 0.8 | 12 | `unit`, `ref`, `:=`, `;`, cadenas, `effect`, `perform`, `handle` |
| 0.9 | 13 | `callcc`, `spawn`, canales |
| 1.0 | 14 | objetos como registros de clausuras, `module`, `module type`, `macro` |

### Lo que Compiladores toma de aquí

Esta especificación es la entrada de [Compiladores](https://aaramirez.github.io/compiladores/temario.html): el analizador léxico y el sintáctico (descenso recursivo, una función por nivel de precedencia), la expansión de macros antes de tipar, la inferencia de Hindley-Milner con niveles, la restricción de valores y los tipos abstractos, el desazucarado, la conversión de clausuras, una máquina con continuaciones explícitas (para `callcc`, los efectos y los procesos), la recolección de basura y las pruebas de conformidad con los programas del curso (`primos.ceiba` y sus 55 llamadas a `sin_divisor`) y con los mensajes de error exactos.

> **Un caso real.** Un equipo de una tienda en línea de la región guardaba el carrito de compras como una lista y, con el tiempo, necesitó un mapa para buscar productos con rapidez. Como el resto del sistema usaba el carrito solo a través de un módulo con interfaz (`agregar`, `quitar`, `total`) y tipo oculto, cambiaron la representación en un solo archivo. En cambio, una pantalla que había leído la lista directamente obligó a tocar muchos archivos: la diferencia entre un detalle escondido y uno expuesto.

## Ejercicios

**Ejercicio 14.1** ★☆☆. Escribe en Ceiba una función `abrir inicial` que devuelva un objeto cuenta con los campos `depositar : int -> unit`, `retirar : int -> bool` (que rechaza el retiro si supera el saldo) y `saldo : unit -> int`. ¿Qué devuelve `(ok1, ok2, c.saldo ())` si se abre con 100, se depositan 50 y se intenta retirar 120 dos veces?

**Pista.** El saldo es una `ref` creada dentro de `abrir`. `retirar` compara antes de restar y devuelve `true` o `false`.

**Solución**

```
type cuenta = { depositar : int -> unit, retirar : int -> bool, saldo : unit -> int }

let abrir inicial =
  let s = ref inicial in
  { depositar = fun m -> s := !s + m,
    retirar = fun m -> if m > !s then false else (s := !s - m; true),
    saldo = fun () -> !s }
```

Tras depositar 50, el saldo es 150. El primer retiro de 120 se acepta y deja 30; el segundo se rechaza. El resultado es `(true, false, 30)`.

**Ejercicio 14.2** ★☆☆. La macro de C `#define DOS_VECES(e) ((e) + (e))` y la de Ceiba `macro dos_veces e = let r = e in r + r` se usan con `paso ()`, una función que incrementa un contador y lo devuelve. Con el contador en 0, ¿qué valor da cada una y cuánto vale el contador después?

**Pista.** La macro de C copia la expresión; la de Ceiba la liga a `r` y la evalúa una vez.

**Solución.** En C, `paso ()` se evalúa dos veces: da 1 y luego 2, la suma es 3 y el contador queda en 2. En Ceiba, `paso ()` se evalúa una vez: `r` vale 1, la suma es 2 y el contador queda en 1. La de Ceiba se comporta como una función; la de C, como una sustitución de texto.

**Ejercicio 14.3** ★★☆. Para cada caso, decide si conviene organizar el programa con datos algebraicos y `match` o con objetos, y justifica con el problema de la expresión. (a) Un compilador con 30 formas de nodo y cada semana una pasada nueva (optimizar, imprimir, medir). (b) Un sistema de reportes en el que terceros agregan tipos de reporte nuevos y hay tres operaciones fijas: generar, exportar y archivar.

**Pista.** Pregunta qué eje crece: las operaciones o las formas.

**Solución.** (a) Datos algebraicos y `match`: las formas son casi fijas y las operaciones crecen, y cada pasada nueva es una función nueva que no toca las demás. (b) Objetos: las operaciones son fijas y los tipos de reporte crecen, y cada tercero entrega un objeto nuevo. Un `match` obligaría a editar tres funciones con cada tipo nuevo.

**Ejercicio 14.4** ★★☆. Define en Ceiba un módulo `Cola` con la interfaz `COLA` (tipo abstracto `'a t`, `vacia`, `encolar`, `sacar`), implementado con **dos listas**, de modo que `encolar` y `sacar` sean casi siempre de tiempo constante. Define antes `type 'a opcion = Nada | Algo of 'a` para que `sacar` devuelva `Nada` si está vacía o `Algo (x, resto)`. Comprueba que `cabeza (Cola.vacia)` no se acepta fuera del módulo.

**Pista.** Una lista recibe las entradas por la cabeza y la otra entrega las salidas; cuando la de salida se acaba, se invierte la de entrada.

**Solución**

```
type 'a opcion = Nada | Algo of 'a

module type COLA = sig
  type 'a t
  val vacia : 'a t
  val encolar : 'a -> 'a t -> 'a t
  val sacar : 'a t -> ('a * 'a t) opcion
end

module Cola : COLA = struct
  type 'a t = 'a list * 'a list
  let vacia = ([], [])
  let encolar x q = (match q with | (e, s) -> (x :: e, s))
  let rec reversa xs acc = match xs with | [] -> acc | y :: r -> reversa r (y :: acc)
  let sacar q =
    match q with
    | (e, y :: s) -> Algo (y, (e, s))
    | (e, []) ->
      (match reversa e [] with
       | [] -> Nada
       | y :: s -> Algo (y, ([], s)))
end
```

Con tres `encolar` (1, 2, 3), `sacar` da `Algo (1, …)`: sale primero lo que entró primero. Fuera del módulo, `cabeza Cola.vacia` es un error de tipo porque `Cola.t` es abstracto.

**Ejercicio 14.5** ★★☆. Con los moldes `base` y `perro` de la sección 3, escribe `gato` que **redefina** `nombre` y que, en `saludar`, llame el saludo del padre y agregue « y maullo». ¿Qué da `(crear gato).saludar ()`?

**Pista**

`saludar` puede llamar `(base self).saludar ()`: ese `self` es el del gato, y por la recursión abierta el nombre será `"gato"`.

**Solución**

```
let gato self =
  { nombre = fun () -> "gato",
    saludar = fun () -> (base self).saludar () ^ " y maullo" }
```

El resultado es `"soy un gato y maullo"`: el saludo de `base` pide `nombre` por `self`, que es el gato, y devuelve `"gato"`.

**Ejercicio 14.6** ★★★. Sea `PorNegativo`, un módulo con la interfaz `CONTADOR` de la sección 4 y `t = int`, donde `crear () = 0`, `subir n = n - 1` y `leer n = 0 - n`. Demuestra que ningún cliente de primer orden distingue `PorNegativo` de `PorEntero`.

**Pista.** Define la relación $n \mathrel{R} m$ como $m = -n$ y comprueba las tres operaciones, como en el teorema.

**Solución.** Sea $n \mathrel{R} m$ si y solo si $m = -n$. Las tres operaciones conservan $R$: `crear`: $0 \mathrel{R} 0$ porque $0 = -0$. `subir`: si $m = -n$, entonces $m - 1 = -(n + 1)$, luego $(n + 1) \mathrel{R} (m - 1)$. `leer`: si $m = -n$, entonces $0 - m = n$, y los dos `leer` dan el mismo entero. Por inducción estructural sobre el cliente de primer orden, como en la demostración del teorema, los valores de tipo `t` quedan relacionados y los de tipo `int` quedan iguales. $\blacksquare$

## La idea clave

Un objeto es un registro de clausuras que comparten un entorno con estado, y su despacho es una búsqueda de campo. Las clases y los prototipos son dos maneras de reusar ese molde; la herencia es reusar campos pasando el mismo `self`, y la recursión abierta hace dinámico el despacho. Datos con `match` y objetos extienden un eje con facilidad y el otro con esfuerzo: es el problema de la expresión. Un módulo con interfaz esconde la representación con un tipo abstracto, y dos implementaciones relacionadas por una simulación son indistinguibles para el cliente. Una macro transforma el árbol antes de tipar, y es higiénica si renombra los ligadores de su plantilla. Los tres esconden un detalle detrás de una interfaz que no cambia. Con ellos Ceiba 1.0 está completo: su gramática, su tipado y su semántica son la entrada de Compiladores.

## Pruébate

### Pruébate

- **¿Qué es un objeto en Ceiba y por qué su estado está encapsulado?**
  Respuesta: Un registro de clausuras que comparten un entorno con una referencia; el estado vive en el entorno, que no se puede nombrar desde fuera.
- **¿En qué se parecen y en qué se distinguen las clases y los prototipos?**
  Respuesta: Ambos reusan comportamiento por una cadena de búsqueda; con clases hay un nivel aparte y con prototipos todo eslabón es un objeto que se puede cambiar en marcha.
- **¿Qué es la recursión abierta?**
  Respuesta: Que un método heredado que llama a otro mediante `self` ejecuta el del objeto que recibió el mensaje, no el de la clase donde está escrito.
- **¿Qué pide el problema de la expresión?**
  Respuesta: Extender los casos de un tipo y las operaciones sobre él sin recompilar lo existente y sin perder la comprobación de tipos.
- **¿Qué es la captura de variables en una macro y cómo la evita la higiene?**
  Respuesta: Que un nombre de la plantilla liga uno del programa; la higiene renombra los ligadores de la plantilla.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre herencia de implementación y subtipado, y por qué algunos lenguajes los separan?
   Pista: busca «inheritance is not subtyping Cook Hill Canning».
2. ¿Qué son las clases de tipos de Haskell y cómo responden al problema de la expresión?
   Pista: busca «type classes expression problem Haskell».
3. ¿Cómo funcionan los funtores de OCaml y para qué se usan en la biblioteca estándar (`Map.Make`)?
   Pista: busca «OCaml functors Map.Make Set.Make».
4. ¿Qué problema resuelve el modelo de «conjuntos de ámbitos» de Racket para las macros?
   Pista: busca «Racket binding as sets of scopes Flatt».

## Para saber más

### Para saber más

- [Herencia y la cadena de prototipos](https://developer.mozilla.org/es/docs/Web/JavaScript/Inheritance_and_the_prototype_chain) · la documentación de MDN, en castellano
- [On Understanding Data Abstraction, Revisited](https://www.cs.utexas.edu/~wcook/Drafts/2009/essay.pdf) · el artículo de Cook (2009) sobre objetos y tipos abstractos, en inglés
- [The Expression Problem](https://homepages.inf.ed.ac.uk/wadler/papers/expression/expression.txt) · el texto de Wadler (1998), en inglés
- [Modules](https://ocaml.org/docs/modules) · el tutorial de módulos de OCaml, en inglés
- [Functors, en Real World OCaml](https://dev.realworldocaml.org/functors.html) · los funtores explicados con ejemplos, en inglés
- [Macros, en la guía de Racket](https://docs.racket-lang.org/guide/macros.html) · macros higiénicas en un lenguaje de la familia Scheme, en inglés
