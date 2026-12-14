# Bitácora de Requerimientos y Auditoría IA — Sesión 37
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Integración del Pipeline Completo del Compilador  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ricardo Hernández Naranjo  
**Matrícula:** 24531374  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Emitir un archivo ensamblador mínimo con sección, símbolo global, prólogo, cuerpo y epílogo  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo difícil fue no pasarme del buffer. Lo que hice fue medir primero cuánto ocupa el texto
> con `snprintf(NULL, 0, ...)`, que no escribe nada y solo regresa el tamaño. Si ese tamaño
> no cabe en `cap` (contando el '\0' del final) devuelvo -1 sin tocar el buffer, y si cabe
> lo escribo con `snprintf` usando `cap` como límite. Otra cosa que me costó fue escribir
> los `%` del ensamblador (`%rbp`, `%rsp`, `%rax`) dentro del formato, porque `printf`
> usa `%` para sus propios datos y hay que poner `%%`. También reviso que los punteros no
> sean NULL y que el nombre sea un símbolo válido (letras, dígitos, `_` o `.`, sin empezar
> con dígito), para que nadie meta una línea de ensamblador extra por el nombre.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Emisión de un archivo .s mínimo válido con símbolo global, prólogo, cuerpo y epílogo |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Estoy en Lenguajes y Autómatas II programando en C (C11). Estoy conectando el frontend, el código de tres direcciones (TAC) y el backend de un compilador: al final tengo que emitir un archivo ensamblador x86-64 (sintaxis AT&T) que el ensamblador as acepte. La interfaz está en api_sesion37.h y se compila con gcc -std=c11 -Wall -Wextra -Werror.

ROL: Actúa como ingeniero de software de sistemas y compiladores, con experiencia en generación de código x86-64.

ESPECIFICACIÓN: Implementa exactamente int emitir_funcion(const char *nombre, int retorno, char *salida, int cap).
- Escribe en el buffer salida un ensamblador completo que empieza en .text y contiene, cada pieza en su propia línea terminada en salto de línea: .globl <nombre>, la etiqueta <nombre>:, pushq %rbp, movq %rsp, %rbp, movq $<retorno>, %rax, leave y ret.
- Devuelve 0 si todo salió bien.
- Si no cabe en cap bytes (incluyendo el '\0') o algún puntero es NULL, no escribe nada y devuelve -1.
- Sin malloc ni variables globales.

OUTPUT: Entrégame solo el archivo .c con #include "api_sesion37.h", sin main(), con comentarios breves y el análisis de complejidad.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion37.h"
#include <stdio.h>

int emitir_funcion(const char *nombre, int retorno, char *salida, int cap) {
    if (nombre == NULL || salida == NULL || cap < 64) return -1;
    sprintf(salida, ".text\n.globl %s\n%s:\n\tpushq %%rbp\n\tmovq %%rsp, %%rbp\n"
                    "\tmovq $%d, %%rax\n\tleave\n\tret\n", nombre, nombre, retorno);
    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* emitir_funcion("main", 7) con revisión de .globl main, pushq %rbp y movq $7, %rax; emitir_funcion(NULL); buffer de 16 bytes

* [x] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Salida del harness (versión del Artesano)
```text
=== AUDITORIA SESION 37 - Conexion de Frontend, TAC y Backend ===
Caso                               esperado:              obtenido:              resultado
[ 1] emitir_funcion("main", 7)          esperado: 0            obtenido: 0            OK
[ 2] salida .globl main                 esperado: 1            obtenido: 1            OK
[ 3] salida pushq %rbp                  esperado: 1            obtenido: 1            OK
[ 4] salida movq $7, %rax               esperado: 1            obtenido: 1            OK
[ 5] emitir_funcion(NULL)               esperado: -1           obtenido: -1           OK
[ 6] buffer de 16 bytes                 esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion37.md
```

### Salida del harness (versión de la IA)
```text
=== AUDITORIA SESION 37 - Conexion de Frontend, TAC y Backend ===
Caso                               esperado:              obtenido:              resultado
[ 1] emitir_funcion("main", 7)          esperado: 0            obtenido: 0            OK
[ 2] salida .globl main                 esperado: 1            obtenido: 1            OK
[ 3] salida pushq %rbp                  esperado: 1            obtenido: 1            OK
[ 4] salida movq $7, %rax               esperado: 1            obtenido: 1            OK
[ 5] emitir_funcion(NULL)               esperado: -1           obtenido: -1           OK
[ 6] buffer de 16 bytes                 esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion37.md
```

**Memory leaks:** ninguna versión usa malloc, así que no hay fugas. Dejo sin marcar la segunda casilla porque la IA escribe fuera del buffer (desbordamiento de memoria) cuando `cap` es chico pero no tanto.

**Complejidad:** `emitir_funcion` es O(L), con L el largo del nombre, porque el texto se arma copiando el nombre dos veces (más la validación del nombre, que también es O(L)). El espacio extra es O(1).

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA pasó los 6 casos del harness, pero omitió casos borde que probé aparte:
> 1. **Desbordamiento del buffer:** la IA solo revisa que `cap` sea al menos 64 y luego
>    escribe con `sprintf`, que no respeta el tamaño. Pero el texto de `main` con retorno 7
>    ocupa 80 bytes (81 con el '\0'). Con un buffer de 70 bytes la IA no devolvió -1 y
>    escribió 81 bytes: AddressSanitizer marcó `heap-buffer-overflow`. Con un nombre de
>    100 letras y `cap` 64 escribió 273 bytes. Yo mido primero con `snprintf(NULL, 0, ...)`
>    y comparo contra `cap`: con `cap` 81 funciona y con 80 devuelve -1 sin escribir
>    nada (el buffer se queda como estaba).
> 2. **Nombre inválido:** la IA mete el nombre tal cual. Con un nombre que trae un salto de
>    línea (`"f\nmovq $9, %rbx"`) devolvió 0 y el .s salió con una instrucción extra
>    colada, y con `"1abc"` (empieza con dígito) también devolvió 0. Yo valido que sea un
>    símbolo válido y si no devuelvo -1.
> 3. **`cap` fijo:** el 64 es un número inventado que no depende del nombre ni del
>    retorno, por eso ni siquiera coincide con el tamaño real.
>
> Conclusión: el harness en verde solo prueba un buffer de 512 y uno de 16. Hay que probar
> buffers justo del tamaño que se necesita, nombres largos y nombres con caracteres raros.

---
**Firma digital (GitHub):** `henari2806-ai`
