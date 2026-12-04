# Bitácora de Requerimientos y Auditoría IA — Sesión 27
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Indexación de Arreglos en Código Intermedio  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ricardo Hernández Naranjo  
**Matrícula:** 24531374  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Indexación de arreglos 1D y 2D con desplazamientos en TAC  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo más difícil fue entender que el índice no es una dirección: A[i] no está en "A + i"
> sino en "A + i * ancho", porque cada elemento ocupa varios bytes (4 en un int). Por eso la
> primera línea siempre multiplica el índice por el ancho y la segunda lee la celda con ese
> resultado. En el arreglo 2D tuve que aplanar los dos índices en uno solo: primero `i *
> filas`, luego `+ j`, y hasta después multiplico por el ancho. Son cuatro instrucciones y
> cada una usa el temporal de la anterior (`_t0`, `_t1`, `_t2`, `_t3`), así que el contador
> `*temporales` tiene que avanzar en cada línea o los nombres se repiten y una línea pisa a
> la otra. El orden también importa, porque `i * filas + j` y `j * filas + i` leen celdas
> distintas. Otro detalle fue el valor de retorno: cuando la base es NULL la función
> devuelve 0 y no emite nada, y para eso revisé todos los datos ANTES de escribir la primera
> línea, para no dejar un acceso a medias. Por último, limité el largo de los nombres a 30
> caracteres, porque `snprintf` corta la línea a 63 y un acceso cortado se vería válido.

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
Estoy generando código de tres direcciones (TAC) para acceder a arreglos de una y dos
dimensiones en un compilador. Las firmas están en api_sesion27.h:
  int emitir_acceso(char lineas[][64], int max, const char *base, const char *indice,
                    int ancho, int *temporales);
  int emitir_acceso_2d(char lineas[][64], int max, const char *base, const char *i,
                       const char *j, int filas, int ancho, int *temporales);
Se compila con gcc -std=c11 -Wall -Wextra -Werror, o sea que cualquier advertencia es error.

ROL: Actúa como ingeniero de software de sistemas y compiladores, con énfasis en generación
de código intermedio y direccionamiento de arreglos.

ESPECIFICACIÓN: Implementa exactamente esas firmas, sin cambiarlas. Las líneas se escriben
desde lineas[0] y los temporales se numeran desde *temporales (_t0, _t1, ...); cada temporal
nuevo incrementa *temporales y no se repiten nombres. emitir_acceso emite dos líneas: el
offset multiplicando el índice por el ancho del elemento, y la lectura base[offset]. Por
ejemplo con base A, índice i y ancho 4 y *temporales en 0: "_t0 = i * 4" y "_t1 = A[_t0]".
emitir_acceso_2d emite cuatro líneas y respeta el orden i * filas + j: primero "_t0 = i * 3",
luego "_t1 = _t0 + j", luego el offset por el ancho "_t2 = _t1 * 4" y al final la lectura
"_t3 = M[_t2]". Ambas devuelven cuántas líneas emitieron y devuelven 0 sin emitir nada si la
base es NULL. Nunca escribas más de max líneas ni más de 63 caracteres por línea; si no caben
las líneas, no escribas nada a medias; devuelve 0 si lineas, temporales, base, índices son
NULL, si el ancho o filas son menores o iguales a cero, o si algún nombre es demasiado largo.

OUTPUT: Entrégame solo el archivo .c con #include "api_sesion27.h", sin main(), con
comentarios breves y el análisis de complejidad de cada función.
```

---

## 3. Código Devuelto por el Modelo
```c
// Código devuelto por el LLM
#include "api_sesion27.h"
#include <stdio.h>

int emitir_acceso(char lineas[][64], int max, const char *base, const char *indice, int ancho, int *temporales) {
    (void)max;
    if (base == NULL) {
        return 0;
    }

    int offset = (*temporales)++;
    snprintf(lineas[0], 64, "_t%d = %s * %d", offset, indice, ancho);

    int lectura = (*temporales)++;
    snprintf(lineas[1], 64, "_t%d = %s[_t%d]", lectura, base, offset);
    return 2;
}

int emitir_acceso_2d(char lineas[][64], int max, const char *base, const char *i, const char *j, int filas, int ancho, int *temporales) {
    (void)max;
    if (base == NULL) {
        return 0;
    }

    int fila = (*temporales)++;
    snprintf(lineas[0], 64, "_t%d = %s * %d", fila, i, filas);

    int suma = (*temporales)++;
    snprintf(lineas[1], 64, "_t%d = _t%d + %s", suma, fila, j);

    int offset = (*temporales)++;
    snprintf(lineas[2], 64, "_t%d = _t%d * %d", offset, suma, ancho);

    int lectura = (*temporales)++;
    snprintf(lineas[3], 64, "_t%d = %s[_t%d]", lectura, base, offset);
    return 4;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* acceso 1D (offset y lectura), acceso 2D (producto por filas, offset por ancho y lectura) y base NULL

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Salida del harness (versión del Artesano)
```text
=== AUDITORIA SESION 27 - Desplazamientos para arreglos 1D y 2D ===
Caso                               esperado:              obtenido:              resultado
[ 1] 1D: i * 4                          esperado: _t0 = i * 4  obtenido: _t0 = i * 4  OK
[ 2] 1D: A[_t0]                         esperado: _t1 = A[_t0] obtenido: _t1 = A[_t0] OK
[ 3] 2D: i * 3                          esperado: _t0 = i * 3  obtenido: _t0 = i * 3  OK
[ 4] 2D: offset por ancho
     esperado: _t2 = _t1 * 4
     obtenido: _t2 = _t1 * 4
     -> OK
[ 5] 2D: M[_t2]                         esperado: _t3 = M[_t2] obtenido: _t3 = M[_t2] OK
[ 6] base NULL (sin acceso)             esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion27.md
```

### Salida del harness (versión de la IA)
```text
=== AUDITORIA SESION 27 - Desplazamientos para arreglos 1D y 2D ===
Caso                               esperado:              obtenido:              resultado
[ 1] 1D: i * 4                          esperado: _t0 = i * 4  obtenido: _t0 = i * 4  OK
[ 2] 1D: A[_t0]                         esperado: _t1 = A[_t0] obtenido: _t1 = A[_t0] OK
[ 3] 2D: i * 3                          esperado: _t0 = i * 3  obtenido: _t0 = i * 3  OK
[ 4] 2D: offset por ancho
     esperado: _t2 = _t1 * 4
     obtenido: _t2 = _t1 * 4
     -> OK
[ 5] 2D: M[_t2]                         esperado: _t3 = M[_t2] obtenido: _t3 = M[_t2] OK
[ 6] base NULL (sin acceso)             esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion27.md
```

**Memory leaks:** ninguna de las dos versiones usa malloc ni variables globales, solo
escriben en el arreglo de líneas que recibe el harness, así que no hay nada que liberar.

**Nota sobre el crash:** el harness siempre manda un arreglo de 8 o 16 líneas, nombres
válidos, un ancho y un número de filas positivos y un contador válido. Por eso la versión de
la IA sale en verde, y con otros datos falla (ver el reporte crítico).

**Complejidad:** cada función escribe como máximo 4 líneas y copia unos cuantos textos
cortos, así que es O(L) con L el largo de los nombres, y O(1) respecto al tamaño del
arreglo. El espacio extra es O(1).

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA pasó los 6 casos del harness, pero omitió casos borde:
> 1. **No respeta `max`:** la IA ignora el parámetro (hasta le puso `(void)max`). Con
>    `emitir_acceso_2d(l, 3, ...)` y un arreglo de solo 3 líneas, escribe la cuarta línea
>    fuera del arreglo y se pasa de su memoria. El harness manda 8 y 16, por eso no lo
>    notó. Lo detecté viendo que `max` no se usa en ningún lado. Lo solucioné exigiendo que
>    quepan las 2 o las 4 líneas antes de escribir, como en mi versión.
> 2. **Solo valida la base:** si `indice`, `i` o `j` son NULL, imprime "(null)" dentro de la
>    instrucción o se cae según el compilador. Si `temporales` o `lineas` son NULL, se cae
>    al primer incremento. Yo reviso todos al inicio.
> 3. **Ancho o filas en cero o negativos:** con ancho 0, el offset siempre es `i * 0` y el
>    código lee siempre la primera celda, sin avisar. Con ancho negativo, el offset sale
>    negativo y apunta antes del arreglo. Yo rechazo `ancho <= 0` y `filas <= 0`.
> 4. **Nombres largos:** `snprintf` corta a 63 caracteres sin avisar, y un acceso cortado
>    como `_t1 = nombre_muy_larg` parece válido pero lee otra cosa. Yo limito los nombres a
>    30 caracteres.
> 5. **La fórmula del contrato:** el contrato pide `i * filas + j`, pero en un arreglo
>    guardado por filas la fórmula correcta es `i * columnas + j`, porque el tamaño de cada
>    fila es el número de columnas. Con una matriz de 3 filas y 4 columnas, usar `filas`
>    lee otra celda. El harness solo prueba con `filas = 3`, que da el resultado que espera.
>    Las dos versiones siguen el contrato al pie de la letra, así que solo lo documento.
> 6. **No se revisa el rango:** nada comprueba que el índice esté entre 0 y el tamaño del
>    arreglo (lo que vimos en la sesión 18), así que `A[100]` en un arreglo de 10 se emite
>    igual. Queda fuera del contrato de esta sesión.
> 7. **Desbordamiento de los temporales:** con `*temporales` cerca de `INT_MAX`, el
>    incremento se desborda y los nombres dejarían de ser únicos. Es poco probable, así
>    que solo lo documento.
> 8. **Qué significa el 0:** el contrato usa 0 para "no se emitió nada", y eso mezcla una
>    base NULL con datos inválidos. Quien llama no puede distinguir los casos.
>
> Conclusión: el harness en verde solo prueba 6 casos con datos bien formados. La IA
> resolvió bien lo principal (el offset por el ancho, el aplanado en orden y los
> temporales sin repetir), pero hay que auditar que respete `max`, los NULL y los valores
> en cero o negativos.

---

**Firma digital (GitHub):** `henari2806-ai`
