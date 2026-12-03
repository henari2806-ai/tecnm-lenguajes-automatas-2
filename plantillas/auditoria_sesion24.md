# Bitácora de Requerimientos y Auditoría IA — Sesión 24
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Control de Flujo: Sentencias If e If-Else  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ricardo Hernández Naranjo  
**Matrícula:** 24531374  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Saltos condicionales con cortocircuito para una condición compuesta  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo más difícil fue entender el cortocircuito. En a && b, si `a` es falso ya no hace falta
> mirar `b`, porque el resultado ya es falso; por eso el primer salto (`IFFALSE a GOTO L9`)
> va ANTES y solo si `a` es verdadero el programa sigue de largo y llega al segundo salto.
> Con || es al revés: si `a` es verdadero ya se sabe el resultado, así que el salto es
> `IFTRUE`. Por eso AND usa IFFALSE y OR usa IFTRUE. Cada operando tiene su propia línea de
> salto y las dos usan la misma etiqueta de salida. Otro detalle fue el segundo operando: si
> `b` es NULL, la condición es simple y solo se emite un salto, y eso hace que el valor que
> devuelve la función (cuántas líneas escribí) sea 1 y no 2. Para un operador que no sea `&`
> ni `|` decidí devolver -1 en lugar de elegir uno por omisión, porque equivocarse de
> instrucción cambia lo que hace el programa. También revisé ANTES de escribir que cupieran
> las líneas (`max`) y que cada una midiera menos de 64 caracteres, para no dejar un salto
> cortado a medias, como `IFFALSE nombre GOTO L`, que mandaría el programa a la etiqueta
> equivocada.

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
Estoy generando código de tres direcciones (TAC) para sentencias if e if-else de un
compilador, usando saltos condicionales con cortocircuito. La firma está en api_sesion24.h:
  int emitir_condicion(char lineas[][64], int max, const char *a, const char *b, char op,
                       const char *etiqueta);
Se compila con gcc -std=c11 -Wall -Wextra -Werror, o sea que cualquier advertencia es error.

ROL: Actúa como ingeniero de software de sistemas y compiladores, con énfasis en generación
de código intermedio y control de flujo.

ESPECIFICACIÓN: Implementa exactamente esa firma, sin cambiarla. Escribe en lineas los saltos
que evalúan la condición y devuelve cuántas líneas emitiste. Reglas: para el operador '&' (AND)
usa IFFALSE, que salta a la etiqueta de salida si el operando es falso; para '|' (OR) usa
IFTRUE, que salta a la etiqueta de salida si el operando es verdadero; el formato de cada
línea es "IFFALSE x GOTO etiqueta" o "IFTRUE x GOTO etiqueta"; el primer operando tiene su
propio salto y el segundo operando, solo si no es NULL, tiene otro salto propio, sin mezclarlos
(cortocircuito); si el segundo operando es NULL emite un solo salto y no inventa una
comparación. Ejemplos: ('a','b','&',"L9") produce "IFFALSE a GOTO L9" y "IFFALSE b GOTO L9" y
devuelve 2; ('a',NULL,'&',"L0") produce "IFFALSE a GOTO L0" y devuelve 1. Nunca escribas más
de max líneas ni más de 63 caracteres por línea; devuelve -1 si lineas, a o etiqueta son NULL,
si max es negativo, si el operador no es '&' ni '|' o si no caben las líneas.

OUTPUT: Entrégame solo el archivo .c con #include "api_sesion24.h", sin main(), con
comentarios breves y el análisis de complejidad de la función.
```

---

## 3. Código Devuelto por el Modelo
```c
// Código devuelto por el LLM
#include "api_sesion24.h"
#include <stdio.h>

int emitir_condicion(char lineas[][64], int max, const char *a, const char *b, char op, const char *etiqueta) {
    (void)max;
    const char *instr = (op == '&') ? "IFFALSE" : "IFTRUE";
    int n = 0;

    snprintf(lineas[n++], 64, "%s %s GOTO %s", instr, a, etiqueta);
    if (b != NULL) {
        snprintf(lineas[n++], 64, "%s %s GOTO %s", instr, b, etiqueta);
    }
    return n;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* a && b (primer y segundo salto y cuenta de líneas), a || b (primer y segundo salto) y condición simple con b NULL

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Salida del harness (versión del Artesano)
```text
=== AUDITORIA SESION 24 - Saltos condicionales con cortocircuito ===
Caso                               esperado:              obtenido:              resultado
[ 1] a && b (primer salto)
     esperado: IFFALSE a GOTO L9
     obtenido: IFFALSE a GOTO L9
     -> OK
[ 2] a && b (segundo salto)
     esperado: IFFALSE b GOTO L9
     obtenido: IFFALSE b GOTO L9
     -> OK
[ 3] a && b (dos saltos)                esperado: 2            obtenido: 2            OK
[ 4] a || b (primer salto)
     esperado: IFTRUE a GOTO L9
     obtenido: IFTRUE a GOTO L9
     -> OK
[ 5] a || b (segundo salto)
     esperado: IFTRUE b GOTO L9
     obtenido: IFTRUE b GOTO L9
     -> OK
[ 6] condicion simple (b NULL)
     esperado: IFFALSE a GOTO L0
     obtenido: IFFALSE a GOTO L0
     -> OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion24.md
```

### Salida del harness (versión de la IA)
```text
=== AUDITORIA SESION 24 - Saltos condicionales con cortocircuito ===
Caso                               esperado:              obtenido:              resultado
[ 1] a && b (primer salto)
     esperado: IFFALSE a GOTO L9
     obtenido: IFFALSE a GOTO L9
     -> OK
[ 2] a && b (segundo salto)
     esperado: IFFALSE b GOTO L9
     obtenido: IFFALSE b GOTO L9
     -> OK
[ 3] a && b (dos saltos)                esperado: 2            obtenido: 2            OK
[ 4] a || b (primer salto)
     esperado: IFTRUE a GOTO L9
     obtenido: IFTRUE a GOTO L9
     -> OK
[ 5] a || b (segundo salto)
     esperado: IFTRUE b GOTO L9
     obtenido: IFTRUE b GOTO L9
     -> OK
[ 6] condicion simple (b NULL)
     esperado: IFFALSE a GOTO L0
     obtenido: IFFALSE a GOTO L0
     -> OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion24.md
```

**Memory leaks:** ninguna de las dos versiones usa malloc ni variables globales, solo
escriben en el arreglo de líneas que recibe el harness, así que no hay nada que liberar.

**Nota sobre el crash:** el harness siempre manda un arreglo de 8 o 4 líneas, operandos y
etiquetas cortos y un operador válido, por eso la versión de la IA sale en verde. Con otros
datos falla (ver el reporte crítico).

**Complejidad:** la función escribe como máximo 2 líneas y mide el largo de unos cuantos
textos cortos, así que es O(L) con L el largo total de los textos (operandos y etiqueta), y
O(1) respecto al número de líneas. El espacio extra es O(1).

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA pasó los 6 casos del harness, pero omitió casos borde:
> 1. **No respeta `max`:** la IA ignora el parámetro (hasta le puso `(void)max`). Con
>    `emitir_condicion(l, 1, "a", "b", '&', "L9")` escribe la segunda línea en `lineas[1]`
>    aunque el arreglo solo tenga una, y se sale del arreglo. El contrato dice que nunca se
>    escriba más de `max` líneas. El harness solo manda 8 y 4, por eso no lo notó. Lo
>    detecté viendo que el parámetro no se usa en ningún lado. Lo solucioné calculando
>    cuántas líneas necesito (1 o 2) y devolviendo -1 si `max` es menor, como en mi versión.
> 2. **Operador inválido:** la IA trata como OR todo lo que no sea `&`. Con op `'x'` o
>    `'\0'` emite `IFTRUE` sin avisar, y la condición hace lo contrario de lo que debía.
>    Yo devuelvo -1 si el operador no es `&` ni `|`.
> 3. **Punteros NULL:** si `a` o `etiqueta` son NULL, el programa se cae o imprime
>    "(null)" dentro del salto; y si `lineas` es NULL se cae al escribir. Yo los reviso al
>    inicio y devuelvo -1.
> 4. **Líneas cortadas en silencio:** si el operando o la etiqueta son largos, `snprintf`
>    corta la línea a 63 caracteres sin avisar. Un `IFFALSE nombre GOTO L1` cortado en
>    `...GOTO L` manda el salto a una etiqueta que no existe, y ese error es muy difícil de
>    encontrar. Yo calculo el largo antes de escribir y devuelvo -1 si no cabe.
> 5. **El destino es el mismo para AND y OR:** el contrato manda las dos a la "etiqueta de
>    salida". En un compilador real, con `if (a || b)` el IFTRUE debería saltar al cuerpo
>    del if y el IFFALSE final a la salida. Con una sola etiqueta solo sirve para el caso
>    simple de la sesión. Lo documento.
> 6. **Solo dos operandos:** no se pueden anidar condiciones como `(a && b) || c`, que un
>    compilador real sí tiene que traducir con varias etiquetas. Queda fuera de esta sesión.
> 7. **Negaciones:** el contrato no cubre `!a`, que normalmente se resuelve cambiando
>    IFTRUE por IFFALSE.
>
> Conclusión: el harness en verde solo prueba 6 casos con datos bien formados. La IA
> resolvió bien lo principal (qué instrucción va con cada operador y el cortocircuito), pero
> hay que auditar que respete `max`, los operadores inválidos y las líneas largas.

---

**Firma digital (GitHub):** `henari2806-ai`
