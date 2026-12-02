# Bitácora de Requerimientos y Auditoría IA — Sesión 08
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Inferencia y Promoción de Tipos  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ricardo Hernández Naranjo  
**Matrícula:** [No. de Control]  
**Track:** C  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Reglas de promoción de tipos y detección de pérdida  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo más difícil fue el caso del tipo error. Como TIPO_ERROR vale 0, es el número más
> chico del enum, y si solo comparaba rangos, promover(ERROR, INT) devolvía INT y el
> error se perdía. Por eso revisé el error ANTES de comparar y lo devolví de inmediato.
> En `hay_perdida` tuve que pensar la dirección de la regla: la pérdida ocurre cuando el
> destino es más angosto que el origen (guardar un int en un char), no al revés. Para los
> tipos error decidí devolver 1, porque no existe una conversión segura de o hacia un tipo
> inválido. Para `nombre_tipo` usé un `switch` con `default` para no devolver basura con
> valores fuera del enum.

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
Estoy haciendo la inferencia de tipos de un compilador. El enum Tipo está definido en
api_sesion08.h: TIPO_ERROR = 0, TIPO_CHAR = 1, TIPO_INT = 2, TIPO_FLOAT = 3. Se compila
con gcc -std=c11 -Wall -Wextra -Werror, o sea que cualquier advertencia es error.

ROL: Actúa como ingeniero de software de sistemas y compiladores, con énfasis en sistemas
de tipos y conversiones seguras.

ESPECIFICACIÓN: Implementa exactamente estas firmas, sin cambiarlas:
  Tipo promover(Tipo a, Tipo b);
  int hay_perdida(Tipo destino, Tipo origen);
  const char *nombre_tipo(Tipo t);
Reglas: la jerarquía es CHAR < INT < FLOAT; promover devuelve el tipo más ancho de los
dos, y si alguno es TIPO_ERROR devuelve TIPO_ERROR; hay_perdida devuelve 1 cuando el
destino es más angosto que el origen y 0 en caso contrario; nombre_tipo devuelve "char",
"int", "float" o "error".

OUTPUT: Entrégame solo el archivo .c con #include "api_sesion08.h", sin main(), con
comentarios breves y el análisis de complejidad de cada función.
```

---

## 3. Código Devuelto por el Modelo
```c
// Código devuelto por el LLM
#include "api_sesion08.h"

Tipo promover(Tipo a, Tipo b) {
    if (a == TIPO_ERROR || b == TIPO_ERROR) {
        return TIPO_ERROR;
    }
    return (a >= b) ? a : b;
}

int hay_perdida(Tipo destino, Tipo origen) {
    return destino < origen;
}

const char *nombre_tipo(Tipo t) {
    switch (t) {
        case TIPO_CHAR:  return "char";
        case TIPO_INT:   return "int";
        case TIPO_FLOAT: return "float";
        case TIPO_ERROR: return "error";
    }
    return "desconocido";
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Promoción entre tipos, centinela ERROR y detección de pérdida

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

**Salida del harness (artesano e IA):**
```
=== AUDITORIA SESION 08 - Reglas de promocion y perdida ===
Caso                               esperado:              obtenido:              resultado
[ 1] promover(CHAR,INT)                 esperado: int          obtenido: int          OK
[ 2] promover(INT,FLOAT)                esperado: float        obtenido: float        OK
[ 3] promover(FLOAT,FLOAT)              esperado: float        obtenido: float        OK
[ 4] promover(ERROR,INT)                esperado: error        obtenido: error        OK
[ 5] hay_perdida(CHAR,INT)              esperado: 1            obtenido: 1            OK
[ 6] hay_perdida(INT,CHAR)              esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion08.md
```
**Complejidad:** las tres funciones son O(1) en tiempo y espacio. Solo hacen unas
comparaciones, sin ciclos, recursión ni memoria dinámica, por eso no hay fugas ni
accesos fuera de límites.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA pasó los 6 casos del harness, pero omitió casos borde:
> 1. **`hay_perdida` con TIPO_ERROR:** la IA solo compara `destino < origen`. Con
>    `hay_perdida(INT, ERROR)` da 0 ("no hay pérdida"), porque 2 no es menor que 0. Esto
>    deja pasar en silencio una conversión desde un tipo inválido. Lo detecté probando a
>    mano ese caso. Lo solucioné revisando primero si alguno es TIPO_ERROR y devolviendo 1,
>    como en mi versión.
> 2. **Valores fuera del enum en `promover`:** si llega un valor inválido, por ejemplo
>    `promover((Tipo)7, TIPO_INT)`, la IA devuelve 7 como si fuera un tipo válido, y el
>    error se propaga por el resto de la compilación sin avisar. Habría que validar que
>    ambos tipos estén entre 1 y 3.
> 3. **Dependencia del orden numérico del enum:** todo se basa en comparar los números
>    del enum. Si alguien reordena el header o agrega un tipo nuevo (por ejemplo
>    TIPO_DOUBLE), las reglas se rompen sin ninguna advertencia. Es mejor una tabla de
>    rangos explícita.
> 4. **Pérdida de precisión de int a float (no lo corregí, solo lo documento):**
>    `hay_perdida(FLOAT, INT)` da 0 por la regla del contrato, pero un int grande (más de
>    2^24) sí pierde precisión al volverse float. Un compilador real debería avisar.
>
> Conclusión: el harness en verde solo comprueba 6 casos con tipos válidos. La IA hizo
> bien la jerarquía principal, pero hay que auditar qué pasa con el tipo error y con
> entradas fuera del enum.
