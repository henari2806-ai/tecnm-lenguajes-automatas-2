# Bitácora de Requerimientos y Auditoría IA — Sesión 31
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Introducción a Ensamblador x86-64 y Arquitectura de CPU  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ricardo Hernández Naranjo  
**Matrícula:** 24531374  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Traducir un cuádruplo TAC a su instrucción x86-64 y ejecutarlo  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> `mnemonico` fue fácil: un if por cada operador (+ → addq, - → subq, * → imulq) y "nop"
> para todo lo demás. Lo difícil fue `ejecutar_tac`, porque hay que leer el texto
> "tN = A op B". Usé `sscanf` con el formato `" t%*d = %ld %c %ld %n"`. El `%*d` lee el
> número del temporal y lo ignora, y el `%n` me dice hasta dónde leyó, para revisar que no
> sobre basura al final del texto. Revisé que `sscanf` devuelva 3 (los tres datos), que el
> puntero no sea NULL y que el operador sea uno conocido; si algo falla devuelvo 0. Las
> operaciones las hice con `unsigned long` para que, si el número se desborda, dé la vuelta
> igual que la CPU y no sea comportamiento indefinido.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Mnemónico AT&T por operador y ejecución de un cuádruplo TAC |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Estoy en Lenguajes y Autómatas II programando en C (C11). Estoy traduciendo cuádruplos TAC (código de tres direcciones) a instrucciones x86-64 en sintaxis AT&T. La interfaz está en api_sesion31.h y se compila con gcc -std=c11 -Wall -Wextra -Werror.

ROL: Actúa como ingeniero de software de sistemas y compiladores, con experiencia en generación de código x86-64.

ESPECIFICACIÓN: Implementa exactamente const char *mnemonico(char op) y long ejecutar_tac(const char *tac).
- mnemonico devuelve "addq" para '+', "subq" para '-', "imulq" para '*' y "nop" para cualquier otro operador.
- ejecutar_tac recibe un cuádruplo con la forma "tN = A op B", donde A y B son literales decimales con signo, y devuelve el resultado que daría la CPU al ejecutarlo.
- Un cuádruplo mal formado devuelve 0. No hay variables ni acceso a memoria.
- Sin malloc ni variables globales.

OUTPUT: Entrégame solo el archivo .c con #include "api_sesion31.h", sin main(), con comentarios breves y el análisis de complejidad.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion31.h"
#include <stdio.h>

const char *mnemonico(char op) {
    switch (op) {
        case '+': return "addq";
        case '-': return "subq";
        case '*': return "imulq";
        default:  return "nop";
    }
}

long ejecutar_tac(const char *tac) {
    int n;
    long a, b;
    char op;
    sscanf(tac, "t%d = %ld %c %ld", &n, &a, &op, &b);
    if (op == '+') return a + b;
    if (op == '-') return a - b;
    if (op == '*') return a * b;
    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* mnemonico con '+', '*' y '?'; ejecutar_tac con "t0 = 4 + 5", "t1 = 10 - 25" y "t2 = 7 * 6"

* [x] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Salida del harness (versión del Artesano)
```text
=== AUDITORIA SESION 31 - Mapeo de TAC a instrucciones mov/add/sub ===
Caso                               esperado:              obtenido:              resultado
[ 1] mnemonico('+')                     esperado: addq         obtenido: addq         OK
[ 2] mnemonico('*')                     esperado: imulq        obtenido: imulq        OK
[ 3] mnemonico('?')                     esperado: nop          obtenido: nop          OK
[ 4] ejecutar_tac("t0 = 4 + 5")         esperado: 9            obtenido: 9            OK
[ 5] ejecutar_tac("t1 = 10 - 25")       esperado: -15          obtenido: -15          OK
[ 6] ejecutar_tac("t2 = 7 * 6")         esperado: 42           obtenido: 42           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion31.md
```

### Salida del harness (versión de la IA)
```text
=== AUDITORIA SESION 31 - Mapeo de TAC a instrucciones mov/add/sub ===
Caso                               esperado:              obtenido:              resultado
[ 1] mnemonico('+')                     esperado: addq         obtenido: addq         OK
[ 2] mnemonico('*')                     esperado: imulq        obtenido: imulq        OK
[ 3] mnemonico('?')                     esperado: nop          obtenido: nop          OK
[ 4] ejecutar_tac("t0 = 4 + 5")         esperado: 9            obtenido: 9            OK
[ 5] ejecutar_tac("t1 = 10 - 25")       esperado: -15          obtenido: -15          OK
[ 6] ejecutar_tac("t2 = 7 * 6")         esperado: 42           obtenido: 42           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion31.md
```

**Memory leaks:** ninguna versión usa malloc, así que no hay nada que liberar. Dejo sin marcar la segunda casilla porque la IA se cae con un puntero NULL y usa variables sin inicializar.

**Complejidad:** `mnemonico` es O(1). `ejecutar_tac` es O(L), con L el largo del texto, porque `sscanf` lo recorre una vez. El espacio extra es O(1).

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA pasó los 6 casos del harness, pero omitió casos borde que probé aparte:
> 1. **Puntero NULL:** `ejecutar_tac(NULL)` en la IA se cae con segmentation fault
>    (AddressSanitizer lo marcó dentro de `sscanf`). Yo reviso `tac == NULL` y devuelvo 0.
> 2. **No revisa lo que devuelve `sscanf`:** si el cuádruplo está incompleto, las variables
>    se quedan sin inicializar. Con `"t0 = 4 +"` la IA devolvió 4, que es 4 + una `b` con
>    basura (el contrato pide 0 porque está mal formado). Yo reviso que `sscanf` lea los 3
>    datos, si no devuelvo 0.
> 3. **Basura al final:** con `"t0 = 4 + 5 basura"` la IA devolvió 9, y por contrato un
>    cuádruplo mal formado vale 0. Yo uso `%n` para comprobar que no sobre texto.
> 4. **Desbordamiento:** `a + b` con enteros con signo es comportamiento indefinido si se
>    pasa del límite, y la CPU simplemente da la vuelta. Yo hago la operación con
>    `unsigned long`.
>
> Conclusión: el harness en verde solo prueba 6 casos con cuádruplos bien escritos. Hay que
> probar entradas mal formadas, NULL y números muy grandes.

---
**Firma digital (GitHub):** `henari2806-ai`
