## Tabla de contenidos
* [Instalación y configuración inicial](#instalacion)
* [Primera aplicación] (#primeraapp)


***

<a name="instalacion"/>

## Instalación y configuración inicial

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

