# Traducción Dirigida por Sintaxis

# Analizador Sintáctico LL(1) con AST y ETDS

**Proyecto:** Implementación de un Esquema de Traducción Dirigida por la Sintaxis (ETDS) para una Gramática Independiente del Contexto (GIC) que realiza operaciones aritméticas básicas: suma, resta, multiplicación y división.

---

## Estructura del proyecto

```
edts_calc/
├── app.py
├── edts_lexer.py
├── edts_sintactico.py
└── out/
    ├── FFP.txt
    └── ATRIBUTOS_ETDS.txt
```

- **`edts_lexer.py`** → Analizador léxico: separa la entrada en tokens (`NUMBER`, `ID`, `+`, `-`, `*`, `/`, `(`, `)`).
- **`edts_sintactico.py`** → Analizador sintáctico LL(1): construye el AST, evalúa valores, calcula FIRST/FOLLOW/PREDICT y genera la gramática de atributos con el ETDS.
- **`app.py`** → Programa principal con interfaz por consola. Permite ingresar expresiones y valores para las variables.
- **`out/`** → Carpeta donde se guardan los reportes:
  - `FFP.txt` → Conjuntos FIRST, FOLLOW y PREDICT.
  - `ATRIBUTOS_ETDS.txt` → Gramática de atributos y ETDS.

---

## Ejecución paso a paso

### Desde la terminal:

```bash
python3 app.py
```

El programa pedirá:

```
Expresión (ENTER para salir): 
Valores de variables [opcional, ej x=2,y=3]: 
Carpeta de reportes [default: out]:
```

### Ejemplo simple:

```
Expresión (ENTER para salir): y+2*2
Valores de variables [opcional, ej x=2,y=3]: y=2
Carpeta de reportes [default: out]:
```

### Salida esperada:

```
== AST ==
BinOp('+')
├── Var(y)
└── BinOp('*')
    ├── Num(2.0)
    └── Num(2.0)

== Tabla de símbolos ==
y         tipo=num valor=2.0 ocurrencias=[(1, 1)]

== Valor de la expresión ==
6.0

Reportes escritos en: /home/usuario/edts_calc/out/
 - FFP.txt
 - ATRIBUTOS_ETDS.txt
```

---

## Funcionamiento

### 1. Gramática usada (GIC)

```
E  → T E'
E' → + T E' | - T E' | ε
T  → F T'
T' → * F T' | / F T' | ε
F  → num | id | ( E )
```

- **No terminales:** `E, E', T, T', F`
- **Terminales:** `+ - * / ( ) num id`
- **Es LL(1):** sin ambigüedades, con precedencia y asociatividad correctas (`* /` antes que `+ -`, evaluación izquierda a derecha).

### 2. Tokens reconocidos

| Tipo | Ejemplo | Descripción |
|------|---------|-------------|
| `NUMBER` | 12, 3.5 | Números reales |
| `ID` | x, total | Identificadores de variables |
| `PLUS` | + | Suma |
| `MINUS` | - | Resta |
| `TIMES` | * | Multiplicación |
| `DIV` | / | División |
| `LPAREN` | ( | Paréntesis izquierdo |
| `RPAREN` | ) | Paréntesis derecho |

### 3. Tabla de símbolos

Durante el análisis, cada identificador (`ID`) se registra en la tabla de símbolos:

```
== Tabla de símbolos ==
y         tipo=num valor=2.0 ocurrencias=[(1, 1)]
```

**Campos:**
- `tipo=num` → tipo de dato (solo numérico).
- `valor` → asignado por el usuario.
- `ocurrencias` → posiciones `(línea, columna)` donde aparece en la expresión.

> **Nota:** Si no das un valor a una variable, el programa mostrará error al intentar evaluarla.

### 4. AST (Árbol de Sintaxis Abstracta)

El AST muestra la estructura jerárquica de la expresión:

```
BinOp('+')
├── Var(y)
└── BinOp('*')
    ├── Num(2.0)
    └── Num(2.0)
```

Cada nodo es:
- **`BinOp`:** operación binaria (`+ - * /`)
- **`Num`:** número
- **`Var`:** variable

Se evalúa de abajo hacia arriba aplicando las operaciones en el orden correcto.

### 5. Atributos y ETDS

**Atributos sintetizados:**
- `tipo` = `'num'`
- `val` = valor calculado del nodo

**Reglas semánticas (SDD):**

```
F → num        { F.node := Num(num.lexeme) }
F → id         { F.node := Var(id.lexeme); touch(id) }
F → ( E )      { F.node := E.node }
T → F T'       { T.node := fold(T', F.node) }
T'→ * F T'     { T'.node := Bin(prev, '*', F.node) … }
E → T E'       { E.node := fold(E', T.node) }
E'→ + T E'     { E'.node := Bin(prev, '+', T.node) … }
E'→ ε          { E'.node := prev }
```

**ETDS (Esquema de Traducción Dirigida por la Sintaxis):** Acciones embebidas que crean nodos del AST y propagan valores.

### 6. Reportes generados

**Archivo: `out/FFP.txt`**

Contiene los conjuntos `FIRST`, `FOLLOW` y `PREDICT` calculados automáticamente.

Ejemplo:

```
=== FIRST ===
FIRST(E) = {num, id, (}
FIRST(Ep) = {+, -, ε}
FIRST(T) = {num, id, (}
FIRST(Tp) = {*, /, ε}
FIRST(F) = {num, id, (}

=== FOLLOW ===
FOLLOW(E) = {$, )}
FOLLOW(Ep) = {$, )}
...
```

**Archivo: `out/ATRIBUTOS_ETDS.txt`**

Contiene la gramática de atributos y el esquema ETDS descrito.

---

## Ejemplos prácticos

| Expresión | Valores | Resultado |
|-----------|---------|-----------|
| `3+4*2-(1/5)` | — | `10.8` |
| `(x+3)*y - z/2` | `x=2,y=5,z=4` | `23.0` |
| `y+2*2` | `y=2` | `6.0` |
| `a*b+c/d` | `a=1.5,b=2,c=7,d=8` | `5.375` |

---

## Requisitos

- Python 3.x
- No requiere librerías externas adicionales

## Características principales

Analizador léxico personalizado  
Parser LL(1) predictivo  
Construcción de AST  
Evaluación de expresiones aritméticas  
Tabla de símbolos con rastreo de variables  
Cálculo automático de FIRST, FOLLOW y PREDICT  
Generación de ETDS  
Reportes detallados en archivos de texto  

---
