# Bitácora de Requerimientos y Auditoría IA — Sesión 39
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Auditoría de Rendimiento y Fugas de Memoria en el Compilador  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ricardo Hernández Naranjo  
**Matrícula:** 24531374  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Medir los bloques de arena de un lote de objetos y contar las reservas sin liberar  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> En `bloques_arena` lo difícil fue el redondeo hacia arriba: saco los bytes totales
> (objetos * tamaño) y hago (total + bloque - 1) / bloque, porque la división normal de C
> corta hacia abajo y dejaría un bloque sin contar. Ese producto puede ser muy grande y se
> desbordaría un `int`, así que lo hago con `long long`. También rechazo números negativos
> y un bloque de 0 (dividiría entre cero) devolviendo -1. En `fugas_en_log` fui leyendo la
> bitácora token por token: cada token tiene que ser exactamente una letra, "m" suma una
> reserva y "f" resta. Si algún token es otra cosa (como "mm" o "x") o si en algún momento
> hay más liberaciones que reservas, devuelvo -1. Decidí que un NULL también da -1, porque
> el contrato no lo explica.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Bloques de arena para un lote de objetos y conteo de reservas sin liberar |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Estoy en Lenguajes y Autómatas II programando en C (C11). Estoy auditando el rendimiento y las fugas de memoria de un compilador. Quiero medir cuántos bloques de arena consume un lote de objetos y cuántas reservas quedan sin liberar después de una compilación. La interfaz está en api_sesion39.h y se compila con gcc -std=c11 -Wall -Wextra -Werror.

ROL: Actúa como ingeniero de software de sistemas y compiladores, con experiencia en gestión de memoria y depuración de fugas.

ESPECIFICACIÓN: Implementa exactamente int bloques_arena(int objetos, int tamano, int bloque) y int fugas_en_log(const char *log).
- bloques_arena devuelve cuántos bloques de arena de tamaño bloque hacen falta para guardar objetos de tamaño tamano. Cada bloque se llena antes de pedir el siguiente y se reserva completo aunque sobre espacio (redondeo hacia arriba). Sin objetos no se reserva ningún bloque.
- fugas_en_log recibe una bitácora con tokens separados por espacios: m es una reserva y f es una liberación. Devuelve cuántas reservas quedaron vivas (m menos f).
- Cualquier otro token es inválido. Si hay más liberaciones que reservas o un token inválido, la bitácora es inconsistente y se devuelve -1.
- Sin malloc ni variables globales.

OUTPUT: Entrégame solo el archivo .c con #include "api_sesion39.h", sin main(), con comentarios breves y el análisis de complejidad.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion39.h"

int bloques_arena(int objetos, int tamano, int bloque) {
    return (objetos * tamano + bloque - 1) / bloque;
}

int fugas_en_log(const char *log) {
    int i, vivas = 0;
    for (i = 0; log[i] != '\0'; i++) {
        if (log[i] == 'm') vivas++;
        else if (log[i] == 'f') vivas--;
    }
    if (vivas < 0) return -1;
    return vivas;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* bloques_arena con (1000,32,4096), (10,32,1024) y (0,32,4096); fugas_en_log con "m f", "m m f" y "f"

* [x] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Salida del harness (versión del Artesano)
```text
=== AUDITORIA SESION 39 - Inspeccion de tiempos y fugas de memoria ===
Caso                               esperado:              obtenido:              resultado
[ 1] bloques_arena(1000, 32, 4096)      esperado: 8            obtenido: 8            OK
[ 2] bloques_arena(10, 32, 1024)        esperado: 1            obtenido: 1            OK
[ 3] bloques_arena(0, 32, 4096)         esperado: 0            obtenido: 0            OK
[ 4] fugas_en_log("m f")                esperado: 0            obtenido: 0            OK
[ 5] fugas_en_log("m m f")              esperado: 1            obtenido: 1            OK
[ 6] fugas_en_log("f")                  esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion39.md
```

### Salida del harness (versión de la IA)
```text
=== AUDITORIA SESION 39 - Inspeccion de tiempos y fugas de memoria ===
Caso                               esperado:              obtenido:              resultado
[ 1] bloques_arena(1000, 32, 4096)      esperado: 8            obtenido: 8            OK
[ 2] bloques_arena(10, 32, 1024)        esperado: 1            obtenido: 1            OK
[ 3] bloques_arena(0, 32, 4096)         esperado: 0            obtenido: 0            OK
[ 4] fugas_en_log("m f")                esperado: 0            obtenido: 0            OK
[ 5] fugas_en_log("m m f")              esperado: 1            obtenido: 1            OK
[ 6] fugas_en_log("f")                  esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion39.md
```

**Memory leaks:** ninguna versión usa malloc, así que no hay nada que liberar. Dejo sin marcar la segunda casilla porque la IA se cae con segmentation fault si la bitácora es NULL y con un error de división entre cero si el bloque es 0.

**Complejidad:** `bloques_arena` es O(1) (una multiplicación y una división). `fugas_en_log` es O(L), con L el largo de la bitácora, porque la recorro una sola vez. El espacio extra es O(1).

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA pasó los 6 casos del harness, pero omitió casos borde que probé aparte:
> 1. **Desbordamiento de int:** `objetos * tamano` se hace con `int`. Con
>    `bloques_arena(1000000, 5000, 4096)` la multiplicación (5,000,000,000) no cabe en un
>    int; UBSan marcó `signed integer overflow` y la IA devolvió 172128, cuando lo correcto
>    es 1220704. Yo calculo con `long long`.
> 2. **Bloque de 0 o datos negativos:** con `bloques_arena(10, 32, 0)` la IA se cae con
>    `Floating point exception` (división entre cero), y con `bloques_arena(-5, 32, 4096)`
>    devuelve 0 en vez de rechazarlo. Yo devuelvo -1 en los dos casos.
> 3. **Lee letras, no tokens:** `fugas_en_log` recorre carácter por carácter. Con `"mm f"` la
>    IA devolvió 1 (contó dos reservas dentro de un solo token inválido), y con `"x"`,
>    `"m x f"` y `"m M"` no marcó error: devolvió 0, 0 y 1, cuando el contrato pide -1
>    para cualquier token inválido. Yo reviso que cada token sea exactamente una letra
>    `m` o `f`.
> 4. **Liberar antes de reservar:** con `"f m"` la IA devolvió 0 porque solo revisa el saldo
>    al final, pero se liberó algo que todavía no existía. Yo reviso el saldo en cada paso
>    y devuelvo -1.
> 5. **Puntero NULL:** con `fugas_en_log(NULL)` la IA se cae con segmentation fault
>    (rc=139). Yo devuelvo -1.
>
> Conclusión: el harness en verde solo prueba números chicos y bitácoras bien escritas.
> Hay que probar productos grandes, bloques en cero, tokens raros y punteros NULL.

---
**Firma digital (GitHub):** `henari2806-ai`
