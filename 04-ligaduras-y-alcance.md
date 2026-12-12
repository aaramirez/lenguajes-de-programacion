---
titulo: "Ligaduras, entornos y alcance"
curso: "Lenguajes de programación"
posicion: "Capítulo 04 de 14"
url: https://aaramirez.github.io/lenguajes-de-programacion/04-ligaduras-y-alcance.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
