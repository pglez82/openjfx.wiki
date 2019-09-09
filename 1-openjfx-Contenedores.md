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
