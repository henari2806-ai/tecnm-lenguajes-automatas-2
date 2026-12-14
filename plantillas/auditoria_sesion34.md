# Bitácora de Requerimientos y Auditoría IA — Sesión 34
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Marco de Pila (Stack Frame) y Prólogo/Epílogo  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ricardo Hernández Naranjo  
**Matrícula:** 24531374  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Calcular el tamaño de marco alineado a 16 bytes y devolver el epílogo  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo que más me costó fue entender de dónde sale la alineación. Al entrar a la función la
> pila está desalineada 8 bytes por la dirección de retorno, y el prólogo empuja %rbp y k
> registros de 8 bytes cada uno. Con eso saqué que N tiene que valer 8*k módulo 16: si k es
> par, N debe ser múltiplo de 16, y si k es impar, N debe quedar 8 arriba de un múltiplo de
> 16. Lo comprobé con los casos del harness, por ejemplo (8, 1) da 8. En el código empiezo
> con n = locales y le voy sumando 1 hasta que n % 16 sea igual al residuo que toca. Además
> rechazo números negativos con -1 y pongo un tope para que el int no se desborde. El
> epílogo es solo devolver el texto "leave; ret".

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Tamaño de marco alineado a 16 bytes y secuencia de epílogo |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Estoy en Lenguajes y Autómatas II programando en C (C11). Estoy generando el prólogo y el epílogo de funciones x86-64 (sintaxis AT&T) en el backend de un compilador. La pila debe quedar alineada a 16 bytes antes de llamar a libc. La interfaz está en api_sesion34.h y se compila con gcc -std=c11 -Wall -Wextra -Werror.

ROL: Actúa como ingeniero de software de sistemas y compiladores, con experiencia en la ABI System V x86-64.

ESPECIFICACIÓN: Implementa exactamente int marco_alineado(int locales, int callee_saved) y const char *epilogo(void).
- El prólogo ya empujó %rbp y los k registros callee-saved antes de restar N a %rsp. Al entrar a la función %rsp está desalineado 8 bytes por la dirección de retorno.
- marco_alineado devuelve el menor N que cubra las locales y deje %rsp alineado a 16 bytes.
- Un número negativo de locales o de registros devuelve -1.
- epilogo devuelve exactamente "leave; ret", sin texto adicional.
- Sin malloc ni variables globales.

OUTPUT: Entrégame solo el archivo .c con #include "api_sesion34.h", sin main(), con comentarios breves y el análisis de complejidad.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion34.h"

int marco_alineado(int locales, int callee_saved) {
    int n, resto;
    if (locales < 0) return -1;
    resto = (callee_saved * 8) % 16;
    n = locales;
    while (n % 16 != resto) n++;
    return n;
}

const char *epilogo(void) {
    return "leave; ret";
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* marco_alineado con (0,0), (8,0), (24,0), (8,1) y (-1,0); epilogo()

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Salida del harness (versión del Artesano)
```text
=== AUDITORIA SESION 34 - Configuracion de punteros RBP y RSP ===
Caso                               esperado:              obtenido:              resultado
[ 1] marco_alineado(0, 0)               esperado: 0            obtenido: 0            OK
[ 2] marco_alineado(8, 0)               esperado: 16           obtenido: 16           OK
[ 3] marco_alineado(24, 0)              esperado: 32           obtenido: 32           OK
[ 4] marco_alineado(8, 1)               esperado: 8            obtenido: 8            OK
[ 5] marco_alineado(-1, 0)              esperado: -1           obtenido: -1           OK
[ 6] epilogo()                          esperado: leave; ret   obtenido: leave; ret   OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion34.md
```

### Salida del harness (versión de la IA)
```text
=== AUDITORIA SESION 34 - Configuracion de punteros RBP y RSP ===
Caso                               esperado:              obtenido:              resultado
[ 1] marco_alineado(0, 0)               esperado: 0            obtenido: 0            OK
[ 2] marco_alineado(8, 0)               esperado: 16           obtenido: 16           OK
[ 3] marco_alineado(24, 0)              esperado: 32           obtenido: 32           OK
[ 4] marco_alineado(8, 1)               esperado: 8            obtenido: 8            OK
[ 5] marco_alineado(-1, 0)              esperado: -1           obtenido: -1           OK
[ 6] epilogo()                          esperado: leave; ret   obtenido: leave; ret   OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion34.md
```

**Memory leaks:** ninguna versión usa malloc ni arreglos, así que no hay fugas ni accesos fuera de límites. El problema de la IA es de resultados incorrectos, no de memoria.

**Complejidad:** `marco_alineado` es O(1) en la práctica, porque el ciclo sube como máximo 15 veces (hasta caer en el residuo correcto). `epilogo` es O(1). El espacio extra es O(1).

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA pasó los 6 casos del harness, pero omitió casos borde que probé aparte:
> 1. **Registros negativos:** el contrato dice que un número negativo de registros debe dar
>    -1, pero la IA solo revisa las locales. Con `marco_alineado(8, -1)` el residuo sale
>    -8 y el `while` nunca lo alcanza (un número positivo nunca da -8 con `%`), así que el
>    ciclo sube hasta que el `int` se desborda y regresa -2147483640. Además tarda
>    muchísimo más de lo normal. Yo reviso `callee_saved < 0` y devuelvo -1 de inmediato.
> 2. **Desbordamiento de int:** con `marco_alineado(2147483647, 0)` la IA hace `n++` sobre el
>    máximo del int. UBSan marcó `signed integer overflow` y regresó -2147483648. Yo pongo un
>    tope en las locales y devuelvo -1.
> 3. **Multiplicar k por 8:** `callee_saved * 8` también puede desbordarse con k muy
>    grande. Yo solo necesito saber si k es par o impar, así que uso `callee_saved % 2`.
>
> Conclusión: el harness en verde solo prueba 6 casos con valores normales. Hay que revisar
> también los valores negativos y los límites del `int`, no solo las locales.

---
**Firma digital (GitHub):** `henari2806-ai`
