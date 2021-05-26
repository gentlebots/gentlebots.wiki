# Visión general

La siguiente figura muestra la vista general de nuestra arquitectura. Es una arquitectura de 4 niveles:

![](https://github.com/gentlebots/gentlebots/blob/main/wiki_figures/General.png)

1. Capa de misión. Se encarga de establecer los goals PDDL que deben conseguirse en una fase de una prueba.
2. PlanSys2
3. Acciones de PlanSys2. Cada acción tendrá una implementación, desde la que se usarán las capacidades de la capa justo inferior.
4. Capacidades: Navegación, atención, percepción, manipulación 

Debido a la naturaleza de las pruebas que vamos a abordar, nuestra aproximación en esta RoboCup será concentrarnos, sin olvidar la capa 1 (misión), en la capa 3 (Acciones). En la figura siguiente se muestra otra perspectiva de la arquitectura donde se muestran todos los componentes (en amarillo), PlanSys2 (en blanco) y el diseño de una acción de PDDL (en azul). Las acciones estarán implementadas como Behavior Trees (BT), y cada nodo BT permitirá acceder a la funcionalidad de las capacidades que implementemos.

![Arquitectura](https://github.com/gentlebots/gentlebots/blob/main/wiki_figures/Arquitectura.png)

En esta figura, la linea verde entre nodos BT será conexiones sus puertos. Las acciones de PlanSys2 que están implementadas como BTs acceden a los argumentos con los que se llamaron a través de los valores `arg1, arg2,..., argN` que están en la blackboard de este BT. El siguiente BT de ejemplo muestra como se podría implementar la acción `move` (pensemos en ejecutar `(move r2d2 kitchen bedroom)`). Sería una secuencia en la que el nodo `GetWPPose` recibe como entrada `arg3` (`bedroom`) y tiene como salida la posición métrica correspondiente a este waypoint. Esta posición lo recibe el nodo BT `Move`. Usando un nodo Parallel, se ejecutan varias cosas hasta que N nodos hijo devuelvan SUCCESS o FAILURE, como se especifica en sus parámetros. De esta manera, a la vez que se mueve, el robot scanea con la atención las posiciones cercanas. Cuando uno de los dos (`Scan` siempre devuelve RUNNING) devuelve SUCCESS, es que el robot ha llegado a su destino y la acción ha finalizado.

```
<root main_tree_to_execute = "MainTree" >
    <BehaviorTree ID="MainTree">
       <Sequence name="root_sequence">
           <GetWPPose name="get_waypoint" wp_id="${arg3} wp_pose="${wp_pose}/>
           <Parallel success_threshold=1 failure_threshold=1>
               <Move name="move" goal="${wp_pose}"/>
               <Scan mode="scan_near"/>
           </Parallel>
       </Sequence>
    </BehaviorTree>
</root>
```

Desde cualquier sitio, incluso dentro de los nodos BT también se podrá acceder al grafo que contienen la representación del mundo y las percepciones.

## Ejecución de un Behavior Tree

Durante el desarrollo de las pruebas vamos a crear los Behavior Trees correspondientes a cada acción PDDL, y los nodos BT que puedes encontrar en ellos. Al desarrollar un nodo BT debemos hacerlo lo suficientemente general para poder usarlo en diferentes Behavior Trees, o en varias partes de un mismo Behavior Tree.

Para facilitar el desarrollo de BTs y nodos BT, tenemos una herramienta [en este paquete](https://github.com/gentlebots/gb_common/tree/main/gb_behavior_tree) que ejecuta un BT sin necesidad de arrancar toda la maquinaria de PlanSys2. Sería normal que durante el desarrollo de un nodo BT, tengamos un Behavior Tree que solo ejecutara este nodo BT, por ejemplo.

La forma de ejecutar un BT es simple. Necesitamos:
1. Un fichero XML con el Behavior Tree. Ej:
```
<root main_tree_to_execute = "MainTree" >
   <BehaviorTree ID="MainTree">
     <Move name="move" goal="${arg1}"/>
     <Scan  name="scan" mode="floor_near"/>
   </BehaviorTree>
</root>
```
2. Un fichero yaml con un parámetros `plugins` con el nombre de los nodos BT que se van a usar. El nombre de los nodos BT se lo diste en el CMakeLists.txt del paquete que los contiene. Con que estén compilados en el mismo workspace, ya lo encontrará. Ejemplo:
```
bt_executor_node:
  ros__parameters:
    plugins:
      - gb_attention_track_bt_node
      - gb_attention_scan_bt_node
      - gb_navigation_move_bt_node
```
3. Como este behavior tree se supone que irá dentro de una acción, como por ejemplo `move kitchen bedroom`, es necesario que estos argumentos lleguen al BT. Esto PlanSys2 lo hace por medio de las entradas `arg0, arg1,...argN` de la blackboard. En este caso, se los vamos a pasar por la linea de comandos al ejecutar este programa.

```
fmrico@argo:~/ros/ros2/gentlebots_ws$ ros2 run gb_behavior_tree bt_executor kitchen bedroom --ros-args --params-file install/gb_behavior_tree/share/gb_behavior_tree/config/default.yaml -p "bt_xml_file:=/home/fmrico/ros/ros2/gentlebots_ws/bt_example_1.xml"
[INFO] [1621755781.384320262] [bt_executor_node]: plugin: [gb_attention_track_bt_node]
[INFO] [1621755781.385680634] [bt_executor_node]: plugin: [gb_attention_scan_bt_node]
[INFO] [1621755781.385680634] [bt_executor_node]: plugin: [gb_navigation_move_bt_node]
[INFO] [1621755781.387013942] [bt_executor_node]: set arg0 = [kitchen]
[INFO] [1621755781.387031478] [bt_executor_node]: set arg1 = [bedroom]
[INFO] [1621755781.387041866] [bt_executor_node]: bt_xml_file: [/home/fmrico/ros/ros2/gentlebots_ws/bt_example_1.xml]
```

## Componentes de la arquitectura

* [World Model](https://github.com/gentlebots/gentlebots/wiki/World-Model)
* [Atención](https://github.com/gentlebots/gentlebots/wiki/Atenci%C3%B3n)
* [Percepción](https://github.com/gentlebots/gentlebots/wiki/Percepci%C3%B3n)
* [Navegación](https://github.com/gentlebots/gentlebots/wiki/Navegaci%C3%B3n)
* [Manipulación](https://github.com/gentlebots/gentlebots/wiki/Manipulaci%C3%B3n)

## Pruebas de la RoboCup

* Clean Up
* Go get it

