# Bitácora de Requerimientos y Auditoría IA — Sesión 25
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Control de Flujo: Bucles While y For  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ricardo Hernández Naranjo  
**Matrícula:** 24531374  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Esqueleto TAC de while y for con etiquetas únicas  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo más difícil fue ubicar a dónde apunta cada salto. En el while, el `IFFALSE` salta a la
> etiqueta de FIN (si la condición es falsa, salgo del ciclo) y el `GOTO` del final regresa a
> la etiqueta de INICIO. Si los cruzo, el ciclo nunca termina. Cada ciclo gasta dos
> etiquetas, así que saco `ini` y `fin` de `*etiquetas` y hasta el final le sumo 2, y así el
> segundo while del harness empieza en L2. En el for, el orden importa: primero la
> inicialización (solo una vez, antes de la marca de inicio), luego la marca, el salto
> condicional, la actualización del iterador y por último el `GOTO` de regreso. Si pongo el
> `i = i + 1` después del `GOTO`, nunca se ejecuta, porque el programa ya regresó al inicio.
> Otro detalle fue el contador `n`: es un puntero, así que el incremento lleva paréntesis,
> `(*n)++`; sin ellos se mueve el puntero y no el número. Con `inicio` o `post` en NULL esa
> línea no se emite, por eso el for sin post da 5 líneas y no 6. Antes de escribir calculo
> cuántas líneas necesito y reviso que quepan en `max`, para no dejar un ciclo a medias, y
> limito el largo de la condición porque `snprintf` la cortaría y se perdería la etiqueta del
> salto.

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
Estoy generando código de tres direcciones (TAC) para los bucles while y for de un compilador.
Las firmas están en api_sesion25.h:
  void emitir_while(char lineas[][64], int max, int *n, const char *cond, int *etiquetas);
  void emitir_for(char lineas[][64], int max, int *n, const char *inicio, const char *cond,
                  const char *post, int *etiquetas);
Se compila con gcc -std=c11 -Wall -Wextra -Werror, o sea que cualquier advertencia es error.

ROL: Actúa como ingeniero de software de sistemas y compiladores, con énfasis en generación
de código intermedio y control de flujo.

ESPECIFICACIÓN: Implementa exactamente esas firmas, sin cambiarlas. Las líneas se agregan al
arreglo en la posición *n y ese contador avanza por cada línea escrita; el número de etiqueta
sale de *etiquetas. Cada ciclo consume dos etiquetas (inicio y fin) y suma 2 a *etiquetas, sin
reutilizar nombres. El while emite cuatro líneas: "L0:", "IFFALSE cond GOTO L1", "GOTO L0" y
"L1:" (la primera etiqueta es la de inicio y la segunda la de fin). El for emite, en este
orden: inicio, la marca de inicio, el salto condicional IFFALSE hacia la marca de fin, post, el
GOTO de regreso a la marca de inicio y la marca de fin; si inicio o post son NULL, esa
instrucción simplemente no se emite (por ejemplo, un for sin post escribe 5 líneas). La
actualización del iterador va antes del GOTO de regreso. Nunca escribas más de max líneas ni
más de 63 caracteres por línea, y si no caben las líneas no escribas nada a medias; ignora la
llamada si lineas, n, etiquetas o cond son NULL, si max o *n son negativos o si cond es
demasiado larga para que quepa el salto completo.

OUTPUT: Entrégame solo el archivo .c con #include "api_sesion25.h", sin main(), con
comentarios breves y el análisis de complejidad de cada función.
```

---

## 3. Código Devuelto por el Modelo
```c
// Código devuelto por el LLM
#include "api_sesion25.h"
#include <stdio.h>

void emitir_while(char lineas[][64], int max, int *n, const char *cond, int *etiquetas) {
    (void)max;
    int ini = (*etiquetas)++;
    int fin = (*etiquetas)++;

    snprintf(lineas[(*n)++], 64, "L%d:", ini);
    snprintf(lineas[(*n)++], 64, "IFFALSE %s GOTO L%d", cond, fin);
    snprintf(lineas[(*n)++], 64, "GOTO L%d", ini);
    snprintf(lineas[(*n)++], 64, "L%d:", fin);
}

void emitir_for(char lineas[][64], int max, int *n, const char *inicio, const char *cond, const char *post, int *etiquetas) {
    (void)max;
    int ini = (*etiquetas)++;
    int fin = (*etiquetas)++;

    if (inicio != NULL) {
        snprintf(lineas[(*n)++], 64, "%s", inicio);
    }
    snprintf(lineas[(*n)++], 64, "L%d:", ini);
    snprintf(lineas[(*n)++], 64, "IFFALSE %s GOTO L%d", cond, fin);
    if (post != NULL) {
        snprintf(lineas[(*n)++], 64, "%s", post);
    }
    snprintf(lineas[(*n)++], 64, "GOTO L%d", ini);
    snprintf(lineas[(*n)++], 64, "L%d:", fin);
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* while (marca de inicio y condición), dos ciclos sin colisión de etiquetas, for (inicialización y actualización) y for sin post

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Salida del harness (versión del Artesano)
```text
=== AUDITORIA SESION 25 - Esqueleto TAC de while y for ===
Caso                               esperado:              obtenido:              resultado
[ 1] while: marca de inicio             esperado: L0:          obtenido: L0:          OK
[ 2] while: condicion
     esperado: IFFALSE a < b GOTO L1
     obtenido: IFFALSE a < b GOTO L1
     -> OK
[ 3] dos ciclos sin colision            esperado: L2:          obtenido: L2:          OK
[ 4] for: inicializacion                esperado: i = 0        obtenido: i = 0        OK
[ 5] for: actualizacion                 esperado: i = i + 1    obtenido: i = i + 1    OK
[ 6] for sin post (NULL)                esperado: 5            obtenido: 5            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion25.md
```

### Salida del harness (versión de la IA)
```text
=== AUDITORIA SESION 25 - Esqueleto TAC de while y for ===
Caso                               esperado:              obtenido:              resultado
[ 1] while: marca de inicio             esperado: L0:          obtenido: L0:          OK
[ 2] while: condicion
     esperado: IFFALSE a < b GOTO L1
     obtenido: IFFALSE a < b GOTO L1
     -> OK
[ 3] dos ciclos sin colision            esperado: L2:          obtenido: L2:          OK
[ 4] for: inicializacion                esperado: i = 0        obtenido: i = 0        OK
[ 5] for: actualizacion                 esperado: i = i + 1    obtenido: i = i + 1    OK
[ 6] for sin post (NULL)                esperado: 5            obtenido: 5            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion25.md
```

**Memory leaks:** ninguna de las dos versiones usa malloc ni variables globales, solo
escriben en el arreglo de líneas que recibe el harness, así que no hay nada que liberar.

**Nota sobre el crash:** el harness siempre manda un arreglo de 16 líneas, un `n` y un `e`
válidos y condiciones cortas, por eso la versión de la IA sale en verde. Con otros datos
falla (ver el reporte crítico).

**Complejidad:** cada función escribe como máximo 6 líneas y copia unos cuantos textos
cortos, así que es O(L) con L el largo de los textos (condición, inicio y post), y O(1)
respecto al número de líneas. El espacio extra es O(1).

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA pasó los 6 casos del harness, pero omitió casos borde:
> 1. **No respeta `max`:** la IA ignora el parámetro (hasta le puso `(void)max`). Con
>    `emitir_while(l, 2, &n, "a < b", &e)` y un arreglo de solo 2 líneas, escribe las
>    líneas 2 y 3 fuera del arreglo y se pasa de su memoria. El parámetro existe justo para
>    evitarlo. El harness manda 16, por eso no lo notó. Lo detecté viendo que `max` no se usa
>    en ningún lado. Lo solucioné calculando cuántas líneas necesito y saliendo sin escribir
>    nada si no caben, como en mi versión.
> 2. **Punteros NULL:** si `n` o `etiquetas` son NULL, la IA se cae al incrementarlos, y si
>    `cond` es NULL imprime "(null)" dentro del salto, o se cae según el compilador. Yo los
>    reviso al inicio y salgo sin hacer nada.
> 3. **Condición larga:** `snprintf` corta la línea a 63 caracteres sin avisar. Con una
>    condición larga, `IFFALSE condicion GOTO L1` se corta en `...GOTO ` y el salto queda
>    sin etiqueta, o con la etiqueta equivocada. Es un error muy difícil de encontrar. Yo
>    limito la condición a 30 caracteres.
> 4. **Escritura a medias:** si el arreglo se llena a la mitad del ciclo, quedaría la marca
>    de inicio y sin la de fin, y el `GOTO` apuntaría a una etiqueta que no existe. Yo
>    compruebo todo antes de escribir la primera línea.
> 5. **No hay forma de avisar el error:** las dos funciones son `void`, así que quien las
>    llama no sabe si se emitió el ciclo o si se ignoró la llamada. Una mejora sería
>    devolver un código de error.
> 6. **El esqueleto no tiene cuerpo:** el while real tiene instrucciones entre el
>    `IFFALSE` y el `GOTO`, y estas funciones solo emiten el marco. Además `continue` en un
>    for debe saltar a la actualización y no a la marca de inicio, y `break` debe saltar a
>    la etiqueta de fin. Eso queda fuera de esta sesión.
> 7. **For sin condición:** `for(;;)` es válido en C, pero aquí `cond` NULL se toma como dato
>    inválido y no emite nada. Lo documento.
> 8. **Etiquetas compartidas:** la numeración funciona solo si todo el compilador usa el
>    mismo contador `*etiquetas`. Si otra parte lleva el suyo, se repiten `L0` y los saltos
>    van al lugar equivocado.
>
> Conclusión: el harness en verde solo prueba 6 casos con arreglos grandes y datos bien
> formados. La IA resolvió bien lo principal (los saltos, el orden del for y las etiquetas
> únicas), pero hay que auditar que respete `max`, los punteros nulos y las condiciones
> largas.

---

**Firma digital (GitHub):** `henari2806-ai`
