El World Model es un componente que se encarga de dos tareas:
* Inicializar el conocimiento sobre el estado del mundo en el grafo.
* Sincronizar el Problem Expert con el contenido del grafo.

![](https://github.com/gentlebots/gentlebots/blob/main/wiki_figures/WorldModel.png)

Para nuestros propósitos, vamos a usar las propiedades de los nodos del grafo para ver si un nodo es:
* **Contenedor**: Esto significa que un nodo puede contener a otro objeto. Si un nodo es contenedor, se debe aportar su posición `[x, y, z]` y el tamaño que ocupa `[min_x, max_x, min_y, max_y, min_z, max_z]` con respecto a esa posición.
* **Navegable**: Este nodo representa un sitio donde hay diferentes waypoints. Se debe aportar la posición de cada waypoint.

Se configura con un fichero de parámetros con este aspecto:

```
gb_world_model_node:
  ros__parameters:
    world_root: room1
    room1:
      class: room
      position: [0.0, 0.0, 1.0, 0.0, 0.0, 0.0]
      dimensions:
        x: [-10.0, 10.0]
        y: [-10.0, 10.0]
        z: [0.0, 3.0]
      is_container: True
      is_navegable: True
      contains: ["table1"]
      waypoints: ["wp1", "wp2", "wp3"]
      wp1: [1.0, 0.0, 0.0]
      wp2: [-1.0, 0.0, 0.0]
      wp3: [0.0, 0.0, 0.0]
    table1:
      class: table
      position: [2.0, 0.0, 0.5, 0.0, 0.0, 0.0]
      dimensions:
        x: [-1.0, 1.0]
        y: [-1.0, 1.0]
        z: [0.0, 0.1]
      is_container: True
      contains: ["bin1", "bin2", "bin3"]
    bin1:
      class: bin
      position: [0.2, 0.0, 0.0, 0.0, 0.0, 0.0]
      dimensions:
        x: [-0.1, 0.1]
        y: [-0.1, 0.1]
        z: [0.0, 0.1]
      is_container: True
    bin2:
      class: bin
      position: [0.4, 0.0, 0.0, 0.0, 0.0, 0.0]
      dimensions:
        x: [-0.1, 0.1]
        y: [-0.1, 0.1]
        z: [0.0, 0.1]
      is_container: True
    bin3:
      class: bin
      position: [0.6, 0.0, 0.0, 0.0, 0.0, 0.0]
      dimensions:
        x: [-0.1, 0.1]
        y: [-0.1, 0.1]
        z: [0.0, 0.1]
      is_container: True
      contains: ["can"]
    can1:
      class: can
      position: [0.0, 0.0, 0.0, 0.0, 0.0, 0.0]
```

Que se correspondería con el siguiente grafo:

![](https://github.com/gentlebots/gentlebots/blob/main/wiki_figures/WorldModel_tree.png)