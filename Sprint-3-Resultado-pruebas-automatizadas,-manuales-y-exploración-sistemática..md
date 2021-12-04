# Pruebas E2E con Espresso

Se recomienda ejecutar las pruebas en un emulador PIXEL XL con API 22. Esta sugerencia se hace ya que el equipo pudo identificar que ciertos bugs surgen cuando la aplicacion se corre en versiones distintas y en smartphones de marcas como Huawei. Uno de los bugs es que botones como `floatingactionbutton.FloatingActionButton` desaparecen de version a otra. Mas detalles de los bugs se pueden encontrar en el backlog de Jira [Reporte Bugs](https://ionicagile.atlassian.net/jira/software/projects/NCPRJCT/boards/2/backlog)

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




