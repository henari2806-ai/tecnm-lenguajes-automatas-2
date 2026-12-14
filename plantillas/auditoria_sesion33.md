# Bitácora de Requerimientos y Auditoría IA — Sesión 33
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Derramamiento a Memoria (Register Spilling)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ricardo Hernández Naranjo  
**Matrícula:** 24531374  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Dimensionar el área de derrame y elegir la víctima de desalojo  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo primero que entendí es que solo se derraman los valores que no caben, o sea
> vivas - registros, y que si caben todos el resultado es 0 (no puede salir negativo). Puse
> un if para eso y también para que valores negativos no den resultados raros. En la
> víctima recorro el arreglo guardando el índice del mayor próximo uso. Lo que más cuidado
> me pidió fue el empate: si uso `>=` gana el último, así que usé `>` estricto para que se
> quede el índice menor. Además reviso que el puntero no sea NULL y que n sea mayor que 0
> antes de leer el arreglo; si no, devuelvo -1.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Ranuras de derrame y víctima de desalojo por próximo uso más lejano |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Estoy en Lenguajes y Autómatas II programando en C (C11). Estoy haciendo el manejo de pila cuando se acaban los registros (register spilling) en el backend de un compilador. La interfaz está en api_sesion33.h y se compila con gcc -std=c11 -Wall -Wextra -Werror.

ROL: Actúa como ingeniero de software de sistemas y compiladores, con experiencia en asignación de registros.

ESPECIFICACIÓN: Implementa exactamente int ranuras_derrame(int vivas, int registros) y int victima_desalojo(const int *proximos, int n).
- ranuras_derrame regresa cuántos valores vivos no caben en los registros (vivas - registros). Si caben todos, regresa 0.
- victima_desalojo regresa el índice del valor con el próximo uso más lejano. Si hay empate, gana el índice menor.
- Un arreglo vacío o NULL no tiene víctima: regresa -1.
- Sin malloc ni variables globales.

OUTPUT: Entrégame solo el archivo .c con #include "api_sesion33.h", sin main(), con comentarios breves y el análisis de complejidad.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion33.h"
#include <stddef.h>

int ranuras_derrame(int vivas, int registros) {
    if (vivas > registros) return vivas - registros;
    return 0;
}

int victima_desalojo(const int *proximos, int n) {
    int i, mejor = 0;
    if (proximos == NULL) return -1;
    for (i = 1; i < n; i++) {
        if (proximos[i] > proximos[mejor]) mejor = i;
    }
    return mejor;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* ranuras_derrame con (12,8), (10,8) y (3,8); victima_desalojo con {1,9,4}, {2,2,2} y NULL

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Salida del harness (versión del Artesano)
```text
=== AUDITORIA SESION 33 - Manejo de pila ante agotamiento de registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] ranuras_derrame(12, 8)             esperado: 4            obtenido: 4            OK
[ 2] ranuras_derrame(10, 8)             esperado: 2            obtenido: 2            OK
[ 3] ranuras_derrame(3, 8)              esperado: 0            obtenido: 0            OK
[ 4] victima_desalojo({1,9,4}, 3)       esperado: 1            obtenido: 1            OK
[ 5] victima_desalojo({2,2,2}, 3)       esperado: 0            obtenido: 0            OK
[ 6] victima_desalojo(NULL, 0)          esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion33.md
```

### Salida del harness (versión de la IA)
```text
=== AUDITORIA SESION 33 - Manejo de pila ante agotamiento de registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] ranuras_derrame(12, 8)             esperado: 4            obtenido: 4            OK
[ 2] ranuras_derrame(10, 8)             esperado: 2            obtenido: 2            OK
[ 3] ranuras_derrame(3, 8)              esperado: 0            obtenido: 0            OK
[ 4] victima_desalojo({1,9,4}, 3)       esperado: 1            obtenido: 1            OK
[ 5] victima_desalojo({2,2,2}, 3)       esperado: 0            obtenido: 0            OK
[ 6] victima_desalojo(NULL, 0)          esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion33.md
```

**Memory leaks:** ninguna versión usa malloc, así que no hay nada que liberar. Las dos solo leen el arreglo dentro de `0..n-1`.

**Complejidad:** `ranuras_derrame` es O(1). `victima_desalojo` es O(n) en tiempo, porque recorre el arreglo una sola vez, y O(1) en espacio extra.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA pasó los 6 casos del harness, pero omitió casos borde que probé aparte:
> 1. **Arreglo vacío con puntero válido:** `victima_desalojo(v, 0)` con un `v` que no es
>    NULL devolvió 0, pero el contrato dice que un arreglo vacío no tiene víctima y debe
>    dar -1. Solo revisó NULL y no revisó `n`. Lo mismo pasó con `n = -1`. Yo reviso
>    `n <= 0`. Si quien llama usa ese 0 como índice, leería `proximos[0]` en un arreglo
>    vacío.
> 2. **Registros negativos:** `ranuras_derrame(5, -3)` en la IA da 8, porque hace
>    `5 - (-3)`, y no existen registros negativos. Yo los dejo en 0 y da 5.
> 3. **Valores vivos negativos:** la IA lo maneja bien por casualidad (`ranuras(-2, 8)` da
>    0), pero porque no valida nada. Yo lo valido de forma explícita.
>
> Conclusión: el harness en verde solo prueba 6 casos con datos normales. Hay que revisar
> también el tamaño `n` y los valores negativos, no solo el puntero NULL.

---
**Firma digital (GitHub):** `henari2806-ai`
