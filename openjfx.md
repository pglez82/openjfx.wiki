## Tabla de contenidos
* [Instalación y configuración inicial](#instalacion)
* [Primera aplicación](#primeraapp)
* [Las clases Stage and Scene](#stagescene)
* [Contenedores](#contenedores)


***

<a name="instalacion"/>

## Instalación y configuración inicial
En este curso vamos a desarrollar aplicaciones utilizando OpenJFX. OpenJFX se crea a partir de JavaFX después de que Oracle (empresa que se encarga del desarrollo de Java), donase el proyecto JavaFX a la comunidad Open Source en 2011. El software que vamos a utilizar es el siguiente: OpenJDK 12 + OpenJFX 12 + Apache Netbeans 11.1 + SceneBuilder 11. Veamos para que sirve cada una de estas partes:
* **OpenJDK 12**. Este es el entorno de desarrollo de Java. Existen dos variantes principalmente, la mantenida por Oracle y la mantenida por la comunidad (OpenJDK). [Descarga](https://jdk.java.net/12/).
* **OpenJFX 12**. La librería de desarrollo de aplicaciones gráficas con la tecnología JavaFx. En versiones anteriores de Java ya venía integrada en el JDK pero en las últimas versiones se ha desacoplado y viene por separado. [Descarga](https://gluonhq.com/products/javafx/).
* **Apache NetBeans 11.1**. Entorno de desarrollo. También tiene versión de Oracle y versión de la comunidad gestionada por Apache. Utilizaremos la versión de Apache que la más nueva. [Descarga](https://netbeans.apache.org/download/nb111/nb111.html).
* **SceneBuilder 11**. Programa específico para diseñar los interfaces gráficos en JavaFX. Nos facilitará mucho la tarea para componer los interfaces sin tener que escribir mucho código. [Descarga](https://gluonhq.com/products/scene-builder/#download).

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

<a name="stagescene"/>

## Las clases Stage and Scene
Un objeto de la clase `Stage` representa una ventana en JavaFX. Como puedes ver en el ejemplo anterior, al extender de la clase Application recibimos un objeto de tipo Stage ya creado. Aún así también es posible crear uno nuevo cuando necesitemos una nueva ventana:

```java
Stage stage = new Stage();
```
Una vez creada la Stage, debemos mostrarla:
```java
stage.show();
```
También podemos definir varias propiedades interesantes:
```java
Stage stage = new Stage();
stage1.setFullScreen(true); //Ejecuta la aplicación en pantalla completa
stage.show();
```
Si ejecutasemos ese código veríamos como se nos muestra una pantalla vacía y transparente (no tiene nada dentro). Dentro de una Stage siempre tendremos que mostrar un objeto `Scene`. Puedes pensar en Stage como un escenario de un teatro y Scene como una escena dentro del escenario donde ya están todos los actores, decorado, etc.
Un objeto de tipo `Scene` siempre tiene un único elemento hijo que será un contenedor (donde posteriormente añadiremos todos los elementos gráficos). Hablaremos de los contenedores más adelante. Veamos como crear un contenedor, meterle un elemento, crear un `Scene` y asignarlo a la `Stage`:

```java
Stage stage = new Stage();
VBox vbox = new VBox(); //Contenedor principal
Label label = new Label("Prueba");
vbox.getChildren().add(label); //Añadimos la label al contenedor
Scene scene = new Scene(vbox,200,200); //Pasamos el tamaño de la escena tambień
stage.setScene(scene);
stage.show();
```

<a name="contenedores"/>

## Contenedores

En este punto vamos a ver los contenedores más habituales en JavaFX. Un contenedor es un componente que agrupa a otros componentes y los muestra en pantalla de una manera determinada. Evidentemente, un contenedor puede contener a otros contenedores para formar interfaces gráficos complejos.

### VBox y HBox
Dos de los contenedores más sencillos en JavaFX. Organizan los elementos de manera vertical y horizontal respectivamente. 

```java
VBox vbox = new VBox();
vbox.getChildren().add(new Label("Label 1"));
vbox.getChildren().add(new Label("Label 2"));
vbox.getChildren().add(new Label("Label 3"));
vbox.setSpacing(10);
```
