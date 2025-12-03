# 📘 Análisis de la Función: integracion

---

## 🔢 Código de la Función

```scala
def integracion(f: Double => Double, a: Double, b: Double): Double = {
  val xBarra = (a + b) / 2.0
  (b - a) * (f(a) + 4 * f(xBarra) + f(b)) / 6.0
}

<html>
<body>
<!--StartFragment--><h2 data-start="671" data-end="703">Características de la Función</h2>
<h3 data-start="705" data-end="768">1. Es una Función de Orden Superior (Higher Order Function)</h3>
<p data-start="770" data-end="837"><strong data-start="770" data-end="789">¿Qué significa?</strong><br data-start="789" data-end="792">
Una función de orden superior es aquella que:</p>
<ul data-start="839" data-end="924">
<li data-start="839" data-end="886">
<p data-start="841" data-end="886">Recibe una o más funciones como parámetros, o</p>
</li>
<li data-start="887" data-end="924">
<p data-start="889" data-end="924">Devuelve una función como resultado</p>
</li>
</ul>
<p data-start="926" data-end="1093"><strong data-start="926" data-end="946">En nuestro caso:</strong><br data-start="946" data-end="949">
La función <code data-start="960" data-end="973">integracion</code> recibe <code data-start="981" data-end="984">f</code> como parámetro, donde <code data-start="1007" data-end="1010">f</code> es una función.<br data-start="1026" data-end="1029">
Esto convierte a <code data-start="1046" data-end="1059">integracion</code> en una función de orden superior.</p>
<hr data-start="1095" data-end="1098">
<h3 data-start="1100" data-end="1132">2. Es una Función con Nombre</h3>
<ul data-start="1134" data-end="1324">
<li data-start="1134" data-end="1163">
<p data-start="1136" data-end="1163"><strong data-start="1136" data-end="1147">Nombre:</strong> <code data-start="1148" data-end="1161">integracion</code></p>
</li>
<li data-start="1164" data-end="1205">
<p data-start="1166" data-end="1205">Se declara con la palabra clave <code data-start="1198" data-end="1203">def</code></p>
</li>
<li data-start="1206" data-end="1261">
<p data-start="1208" data-end="1261">Puede ser reutilizada en cualquier parte del código</p>
</li>
<li data-start="1262" data-end="1324">
<p data-start="1264" data-end="1324">Es parte del paradigma de programación funcional declarativa</p>
</li>
</ul>
<hr data-start="1326" data-end="1329">
<h3 data-start="1331" data-end="1359">3. Parámetros que Recibe</h3>
<p data-start="1361" data-end="1392">La función recibe 3 parámetros:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Parámetro | Tipo | Descripción | Ejemplo
-- | -- | -- | --
f | Double => Double | Función a integrar | f = (x: Double) => x * x
a | Double | Límite inferior de integración | a = 3.0
b | Double | Límite superior de integración | b = 5.0

</div></div><!--EndFragment-->
</body>
</html>