# Bitácora de Requerimientos y Auditoría IA — Sesión 21
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Fundamentos de Código de Tres Direcciones (TAC)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ricardo Hernández Naranjo  
**Matrícula:** 24531374  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Cuádruplos y temporales únicos para código de tres direcciones  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo más difícil fue el orden del contador. El contrato dice que se USA y después se
> incrementa, así que `snprintf` va primero con `*contador` y hasta después hago
> `(*contador)++`. Si lo hago al revés, la primera llamada sale `_t1` en vez de `_t0` y el
> caso 1 del harness falla. Otro detalle fue que `contador` es un puntero (`int *`), así que
> el `++` debe llevar paréntesis, `(*contador)++`; sin ellos incrementaría el puntero y no el
> número, y el contador de quien me llama nunca cambiaría. En `emitir_cuadruplo` el problema
> fueron los argumentos que faltan: un `NULL` pasado a `%s` es comportamiento indefinido, por
> eso hice una función auxiliar que cambia el `NULL` por un guion bajo. Con eso salen
> `(=, a, _, x)` y `(goto, L1, _, _)` sin casos especiales. Por último, usé `snprintf` en
> lugar de `sprintf` para no pasarme del tamaño del buffer, y revisé que `dst` no sea NULL y
> que `cap` sea mayor que cero, porque un `cap` negativo convertido a `size_t` se vuelve un
> número enorme.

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
Estoy generando código de tres direcciones (TAC) para un compilador, representado como
cuádruplos (op, a1, a2, res) con temporales únicos _t0, _t1, ... Las firmas están en
api_sesion21.h. Se compila con gcc -std=c11 -Wall -Wextra -Werror, o sea que cualquier
advertencia es error.

ROL: Actúa como ingeniero de software de sistemas y compiladores, con énfasis en generación
de código intermedio y manejo seguro de buffers.

ESPECIFICACIÓN: Implementa exactamente estas firmas, sin cambiarlas:
  void nuevo_temporal(char *dst, int cap, int *contador);
  void emitir_cuadruplo(char *dst, int cap, const char *op, const char *a1,
                        const char *a2, const char *res);
Reglas: nuevo_temporal escribe en dst el nombre "_t" seguido del valor actual del contador y
después lo incrementa (la primera llamada con contador 0 produce _t0, y con 7 produce _t7);
emitir_cuadruplo escribe en dst el formato exacto "(op, a1, a2, res)" y cuando un argumento
es NULL escribe un guion bajo "_" en su lugar, sin omitirlo ni inventarlo; ejemplos:
"(+, a, b, _t0)", "(=, a, _, x)" y "(goto, L1, _, _)"; las funciones no imprimen, escriben
siempre en el buffer recibido; nunca escribas más de cap-1 caracteres más el '\0'; no uses
malloc ni variables globales; debe manejar dst NULL, cap menor o igual a cero y contador NULL
sin caerse.

OUTPUT: Entrégame solo el archivo .c con #include "api_sesion21.h", sin main(), con
comentarios breves y el análisis de complejidad de cada función.
```

---

## 3. Código Devuelto por el Modelo
```c
// Código devuelto por el LLM
#include "api_sesion21.h"
#include <stdio.h>

void nuevo_temporal(char *dst, int cap, int *contador) {
    snprintf(dst, (size_t)cap, "_t%d", (*contador)++);
}

void emitir_cuadruplo(char *dst, int cap, const char *op, const char *a1, const char *a2, const char *res) {
    snprintf(dst, (size_t)cap, "(%s, %s, %s, %s)",
             op,
             a1 ? a1 : "_",
             a2 ? a2 : "_",
             res ? res : "_");
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* nuevo_temporal con contador 0 y 7, cuádruplo de suma y multiplicación, asignación simple y goto sin operandos

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Salida del harness (versión del Artesano)
```text
=== AUDITORIA SESION 21 - Cuadruplos y temporales unicos ===
Caso                               esperado:              obtenido:              resultado
[ 1] nuevo_temporal(_t0)                esperado: _t0          obtenido: _t0          OK
[ 2] nuevo_temporal(_t7)                esperado: _t7          obtenido: _t7          OK
[ 3] cuadruplo de a + b
     esperado: (+, a, b, _t0)
     obtenido: (+, a, b, _t0)
     -> OK
[ 4] cuadruplo de _t0 * c
     esperado: (*, _t0, c, _t1)
     obtenido: (*, _t0, c, _t1)
     -> OK
[ 5] asignacion simple                  esperado: (=, a, _, x) obtenido: (=, a, _, x) OK
[ 6] goto sin operandos
     esperado: (goto, L1, _, _)
     obtenido: (goto, L1, _, _)
     -> OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion21.md
```

### Salida del harness (versión de la IA)
```text
=== AUDITORIA SESION 21 - Cuadruplos y temporales unicos ===
Caso                               esperado:              obtenido:              resultado
[ 1] nuevo_temporal(_t0)                esperado: _t0          obtenido: _t0          OK
[ 2] nuevo_temporal(_t7)                esperado: _t7          obtenido: _t7          OK
[ 3] cuadruplo de a + b
     esperado: (+, a, b, _t0)
     obtenido: (+, a, b, _t0)
     -> OK
[ 4] cuadruplo de _t0 * c
     esperado: (*, _t0, c, _t1)
     obtenido: (*, _t0, c, _t1)
     -> OK
[ 5] asignacion simple                  esperado: (=, a, _, x) obtenido: (=, a, _, x) OK
[ 6] goto sin operandos
     esperado: (goto, L1, _, _)
     obtenido: (goto, L1, _, _)
     -> OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion21.md
```

**Memory leaks:** ninguna de las dos versiones usa malloc ni variables globales, solo
escriben en el buffer que recibe el harness, así que no hay nada que liberar.

**Nota sobre el crash:** el harness siempre manda buffers válidos, un contador válido y un
operador (`op`) que nunca es NULL, por eso la versión de la IA sale en verde. Con otros
datos falla (ver el reporte crítico).

**Complejidad:** `nuevo_temporal` es O(1), porque solo escribe un número corto.
`emitir_cuadruplo` es O(L) con L el largo total de los textos que copia, limitado por
`cap`. El espacio extra es O(1).

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA pasó los 6 casos del harness, pero omitió casos borde:
> 1. **`op` igual a NULL:** la IA cambia a `_` los argumentos `a1`, `a2` y `res`, pero el
>    operador lo pasa directo a `%s`. Con `emitir_cuadruplo(b, 64, NULL, "a", "b", "t")`
>    imprimir un NULL con `%s` es comportamiento indefinido (en GCC sale "(null)", pero en
>    otros compiladores se cae). Lo detecté comparando cómo trata cada uno de los cuatro
>    argumentos. Lo solucioné pasando también `op` por la función auxiliar, como en mi
>    versión.
> 2. **`cap` menor o igual a cero:** la IA convierte `cap` a `size_t` sin revisarlo. Un
>    `cap` negativo se vuelve un número enorme y `snprintf` cree que tiene espacio de
>    sobra, así que escribe fuera del buffer. Yo reviso `cap <= 0` al inicio.
> 3. **`dst` o `contador` en NULL:** la IA no los valida. `nuevo_temporal(b, 32, NULL)` se
>    cae al hacer `(*contador)++`, y con `dst` NULL se cae al escribir. En mi versión salgo
>    sin hacer nada.
> 4. **Truncado silencioso:** si el cuádruplo no cabe en el buffer, `snprintf` lo corta y
>    nadie se entera. Un cuádruplo cortado, por ejemplo `(+, a, b, _t`, parece válido y
>    rompe la generación de código sin avisar. Como las funciones son `void`, quien las
>    llama no puede saberlo. Una mejora sería devolver cuántos caracteres hacían falta.
> 5. **Desbordamiento del contador:** con un contador cerca de `INT_MAX`, el `++` se
>    desborda, que es comportamiento indefinido, y los temporales dejarían de ser únicos.
>    Es poco probable en la práctica, así que solo lo documento.
> 6. **El guion bajo puede confundirse:** si un identificador del programa se llama `_`, se
>    ve igual que un argumento vacío. Un compilador real usaría un valor especial y no un
>    texto normal.
> 7. **Temporales con el mismo nombre que variables:** si el programa del usuario ya tiene
>    una variable llamada `_t0`, choca con el temporal generado. Los compiladores reales
>    usan nombres que el usuario no puede escribir.
>
> Conclusión: el harness en verde solo prueba 6 casos con buffers y argumentos
> razonables. La IA resolvió bien el orden del contador y el formato del cuádruplo, pero
> hay que auditar los NULL, el tamaño del buffer y el truncado.

---

**Firma digital (GitHub):** `henari2806-ai`
