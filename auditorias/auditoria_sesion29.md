# Bitácora de Requerimientos y Auditoría IA — Sesión 29
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Optimización: Dead Code Elimination  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ricardo Hernández Naranjo  
**Matrícula:** 24531374  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Detección de código inalcanzable  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo más difícil fue el caso de las etiquetas. Después de un `return` o un `goto` todo lo
> que sigue es código muerto, pero si llega una etiqueta `L1:` y algún `goto L1` salta a
> ella, el código vuelve a estar vivo. Para eso hice una función aparte que busca si existe
> un `goto` hacia esa etiqueta: pego "L1" con ":" y comparo con cada línea. Si la etiqueta no
> tiene ningún goto, se queda muerta. Otro detalle fue el `return` en la última línea: no hay
> nada después, así que no es código muerto y devuelve -1. Reviso al inicio que el arreglo no
> sea NULL y que `n` no sea negativo (-2).

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Análisis de flujo tras retornos y gotos |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Estoy en Lenguajes y Autómatas II, programando en C (C11). Estoy haciendo la eliminación de código muerto: encontrar la primera instrucción que nunca se ejecuta. La interfaz está en api_sesion29.h. Se compila con gcc -std=c11 -Wall -Wextra -Werror.

ROL: Actúa como ingeniero de software de sistemas y compiladores, con énfasis en análisis de flujo de control.

ESPECIFICACIÓN: Implementa exactamente `int primer_inalcanzable(const char lineas[][32], int n)`. Cada línea es "return", "goto L", una etiqueta "L:" u otra instrucción. Después de un return o un goto el código es muerto, hasta que llegue una etiqueta a la que algún goto salte. Devuelve el índice de la primera línea inalcanzable, -1 si todo es alcanzable y -2 si el arreglo es NULL o n < 0. Sin malloc.

OUTPUT: Entrégame solo el archivo .c con #include "api_sesion29.h", sin main(), con comentarios breves y el análisis de complejidad.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion29.h"
#include <string.h>

/* despues de return o goto todo es muerto, salvo que llegue una etiqueta */
int primer_inalcanzable(const char lineas[][32], int n) {
    int i, vivo = 1;
    for (i = 0; i < n; i++) {
        size_t k = strlen(lineas[i]);
        if (k > 1 && lineas[i][k - 1] == ':') vivo = 1;
        if (!vivo) return i;
        if (strcmp(lineas[i], "return") == 0 || strncmp(lineas[i], "goto ", 5) == 0) vivo = 0;
    }
    return -1;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* código tras return, return al final, línea muerta tras goto, etiqueta con goto, sin saltos y programa vacío

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Salida del harness (versión del Artesano)
```text
=== AUDITORIA SESION 29 - Optimizacion: Dead Code Elimination ===
Caso                               esperado:              obtenido:              resultado
[ 1] codigo despues de return           esperado: 2            obtenido: 2            OK
[ 2] return es la ultima linea          esperado: -1           obtenido: -1           OK
[ 3] linea muerta tras goto             esperado: 1            obtenido: 1            OK
[ 4] etiqueta con goto sigue viva       esperado: -1           obtenido: -1           OK
[ 5] sin saltos ni return               esperado: -1           obtenido: -1           OK
[ 6] programa vacio (n = 0)             esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion29.md
```

### Salida del harness (versión de la IA)
```text
=== AUDITORIA SESION 29 - Optimizacion: Dead Code Elimination ===
Caso                               esperado:              obtenido:              resultado
[ 1] codigo despues de return           esperado: 2            obtenido: 2            OK
[ 2] return es la ultima linea          esperado: -1           obtenido: -1           OK
[ 3] linea muerta tras goto             esperado: 1            obtenido: 1            OK
[ 4] etiqueta con goto sigue viva       esperado: -1           obtenido: -1           OK
[ 5] sin saltos ni return               esperado: -1           obtenido: -1           OK
[ 6] programa vacio (n = 0)             esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion29.md
```

**Memory leaks:** ninguna de las dos versiones usa malloc, así que no hay nada que liberar.

**Complejidad:** La versión del artesano es O(n²) en el peor caso: por cada etiqueta recorre todas las líneas buscando un goto. Con n pequeño no importa. El espacio extra es O(1).

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA pasó los 6 casos del harness, pero omitió casos borde:
> 1. **Etiqueta sin ningún goto:** la IA siempre revive el código en cualquier etiqueta, aunque
>    nadie salte a ella. Con `{"return", "L1:", "y=1"}` el artesano devuelve 1 (la etiqueta no
>    se alcanza) y la IA devuelve -1 (dice que todo es alcanzable). Lo corrí aparte y salió
>    así. En un compilador eso deja código muerto sin borrar.
> 2. **Arreglo NULL o `n` negativo:** la IA no los revisa. Con `lineas` NULL se cae (por lo
>    que veo en el código) y con `n` negativo devuelve -1 en lugar de -2. Yo los reviso.
> 3. **Alcance real del goto:** las dos versiones solo ven gotos que están en la misma lista
>    y no distinguen gotos que están en código también muerto. Eso necesitaría un análisis de
>    flujo completo (grafo de bloques).
>
> Conclusión: el harness en verde solo prueba casos simples. Hay que decidir si una etiqueta
> está viva por los saltos reales, no por suponer que siempre lo está.

---
**Firma digital (GitHub):** `henari2806-ai`
