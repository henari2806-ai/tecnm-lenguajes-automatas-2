# Bitácora de Requerimientos y Auditoría IA — Sesión 35
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Paso de Parámetros por Registro y Convención ABI  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ricardo Hernández Naranjo  
**Matrícula:** 24531374  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Asignar argumentos enteros y flotantes a registros y contar los que van a la pila  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo que más me costó fue entender que los enteros y los flotantes llevan contadores
> separados: el tercer flotante usa %xmm2 aunque antes haya enteros. Por eso en
> `registro_argumento` el índice es la posición dentro de su propio tipo. Usé dos arreglos
> `static` (seis registros enteros y ocho xmm) y, si el índice se pasa del arreglo, devuelvo
> "pila". Para `en_pila` el total incluye a los flotantes, así que primero saco los enteros
> con total - flotantes y luego sumo lo que se pasa de 6 enteros y de 8 flotantes. El
> contrato no dice qué hacer con entradas imposibles, así que decidí devolver "ninguno"
> (índice negativo o tipo que no es 'e' ni 'f') y -1 en `en_pila` (negativos o más
> flotantes que el total).

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Asignación de argumentos a registros System V y conteo de los que van a la pila |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Estoy en Lenguajes y Autómatas II programando en C (C11). Estoy haciendo el paso de parámetros por registro del backend de un compilador, con la convención System V x86-64. La interfaz está en api_sesion35.h y se compila con gcc -std=c11 -Wall -Wextra -Werror.

ROL: Actúa como ingeniero de software de sistemas y compiladores, con experiencia en la ABI System V x86-64.

ESPECIFICACIÓN: Implementa exactamente const char *registro_argumento(int indice, char tipo) y int en_pila(int total, int flotantes).
- tipo 'e' es entero o puntero y usa %rdi, %rsi, %rdx, %rcx, %r8 y %r9, en ese orden. tipo 'f' es float o double y usa %xmm0 a %xmm7. Cada tipo lleva su propio contador.
- El séptimo entero o el noveno flotante ya no recibe registro: se responde "pila".
- en_pila recibe el total de argumentos (incluye a los flotantes) y cuántos son flotantes, y devuelve cuántos argumentos terminan en la pila.
- Sin malloc ni variables globales.

OUTPUT: Entrégame solo el archivo .c con #include "api_sesion35.h", sin main(), con comentarios breves y el análisis de complejidad.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion35.h"

const char *registro_argumento(int indice, char tipo) {
    const char *enteros[] = {"%rdi", "%rsi", "%rdx", "%rcx", "%r8", "%r9"};
    const char *flotantes[] = {"%xmm0", "%xmm1", "%xmm2", "%xmm3",
                               "%xmm4", "%xmm5", "%xmm6", "%xmm7"};
    if (tipo == 'e') {
        if (indice > 5) return "pila";
        return enteros[indice];
    }
    if (indice > 7) return "pila";
    return flotantes[indice];
}

int en_pila(int total, int flotantes) {
    int enteros = total - flotantes;
    int pila = 0;
    if (enteros > 6) pila += enteros - 6;
    if (flotantes > 8) pila += flotantes - 8;
    return pila;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* registro_argumento con (0,'e'), (5,'e'), (3,'f') y (6,'e'); en_pila con (8,0) y (7,3)

* [x] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Salida del harness (versión del Artesano)
```text
=== AUDITORIA SESION 35 - Mapeo a registros RDI, RSI, RDX, RCX, R8, R9 ===
Caso                               esperado:              obtenido:              resultado
[ 1] registro_argumento(0, 'e')         esperado: %rdi         obtenido: %rdi         OK
[ 2] registro_argumento(5, 'e')         esperado: %r9          obtenido: %r9          OK
[ 3] registro_argumento(3, 'f')         esperado: %xmm3        obtenido: %xmm3        OK
[ 4] registro_argumento(6, 'e')         esperado: pila         obtenido: pila         OK
[ 5] en_pila(8, 0)                      esperado: 2            obtenido: 2            OK
[ 6] en_pila(7, 3)                      esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion35.md
```

### Salida del harness (versión de la IA)
```text
=== AUDITORIA SESION 35 - Mapeo a registros RDI, RSI, RDX, RCX, R8, R9 ===
Caso                               esperado:              obtenido:              resultado
[ 1] registro_argumento(0, 'e')         esperado: %rdi         obtenido: %rdi         OK
[ 2] registro_argumento(5, 'e')         esperado: %r9          obtenido: %r9          OK
[ 3] registro_argumento(3, 'f')         esperado: %xmm3        obtenido: %xmm3        OK
[ 4] registro_argumento(6, 'e')         esperado: pila         obtenido: pila         OK
[ 5] en_pila(8, 0)                      esperado: 2            obtenido: 2            OK
[ 6] en_pila(7, 3)                      esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion35.md
```

**Memory leaks:** ninguna versión usa malloc, así que no hay nada que liberar. Dejo sin marcar la segunda casilla porque la IA lee fuera de sus arreglos con un índice negativo.

**Complejidad:** `registro_argumento` es O(1) (un if y un acceso al arreglo). `en_pila` es O(1) (solo restas y comparaciones). El espacio extra es O(1).

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA pasó los 6 casos del harness, pero omitió casos borde que probé aparte:
> 1. **Índice negativo:** `registro_argumento(-1, 'e')` en la IA lee fuera del arreglo
>    (AddressSanitizer marcó `stack-buffer-underflow` y UBSan `index -1 out of bounds`),
>    porque solo revisa `indice > 5`. Yo reviso `indice < 0` y devuelvo "ninguno".
> 2. **Tipo desconocido:** cualquier tipo que no sea 'e' lo trata como flotante. Con
>    `registro_argumento(0, 'x')` devolvió `%xmm0`. Yo solo acepto 'e' y 'f', y lo demás da
>    "ninguno".
> 3. **Datos imposibles en `en_pila`:** con `en_pila(3, 5)` (5 flotantes de un total de 3)
>    los enteros salen -2 y la IA devuelve 0 como si nada. Con `en_pila(10, 12)` devolvió
>    4, un resultado sin sentido, y con `en_pila(-4, 0)` devolvió 0. Yo valido que no haya
>    negativos y que los flotantes no pasen del total, y si no devuelvo -1.
>
> Conclusión: el harness en verde solo prueba 6 casos con datos normales. Hay que revisar
> también los índices negativos, los tipos raros y los números que no tienen sentido.

---
**Firma digital (GitHub):** `henari2806-ai`
