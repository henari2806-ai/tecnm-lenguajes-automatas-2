# Bitácora de Requerimientos y Auditoría IA — Sesión 22
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Generación de TAC para Expresiones Aritmético-Lógicas  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ricardo Hernández Naranjo  
**Matrícula:** 24531374  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Traductor de AST a TAC (código de tres direcciones) con precedencia  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo más difícil fue entender en qué momento se pide el temporal. Si lo pido antes de
> recorrer los hijos, el operador de arriba se queda con `_t0` y los de adentro salen
> después, y en a + b * c el resultado sale al revés. Por eso primero recorro el hijo
> izquierdo, luego el derecho, y hasta que los dos terminaron pido el temporal y escribo la
> línea. Así `b * c` se queda con `_t0` y `a + _t0` con `_t1`, que es lo que pide el
> harness. También tuve que separar el recorrido en dos líneas distintas (una para el
> izquierdo y otra para el derecho): si los pongo como dos argumentos de la misma llamada,
> C no garantiza cuál se evalúa primero y los temporales saldrían en desorden. Otro detalle
> fue qué devuelve la función recursiva: no son las líneas, sino el nombre donde quedó el
> resultado. Para una hoja es su propio valor (por eso no genera línea) y para un operador
> es su temporal. Por último, revisé que la línea cupiera (`cantidad < max`) y que el pool
> de temporales no se llenara, porque `nuevo_temporal` devuelve "_t?" cuando se acaba y eso
> habría metido un nombre falso en el resultado.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Gestión de memoria dinámica C99/Rust |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Estoy en la materia Lenguajes y Autómatas II, programando en C (estándar C11).
Estoy generando código de tres direcciones (TAC) a partir de un árbol sintáctico. El nodo está
definido en api_sesion22.h:
  typedef struct Nodo { char tipo; char op; char valor[16]; struct Nodo *izq; struct Nodo *der; } Nodo;
donde tipo 'H' es una hoja (el texto está en valor) y tipo 'B' es un operador binario (op).
Se compila con gcc -std=c11 -Wall -Wextra -Werror, o sea que cualquier advertencia es error.
En este archivo NO existe ninguna función nuevo_temporal: genera tú mismo los nombres _t0,
_t1, ... dentro del mismo archivo.

ROL: Actúa como ingeniero de software de sistemas y compiladores, con énfasis en generación
de código intermedio y recorridos de árboles.

ESPECIFICACIÓN: Implementa exactamente esta firma, sin cambiarla:
  int generar_tac(const Nodo *raiz, char lineas[][64], int max);
Reglas: recorre el árbol en postorden (primero el hijo izquierdo, luego el derecho y al final
el operador); cada operador escribe exactamente una línea con el formato "_tN = izq op der"
en lineas y las hojas no escriben nada; los temporales se numeran en orden desde _t0 y no
se reutilizan; el resultado de cada subárbol es el valor de la hoja o el temporal del
operador; nunca escribas más de max líneas ni más de 63 caracteres por línea; devuelve cuántas
líneas emitiste (una hoja sola devuelve 0). Ejemplo: a + b * c produce "_t0 = b * c" y
"_t1 = a + _t0".

OUTPUT: Entrégame solo el archivo .c con #include "api_sesion22.h", sin main(), con
comentarios breves y el análisis de complejidad de la función.
```

---

## 3. Código Devuelto por el Modelo
```c
// Código devuelto por el LLM
#include "api_sesion22.h"
#include <stdio.h>

typedef struct {
    char (*lineas)[64];
    int max;
    int n;
    int temporal;
    char nombres[64][16];
} Estado;

static const char *emitir(const Nodo *nodo, Estado *e) {
    if (nodo == NULL) {
        return NULL;
    }
    if (nodo->tipo == 'H') {
        return nodo->valor;
    }

    const char *izq = emitir(nodo->izq, e);
    const char *der = emitir(nodo->der, e);
    if (izq == NULL || der == NULL) {
        return NULL;
    }
    if (e->n >= e->max || e->temporal >= 64) {
        return NULL;
    }

    char *t = e->nombres[e->temporal];
    snprintf(t, sizeof e->nombres[0], "_t%d", e->temporal);
    e->temporal++;

    snprintf(e->lineas[e->n], 64, "%s = %s %c %s", t, izq, nodo->op, der);
    e->n++;
    return t;
}

int generar_tac(const Nodo *raiz, char lineas[][64], int max) {
    if (raiz == NULL) {
        return -1;
    }
    Estado e;
    e.lineas = lineas;
    e.max = max;
    e.n = 0;
    e.temporal = 0;

    if (emitir(raiz, &e) == NULL) {
        return -1;
    }
    return e.n;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* a + b * c (dos líneas), (a + b) * c, x * (y - z) + w, hoja sola y (a + b) * (c - d)

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Salida del harness (versión del Artesano)
```text
=== AUDITORIA SESION 22 - Traductor de AST a TAC con precedencia ===
Caso                               esperado:              obtenido:              resultado
[ 1] a + b * c                          esperado: _t0 = b * c  obtenido: _t0 = b * c  OK
[ 2] a + b * c (2a linea)
     esperado: _t1 = a + _t0
     obtenido: _t1 = a + _t0
     -> OK
[ 3] (a + b) * c
     esperado: _t1 = _t0 * c
     obtenido: _t1 = _t0 * c
     -> OK
[ 4] x * (y - z) + w
     esperado: _t2 = _t1 + w
     obtenido: _t2 = _t1 + w
     -> OK
[ 5] hoja sin operaciones               esperado: 0            obtenido: 0            OK
[ 6] (a + b) * (c - d)
     esperado: _t2 = _t0 * _t1
     obtenido: _t2 = _t0 * _t1
     -> OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion22.md
```

### Salida del harness (versión de la IA)
```text
=== AUDITORIA SESION 22 - Traductor de AST a TAC con precedencia ===
Caso                               esperado:              obtenido:              resultado
[ 1] a + b * c                          esperado: _t0 = b * c  obtenido: _t0 = b * c  OK
[ 2] a + b * c (2a linea)
     esperado: _t1 = a + _t0
     obtenido: _t1 = a + _t0
     -> OK
[ 3] (a + b) * c
     esperado: _t1 = _t0 * c
     obtenido: _t1 = _t0 * c
     -> OK
[ 4] x * (y - z) + w
     esperado: _t2 = _t1 + w
     obtenido: _t2 = _t1 + w
     -> OK
[ 5] hoja sin operaciones               esperado: 0            obtenido: 0            OK
[ 6] (a + b) * (c - d)
     esperado: _t2 = _t0 * _t1
     obtenido: _t2 = _t0 * _t1
     -> OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion22.md
```

**Memory leaks:** ninguna de las dos versiones usa malloc. Los temporales viven en un arreglo
dentro de la función (el pool o el estado) y los nodos son del harness, así que no hay nada
que liberar. Antes de escribir cada línea se comprueba `cantidad < max`, por eso no se sale
del arreglo `lineas`.

**Nota sobre el crash:** el harness siempre manda un arreglo de líneas válido y nodos con
tipo `'H'` o `'B'`, por eso la versión de la IA sale en verde. Con otros datos falla (ver el
reporte crítico).

**Complejidad:** el recorrido visita cada nodo una vez, así que es O(n) con n el número de
nodos. Cada línea se arma con `snprintf` sobre textos de máximo 15 caracteres, que cuesta
O(1). El espacio extra es O(h) por la recursión, con h la altura del árbol, más el arreglo
fijo de 64 temporales.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA pasó los 6 casos del harness, pero omitió casos borde:
> 1. **`lineas` en NULL o `max` negativo:** la IA solo revisa que la raíz no sea NULL. Con
>    `generar_tac(&s, NULL, 8)` el programa se cae al escribir la primera línea, porque
>    intenta guardarla en un arreglo que no existe. El harness nunca manda eso. Lo detecté
>    comparando las validaciones de la función con los datos que recibe (raíz, lineas y
>    max). Lo solucioné revisando también `lineas == NULL || max < 0` al inicio, como en mi
>    versión.
> 2. **Nodo con un tipo desconocido:** la IA trata como operador a todo lo que no sea `'H'`.
>    Si llega un nodo con tipo `'X'` o con tipo vacío, genera una línea con un operador
>    basura y sigue como si nada. Yo acepto solo `'H'` y `'B'` y devuelvo -1 en otro caso.
> 3. **Hoja con texto sin terminar:** el campo `valor` mide 16. Si no trae el `'\0'`,
>    `snprintf` con `%s` lee más allá del campo. Es un dato dañado que el contrato no
>    prevé, solo lo documento.
> 4. **Líneas ya escritas cuando falla:** si el árbol no cabe (por ejemplo, 3 operadores con
>    `max = 2`), las dos primeras líneas ya quedaron escritas y la función devuelve -1.
>    Quien llama recibe un arreglo con basura parcial. Habría que limpiarlo o devolver cuántas
>    líneas sí cupieron.
> 5. **Límite de 64 temporales:** una expresión con más de 64 operadores falla aunque
>    `max` sea grande. El contrato no define ese límite, viene de que el pool es fijo.
> 6. **Operador sin validar:** el carácter `op` se imprime tal cual. Un `'\0'` produce
>    líneas como "_t0 = a  b" sin ningún aviso. Una versión mejor revisaría que sea uno de
>    `+ - * /` y los operadores lógicos de la sesión.
> 7. **Qué devuelve el -1:** significa "datos inválidos" y también "no cupo", y quien llama no
>    puede distinguirlos.
>
> Conclusión: el harness en verde solo prueba 6 árboles bien formados. La IA resolvió bien
> lo principal (el postorden y el momento de pedir el temporal), pero hay que auditar los
> punteros nulos, los tipos de nodo inválidos y qué pasa cuando no cabe.

---

**Firma digital (GitHub):** `henari2806-ai`
