---
titulo: "El primer intérprete: evaluar por recursión estructural"
curso: "Lenguajes de programación"
posicion: "Capítulo 03 de 14"
url: https://aaramirez.github.io/lenguajes-de-programacion/03-primer-interprete.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
