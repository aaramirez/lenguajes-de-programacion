---
titulo: "Sintaxis concreta y abstracta"
curso: "Lenguajes de programación"
posicion: "Capítulo 02 de 14"
url: https://aaramirez.github.io/lenguajes-de-programacion/02-sintaxis-concreta-y-abstracta.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
