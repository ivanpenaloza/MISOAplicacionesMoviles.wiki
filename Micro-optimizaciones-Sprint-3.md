### Micro-optimizaciones y manejo de memoria
* Optimiza los imports no usados. [Commit](https://github.com/ivan1016017/MISOAplicacionesMoviles/commit/f4538eb1e8a6d788d2ce91a4769eaca26ab10298)
* Refactor de variables no usadas [Commit](https://github.com/ivan1016017/MISOAplicacionesMoviles/commit/aa90c99bddc2f43dfd46b3e213a6dc2ca9d71e6d)

### Prácticas para evitar ANRs

* Se implementan corrutinas para los llamados http y se regresa al hilo principal para el pintado del view.