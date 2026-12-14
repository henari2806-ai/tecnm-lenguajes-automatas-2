# Bitácora de Requerimientos y Auditoría IA — Sesión 36
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Traducción de Comparaciones y Saltos a Ensamblador  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ricardo Hernández Naranjo  
**Matrícula:** 24531374  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Elegir el salto condicional correcto (con y sin signo) y evaluar la comparación  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo difícil fue acordarme de que el signo cambia el salto: para "<" con signo es `jl` y
> sin signo es `jb` (below), y lo mismo con "<=", ">" y ">=". La igualdad y la diferencia
> (`je` y `jne`) no cambian. Como `con_signo` es un int, lo traté como verdadero con
> cualquier valor distinto de 0 (`con_signo ? "jl" : "jb"`). Los operadores son texto, así
> que los comparo con `strcmp`, y primero reviso que el puntero no sea NULL. Para
> `evaluar_salto` comparo los `long` completos (sin pasarlos a int) y devuelvo 1 o 0. Si el
> operador no existe devuelvo "nop" en el salto y 0 en la evaluación.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Traducción de operadores relacionales a saltos condicionales y evaluación de la comparación |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Estoy en Lenguajes y Autómatas II programando en C (C11). Estoy traduciendo comparaciones y saltos condicionales (if y while) a ensamblador x86-64 en sintaxis AT&T, en el backend de un compilador. La interfaz está en api_sesion36.h y se compila con gcc -std=c11 -Wall -Wextra -Werror.

ROL: Actúa como ingeniero de software de sistemas y compiladores, con experiencia en generación de código x86-64.

ESPECIFICACIÓN: Implementa exactamente const char *salto_para(const char *operador, int con_signo) y int evaluar_salto(const char *operador, long a, long b).
- Los operadores válidos son <, <=, >, >=, == y !=.
- Con signo (con_signo distinto de 0) se usan jl, jle, jg y jge; sin signo, jb, jbe, ja y jae. La igualdad (je) y la diferencia (jne) no cambian.
- Un operador desconocido devuelve "nop" en salto_para y falso (0) en evaluar_salto.
- evaluar_salto devuelve 1 solo si la comparación de a con b es verdadera, igual que las banderas de cmp.
- Sin malloc ni variables globales.

OUTPUT: Entrégame solo el archivo .c con #include "api_sesion36.h", sin main(), con comentarios breves y el análisis de complejidad.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion36.h"
#include <string.h>

const char *salto_para(const char *operador, int con_signo) {
    if (strcmp(operador, "<") == 0)  return con_signo == 1 ? "jl"  : "jb";
    if (strcmp(operador, "<=") == 0) return con_signo == 1 ? "jle" : "jbe";
    if (strcmp(operador, ">") == 0)  return con_signo == 1 ? "jg"  : "ja";
    if (strcmp(operador, ">=") == 0) return con_signo == 1 ? "jge" : "jae";
    if (strcmp(operador, "==") == 0) return "je";
    if (strcmp(operador, "!=") == 0) return "jne";
    return "nop";
}

int evaluar_salto(const char *operador, long a, long b) {
    int x = (int)a;
    int y = (int)b;
    if (strcmp(operador, "<") == 0)  return x < y;
    if (strcmp(operador, "<=") == 0) return x <= y;
    if (strcmp(operador, ">") == 0)  return x > y;
    if (strcmp(operador, ">=") == 0) return x >= y;
    if (strcmp(operador, "==") == 0) return x == y;
    if (strcmp(operador, "!=") == 0) return x != y;
    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* salto_para con ("<",1), ("<",0) y ("==",0); evaluar_salto con ("<",3,5), (">=",5,5) y ("!=",7,7)

* [x] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Salida del harness (versión del Artesano)
```text
=== AUDITORIA SESION 36 - Instrucciones cmp, jmp y saltos condicionales ===
Caso                               esperado:              obtenido:              resultado
[ 1] salto_para("<", 1)                 esperado: jl           obtenido: jl           OK
[ 2] salto_para("<", 0)                 esperado: jb           obtenido: jb           OK
[ 3] salto_para("==", 0)                esperado: je           obtenido: je           OK
[ 4] evaluar_salto("<", 3, 5)           esperado: 1            obtenido: 1            OK
[ 5] evaluar_salto(">=", 5, 5)          esperado: 1            obtenido: 1            OK
[ 6] evaluar_salto("!=", 7, 7)          esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion36.md
```

### Salida del harness (versión de la IA)
```text
=== AUDITORIA SESION 36 - Instrucciones cmp, jmp y saltos condicionales ===
Caso                               esperado:              obtenido:              resultado
[ 1] salto_para("<", 1)                 esperado: jl           obtenido: jl           OK
[ 2] salto_para("<", 0)                 esperado: jb           obtenido: jb           OK
[ 3] salto_para("==", 0)                esperado: je           obtenido: je           OK
[ 4] evaluar_salto("<", 3, 5)           esperado: 1            obtenido: 1            OK
[ 5] evaluar_salto(">=", 5, 5)          esperado: 1            obtenido: 1            OK
[ 6] evaluar_salto("!=", 7, 7)          esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion36.md
```

**Memory leaks:** ninguna versión usa malloc, así que no hay nada que liberar. Dejo sin marcar la segunda casilla porque la IA se cae con segmentation fault si el operador es NULL.

**Complejidad:** las dos funciones son O(1): como máximo seis `strcmp` sobre textos de uno o dos caracteres. El espacio extra es O(1).

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA pasó los 6 casos del harness, pero omitió casos borde que probé aparte:
> 1. **Truncar a int:** en `evaluar_salto` convierte `a` y `b` de `long` a `int` antes de
>    comparar. Con `evaluar_salto("<", 4294967296, 1)` la IA devolvió 1 (el 4294967296 se
>    vuelve 0 al truncarlo y 0 < 1), pero 4294967296 no es menor que 1, así que debía dar
>    0. Lo mismo con `"=="`: `4294967296 == 0` dio 1. Yo comparo directamente los `long`.
> 2. **`con_signo` distinto de 1:** la IA usa `con_signo == 1`, así que cualquier otro valor
>    verdadero cuenta como "sin signo". Con `salto_para("<", 2)` y con `salto_para("<", -1)`
>    devolvió `jb` en lugar de `jl`. Yo uso `con_signo ? ... : ...`, o sea cualquier valor
>    distinto de 0 es "con signo".
> 3. **Puntero NULL:** con `salto_para(NULL, 1)` o `evaluar_salto(NULL, 1, 2)` la IA se cae
>    con segmentation fault (rc=139), porque le pasa NULL a `strcmp`. Yo reviso NULL y
>    devuelvo "nop" y 0.
>
> Conclusión: el harness en verde solo prueba 6 casos con números chicos y operadores
> válidos. Hay que probar números que no caben en un int, valores raros de la bandera de
> signo y punteros NULL.

---
**Firma digital (GitHub):** `henari2806-ai`
