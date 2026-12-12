---
titulo: "Estrategias de evaluación: estricta y perezosa"
curso: "Lenguajes de programación"
posicion: "Capítulo 08 de 14"
url: https://aaramirez.github.io/lenguajes-de-programacion/08-evaluacion-estricta-y-perezosa.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
