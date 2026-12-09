# Bitácora de Requerimientos y Auditoría IA — Sesión 28
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Optimización: Constant Folding  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ricardo Hernández Naranjo  
**Matrícula:** 24531374  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Plegado y simplificación de constantes  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo más difícil fue el orden de las respuestas. Si un lado tiene una variable devuelve 0,
> pero si el otro lado tiene un error (como 7/0) el resultado tiene que ser -1, no 0. Por eso
> primero calculo los dos hijos y reviso los errores antes de decidir si hay variable. La
> división entre cero la detecto cuando el hijo derecho es constante y vale 0, aunque el
> izquierdo tenga una variable (x + 7/0 sigue siendo error). Para los números uso `*res` solo
> cuando de verdad se pudo plegar, para no dejar basura. También reviso que `n` y `res` no sean
> NULL y que el tipo del nodo sea 'N', 'V' o 'B'.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Reducción estática en compilación |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Estoy en Lenguajes y Autómatas II, programando en C (C11). Estoy haciendo la optimización de constant folding: calcular en tiempo de compilación las partes del árbol que solo tienen números. La interfaz está en api_sesion28.h. Se compila con gcc -std=c11 -Wall -Wextra -Werror.

ROL: Actúa como ingeniero de software de sistemas y compiladores, con énfasis en optimización de código.

ESPECIFICACIÓN: Implementa exactamente `int plegar(const Nodo *n, int *res)`. Devuelve 1 si TODO el árbol es constante y deja el valor en *res; 0 si hay alguna variable; -1 si hay error: árbol NULL, res NULL, división entre cero u operador desconocido. Un error en cualquier parte del árbol manda sobre todo lo demás (aunque haya variables). Sin malloc.

OUTPUT: Entrégame solo el archivo .c con #include "api_sesion28.h", sin main(), con comentarios breves y el análisis de complejidad.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion28.h"
#include <stddef.h>

int plegar(const Nodo *n, int *res) {
    int a, b;
    if (n == NULL) return -1;
    if (n->tipo == 'N') { *res = n->valor; return 1; }
    if (n->tipo == 'V') return 0;
    if (plegar(n->izq, &a) != 1 || plegar(n->der, &b) != 1) return 0;
    switch (n->op) {
        case '+': *res = a + b; return 1;
        case '-': *res = a - b; return 1;
        case '*': *res = a * b; return 1;
        case '/': if (b == 0) return -1; *res = a / b; return 1;
    }
    return -1;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* 2+3*4, (1+2)*(3+4), x + 3*4, 7/0 y árbol NULL

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Salida del harness (versión del Artesano)
```text
=== AUDITORIA SESION 28 - Optimizacion: Constant Folding ===
Caso                               esperado:              obtenido:              resultado
[ 1] plegar(2+3*4) es constante         esperado: 1            obtenido: 1            OK
[ 2] valor de 2+3*4                     esperado: 14           obtenido: 14           OK
[ 3] plegar((1+2)*(3+4))                esperado: 1            obtenido: 1            OK
[ 4] valor de (1+2)*(3+4)               esperado: 21           obtenido: 21           OK
[ 5] x + 3*4 no es constante            esperado: 0            obtenido: 0            OK
[ 6] 7/0 -> error                       esperado: -1           obtenido: -1           OK
[ 7] arbol NULL -> error                esperado: -1           obtenido: -1           OK

RESULTADO: 7/7 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion28.md
```

### Salida del harness (versión de la IA)
```text
=== AUDITORIA SESION 28 - Optimizacion: Constant Folding ===
Caso                               esperado:              obtenido:              resultado
[ 1] plegar(2+3*4) es constante         esperado: 1            obtenido: 1            OK
[ 2] valor de 2+3*4                     esperado: 14           obtenido: 14           OK
[ 3] plegar((1+2)*(3+4))                esperado: 1            obtenido: 1            OK
[ 4] valor de (1+2)*(3+4)               esperado: 21           obtenido: 21           OK
[ 5] x + 3*4 no es constante            esperado: 0            obtenido: 0            OK
[ 6] 7/0 -> error                       esperado: -1           obtenido: -1           OK
[ 7] arbol NULL -> error                esperado: -1           obtenido: -1           OK

RESULTADO: 7/7 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion28.md
```

**Memory leaks:** ninguna de las dos versiones usa malloc, así que no hay nada que liberar.

**Complejidad:** `plegar` visita cada nodo una vez, así que es O(n) con n el número de nodos. El espacio extra es O(h) por la recursión, con h la altura del árbol. No usa malloc.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA pasó los 7 casos del harness, pero omitió casos borde:
> 1. **Error escondido bajo una variable:** con `x + 7/0` el harness no lo prueba. La IA
>    devuelve 0 ("no es constante") cuando tendría que devolver -1, porque cuando un hijo no
>    es 1 sale directo con 0 sin ver que el otro era un error. Lo corrí aparte: IA = 0,
>    artesano = -1. Es grave porque el compilador dejaría pasar una división entre cero.
> 2. **`res` NULL:** la IA escribe en `*res` sin revisar, así que con `res` NULL se cae
>    (por lo que veo en el código). Yo lo reviso al inicio.
> 3. **Nodos raros:** si el tipo no es 'N', 'V' ni 'B', la IA lo trata como operador. Yo
>    devuelvo -1.
> 4. **Desbordamiento de int:** las dos versiones calculan `a * b` en `int` y con números
>    grandes se desborda (comportamiento indefinido en C). Un compilador real tendría que
>    revisarlo o usar un tipo más grande.
>
> Conclusión: el harness en verde solo prueba lo normal. Un optimizador que se traga errores
> es peligroso, por eso hay que propagar el -1.

---
**Firma digital (GitHub):** `henari2806-ai`
