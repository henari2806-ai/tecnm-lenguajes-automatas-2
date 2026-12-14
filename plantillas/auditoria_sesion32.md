# Bitácora de Requerimientos y Auditoría IA — Sesión 32
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Asignación Ingenua de Registros (Naive Allocation)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ricardo Hernández Naranjo  
**Matrícula:** 24531374  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Mapa de temporales a desplazamientos de pila y tabla de registros de trabajo  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo más difícil fue decidir qué nombres son válidos. Un temporal es una "t" seguida de
> puros dígitos, así que "t" sola, "t1x" o "x" tienen que dar 0. Lo hice con un ciclo que
> revisa cada carácter con `isdigit` y va armando el número. Con el número N saco el
> desplazamiento con la fórmula -8 * (N + 1). También puse un límite de 6 dígitos para que
> la multiplicación no se desborde, y reviso que el puntero no sea NULL. En los registros
> usé un arreglo `static` con %rax, %rbx, %r10 y %r11, y revisé que el índice esté entre 0
> y 3; si no, devuelvo "ninguno" (incluyendo los negativos).

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Mapa de temporales a ranuras de pila y pool de registros de trabajo |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Estoy en Lenguajes y Autómatas II programando en C (C11). Estoy haciendo la asignación ingenua de registros del backend: cada temporal vive en una ranura fija de la pila y se usan registros de trabajo para cargar, operar y almacenar. La interfaz está en api_sesion32.h y se compila con gcc -std=c11 -Wall -Wextra -Werror.

ROL: Actúa como ingeniero de software de sistemas y compiladores, con experiencia en generación de código x86-64 (sintaxis AT&T).

ESPECIFICACIÓN: Implementa exactamente int slot_temporal(const char *temporal) y const char *registro_de_trabajo(int indice).
- Cada temporal tN ocupa 8 bytes: su desplazamiento es -8 * (N + 1).
- Un nombre que no sea "t" seguido de uno o más dígitos es inválido y devuelve 0.
- Los registros de trabajo son %rax, %rbx, %r10 y %r11, en ese orden (índices 0 a 3). Cualquier otro índice devuelve "ninguno".
- Sin malloc ni variables globales.

OUTPUT: Entrégame solo el archivo .c con #include "api_sesion32.h", sin main(), con comentarios breves y el análisis de complejidad.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion32.h"
#include <stdlib.h>

int slot_temporal(const char *temporal) {
    if (temporal[0] != 't') return 0;
    return -8 * (atoi(temporal + 1) + 1);
}

const char *registro_de_trabajo(int indice) {
    const char *regs[] = {"%rax", "%rbx", "%r10", "%r11"};
    if (indice > 3) return "ninguno";
    return regs[indice];
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* slot_temporal con "t0", "t7" y "x"; registro_de_trabajo con los índices 0, 3 y 4

* [x] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Salida del harness (versión del Artesano)
```text
=== AUDITORIA SESION 32 - Asignador directo de temporales a registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] slot_temporal("t0")                esperado: -8           obtenido: -8           OK
[ 2] slot_temporal("t7")                esperado: -64          obtenido: -64          OK
[ 3] slot_temporal("x")                 esperado: 0            obtenido: 0            OK
[ 4] registro_de_trabajo(0)             esperado: %rax         obtenido: %rax         OK
[ 5] registro_de_trabajo(3)             esperado: %r11         obtenido: %r11         OK
[ 6] registro_de_trabajo(4)             esperado: ninguno      obtenido: ninguno      OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion32.md
```

### Salida del harness (versión de la IA)
```text
=== AUDITORIA SESION 32 - Asignador directo de temporales a registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] slot_temporal("t0")                esperado: -8           obtenido: -8           OK
[ 2] slot_temporal("t7")                esperado: -64          obtenido: -64          OK
[ 3] slot_temporal("x")                 esperado: 0            obtenido: 0            OK
[ 4] registro_de_trabajo(0)             esperado: %rax         obtenido: %rax         OK
[ 5] registro_de_trabajo(3)             esperado: %r11         obtenido: %r11         OK
[ 6] registro_de_trabajo(4)             esperado: ninguno      obtenido: ninguno      OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion32.md
```

**Memory leaks:** ninguna versión usa malloc, así que no hay nada que liberar. Dejo sin marcar la segunda casilla porque la IA lee fuera del arreglo con un índice negativo.

**Complejidad:** `slot_temporal` es O(d), con d los dígitos del nombre (máximo 6, así que en la práctica O(1)). `registro_de_trabajo` es O(1). El espacio extra es O(1).

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA pasó los 6 casos del harness, pero omitió casos borde que corrí aparte:
> 1. **Nombres mal formados:** con `"t"` la IA devolvió -8 y con `"t1x"` devolvió -16, y
>    el contrato pide 0 en los dos. Usa `atoi`, que lee "" como 0 y se detiene en la "x"
>    sin avisar. Yo reviso que todo lo que sigue a la "t" sean dígitos.
> 2. **Índice negativo:** `registro_de_trabajo(-1)` en la IA lee fuera del arreglo
>    (AddressSanitizer marcó `stack-buffer-underflow`), porque solo revisa `indice > 3`.
>    Yo reviso `indice < 0 || indice > 3`.
> 3. **Puntero NULL:** con `slot_temporal(NULL)` la IA se cae con segmentation fault. Yo
>    devuelvo 0.
> 4. **Nombres muy largos:** las dos versiones tendrían problemas con números enormes si no
>    se limitan; yo corto en 6 dígitos para que `-8 * (n + 1)` no se desborde.
>
> Conclusión: el harness en verde solo prueba 6 casos con datos bien formados. Hay que
> validar el texto completo y el rango de los índices.

---
**Firma digital (GitHub):** `henari2806-ai`
