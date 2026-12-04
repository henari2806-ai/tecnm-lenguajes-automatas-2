# Bitácora de Requerimientos y Auditoría IA — Sesión 17
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Comprobación Semántica de Retornos y Rutas de Control  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ricardo Hernández Naranjo  
**Matrícula:** 24531374  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Diagnóstico de retornos: tipo del return y rutas de control  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo más difícil fue decidir en qué orden hacer las revisiones. El criterio dice que el
> tipo se compara ANTES que las rutas: si una función `int` devuelve un `double` y además
> le falta un return en un if, el error que se reporta debe ser el 1 (tipo incompatible) y
> no el 2. Por eso revisé el tipo primero. Otro detalle fue la dirección de la
> compatibilidad: `double` acepta `int` (se ensancha sin perder datos) pero `int` no acepta
> `double`, así que le di un número a cada tipo (char=1, int=2, float=3, double=4) y solo
> acepto si el de la expresión es menor o igual que el de la función. Con `void` tuve que
> pensar aparte: una función void solo es válida si lo que devuelve también es void, y en
> una función void no tiene sentido exigir un return en todas las rutas. Por último, usé
> -1 para datos inválidos (por ejemplo cero rutas, como pide el caso 6) y no mezclé ese
> valor con los diagnósticos 0, 1 y 2.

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
Estoy implementando la comprobación semántica de retornos de un compilador. La firma está en
api_sesion17.h:
  int diagnosticar_retorno(const char *tipo_funcion, const char *tipo_expresion,
                           int rutas_totales, int rutas_con_return);
Se compila con gcc -std=c11 -Wall -Wextra -Werror, o sea que cualquier advertencia es error.

ROL: Actúa como ingeniero de software de sistemas y compiladores, con énfasis en análisis
semántico y flujo de control.

ESPECIFICACIÓN: Implementa exactamente esa firma, sin cambiarla. Devuelve 0 si todo está
bien, 1 si el tipo devuelto es incompatible con el de la función, 2 si queda una ruta sin
retorno y -1 si los datos son inválidos (NULL, cero rutas, conteos negativos o más rutas con
return que rutas totales). Reglas: la jerarquía de tipos es char < int < float < double y
una expresión solo es compatible si su tipo es igual o más angosto que el de la función
(double acepta int, int no acepta double); una función void solo es válida cuando la
expresión devuelta también es void, y en ese caso no se exige retorno en todas las rutas;
el tipo se compara ANTES que las rutas, así que un return incompatible nunca se reporta
como ruta faltante; una ruta sin retorno solo se reporta en funciones no-void.

OUTPUT: Entrégame solo el archivo .c con #include "api_sesion17.h", sin main(), con
comentarios breves y el análisis de complejidad de la función.
```

---

## 3. Código Devuelto por el Modelo
```c
// Código devuelto por el LLM
#include "api_sesion17.h"
#include <string.h>

static int rango(const char *t) {
    if (strcmp(t, "void") == 0)   return 0;
    if (strcmp(t, "char") == 0)   return 1;
    if (strcmp(t, "int") == 0)    return 2;
    if (strcmp(t, "float") == 0)  return 3;
    if (strcmp(t, "double") == 0) return 4;
    return -1;
}

int diagnosticar_retorno(const char *tipo_funcion, const char *tipo_expresion, int rutas_totales, int rutas_con_return) {
    if (tipo_funcion == NULL || tipo_expresion == NULL || rutas_totales <= 0) {
        return -1;
    }

    int rf = rango(tipo_funcion);
    int re = rango(tipo_expresion);
    if (rf < 0 || re < 0) {
        return -1;
    }

    /* void solo acepta void */
    if (rf == 0 || re == 0) {
        return (rf == re) ? 0 : 1;
    }

    if (re > rf) {
        return 1;
    }
    if (rutas_con_return < rutas_totales) {
        return 2;
    }
    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* int con int, void que devuelve valor, ruta sin retorno, double acepta int, int no acepta double y cero rutas

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

**Salida del harness (artesano e IA):**
```text
=== AUDITORIA SESION 17 - Validacion de retornos y rutas ===
Caso                               esperado:              obtenido:              resultado
[ 1] int con int y dos rutas            esperado: 0            obtenido: 0            OK
[ 2] void devuelve valor                esperado: 1            obtenido: 1            OK
[ 3] ruta sin retorno                   esperado: 2            obtenido: 2            OK
[ 4] double acepta int                  esperado: 0            obtenido: 0            OK
[ 5] int no acepta double               esperado: 1            obtenido: 1            OK
[ 6] cero rutas de ejecucion            esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion17.md
```

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA pasó los 6 casos del harness, pero omitió casos borde:
> 1. **Conteos de rutas imposibles:** la IA no valida `rutas_con_return`. Con
>    `diagnosticar_retorno("int", "int", 2, 5)` (cinco returns en dos rutas) devuelve 0,
>    "todo bien", cuando los datos no tienen sentido. Con un conteo negativo, como
>    `(…, 2, -1)`, devuelve 2 (ruta sin retorno), que tampoco es la causa real. Lo detecté
>    pensando qué pasa con los valores que el harness nunca manda. Lo solucioné devolviendo
>    -1 cuando `rutas_con_return` es negativo o mayor que `rutas_totales`, como en mi
>    versión.
> 2. **El -1 significa varias cosas:** se usa para punteros NULL, cero rutas, conteos malos
>    y también para tipos desconocidos. Quien llama no puede distinguir un dato inválido de
>    un tipo que simplemente el compilador todavía no soporta. Lo documento, porque el
>    contrato solo define un -1.
> 3. **Tipos que faltan:** "long", "short", "unsigned" o "char *" caen en -1. Un compilador
>    real tiene muchos más tipos y reglas, por ejemplo que `char` y `short` se promueven a
>    `int`. Lo documento.
> 4. **Mayúsculas y espacios:** "Int" o "int " no coinciden con la tabla y dan -1. Es lo
>    esperado con `strcmp`, pero conviene decidir cómo tratarlos.
> 5. **Qué cuenta como "ruta":** la función recibe solo dos números. No puede saber si el
>    conteo de rutas es correcto, por ejemplo un `if` sin `else` que deja un camino abierto
>    o un ciclo infinito. Eso lo tiene que calcular el analizador antes de llamar.
> 6. **Diagnóstico único:** solo devuelve un error aunque haya dos a la vez (tipo malo y
>    ruta faltante). Por el criterio del tipo primero, el segundo se oculta hasta que se
>    corrija el primero.
>
> Conclusión: el harness en verde solo prueba 6 combinaciones válidas. La IA resolvió bien
> el orden de las revisiones y el caso de void, pero hay que auditar los conteos que no
> tienen sentido.

---

**Firma digital (GitHub):** `henari2806-ai`
