# Bitácora de Requerimientos y Auditoría IA — Sesión 40
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Hito 4: Demostración Final del Compilador End-to-End  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ricardo Hernández Naranjo  
**Matrícula:** 24531374  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Interpretar un mini lenguaje de asignaciones y return de principio a fin  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Los ayudantes de lectura ya venían hechos, así que solo escribí `ejecutar_programa`.
> Hice un ciclo que va sentencia por sentencia: salto espacios y los `;` sueltos, y si
> encuentro "return" evalúo la expresión y termino ahí mismo. Lo que me costó fue
> distinguir "return" de una variable que empieza igual (como `returned`), así que además
> de `strncmp` reviso que el siguiente carácter no sea letra, dígito ni `_`. Para las
> asignaciones leo el nombre, busco si la variable ya existe en la tabla (para
> reasignarla y no duplicarla) y, si es nueva y hay lugar, la agrego. La tabla es de 16
> variables, así que reviso `n < 16` antes de agregar, para no pasarme del arreglo. Si
> una sentencia está rara, me salto hasta el siguiente `;` para no quedarme en un ciclo
> infinito. Y si no hay return, regreso 0.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Intérprete de asignaciones y return de un mini lenguaje, de principio a fin |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Estoy en Lenguajes y Autómatas II programando en C (C11). Estoy cerrando el pipeline de un compilador con un mini lenguaje de asignaciones y return, que se ejecuta de principio a fin desde el texto fuente. La interfaz está en api_sesion40.h (trae el tipo Variable con nombre[16] y valor) y se compila con gcc -std=c11 -Wall -Wextra -Werror.

ROL: Actúa como ingeniero de software de sistemas y compiladores, con experiencia en intérpretes y análisis de expresiones.

ESPECIFICACIÓN: Implementa exactamente long ejecutar_programa(const char *fuente).
- El programa son sentencias separadas por ';'. Una sentencia puede ser una asignación "nombre = expresion" o un "return expresion".
- Cada expresión usa a lo sumo un operador (+, - o *) entre dos átomos; un átomo es un número entero (con signo opcional) o una variable.
- Las variables no asignadas valen cero y conservan su valor hasta el final; reasignar una variable cambia su valor.
- El return devuelve el valor de su expresión y termina el programa. Si no hay return o el programa está vacío, el resultado es 0. Si fuente es NULL, devuelve 0.
- Sin malloc. El archivo debe compilar solo, sin depender de otras funciones.

OUTPUT: Entrégame solo el archivo .c con #include "api_sesion40.h", sin main(), con comentarios breves y el análisis de complejidad.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion40.h"
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
#include <ctype.h>

static long valor_de(const char *s, Variable *vars, int n) {
    int i;
    if (isdigit((unsigned char)s[0]) || s[0] == '-') return atol(s);
    for (i = 0; i < n; i++) {
        if (strcmp(vars[i].nombre, s) == 0) return vars[i].valor;
    }
    return 0;
}

static long calcular(const char *expr, Variable *vars, int n) {
    char a[32], b[32], op;
    long x, y;
    int c = sscanf(expr, "%31s %c %31s", a, &op, b);
    if (c < 1) return 0;
    x = valor_de(a, vars, n);
    if (c < 3) return x;
    y = valor_de(b, vars, n);
    if (op == '+') return x + y;
    if (op == '-') return x - y;
    if (op == '*') return x * y;
    return x;
}

long ejecutar_programa(const char *fuente) {
    char copia[256];
    Variable vars[16];
    int n = 0;
    char *s;
    strncpy(copia, fuente, 255);
    copia[255] = '\0';
    for (s = strtok(copia, ";"); s != NULL; s = strtok(NULL, ";")) {
        while (*s == ' ') s++;
        if (strncmp(s, "return", 6) == 0) {
            return calcular(s + 6, vars, n);
        } else {
            char *igual = strchr(s, '=');
            if (igual == NULL) continue;
            sscanf(s, "%15s", vars[n].nombre);
            vars[n].valor = calcular(igual + 1, vars, n);
            n++;
        }
    }
    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* "x = 5; return x + 3", "x = 2; y = x * 3; return y - 1", "a = 4; b = a * a; return b", "return 7", "x = 0; return x" y "return z"

* [x] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Salida del harness (versión del Artesano)
```text
=== AUDITORIA SESION 40 - Compilador Modular Funcional Completo ===
Caso                               esperado:              obtenido:              resultado
[ 1] x = 5; return x + 3                esperado: 8            obtenido: 8            OK
[ 2] x = 2; y = x * 3; return y - 1     esperado: 5            obtenido: 5            OK
[ 3] a = 4; b = a * a; return b         esperado: 16           obtenido: 16           OK
[ 4] return 7                           esperado: 7            obtenido: 7            OK
[ 5] x = 0; return x                    esperado: 0            obtenido: 0            OK
[ 6] return z                           esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion40.md
```

### Salida del harness (versión de la IA)
```text
=== AUDITORIA SESION 40 - Compilador Modular Funcional Completo ===
Caso                               esperado:              obtenido:              resultado
[ 1] x = 5; return x + 3                esperado: 8            obtenido: 8            OK
[ 2] x = 2; y = x * 3; return y - 1     esperado: 5            obtenido: 5            OK
[ 3] a = 4; b = a * a; return b         esperado: 16           obtenido: 16           OK
[ 4] return 7                           esperado: 7            obtenido: 7            OK
[ 5] x = 0; return x                    esperado: 0            obtenido: 0            OK
[ 6] return z                           esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion40.md
```

**Memory leaks:** ninguna versión usa malloc, así que no hay nada que liberar. Dejo sin marcar la segunda casilla porque la IA se pasa de su tabla de 16 variables y escribe fuera del arreglo (AddressSanitizer marcó `stack-buffer-overflow`), y además se cae con NULL.

**Complejidad:** `ejecutar_programa` es O(L · V), con L el largo del programa y V el máximo de variables (16, una constante), así que en la práctica es O(L). Recorre el texto una sola vez y cada búsqueda de variable revisa a lo mucho 16 entradas. El espacio extra es O(1) (la tabla fija de 16 variables).

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA pasó los 6 casos del harness, pero omitió casos borde que probé aparte:
> 1. **Reasignar una variable:** `"x = 1; x = 2; return x"` devolvió 1 en la IA y debía dar
>    2. Cada asignación agrega una entrada nueva a la tabla y la búsqueda siempre encuentra
>    la primera. Yo busco primero si la variable ya existe y le cambio el valor.
> 2. **Sin espacios:** `"x=5; return x+3"` devolvió 0 en la IA (debía dar 8), porque separa
>    por espacios y lee `x=5` y `x+3` como una sola palabra. Mis ayudantes leen carácter por
>    carácter, así que funciona con o sin espacios.
> 3. **Una variable que empieza con "return":** `"returned = 4; return returned"` devolvió
>    0 en la IA (debía dar 4), porque cualquier sentencia que empiece con "return" la toma
>    como el return. Yo reviso también que después de "return" no siga una letra, un
>    dígito o `_`.
> 4. **Programa largo:** la IA copia el programa a un arreglo de 256 caracteres y lo corta
>    en silencio. Con 390 espacios y después `return 5` devolvió 0 en vez de 5. Yo recorro
>    el texto original sin copiarlo.
> 5. **Más de 16 variables:** la IA no revisa el límite de su tabla y con 20 variables
>    escribe fuera del arreglo (AddressSanitizer: `stack-buffer-overflow`). Yo reviso
>    `n < 16` antes de agregar (las que sobran se ignoran).
> 6. **Puntero NULL:** con `ejecutar_programa(NULL)` la IA se cae con segmentation fault.
>    Yo devuelvo 0.
>
> Conclusión: el harness en verde solo prueba 6 programas cortos, con espacios y variables
> nuevas. Hay que probar reasignaciones, programas sin espacios, nombres parecidos a
> "return", textos largos, muchas variables y NULL.

---
**Firma digital (GitHub):** `henari2806-ai`
