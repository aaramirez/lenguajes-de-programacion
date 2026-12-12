---
titulo: "Semántica formal: operacional, denotacional y axiomática"
curso: "Lenguajes de programación"
posicion: "Capítulo 07 de 14"
url: https://aaramirez.github.io/lenguajes-de-programacion/07-semantica-formal.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
