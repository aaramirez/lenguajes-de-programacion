---
titulo: "Polimorfismo e inferencia de Hindley-Milner"
curso: "Lenguajes de programación"
posicion: "Capítulo 10 de 14"
url: https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
