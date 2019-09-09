## Tabla de contenidos
* [Instalación y configuración inicial](#instalacion)
* [Primera aplicación](#primeraapp)


***

<a name="instalacion"/>

## Instalación y configuración inicial
En este curso vamos a desarrollar aplicaciones utilizando OpenJFX. OpenJFX se crea a partir de JavaFX después de que Oracle (empresa que se encarga del desarrollo de Java), donase el proyecto JavaFX a la comunidad Open Source en 2011. El software que vamos a utilizar es el siguiente: OpenJDK 12 + OpenJFX 12 + Apache Netbeans 11.1 + SceneBuilder 11. Veamos para que sirve cada una de estas partes:
* OpenJDK 12. Este es el entorno de desarrollo de Java. Existen dos variantes principalmente, la mantenida por Oracle y la mantenida por la comunidad (OpenJDK).
* OpenJFX 12. La librería de desarrollo de aplicaciones gráficas con la tecnología JavaFx. En versiones anteriores de Java ya venía integrada en el JDK pero en las últimas versiones se ha desacoplado y viene por separado.
Apache NetBeans 11.1. Entorno de desarrollo. También tiene versión de Oracle y versión de la comunidad gestionada por Apache. Utilizaremos la versión de Apache que la más nueva.
* SceneBuilder 11. Programa específico para diseñar los interfaces gráficos en JavaFX. Nos facilitará mucho la tarea para componer los interfaces sin tener que escribir mucho código.

<a name="primeraapp"/>

## Primera aplicación
Un ejemplo de "Hola mundo" en OpenJFX podría ser el siguiente:

```java
public class App extends Application {
    @Override
    public void start(Stage stage) {
        Label label = new Label("Hola mundo");
        Scene scene = new Scene(label, 100, 100);
        stage.setScene(scene);
        stage.show();
    }
    public static void main(String[] args) {
        launch();
    }
}
```
Como puedes ver, partimos de un objeto **Stage** que controla todo lo que se muestra en la pantalla. A partir de ahí, añadimos un objeto **Scene** con todos los nodos (elementos gráficos) necesarios para nuestro interfaz. En este caso, como us un hola mundo, solo añadimos un **Label** que es el componente más básico que nos permite mostrar un texto.

