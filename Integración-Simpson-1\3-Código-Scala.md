# 📘 Análisis de la Función: Integración

---

## Código de la Función

   ```scala
   def integracion(f: Double => Double, a: Double, b: Double): Double = {
      val xBarra = (a + b) / 2.0
      (b - a) * (f(a) + 4 * f(xBarra) + f(b)) / 6.0
   }

Características de la Función
1. Es una Función de Orden S