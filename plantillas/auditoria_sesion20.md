# Bitácora de Requerimientos y Auditoría IA — Sesión 20
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Hito 2: Analizador Semántico Completo y Scopes  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ricardo Hernández Naranjo  
**Matrícula:** 24531374  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Resolución de nombres con profundidad y conteo de símbolos visibles  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo más difícil fue `contar_visibles`, porque no basta con sumar todos los símbolos de
> todos los ámbitos: si `y` está en el global y también en el bloque, solo se ve una `y`
> (la del bloque), así que sumaría 4 en lugar de 3. Mi idea fue usar `profundidad_de` para
> preguntar, por cada símbolo, "¿el ámbito más cercano que declara este nombre es este
> mismo?". Si la respuesta es sí, lo cuento; si no, otro ámbito más interno lo está
> tapando (shadowing) y no se cuenta. Para eso llevo un contador de nivel mientras subo por
> los padres. En `profundidad_de` el primer ámbito donde aparece el nombre es el más
> cercano, así que regreso en cuanto lo encuentro, sin seguir subiendo. También separé los
> códigos de error: -1 es "el nombre no existe" y -2 es "me pasaron un NULL", que son cosas
> distintas. Por último, limité los ciclos con `AMBITO_MAX` y salté los símbolos NULL
> para no leer fuera del arreglo ni pasar un puntero nulo a `strcmp`.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Gestión de memoria dinámica C99/Rust |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Estoy en la materia Lenguajes y Autómatas II, programando en C (estándar C11).
Estoy integrando la tabla de símbolos con el árbol de ámbitos de un compilador (Hito 2). El
tipo está definido en api_sesion20.h:
  typedef struct Ambito { const char *nombre; const char *simbolos[AMBITO_MAX]; int total;
                          struct Ambito *padre; } Ambito;   (AMBITO_MAX vale 8)
Se compila con gcc -std=c11 -Wall -Wextra -Werror, o sea que cualquier advertencia es error.

ROL: Actúa como ingeniero de software de sistemas y compiladores, con énfasis en tablas de
símbolos, ámbitos y resolución de nombres.

ESPECIFICACIÓN: Implementa exactamente estas firmas, sin cambiarlas:
  int profundidad_de(const Ambito *actual, const char *nombre);
  int contar_visibles(const Ambito *actual);
Reglas: profundidad_de recorre la cadena completa desde el ámbito actual hacia la raíz y
devuelve el nivel del ámbito más cercano que declara el nombre (0 es el ámbito actual, 1 su
padre, etc.); devuelve -1 si el nombre no existe y -2 si algún argumento es NULL;
contar_visibles cuenta cada nombre una sola vez aunque esté en varios ámbitos, y el ámbito
más interno siempre gana (el shadowing no se suma); un argumento NULL se reporta con -2 sin
desreferenciar memoria inválida; los símbolos NULL se ignoran y los ciclos se limitan a
AMBITO_MAX por ámbito.

OUTPUT: Entrégame solo el archivo .c con #include "api_sesion20.h", sin main(), con
comentarios breves y el análisis de complejidad de cada función.
```

---

## 3. Código Devuelto por el Modelo
```c
// Código devuelto por el LLM
#include "api_sesion20.h"
#include <string.h>

int profundidad_de(const Ambito *actual, const char *nombre) {
    if (actual == NULL || nombre == NULL) {
        return -2;
    }
    int nivel = 0;
    for (const Ambito *a = actual; a != NULL; a = a->padre, nivel++) {
        for (int i = 0; i < a->total; i++) {
            if (strcmp(a->simbolos[i], nombre) == 0) {
                return nivel;
            }
        }
    }
    return -1;
}

int contar_visibles(const Ambito *actual) {
    int total = 0;
    int nivel = 0;
    for (const Ambito *a = actual; a != NULL; a = a->padre, nivel++) {
        for (int i = 0; i < a->total; i++) {
            if (profundidad_de(actual, a->simbolos[i]) == nivel) {
                total++;
            }
        }
    }
    return total;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* nombre en el ámbito actual, nombre dos niveles arriba, shadowing, nombre no visible, visibles sin repetir y ámbito NULL

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

**Salida del harness (artesano e IA):**
```text
=== AUDITORIA SESION 20 - Resolucion de nombres y visibilidad ===
Caso                               esperado:              obtenido:              resultado
[ 1] nombre en el ambito actual         esperado: 0            obtenido: 0            OK
[ 2] nombre dos niveles arriba          esperado: 2            obtenido: 2            OK
[ 3] shadowing gana el interno          esperado: 0            obtenido: 0            OK
[ 4] nombre no visible                  esperado: -1           obtenido: -1           OK
[ 5] visibles sin repetir               esperado: 3            obtenido: 3            OK
[ 6] ambito NULL                        esperado: -2           obtenido: -2           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion20.md
```

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA pasó los 6 casos del harness, pero omitió casos borde:
> 1. **`contar_visibles(NULL)`:** el contrato dice que un argumento NULL se reporta con -2.
>    La IA no lo valida, el ciclo no se ejecuta y devuelve 0, que se confunde con "no hay
>    símbolos visibles". El harness solo prueba NULL en `profundidad_de`, por eso no lo
>    notó. Lo detecté releyendo el criterio de aceptación contra el código de cada función.
>    Lo solucioné devolviendo -2 al inicio, como en mi versión.
> 2. **Nombre repetido dentro del mismo ámbito:** si un ámbito trae el mismo nombre dos
>    veces, la IA lo cuenta dos veces, porque en ambas `profundidad_de` da el mismo nivel.
>    Pero el contrato pide contar cada nombre una sola vez. Yo reviso antes si el nombre ya
>    salió en una posición anterior de ese ámbito.
> 3. **Símbolos NULL:** si el arreglo de símbolos trae un NULL dentro de `total`, la IA lo
>    pasa a `strcmp` y el programa se cae. Yo salto esos símbolos.
> 4. **`total` dañado:** si un ámbito trae `total` mayor que 8, la IA lee fuera del
>    arreglo. Yo limité los ciclos con `AMBITO_MAX`.
> 5. **Ciclo en la cadena de padres:** si un ámbito es su propio padre por error, los dos
>    ciclos se quedan dando vueltas para siempre cuando el nombre no existe. Ninguna de las
>    dos versiones lo protege. Un compilador real pondría un límite de profundidad.
> 6. **La eficiencia:** volver a buscar desde el ámbito actual por cada símbolo es
>    cuadrático. Para el tamaño del ejercicio no importa, pero con muchos ámbitos y
>    símbolos sería lento. Una tabla con los nombres ya vistos sería más rápida.
>
> Conclusión: el harness en verde solo prueba 6 casos con datos bien formados. La IA
> resolvió bien la idea principal (el nivel más cercano gana, así se maneja el shadowing),
> pero hay que auditar los NULL, los nombres repetidos y los datos dañados.

---

**Firma digital (GitHub):** `henari2806-ai`
