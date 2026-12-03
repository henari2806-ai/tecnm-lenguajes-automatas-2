# Bitácora de Requerimientos y Auditoría IA — Sesión 23
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Etiquetas y Saltos Incondicionales (Goto)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ricardo Hernández Naranjo  
**Matrícula:** 24531374  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Etiquetas únicas y saltos incondicionales (GOTO)  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo más difícil fue el orden del contador, igual que con los temporales. Primero uso el
> valor con `snprintf` y hasta después hago `(*contador)++`, así la primera etiqueta sale
> `L0` y no `L1`. Como `contador` es un puntero, el incremento lleva paréntesis; sin ellos
> se incrementaría el puntero y no el número. En `emitir_flujo` lo importante es que el GOTO
> y la marca de destino usen exactamente el mismo texto de etiqueta: `GOTO L2` y `L2:`,
> porque si difieren aunque sea por una letra el salto no llega a ningún lado. La diferencia
> entre los dos modos es solo el formato: con `es_salto` distinto de cero va `GOTO ` antes
> y con cero van dos puntos después. Para la etiqueta NULL dejé la cadena vacía poniendo
> `dst[0] = '\0'` desde antes, así no hace falta un caso especial, y usé `snprintf` en lugar
> de `sprintf` para no pasarme del tamaño del buffer. Revisé también que `dst` no sea NULL y
> que `cap` sea mayor que cero, porque un `cap` negativo convertido a `size_t` se vuelve un
> número enorme.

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
Estoy generando código intermedio para un compilador, con etiquetas únicas y saltos
incondicionales (GOTO). Las firmas están en api_sesion23.h. Se compila con
gcc -std=c11 -Wall -Wextra -Werror, o sea que cualquier advertencia es error.

ROL: Actúa como ingeniero de software de sistemas y compiladores, con énfasis en generación
de código intermedio y manejo seguro de buffers.

ESPECIFICACIÓN: Implementa exactamente estas firmas, sin cambiarlas:
  void nueva_etiqueta(char *dst, int cap, int *contador);
  void emitir_flujo(char *dst, int cap, const char *etiqueta, int es_salto);
Reglas: nueva_etiqueta escribe en dst la letra "L" seguida del valor actual del contador y
después lo incrementa (con contador 0 produce L0, con 5 produce L5 y con 10 produce L10);
emitir_flujo con es_salto distinto de cero escribe "GOTO " seguido de la etiqueta (por
ejemplo "GOTO L2") y con es_salto igual a cero escribe la marca de destino con dos puntos
(por ejemplo "L2:"); una etiqueta NULL produce cadena vacía; las funciones no imprimen,
escriben siempre en el buffer recibido; nunca escribas más de cap-1 caracteres más el '\0';
no uses malloc ni variables globales.

OUTPUT: Entrégame solo el archivo .c con #include "api_sesion23.h", sin main(), con
comentarios breves y el análisis de complejidad de cada función.
```

---

## 3. Código Devuelto por el Modelo
```c
// Código devuelto por el LLM
#include "api_sesion23.h"
#include <stdio.h>

void nueva_etiqueta(char *dst, int cap, int *contador) {
    snprintf(dst, (size_t)cap, "L%d", (*contador)++);
}

void emitir_flujo(char *dst, int cap, const char *etiqueta, int es_salto) {
    if (etiqueta == NULL) {
        dst[0] = '\0';
        return;
    }
    if (es_salto) {
        snprintf(dst, (size_t)cap, "GOTO %s", etiqueta);
    } else {
        snprintf(dst, (size_t)cap, "%s:", etiqueta);
    }
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* nueva_etiqueta con contador 0, 5 y 10, GOTO L2, marca L2: y etiqueta NULL

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Salida del harness (versión del Artesano)
```text
=== AUDITORIA SESION 23 - Etiquetas y saltos incondicionales ===
Caso                               esperado:              obtenido:              resultado
[ 1] nueva_etiqueta(L0)                 esperado: L0           obtenido: L0           OK
[ 2] nueva_etiqueta(L5)                 esperado: L5           obtenido: L5           OK
[ 3] emitir_flujo(GOTO L2)              esperado: GOTO L2      obtenido: GOTO L2      OK
[ 4] emitir_flujo(marca L2)             esperado: L2:          obtenido: L2:          OK
[ 5] emitir_flujo(NULL)                 esperado:              obtenido:              OK
[ 6] nueva_etiqueta(L10)                esperado: L10          obtenido: L10          OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion23.md
```

### Salida del harness (versión de la IA)
```text
=== AUDITORIA SESION 23 - Etiquetas y saltos incondicionales ===
Caso                               esperado:              obtenido:              resultado
[ 1] nueva_etiqueta(L0)                 esperado: L0           obtenido: L0           OK
[ 2] nueva_etiqueta(L5)                 esperado: L5           obtenido: L5           OK
[ 3] emitir_flujo(GOTO L2)              esperado: GOTO L2      obtenido: GOTO L2      OK
[ 4] emitir_flujo(marca L2)             esperado: L2:          obtenido: L2:          OK
[ 5] emitir_flujo(NULL)                 esperado:              obtenido:              OK
[ 6] nueva_etiqueta(L10)                esperado: L10          obtenido: L10          OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion23.md
```

**Memory leaks:** ninguna de las dos versiones usa malloc ni variables globales, solo
escriben en el buffer que recibe el harness, así que no hay nada que liberar.

**Nota sobre el crash:** el harness siempre manda buffers de 32 bytes, un contador válido y
etiquetas cortas, por eso la versión de la IA sale en verde. Con otros datos falla (ver el
reporte crítico).

**Complejidad:** `nueva_etiqueta` es O(1), porque solo escribe un número corto.
`emitir_flujo` es O(L) con L el largo de la etiqueta, limitado por `cap`. El espacio extra
es O(1).

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA pasó los 6 casos del harness, pero omitió casos borde:
> 1. **`dst` NULL o `cap` menor o igual a cero:** en `emitir_flujo` la IA hace
>    `dst[0] = '\0'` cuando la etiqueta es NULL sin revisar `dst` ni `cap`. Con `dst` NULL
>    se cae, y con `cap` en 0 escribe un byte en un buffer que no tiene espacio. Además
>    convierte `cap` a `size_t` sin revisarlo, y un `cap` negativo se vuelve un número
>    enorme. Lo detecté comparando qué datos valida cada función contra los que recibe.
>    Lo solucioné revisando `dst == NULL || cap <= 0` al inicio, como en mi versión.
> 2. **`contador` NULL:** `nueva_etiqueta(b, 32, NULL)` se cae al hacer `(*contador)++`. En
>    mi versión salgo sin hacer nada.
> 3. **Truncado silencioso:** si el buffer es muy corto, `snprintf` corta el texto sin
>    avisar. Con una etiqueta `L2` y un buffer de 6 bytes, el `GOTO L2` queda como
>    `GOTO ` y un salto cortado no llega a ningún lado. Es un error difícil de encontrar,
>    porque las funciones son `void` y quien las llama no se entera. Una mejora sería
>    devolver cuántos caracteres hacían falta.
> 4. **Etiqueta vacía:** una etiqueta `""` no es NULL, y la IA produce `GOTO ` (sin
>    destino) o `:` (una marca sin nombre). Las dos son inválidas. Mi versión también
>    las acepta, solo lo documento.
> 5. **Contador compartido:** las etiquetas son únicas solo si todo el programa usa el
>    mismo contador. Si dos partes del compilador llevan cada una el suyo, repiten `L0` y
>    los saltos van al lugar equivocado. Es un riesgo de diseño del contrato.
> 6. **Desbordamiento del contador:** cerca de `INT_MAX` el `++` se desborda y las
>    etiquetas dejarían de ser únicas. Es poco probable, así que solo lo documento.
>
> Conclusión: el harness en verde solo prueba 6 casos con buffers y datos razonables. La
> IA resolvió bien el orden del contador y los dos formatos, pero hay que auditar los NULL,
> el tamaño del buffer y el truncado.

---

**Firma digital (GitHub):** `henari2806-ai`
