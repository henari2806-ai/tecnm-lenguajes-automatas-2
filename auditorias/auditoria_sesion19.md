# Bitácora de Requerimientos y Auditoría IA — Sesión 19
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Estructuras (struct) y Offsets de Miembros  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ricardo Hernández Naranjo  
**Matrícula:** 24531374  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Offsets de miembros y tamaño de una estructura con padding  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo más difícil fue entender que el tamaño de un struct no es la suma de sus campos. En
> {char a; int b; short c;} los campos suman 1 + 4 + 2 = 7, pero el struct mide 12: el
> char queda en 0, el int tiene que empezar en un múltiplo de 4 así que se va al 4 (se
> pierden 3 bytes), el short queda en 8 y termina en 10, y al final se agregan 2 bytes más
> para que el tamaño total sea múltiplo de 4, que es el ancho del campo más grande. Ese
> relleno del final es el que más se me olvidaba, y sirve para que en un arreglo de
> structs cada elemento siga bien alineado. Para el orden de las operaciones tuve que
> acordarme de que primero se alinea el cursor y hasta entonces se asigna el offset, y
> después se avanza el cursor con el ancho del campo. También cuidé la diferencia entre
> "struct sin campos" (tamaño 0, válido) y los datos inválidos (-1).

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
Estoy calculando la disposición en memoria de una estructura (struct) dentro de un
compilador. El tipo está definido en api_sesion19.h:
  typedef struct Campo { const char *nombre; const char *tipo; } Campo;
Se compila con gcc -std=c11 -Wall -Wextra -Werror, o sea que cualquier advertencia es error.

ROL: Actúa como ingeniero de software de sistemas y compiladores, con énfasis en alineación
de memoria y generación de código.

ESPECIFICACIÓN: Implementa exactamente estas firmas, sin cambiarlas:
  int offset_campo(const Campo *campos, int total, const char *nombre);
  int tamano_struct(const Campo *campos, int total);
Reglas: los anchos son char=1, short=2, int=4, float=4, double=8, puntero=8; cada campo se
alinea a su propio ancho antes de asignarle offset; offset_campo devuelve la posición del
campo con ese nombre; tamano_struct suma los campos con su relleno (padding) y redondea el
total al múltiplo del campo más grande; un campo inexistente, una lista NULL, un nombre NULL,
un total negativo o un tipo desconocido devuelven -1; una estructura sin campos (total 0)
devuelve tamaño 0. Ejemplos: {char a; int b;} deja b en 4, y {char a; int b; short c;} deja
c en 8 y mide 12.

OUTPUT: Entrégame solo el archivo .c con #include "api_sesion19.h", sin main(), con
comentarios breves y el análisis de complejidad de cada función.
```

---

## 3. Código Devuelto por el Modelo
```c
// Código devuelto por el LLM
#include "api_sesion19.h"
#include <string.h>

static int ancho(const char *t) {
    static const struct {
        const char *nombre;
        int bytes;
    } tabla[] = {
        {"char", 1}, {"short", 2}, {"int", 4},
        {"float", 4}, {"double", 8}, {"puntero", 8}
    };

    for (size_t i = 0; i < sizeof(tabla) / sizeof(tabla[0]); i++) {
        if (strcmp(t, tabla[i].nombre) == 0) {
            return tabla[i].bytes;
        }
    }
    return -1;
}

static int alinear(int pos, int a) {
    return (pos + a - 1) / a * a;
}

int offset_campo(const Campo *campos, int total, const char *nombre) {
    if (campos == NULL) {
        return -1;
    }
    int pos = 0;
    for (int i = 0; i < total; i++) {
        int a = ancho(campos[i].tipo);
        if (a < 0) {
            return -1;
        }
        pos = alinear(pos, a);
        if (strcmp(campos[i].nombre, nombre) == 0) {
            return pos;
        }
        pos += a;
    }
    return -1;
}

int tamano_struct(const Campo *campos, int total) {
    if (campos == NULL) {
        return -1;
    }
    int pos = 0;
    int mayor = 1;
    for (int i = 0; i < total; i++) {
        int a = ancho(campos[i].tipo);
        if (a < 0) {
            return -1;
        }
        if (a > mayor) {
            mayor = a;
        }
        pos = alinear(pos, a) + a;
    }
    return alinear(pos, mayor);
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* offset de b en {char, int}, offset de c en {char, int, short}, tamaño con padding, {double, char}, miembro inexistente y struct sin campos

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Salida del harness (versión del Artesano)
```text
=== AUDITORIA SESION 19 - Offsets de miembros y tamano de struct ===
Caso                               esperado:              obtenido:              resultado
[ 1] struct char e int: b               esperado: 4            obtenido: 4            OK
[ 2] struct de tres campos: c           esperado: 8            obtenido: 8            OK
[ 3] tamano total con padding           esperado: 12           obtenido: 12           OK
[ 4] double seguido de char             esperado: 16           obtenido: 16           OK
[ 5] miembro inexistente                esperado: -1           obtenido: -1           OK
[ 6] struct sin campos                  esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion19.md
```

### Salida del harness (versión de la IA)
```text
=== AUDITORIA SESION 19 - Offsets de miembros y tamano de struct ===
Caso                               esperado:              obtenido:              resultado
[ 1] struct char e int: b               esperado: 4            obtenido: 4            OK
[ 2] struct de tres campos: c           esperado: 8            obtenido: 8            OK
[ 3] tamano total con padding           esperado: 12           obtenido: 12           OK
[ 4] double seguido de char             esperado: 16           obtenido: 16           OK
[ 5] miembro inexistente                esperado: -1           obtenido: -1           OK
[ 6] struct sin campos                  esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion19.md
```

**Memory leaks:** ninguna de las dos versiones usa malloc, solo enteros y una tabla fija,
así que no hay nada que liberar. Los ciclos se limitan a `total`, que es lo que el
harness manda.

**Nota sobre el crash:** el harness siempre manda nombres válidos y campos con nombre y
tipo, por eso la versión de la IA sale en verde. Con un nombre NULL o un campo sin tipo
se cae (ver el reporte crítico).

**Complejidad:** `offset_campo` y `tamano_struct` recorren la lista de campos una vez, así
que son O(n) con n el número de campos (cada `strcmp` cuesta O(L) con L el largo del
nombre). El espacio extra es O(1).

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA pasó los 6 casos del harness, pero omitió casos borde:
> 1. **`nombre` NULL en `offset_campo`:** la IA solo revisa que la lista no sea NULL. Con
>    `offset_campo(c, 2, NULL)` el nombre llega a `strcmp` y el programa se cae. El
>    contrato lo pide como -1. Lo detecté comparando cada regla del contrato contra los
>    `if` del código. Lo solucioné revisando `nombre == NULL` al inicio, como en mi versión.
> 2. **Campos con nombre o tipo NULL:** si un campo trae `tipo == NULL` o `nombre == NULL`,
>    la IA lo pasa directo a `strcmp` y se cae. Yo reviso el tipo dentro de
>    `ancho_de_tipo` y el nombre antes de comparar.
> 3. **`total` negativo en `tamano_struct`:** la IA no lo valida y el ciclo simplemente no
>    corre, así que devuelve 0 como si fuera "struct sin campos". Pero el contrato separa
>    las dos cosas: sin campos es 0 y los datos inválidos son -1. Yo devuelvo -1 cuando
>    `total < 0`.
> 4. **Un tipo desconocido después del campo buscado:** `offset_campo` solo revisa los
>    tipos de los campos que va recorriendo. Si el nombre se encuentra antes, un tipo malo
>    más adelante no se detecta, aunque `tamano_struct` de esa misma lista sí daría -1. Las
>    dos versiones se comportan igual. Lo documento.
> 5. **Solo tipos simples:** no se pueden poner arreglos ni structs dentro de otro struct,
>    que un compilador real sí tiene que dimensionar con la alineación del tipo interno.
> 6. **Un struct sin campos:** devuelve tamaño 0, como pide el contrato, pero en C estándar
>    no se permite una estructura vacía (solo GCC la acepta como extensión). Lo documento.
>
> Conclusión: el harness en verde solo prueba 6 casos con datos bien formados. La IA
> resolvió bien la alineación y el padding final, pero hay que auditar los punteros nulos y
> la diferencia entre una estructura vacía y datos inválidos.

---

**Firma digital (GitHub):** `henari2806-ai`
