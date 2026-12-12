---
titulo: "El cálculo lambda"
curso: "Lenguajes de programación"
posicion: "Capítulo 06 de 14"
url: https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
