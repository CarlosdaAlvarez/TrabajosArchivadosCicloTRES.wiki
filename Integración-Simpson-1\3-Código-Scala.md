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

Funcionamiento Paso a Paso Llamada de ejemplo: scala Copiar código val resultado = integracion(x => -x*x + 8*x - 12, 3, 5) Paso 1: Recepción de parámetros scala Copiar código f = x => -x*x + 8*x - 12 // La función a integrar a = 3 // Límite inferior b = 5 // Límite superior Paso 2: Cálculo del punto medio scala Copiar código val xBarra = (a + b) / 2.0 // xBarra = (3 + 5) / 2.0 = 4.0 Paso 3: Evaluación de la función en tres puntos scala Copiar código f(a) = f(3) = -(3)^2 + 8*3 - 12 = 3 f(xBarra) = f(4) = -(4)^2 + 8*4 - 12 = 4 f(b) = f(5) = -(5)^2 + 8*5 - 12 = 3 Paso 4: Aplicación de la fórmula de Simpson markdown Copiar código (b - a) * (f(a) + 4 * f(xBarra) + f(b)) / 6.0 = (5 - 3) * (3 + 4*4 + 3) / 6.0 = 2 * 22 / 6.0 = 44 / 6.0 = 7.333333... Paso 5: Retorno del resultado scala Copiar código return 7.333333... Ventajas de este Diseño Reutilización La misma función integracion puede calcular la integral de cualquier función: scala Copiar código integracion(x => x * x, 0, 2) // ∫₀² x²dx integracion(x => Math.exp(x), 0, 1) // ∫₀¹ eˣdx integracion(x => 1/(1+x*x), 0, 1) // ∫₀¹ 1/(1+x²)dx Abstracción No necesitamos saber los detalles de la función f, solo que recibe un Double y devuelve un Double. Composición Podemos crear funciones más complejas combinando otras: scala Copiar código val g = (x: Double) => x * x val h = (x: Double) => 2 * x val f = (x: Double) => g(x) + h(x) // f(x) = x² + 2x integracion(f, 0, 1) Inmutabilidad Todos los valores son val, lo que hace el código más seguro y predecible. Cálculo de Errores scala Copiar código def calcularError(valorEsperado: Double, valorObtenido: Double): Double = { Math.abs(valorEsperado - valorObtenido) } val esperado = 7.33 val obtenido = 7.333333 val error = calcularError(esperado, obtenido) // Error: 0.003333... Conceptos de Programación Funcional Aplicados Funciones de Orden Superior integracion recibe una función como parámetro. Inmutabilidad Todas las variables son val (no pueden cambiar). Expresiones vs Declaraciones Todo es una expresión que devuelve un valor. Sin Efectos Secundarios La función no modifica ningún estado externo. Solo depende de sus parámetros. Siempre devuelve el mismo resultado para los mismos parámetros.; algo esta mal, porque desde el codigo todo el texto se hace parte del codigo cambiando la letra y colores