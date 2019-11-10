# Introducción
La automatización de pruebas es una parte muy importante del desarrollo de software. En este aspecto, JavaFX tiene una librería llamada [TestFX](https://github.com/TestFX/TestFX) que nos permite automatizar estas pruebas en el interfaz gráfico. Veamos en primer lugar como configurar la librería.

# Configuración de la librería
El primer paso sería descargar la librería. Podemos usar este [enlace](https://repo1.maven.org/maven2/org/testfx/testfx-core/4.0.16-alpha/) para descargar la última versión disponible en el momento.
Una vez obtenido el jar, debemos configurarlo como librería en nuestro entorno. Te recomiendo hacerlo como librería global para poder usarla en cualquier proyecto rápidamente. Para ello, si utilizamos idea vamos a las librerías globales y la añadimos usando Maven. Esto no quiere decir que vayamos a usar Maven en el proyecto, simplemente que vamos a descargar la librería de los repositorios de Maven. Buscaremos testfx-junit y elegiremos la ubicación doonde descargarla. Una vez la hayamos encontrado y descargado ya la tendremos como dependencia de nuestro módulo. Es importante configurarla como librería de "Test" y no "Compile" ya que esta librería no hace falta para la ejecución del programa, simplemente sirve para hacer los tests.
Por último, creamos un directorio "test" al nivel de "src" y en la configuración del proyecto lo configuramos como directorio con fuentes de test.

# La primera clase de Test
Las clases de test deben extender de `ApplicationTest`, por ejemplo:
```java
public class MainTest extends ApplicationTest
```