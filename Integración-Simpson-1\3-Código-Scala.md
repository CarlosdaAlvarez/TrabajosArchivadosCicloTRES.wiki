# Análisis de la Función: integracion

---

## Código de la Función

```scala
def integracion(f: Double => Double, a: Double, b: Double): Double = {
  val xBarra = (a + b) / 2.0
  (b - a) * (f(a) + 4 * f(xBarra) + f(b)) / 6.0
}
```


---

# Características
---
## 1. Es una Función de Orden Superior (Higher Order Function)

**¿Qué significa?**  
Una función de orden superior es aquella que:

- Recibe una o más funciones como parámetros, o
- Devuelve una función como resultado

**En nuestro caso:**  
La función `integracion` recibe `f` como parámetro, donde `f` es una función.  
Esto convierte a `integracion` en una función de orden superior.

---

## 2. Es una Función con Nombre

- **Nombre:** `integracion`  
- Se declara con la palabra clave `def`  
- Puede ser reutilizada en cualquier parte del código  
- Es parte del paradigma de programación funcional declarativa  

---

## 3. Parámetros que Recibe

La función recibe 3 parámetros:

| Parámetro | Tipo           | Descripción               | Ejemplo                     |
|-----------|----------------|---------------------------|-----------------------------|
| f         | Double => Double | Función a integrar        | `f = (x: Double) => x * x` |
| a         | Double         | Límite inferior de integración | `a = 3.0`                 |
| b         | Double         | Límite superior de integración | `b = 5.0`                 |

**Detalle del parámetro f:**

- **Tipo:** `Double => Double`  
- **Significado:** Es una función que toma un Double como entrada y devuelve un Double.  
- **Ejemplo:** `f = (x: Double) => x * x` representa la función \( f(x) = x^2 \).

---

## 4. Tipo de Dato que Devuelve

- **Tipo de retorno:** Double  
- **Significado:** El resultado de la aproximación de la integral (valor numérico).  
- **Ejemplo:** Si calculamos \(\int_3^5 (-x^2 + 8x - 12) dx\), devuelve 7.333333...

---

# Funcionamiento Paso a Paso
Vamos a analizar cómo funciona la función con un ejemplo.

## Llamada de ejemplo:

```scala
val resultado = integracion(x => -x*x + 8*x - 12, 3, 5)
```

## Paso 1: Recepción de parámetros

```scala
f = x => -x*x + 8*x - 12  // La función a integrar
a = 3                      // Límite inferior
b = 5                      // Límite superior
```

---

## Paso 2: Cálculo del punto medio

```scala
val xBarra = (a + b) / 2.0
// xBarra = (3 + 5) / 2.0 = 4.0
```

---

## Paso 3: Evaluación de la función en tres puntos

```scala
f(a) = f(3) = -(3)^2 + 8*3 - 12 = 3
f(xBarra) = f(4) = -(4)^2 + 8*4 - 12 = 4
f(b) = f(5) = -(5)^2 + 8*5 - 12 = 3
```
---

## Paso 4: Aplicación de la fórmula de Simpson

```scala
(b - a) * (f(a) + 4 * f(xBarra) + f(b)) / 6.0
= (5 - 3) * (3 + 4*4 + 3) / 6.0
= 2 * 22 / 6.0
= 44 / 6.0
= 7.333333...
```

---

## Paso 5: Retorno del resultado

```scala
return 7.333333...
```

## Ventajas de este Diseño
---
## 1. Reutilización
---
La misma función integracion puede calcular la integral de cualquier función:

```scala
integracion(x => x * x, 0, 2)           // ∫₀² x²dx
integracion(x => Math.exp(x), 0, 1)     // ∫₀¹ eˣdx
integracion(x => 1/(1+x*x), 0, 1)       // ∫₀¹ 1/(1+x²)dx
```
---

## 2. Abstracción
---
No necesitamos saber los detalles de la función f, solo que recibe un Double y devuelve un Double.

---

## 3. Composición
---
Podemos crear funciones más complejas combinando otras:

```scala
val g = (x: Double) => x * x
val h = (x: Double) => 2 * x
val f = (x: Double) => g(x) + h(x)  // f(x) = x² + 2x

integracion(f, 0, 1)
```

---

## 4. Inmutabilidad
---
Todos los valores son val, lo que hace el código más seguro y predecible.

# Cálculo de Errores
Para evaluar la precisión del método, calculamos el error:

```scala
def calcularError(valorEsperado: Double, valorObtenido: Double): Double = {  
  Math.abs(valorEsperado - valorObtenido)  
}
```

### Uso
```scala
val esperado = 7.33
val obtenido = 7.333333
val error = calcularError(esperado, obtenido)
// Error: 0.003333...
```

## Conceptos de Programación Funcional Aplicados

## 1. Funciones de Orden Superior
integracion recibe una función como parámetro.

---

## 2. Inmutabilidad
Todas las variables son val (no pueden cambiar).

---

## 3. Expresiones vs Declaraciones
Todo es una expresión que devuelve un valor.

---

## 4. Sin Efectos Secundarios
La función no modifica ningún estado externo.
Solo depende de sus parámetros.
Siempre devuelve el mismo resultado para los mismos parámetros.