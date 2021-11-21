### Micro-optimizaciones y manejo de memoria

* Remueve código innecesario de los layouts. [Commit](https://github.com/ivan1016017/MISOAplicacionesMoviles/commit/7b50fea7b13467793b90eefe6b33b8bc5c649bd0)
* Optimiza los imports no usados. [Commit](https://github.com/ivan1016017/MISOAplicacionesMoviles/commit/7a393946b5ccde4fed16c61654686f794cfeb67a)
* Remueve constructores redundantes, variables no usadas, código no usado y otros imports no usados. [Commit](https://github.com/ivan1016017/MISOAplicacionesMoviles/commit/2f017c69e0e820d6713c903d364727925d62f201)
* Evita el sobrepintado del background. [Commit](https://github.com/ivan1016017/MISOAplicacionesMoviles/commit/bbc35bdfbd9ecdc31a240a9a649ef0e352deec75)
* Se implementa caching para las imágenes con la libreria Picasso. Esta librería hace cache usando como llave el URL de la imágen. Así también luego de hacer las pruebas de [perfilamiento](https://github.com/ivan1016017/MISOAplicacionesMoviles/wiki/Sprint-2---Resultado-pruebas-de-perfilamiento) notamos que no existen usos exesivos de CPU. Dado que los unicos picos de CPU se dan en los llamados http pensamos hacer cache de estas peticiones, pero preferimos dejarlos asi dado el bajo consumo de CPU.


### Buenas prácticas para evitar ANRs

* Se implementan corrutinas para los llamados http y se regresa al hilo principal para el pintado de los view. [Commit](https://github.com/ivan1016017/MISOAplicacionesMoviles/commit/63601e23d856e1404474238bfe323b38d5ea8a51)

