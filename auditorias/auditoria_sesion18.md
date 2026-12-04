# Bitácora de Requerimientos y Auditoría IA — Sesión 18
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Arreglos y Verificación de Límites Estáticos  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ricardo Hernández Naranjo  
**Matrícula:** 24531374  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Tamaño de arreglos y verificación de índices  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo más difícil fue el límite del índice. Un arreglo de 5 elementos tiene los índices 0, 1,
> 2, 3 y 4, así que el último válido es `elementos - 1` y el 5 ya está fuera. Por eso la
> condición es `indice < elementos` y no `<=`; ese es el famoso error de "uno de más" (off
> by one). También cuidé que el índice no sea negativo, y lo revisé con una comparación
> normal (`indice >= 0`) para que fuera fácil de leer. En `bytes_arreglo` me fijé en el
> orden de las revisiones: primero que `elementos` no sea negativo, luego que el tipo
> exista. Un detalle fue la multiplicación: `elementos * ancho` son dos `int`, y el
> resultado se podía desbordar antes de guardarse en el `long`, así que convertí
> `elementos` a `long` antes de multiplicar. Por último, con 0 elementos el resultado es 0
> bytes, que es válido, y no lo confundí con el -1 de error.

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
Estoy implementando el cálculo de memoria y la verificación de límites estáticos de
arreglos en un compilador. Las firmas están en api_sesion18.h:
  long bytes_arreglo(const char *tipo, int elementos);
  int indice_en_rango(int indice, int elementos);
Se compila con gcc -std=c11 -Wall -Wextra -Werror, o sea que cualquier advertencia es error.

ROL: Actúa como ingeniero de software de sistemas y compiladores, con énfasis en análisis
semántico y seguridad de memoria.

ESPECIFICACIÓN: Implementa exactamente esas firmas, sin cambiarlas. bytes_arreglo devuelve
elementos por el ancho del tipo (char=1, short=2, int=4, float=4, double=8, puntero=8); un
tipo desconocido o un número negativo de elementos devuelven -1, y cero elementos pesa cero
bytes. indice_en_rango devuelve 1 si el índice puede leerse y 0 si no; el primer índice
válido es 0 y el más alto es elementos - 1, nunca elementos; los índices negativos se
rechazan sin desbordar la comparación. Debe cubrir también datos inválidos como un tipo NULL
y un número negativo de elementos en indice_en_rango.

OUTPUT: Entrégame solo el archivo .c con #include "api_sesion18.h", sin main(), con
comentarios breves y el análisis de complejidad de cada función.
```

---

## 3. Código Devuelto por el Modelo
```c
// Código devuelto por el LLM
#include "api_sesion18.h"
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

long bytes_arreglo(const char *tipo, int elementos) {
    if (elementos < 0) {
        return -1;
    }
    int a = ancho(tipo);
    if (a < 0) {
        return -1;
    }
    return (long)elementos * a;
}

int indice_en_rango(int indice, int elementos) {
    return (unsigned int)indice < (unsigned int)elementos;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* int[10], double[3], int[-4], índice 0 de 5, índice 5 de 5 e índice negativo

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

**Salida del harness (artesano e IA):**
```text
=== AUDITORIA SESION 18 - Tamano de arreglo y limites ===
Caso                               esperado:              obtenido:              resultado
[ 1] int[10]                            esperado: 40           obtenido: 40           OK
[ 2] double[3]                          esperado: 24           obtenido: 24           OK
[ 3] int[-4]                            esperado: -1           obtenido: -1           OK
[ 4] indice 0 de 5                      esperado: 1            obtenido: 1            OK
[ 5] indice 5 de 5                      esperado: 0            obtenido: 0            OK
[ 6] indice negativo                    esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion18.md
```

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA pasó los 6 casos del harness, pero omitió casos borde:
> 1. **`indice_en_rango` con un número negativo de elementos:** la IA usa el truco de
>    convertir a `unsigned`. Con `indice_en_rango(0, -1)` el -1 se vuelve 4294967295 y el
>    0 queda "en rango" (devuelve 1), aunque un arreglo con elementos negativos no puede
>    existir. El harness solo prueba elementos positivos, por eso no lo notó. Lo detecté
>    pensando qué pasa cuando también `elementos` es negativo y no solo el índice. Lo
>    solucioné con la comparación normal, `indice >= 0 && indice < elementos`, como en mi
>    versión.
> 2. **Tipo NULL:** `bytes_arreglo(NULL, 5)` pasa el puntero a `strcmp` y el programa se
>    cae. En mi versión reviso `tipo == NULL` y devuelvo -1.
> 3. **El truco de `unsigned` es difícil de leer:** funciona para el índice negativo, pero
>    quien lo lea después tiene que adivinar por qué se hace. En un proyecto de equipo
>    conviene la comparación clara.
> 4. **Desbordamiento en `long` de 32 bits:** en un sistema donde `long` mide 4 bytes (como
>    Windows) un arreglo de `double` con 400 millones de elementos da más de lo que cabe y
>    el resultado sale mal. En Colab (Linux de 64 bits) no pasa. Lo documento.
> 5. **Solo arreglos de una dimensión:** el contrato no cubre matrices como `int[3][4]`,
>    que un compilador real también tiene que dimensionar. Queda fuera de esta sesión.
> 6. **Solo se verifican límites estáticos:** esto sirve cuando el índice es un número
>    literal conocido al compilar (`a[7]`). Si el índice es una variable, solo se puede
>    comprobar al ejecutar. Lo documento.
>
> Conclusión: el harness en verde solo prueba 6 casos con datos razonables. La IA resolvió
> bien las dimensiones y el índice negativo, pero un truco corto puede esconder un error
> con entradas que el harness no manda.

---

**Firma digital (GitHub):** `henari2806-ai`
