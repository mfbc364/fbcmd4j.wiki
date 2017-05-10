Bienvenido al fbcmd4j wiki!

FBcmd4J es una aplicación de prueba para conexión como cliente de Facebook como si fuera un cliente original de Facebook. **Esta aplicación es una prueba**

Cuenta con 2 clases, la clase Main y la Clase Utils.

Main: Es la clase que contiene la entrada del programa, validaciones y llamadas a métodos de la otra clase y librerias.
Utils: Contiene los métodos con más acciones ejecutadas como post, home, etc.

Estas clases cuentan con diversos asepectos, como son validaciones de Id, clave secreta, tokens y permisos.

Los métodos de los que provee Utils son: 
getAccessToken(String, String, Properties) -> Provee acceso y obtiene el token desde el servidor remoto de Facebook con intervención del usuario.
configFB(Properties) -> Valida las configuraciones del archivo properties con el servidor.
loadProperties(String, String) -> Carga el archivo properties.
saveProperties(String, String, Properties) -> Guarda modificaciones realizadas por el método getAccessToken().
getNewsFeed(Object, Int) -> Obtiene home para cargar el newsfeed.
getWall(Object, Int) -> Obtiene posts para cargar wall (publicaciones del usuario).
printNewsFeed(Object, Int, Path) -> Exporta NewsFeed a un txt.
printWall(Object, Int, Path) -> Exporta Wall a un txt.