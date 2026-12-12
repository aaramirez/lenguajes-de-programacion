---
titulo: "Sistemas de tipos: reglas y seguridad"
curso: "Lenguajes de programación"
posicion: "Capítulo 09 de 14"
url: https://aaramirez.github.io/lenguajes-de-programacion/09-sistemas-de-tipos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
