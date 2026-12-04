# Bitácora de Requerimientos y Auditoría IA — Sesión 30
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Hito 3: Generador de TAC End-to-End  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ricardo Hernández Naranjo  
**Matrícula:** 24531374  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Traductor completo de AST a TAC  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo más difícil fue juntar todo: analizar el texto y generar el TAC en una sola pasada. Usé
> descenso recursivo con tres niveles: `expr` (+ y -), `termino` (* y /) y `factor` (número,
> nombre o paréntesis). Así la precedencia sale sola: `a + b * c` hace primero `b * c`.
> Para que `a - b - c` agrupe de izquierda a derecha uso un ciclo en lugar de recursión por la
> derecha. Cada operación guarda su resultado en un temporal nuevo y ese temporal se vuelve
> el operando de la siguiente. Lo más delicado fue el manejo de errores: una bandera `error`
> que se revisa antes de escribir cada línea, para que si falta un `;` o un paréntesis no
> quede un TAC a medias. También valido que no se pase de `max`, que las líneas quepan en 63
> caracteres, que los nombres no pasen de 15 caracteres y que el programa no sea NULL.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Contrato de Emisión Lineal Optimizada |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Estoy en Lenguajes y Autómatas II, programando en C (C11). Estoy haciendo el Hito 3: un generador de TAC que recibe un programa de asignaciones en texto y escribe código de tres direcciones. La interfaz está en api_sesion30.h. Se compila con gcc -std=c11 -Wall -Wextra -Werror.

ROL: Actúa como ingeniero de software de sistemas y compiladores, con énfasis en análisis sintáctico descendente recursivo y generación de código intermedio.

ESPECIFICACIÓN: Implementa exactamente `int compilar(const char *programa, char lineas[][64], int max)`. El programa son asignaciones `id = expr;` con identificadores, enteros, + - * / y paréntesis. * y / mandan sobre + y -, y los operadores iguales se agrupan de izquierda a derecha. Cada operación usa un temporal nuevo (_t0, _t1, ...) y al final se emite `id = resultado`. Devuelve el número de líneas escritas, o -1 si hay error de sintaxis, NULL o no caben en max. Líneas de máximo 63 caracteres. Sin malloc.

OUTPUT: Entrégame solo el archivo .c con #include "api_sesion30.h", sin main(), con comentarios breves y el análisis de complejidad.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion30.h"
#include <stdio.h>
#include <string.h>
#include <ctype.h>

static const char *p;
static char (*out)[64];
static int cap, cnt, tmp, bad;

static void blank(void) { while (isspace((unsigned char)*p)) p++; }
static void put(const char *s) {
    if (cnt >= cap) { bad = 1; return; }
    snprintf(out[cnt++], 64, "%s", s);
}
static void expr(char *r);

static void factor(char *r) {
    int k = 0;
    blank();
    if (*p == '(') { p++; expr(r); blank(); if (*p == ')') p++; else bad = 1; }
    else if (isalnum((unsigned char)*p) || *p == '_') {
        while (isalnum((unsigned char)*p) || *p == '_') r[k++] = *p++;
        r[k] = 0;
    } else bad = 1;
}
static void term(char *r) {
    char a[16], b[16], l[64], op;
    factor(a);
    blank();
    while (*p == '*' || *p == '/') {
        op = *p++; factor(b);
        sprintf(r, "_t%d", tmp++);
        sprintf(l, "%s = %s %c %s", r, a, op, b);
        put(l); strcpy(a, r); blank();
    }
    strcpy(r, a);
}
static void expr(char *r) {
    char a[16], b[16], l[64], op;
    term(a);
    blank();
    while (*p == '+' || *p == '-') {
        op = *p++; term(b);
        sprintf(r, "_t%d", tmp++);
        sprintf(l, "%s = %s %c %s", r, a, op, b);
        put(l); strcpy(a, r); blank();
    }
    strcpy(r, a);
}

int compilar(const char *programa, char lineas[][64], int max) {
    char name[16], val[16], l[64];
    int k;
    if (programa == NULL) return -1;
    p = programa; out = lineas; cap = max; cnt = 0; tmp = 0; bad = 0;
    for (;;) {
        blank();
        if (*p == 0) break;
        k = 0;
        while (isalnum((unsigned char)*p) || *p == '_') name[k++] = *p++;
        name[k] = 0;
        blank();
        if (*p != '=') return -1;
        p++;
        expr(val);
        blank();
        if (*p != ';') return -1;
        p++;
        sprintf(l, "%s = %s", name, val);
        put(l);
        if (bad) return -1;
    }
    return bad ? -1 : cnt;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* suite de 5 programas (precedencia, paréntesis, dos asignaciones, resta/división, programa vacío) y un error de sintaxis

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Salida del harness (versión del Artesano)
```text
=== AUDITORIA SESION 30 - Hito 3: Generador de TAC end-to-end ===
Caso                               resultado
[ 1] P1: x = a + b * c;                 OK
[ 2] P2: y = (a + b) * (c - d);         OK
[ 3] P3: dos asignaciones               OK
[ 4] P4: resta y division izq a der     OK
[ 5] P5: programa vacio                 OK
[ 6] P6: falta el punto y coma          esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion30.md
```

### Salida del harness (versión de la IA)
```text
=== AUDITORIA SESION 30 - Hito 3: Generador de TAC end-to-end ===
Caso                               resultado
[ 1] P1: x = a + b * c;                 OK
[ 2] P2: y = (a + b) * (c - d);         OK
[ 3] P3: dos asignaciones               OK
[ 4] P4: resta y division izq a der     OK
[ 5] P5: programa vacio                 OK
[ 6] P6: falta el punto y coma          esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion30.md
```

**Memory leaks:** ninguna de las dos versiones usa malloc, así que no hay nada que liberar.

**Complejidad:** El analizador recorre el texto una sola vez, así que es O(n) con n el largo del programa, y cada línea de TAC se arma con `snprintf` sobre textos de máximo 15 caracteres (O(1)). El espacio extra es O(p) por la recursión de los paréntesis, con p la profundidad.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA pasó los 6 casos del harness, pero omitió casos borde:
> 1. **Nombres largos:** la IA copia el nombre de la variable en un arreglo de 16 caracteres
>    sin revisar el largo. Con `abcdefghijklmnopqrst = 1;` (20 letras) el artesano devuelve
>    -1 y la IA devuelve 1, o sea que escribió fuera del arreglo y no se dio cuenta. Lo corrí
>    aparte y salió así.
> 2. **Estado global:** la IA usa variables `static` globales (`p`, `out`, `cnt`...). No se
>    puede llamar dos veces a la vez ni desde varios hilos; la mía guarda todo en una
>    estructura local.
> 3. **Texto cortado en silencio:** `put` usa `snprintf(..., 64, ...)`, que corta a 63
>    caracteres sin avisar y deja un TAC distinto del que se pidió. Yo devuelvo -1 si no
>    cabe.
> 4. **`lineas` NULL:** la IA solo revisa `programa`. Con `lineas` NULL o `max <= 0` no está
>    protegida. Yo los reviso al inicio.
>
> Conclusión: el harness solo manda programas válidos y cortos. Un compilador real recibe
> código de usuarios, así que hay que validar nombres, tamaños y punteros.

---
**Firma digital (GitHub):** `henari2806-ai`
