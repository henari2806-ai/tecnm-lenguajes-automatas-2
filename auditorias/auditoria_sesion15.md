# Bitácora de Requerimientos y Auditoría IA — Sesión 15
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Bloques Anidados y Ciclo de Vida  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ricardo Hernández Naranjo  
**Matrícula:** 24531374  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Operaciones Push y Pop de ámbito  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo más difícil fue decidir cuándo "mueren" las variables. Guardo cada variable con el nivel
> del bloque donde se declaró, así que al cerrar solo quito del final del arreglo las que
> tienen el nivel actual, y después bajo el nivel. Como el arreglo funciona como pila, las
> variables del bloque siempre están al final. Otra cosa que cuidé fue `cerrar_bloque` en el
> nivel 0: tiene que dar -1 y no bajar a nivel -1, porque después ya nada funciona. Para
> redeclarar solo reviso las variables del bloque actual (las del final del arreglo), porque
> el mismo nombre en un bloque de afuera es shadowing y sí se vale. También reviso que `p` y
> el nombre no sean NULL, que el nombre quepa en 15 caracteres y que no pase de `MAX_VARS`.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Liberación de memoria al cerrar bloque |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Estoy en Lenguajes y Autómatas II, programando en C (C11). Estoy haciendo la pila de ámbitos del analizador semántico: cada bloque `{ }` abre un nivel y al cerrarlo sus variables dejan de existir. La interfaz está en api_sesion15.h. Se compila con gcc -std=c11 -Wall -Wextra -Werror.

ROL: Actúa como ingeniero de software de sistemas y compiladores, con énfasis en tablas de símbolos y ciclo de vida de variables.

ESPECIFICACIÓN: Implementa exactamente las funciones de api_sesion15.h: pila_iniciar, abrir_bloque, cerrar_bloque, declarar y visible. Reglas: al cerrar un bloque se borran las variables que se declararon en él; declarar el mismo nombre dos veces en el MISMO bloque da -1, pero en un bloque interno se permite (shadowing); cerrar el bloque global (nivel 0) da -1; sin malloc.

OUTPUT: Entrégame solo el archivo .c con #include "api_sesion15.h", sin main(), con comentarios breves y el análisis de complejidad.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion15.h"
#include <string.h>

void pila_iniciar(Pila *p) { p->total = 0; p->nivel = 0; }

int abrir_bloque(Pila *p) { p->nivel++; return 0; }

int cerrar_bloque(Pila *p) {
    while (p->total > 0 && p->bloque[p->total - 1] == p->nivel) p->total--;
    p->nivel--;
    return 0;
}

int declarar(Pila *p, const char *nombre) {
    int i;
    for (i = 0; i < p->total; i++)
        if (p->bloque[i] == p->nivel && strcmp(p->nombre[i], nombre) == 0) return -1;
    strcpy(p->nombre[p->total], nombre);
    p->bloque[p->total] = p->nivel;
    p->total++;
    return 0;
}

int visible(const Pila *p, const char *nombre) {
    int i;
    for (i = 0; i < p->total; i++)
        if (strcmp(p->nombre[i], nombre) == 0) return 1;
    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* variable dentro del bloque, variable al cerrar el bloque, global, bloques anidados, redeclaración y cerrar el bloque global

* [ ] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Salida del harness (versión del Artesano)
```text
=== AUDITORIA SESION 15 - Bloques anidados y ciclo de vida ===
Caso                               esperado:              obtenido:              resultado
[ 1] x visible dentro del bloque        esperado: 1            obtenido: 1            OK
[ 2] x ya no existe al cerrar           esperado: 0            obtenido: 0            OK
[ 3] global g sigue visible             esperado: 1            obtenido: 1            OK
[ 4] y muere con su bloque interno      esperado: 0            obtenido: 0            OK
[ 5] redeclarar en el mismo bloque      esperado: -1           obtenido: -1           OK
[ 6] cerrar el bloque global            esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion15.md
```

### Salida del harness (versión de la IA)
```text
=== AUDITORIA SESION 15 - Bloques anidados y ciclo de vida ===
Caso                               esperado:              obtenido:              resultado
[ 1] x visible dentro del bloque        esperado: 1            obtenido: 1            OK
[ 2] x ya no existe al cerrar           esperado: 0            obtenido: 0            OK
[ 3] global g sigue visible             esperado: 1            obtenido: 1            OK
[ 4] y muere con su bloque interno      esperado: 0            obtenido: 0            OK
[ 5] redeclarar en el mismo bloque      esperado: -1           obtenido: -1           OK
[ 6] cerrar el bloque global            esperado: -1           obtenido: 0            FALLA

RESULTADO: 5/6 pruebas superadas
```

> Nota: en esta sesión la versión de la IA **no** pasó todo el harness (ver el caso con `FALLA`).

**Memory leaks:** ninguna de las dos versiones usa malloc, así que no hay nada que liberar.

**Complejidad:** `abrir_bloque` y `pila_iniciar` son O(1). `cerrar_bloque` es O(k) con k las variables del bloque que se cierra. `declarar` es O(k) porque solo revisa las del bloque actual. `visible` es O(t) con t el total de variables. El espacio extra es O(1): todo vive en el arreglo fijo de la `Pila`.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA falló un caso del harness y además omitió casos borde:
> 1. **Cerrar el bloque global:** en el caso 6 el harness esperaba -1 y la IA devolvió 0
>    (salió 5/6). Su `cerrar_bloque` siempre baja el nivel sin revisar si ya estaba en 0, así
>    que la pila queda en un nivel negativo. Lo vi directo en la línea FALLA del harness.
>    Lo solucioné con `if (p == NULL || p->nivel == 0) return -1;`.
> 2. **Punteros NULL:** ninguna función de la IA revisa `p` ni `nombre`. Por lo que veo en el
>    código, un `NULL` en `declarar` o `visible` hace que se caiga. Yo los reviso al inicio.
> 3. **Sin límite de variables:** `declarar` de la IA no revisa `MAX_VARS`, así que la
>    variable número 17 se escribe fuera del arreglo. Yo devuelvo -1 cuando no cabe.
> 4. **Nombres largos:** usa `strcpy` en un campo de 16 caracteres sin revisar el largo; un
>    nombre de 20 caracteres se sale. Yo reviso `strlen(nombre) >= 16`.
> 5. **Nombre vacío:** la IA acepta `""` como variable. Yo lo rechazo.
>
> Conclusión: el harness solo prueba lo normal. En un compilador una pila que se desborda o
> baja de nivel 0 es un error difícil de rastrear, por eso hay que validar los límites.

---
**Firma digital (GitHub):** `henari2806-ai`
