# Bitácora de Requerimientos y Auditoría IA — Sesión 38
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Enlace (Linking) y Creación de Binarios Ejecutables ELF  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ricardo Hernández Naranjo  
**Matrícula:** 24531374  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Predecir el código de salida de main y contar los símbolos sin resolver  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> `codigo_salida` fue una sola línea: el shell solo ve el byte bajo, así que hago
> `retorno & 0xFF`. Lo convertí a `unsigned` primero para que los negativos (como -1, que
> da 255) no me den problemas con el signo. Lo difícil fue `simbolos_sin_resolver`. Pensé
> en usar `strtok`, pero modifica el texto original (y la cadena que llega es `const`), así
> que mejor la recorrí a mano: salto los espacios, avanzo hasta el final de cada token y
> reviso que los dos últimos caracteres sean `:U`. También pedí que el token tenga nombre
> (más de 2 caracteres, o sea que ":U" solo no cuenta). Acepto cualquier espacio en blanco
> (espacios, tabuladores, saltos de línea) como separador, y reviso NULL.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Código de salida recortado a 8 bits y conteo de símbolos indefinidos (:U) |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Estoy en Lenguajes y Autómatas II programando en C (C11). Estoy viendo la parte final del compilador: el recorrido as, .o, ld/gcc y el binario ELF. Quiero predecir dos cosas observables: el código de salida que ve el shell y los símbolos que el enlazador todavía debe resolver. La interfaz está en api_sesion38.h y se compila con gcc -std=c11 -Wall -Wextra -Werror.

ROL: Actúa como ingeniero de software de sistemas y compiladores, con experiencia en enlazado y formato ELF.

ESPECIFICACIÓN: Implementa exactamente int codigo_salida(int retorno_main) y int simbolos_sin_resolver(const char *tabla).
- codigo_salida devuelve retorno_main & 0xFF: los valores negativos y los mayores que 255 se recortan a 8 bits.
- En la tabla, cada símbolo es un token separado por espacios y termina en :U (indefinido) o :T (definido). simbolos_sin_resolver cuenta los tokens que terminan en :U.
- Una tabla vacía o NULL tiene 0 símbolos indefinidos; un token que no termina en :U no se cuenta.
- Sin malloc ni variables globales.

OUTPUT: Entrégame solo el archivo .c con #include "api_sesion38.h", sin main(), con comentarios breves y el análisis de complejidad.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion38.h"
#include <string.h>

int codigo_salida(int retorno_main) {
    return retorno_main & 0xFF;
}

int simbolos_sin_resolver(const char *tabla) {
    int cuenta = 0;
    const char *p = tabla;
    while ((p = strstr(p, ":U")) != NULL) {
        cuenta++;
        p += 2;
    }
    return cuenta;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* codigo_salida con 42, 256 y -1; simbolos_sin_resolver con "printf:U malloc:U main:T", "" y "main:T"

* [x] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Salida del harness (versión del Artesano)
```text
=== AUDITORIA SESION 38 - Llamada a ensamblador as y enlazador gcc ===
Caso                               esperado:              obtenido:              resultado
[ 1] codigo_salida(42)                  esperado: 42           obtenido: 42           OK
[ 2] codigo_salida(256)                 esperado: 0            obtenido: 0            OK
[ 3] codigo_salida(-1)                  esperado: 255          obtenido: 255          OK
[ 4] simbolos_sin_resolver("printf:U malloc:U main:T") esperado: 2            obtenido: 2            OK
[ 5] simbolos_sin_resolver("")          esperado: 0            obtenido: 0            OK
[ 6] simbolos_sin_resolver("main:T")    esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion38.md
```

### Salida del harness (versión de la IA)
```text
=== AUDITORIA SESION 38 - Llamada a ensamblador as y enlazador gcc ===
Caso                               esperado:              obtenido:              resultado
[ 1] codigo_salida(42)                  esperado: 42           obtenido: 42           OK
[ 2] codigo_salida(256)                 esperado: 0            obtenido: 0            OK
[ 3] codigo_salida(-1)                  esperado: 255          obtenido: 255          OK
[ 4] simbolos_sin_resolver("printf:U malloc:U main:T") esperado: 2            obtenido: 2            OK
[ 5] simbolos_sin_resolver("")          esperado: 0            obtenido: 0            OK
[ 6] simbolos_sin_resolver("main:T")    esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion38.md
```

**Memory leaks:** ninguna versión usa malloc, así que no hay fugas. Dejo sin marcar la segunda casilla porque la IA se cae con un puntero NULL (le pasa NULL a `strstr`).

**Complejidad:** `codigo_salida` es O(1). `simbolos_sin_resolver` es O(L), con L el largo de la tabla, porque la recorro una sola vez. El espacio extra es O(1).

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA pasó los 6 casos del harness, pero omitió casos borde que probé aparte:
> 1. **Cuenta `:U` en cualquier parte, no solo al final del token:** usa `strstr(":U")`.
>    Con `"x:Ufoo main:T"` devolvió 1, pero el token `x:Ufoo` no termina en `:U` y el
>    contrato dice que un token que no termina en `:U` no se cuenta, así que debía dar 0.
>    Yo reviso los dos últimos caracteres de cada token.
> 2. **Cuenta de más dentro de un mismo token:** con `"a:U:U"` (un solo token) la IA
>    devolvió 2 en vez de 1, porque encuentra `:U` dos veces dentro del mismo token. Yo
>    cuento tokens, no apariciones.
> 3. **Puntero NULL:** con `simbolos_sin_resolver(NULL)` la IA se cae con segmentation
>    fault (rc=139). Yo reviso NULL y devuelvo 0.
>
> `codigo_salida` la hizo bien (`& 0xFF` funciona incluso con 300 y -256).
>
> Conclusión: el harness en verde solo prueba tablas bien escritas con tokens como
> `printf:U`. Hay que probar tokens raros, repetidos y punteros NULL.

---
**Firma digital (GitHub):** `henari2806-ai`
