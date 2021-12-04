# Pruebas E2E con Espresso

Se recomienda ejecutar las pruebas en un emulador PIXEL XL con API 22. Esta sugerencia se hace ya que el equipo pudo identificar que ciertos bugs surgen cuando la aplicacion se corre en versiones distintas y en smartphones de marcas como Huawei. Uno de los bugs es que botones como `floatingactionbutton.FloatingActionButton` desaparecen de version a otra. Mas detalles de los bugs se pueden encontrar en el backlog de Jira [Reporte Bugs](https://ionicagile.atlassian.net/jira/software/projects/NCPRJCT/boards/2/backlog) o ver el listado al final.

Resultados:
* [Link youtube pruebas E2E Espresso](https://youtu.be/3optr4qDPAk)

| HU | Nombre de prueba | Resultado |
|-----|---------|------|
|Listar albumes|AlbumsActivityTest| OK |
|Detalle album|AlbumDetailActivityTest| OK |
|Agregar trak a album|AlbumsTracksActivityTest| OK |
|Detalle de artista|ArtistDetailAcvityTest| OK |
|Listar artistas|ArtistsActivityTest| OK |
|Listar coleccionistas|CollectorActivityTest| OK |
|Detalle coleccionista|CollectorDetailActivityTest| OK |
|Crear album|CreateAlbumActivityTest| OK |

# Pruebas de exploración sistemática con TestLab
Se encontraron **0 errores** al navegar todas las vistas, cubriendo las 8 historias de usuario. 

![https://github.com/ivan1016017/MISOAplicacionesMoviles/blob/main/images/sistemica.png](https://github.com/ivan1016017/MISOAplicacionesMoviles/blob/main/images/sistemica.png)

# Pruebas manuales de aceptación.


* Video prueba manual de aceptación y regresión en dispositivo **HUAWEI Y7 - Android 7.0**: 
[https://youtu.be/Zhk6lEtf2No](https://youtu.be/Zhk6lEtf2No)

* Video prueba manual de aceptación en dispositivo **Xiaomi REDMI 9 - Android 10.0**: 
[https://youtu.be/Tq_YlXlMSCg](https://youtu.be/Tq_YlXlMSCg)

Resultados:

| Id   | Nombre                                              | Pruebas de aceptación/aceptación manuales |  Pruebas de sistema manuales |    Pruebas E2E Espresso|                                                                                          
| ---- | --------------------------------------------------- | ---------- |---------- |---------- |
| [HU01](https://ionicagile.atlassian.net/browse/NCPRJCT-102) |Consultar catálogo de álbumes |**Ok** |No aplica|
| [HU02](https://ionicagile.atlassian.net/browse/NCPRJCT-103) | Consultar la información detallada de un álbum|**Bug** |No aplica|
| [HU03](https://ionicagile.atlassian.net/browse/NCPRJCT-104) |Consultar el listado de artistas |**Ok** |No aplica|
| [HU16](https://ionicagile.atlassian.net/browse/NCPRJCT-120) |Crear view de navegación |No aplica|**Ok** |
| [HU04](https://ionicagile.atlassian.net/browse/NCPRJCT-105) |Consultar la información detallada de un artista|**Ok**|No aplica|
| [HU05](https://ionicagile.atlassian.net/browse/NCPRJCT-106) |Consultar listado de coleccionistas      |**Ok**|**Ok**|
| [HU06](https://ionicagile.atlassian.net/browse/NCPRJCT-107) |Consultar la informacion detallada de coleccionista|**Ok**|No aplica|
| [HU07](https://ionicagile.atlassian.net/browse/NCPRJCT-106) |Crear un álbum      |**Bug**|**Ok**|
| [HU08](https://ionicagile.atlassian.net/browse/NCPRJCT-107) |Asociar tracks con un album|**Bug**|**Ok**|


### Reporte de Issues
| Origen | Nuevo Issue  | Nombre                                              |
| ---- | --------------------------------------------------- | ------|
| [HU07](https://ionicagile.atlassian.net/browse/NCPRJCT-107) | [NCPRJCT-124](https://ionicagile.atlassian.net/browse/NCPRJCT-124) |Boton flotante en dispositivos Huawei y Xiaomi |
| [HU02](https://ionicagile.atlassian.net/browse/NCPRJCT-103) | [NCPRJCT-125](https://ionicagile.atlassian.net/browse/NCPRJCT-125) |No se visualiza el listado de tracks |
| [HU08](https://ionicagile.atlassian.net/browse/NCPRJCT-106) | [NCPRJCT-126](https://ionicagile.atlassian.net/browse/NCPRJCT-126) | Duplicidad al momento de crear album|



