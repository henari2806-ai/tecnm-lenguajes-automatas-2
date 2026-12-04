# Bitácora de Requerimientos y Auditoría IA — Sesión 26
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** TAC para Llamadas a Funciones y Retornos  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ricardo Hernández Naranjo  
**Matrícula:** 24531374  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Secuencia PARAM, CALL y RETURN para llamadas a funciones  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo más difícil fue el número que acompaña al CALL. No es "2" fijo: es la cantidad REAL de
> PARAM que se emitieron, así que cuento los argumentos que no son NULL y uso ese número.
> Así una llamada sin argumentos da `CALL p, 0` y una con uno da `CALL f, 1`. El orden también
> importa: primero van todos los PARAM, en el orden a1 y luego a2, y hasta el final el CALL,
> porque la función necesita sus argumentos ya puestos cuando se llama. Para la llamada
> anidada f(g(x)), la llamada de adentro se emite primero y deja su resultado en `_t0`; luego
> la de afuera usa `_t0` como argumento y guarda el suyo en `_t1`. Por eso no hay que reusar
> el mismo temporal para las dos. Si `resultado` es NULL el CALL no asigna (una función sin
> valor de retorno), y si el valor del RETURN es NULL se escribe solo `RETURN`. Como `n` es un
> puntero, el incremento lleva paréntesis, `(*n)++`. Antes de escribir calculo cuántas líneas
> necesito y reviso que quepan en `max` y en 63 caracteres, para no dejar un CALL cortado.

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
Estoy generando código de tres direcciones (TAC) para llamadas a funciones y retornos en un
compilador. Las firmas están en api_sesion26.h:
  int emitir_llamada(char lineas[][64], int max, int *n, const char *funcion, const char *a1,
                     const char *a2, const char *resultado);
  void emitir_return(char *dst, int cap, const char *valor);
Se compila con gcc -std=c11 -Wall -Wextra -Werror, o sea que cualquier advertencia es error.

ROL: Actúa como ingeniero de software de sistemas y compiladores, con énfasis en generación
de código intermedio y convenciones de llamada.

ESPECIFICACIÓN: Implementa exactamente esas firmas, sin cambiarlas. emitir_llamada agrega líneas
al arreglo en la posición *n y avanza ese contador: primero un "PARAM x" por cada argumento que
no sea NULL, en el orden a1 y luego a2, y al final la instrucción CALL con el formato
"res = CALL f, N", donde N es la cantidad real de PARAM emitidos; si resultado es NULL el CALL
no asigna y se escribe "CALL f, N". Devuelve cuántas líneas emitió (PARAMs más el CALL) o -1 si
hay datos inválidos. emitir_return escribe en dst "RETURN valor", o solo "RETURN" si valor es
NULL. Ejemplos: f con x e y y resultado "_t0" produce "PARAM x", "PARAM y" y
"_t0 = CALL f, 2"; p sin argumentos produce "_t0 = CALL p, 0"; el retorno de "_t0" produce
"RETURN _t0". Nunca escribas más de max líneas ni más de 63 caracteres por línea; si no caben
las líneas no escribas nada a medias; devuelve -1 si lineas, n o funcion son NULL, si max o *n
son negativos o si algún texto es demasiado largo. En emitir_return nunca escribas más de cap-1
caracteres más el '\0', y si dst es NULL o cap es menor o igual a cero no hagas nada.

OUTPUT: Entrégame solo el archivo .c con #include "api_sesion26.h", sin main(), con
comentarios breves y el análisis de complejidad de cada función.
```

---

## 3. Código Devuelto por el Modelo
```c
// Código devuelto por el LLM
#include "api_sesion26.h"
#include <stdio.h>

int emitir_llamada(char lineas[][64], int max, int *n, const char *funcion, const char *a1, const char *a2, const char *resultado) {
    (void)max;
    int params = 0;

    if (a1 != NULL) {
        snprintf(lineas[(*n)++], 64, "PARAM %s", a1);
        params++;
    }
    if (a2 != NULL) {
        snprintf(lineas[(*n)++], 64, "PARAM %s", a2);
        params++;
    }

    if (resultado != NULL) {
        snprintf(lineas[(*n)++], 64, "%s = CALL %s, %d", resultado, funcion, params);
    } else {
        snprintf(lineas[(*n)++], 64, "CALL %s, %d", funcion, params);
    }
    return params + 1;
}

void emitir_return(char *dst, int cap, const char *valor) {
    if (valor == NULL) {
        snprintf(dst, (size_t)cap, "RETURN");
    } else {
        snprintf(dst, (size_t)cap, "RETURN %s", valor);
    }
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* PARAM x y PARAM y, CALL con dos argumentos, llamada anidada f(g(x)), CALL sin argumentos y RETURN con valor

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Salida del harness (versión del Artesano)
```text
=== AUDITORIA SESION 26 - Llamadas, parametros y retorno ===
Caso                               esperado:              obtenido:              resultado
[ 1] PARAM x                            esperado: PARAM x      obtenido: PARAM x      OK
[ 2] PARAM y                            esperado: PARAM y      obtenido: PARAM y      OK
[ 3] CALL con dos argumentos
     esperado: _t0 = CALL f, 2
     obtenido: _t0 = CALL f, 2
     -> OK
[ 4] llamada anidada f(g(x))
     esperado: _t1 = CALL f, 1
     obtenido: _t1 = CALL f, 1
     -> OK
[ 5] CALL sin argumentos
     esperado: _t0 = CALL p, 0
     obtenido: _t0 = CALL p, 0
     -> OK
[ 6] RETURN con valor                   esperado: RETURN _t0   obtenido: RETURN _t0   OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion26.md
```

### Salida del harness (versión de la IA)
```text
=== AUDITORIA SESION 26 - Llamadas, parametros y retorno ===
Caso                               esperado:              obtenido:              resultado
[ 1] PARAM x                            esperado: PARAM x      obtenido: PARAM x      OK
[ 2] PARAM y                            esperado: PARAM y      obtenido: PARAM y      OK
[ 3] CALL con dos argumentos
     esperado: _t0 = CALL f, 2
     obtenido: _t0 = CALL f, 2
     -> OK
[ 4] llamada anidada f(g(x))
     esperado: _t1 = CALL f, 1
     obtenido: _t1 = CALL f, 1
     -> OK
[ 5] CALL sin argumentos
     esperado: _t0 = CALL p, 0
     obtenido: _t0 = CALL p, 0
     -> OK
[ 6] RETURN con valor                   esperado: RETURN _t0   obtenido: RETURN _t0   OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion26.md
```

**Memory leaks:** ninguna de las dos versiones usa malloc ni variables globales, solo
escriben en el arreglo de líneas y en el buffer que recibe el harness, así que no hay nada
que liberar.

**Nota sobre el crash:** el harness siempre manda un arreglo de 16 líneas, un `n` válido y
textos cortos, por eso la versión de la IA sale en verde. Con otros datos falla (ver el
reporte crítico).

**Complejidad:** `emitir_llamada` escribe como máximo 3 líneas y copia unos cuantos textos
cortos, así que es O(L) con L el largo de esos textos, y O(1) respecto al número de líneas.
`emitir_return` es O(L) con L el largo del valor. El espacio extra es O(1).

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA pasó los 6 casos del harness, pero omitió casos borde:
> 1. **No respeta `max`:** la IA ignora el parámetro (hasta le puso `(void)max`). Con
>    `emitir_llamada(l, 2, &n, "f", "x", "y", "_t0")` y un arreglo de solo 2 líneas, escribe
>    la línea del CALL fuera del arreglo. El harness manda 16, por eso no lo notó. Lo
>    detecté viendo que `max` no se usa en ningún lado. Lo solucioné calculando cuántas
>    líneas necesito y devolviendo -1 sin escribir nada si no caben, como en mi versión.
> 2. **Punteros NULL:** si `lineas`, `n` o `funcion` son NULL, la IA se cae, o imprime
>    "(null)" dentro del CALL según el compilador. En `emitir_return`, un `dst` NULL también
>    se cae. Yo los reviso al inicio.
> 3. **Líneas cortadas en silencio:** `snprintf` corta a 63 caracteres sin avisar. Un
>    `_t0 = CALL funcion_larga, 2` cortado queda como `..., ` sin el número, y el CALL
>    parece válido pero dice otra cosa. Yo calculo el largo antes de escribir.
> 4. **`RETURN` cortado:** con un buffer chico, `RETURN _t0` puede quedar como `RETU` y
>    pasar como instrucción. Yo dejo cadena vacía si no cabe completo.
> 5. **`cap` negativo en `emitir_return`:** la IA convierte `cap` a `size_t` sin revisarlo,
>    y un valor negativo se vuelve un número enorme y escribe fuera del buffer.
> 6. **Solo dos argumentos:** el contrato limita a `a1` y `a2`. Una llamada real puede
>    tener cualquier cantidad de argumentos.
> 7. **Solo se cuenta, no se valida:** si `a1` es NULL y `a2` no, se emite un solo PARAM con
>    el valor de `a2`, que se ve igual que una llamada de un argumento. El contrato dice
>    "cada argumento no NULL genera un PARAM", así que las dos versiones lo aceptan, pero
>    un compilador real lo trataría como error. Lo documento.
> 8. **Valor de retorno distinto de lo que devuelve:** `emitir_llamada` devuelve cuántas
>    líneas escribió, y el contrato no dice qué debe devolver. Fue una decisión mía.
>
> Conclusión: el harness en verde solo prueba 6 casos con arreglos grandes y datos bien
> formados. La IA resolvió bien lo principal (el orden de los PARAM, la cuenta real y los
> dos casos de RETURN), pero hay que auditar que respete `max`, los punteros nulos y las
> líneas largas.

---

**Firma digital (GitHub):** `henari2806-ai`
