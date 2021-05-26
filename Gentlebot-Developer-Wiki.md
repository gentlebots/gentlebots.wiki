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
               <Scan mode="scan_near/>
           </Parallel>
       </Sequence>
    </BehaviorTree>
</root>
```

Desde cualquier sitio, incluso dentro de los nodos BT también se podrá acceder al grafo que contienen la representación del mundo y las percepciones.

## Componentes de la arquitectura

* [Atención](https://github.com/gentlebots/gentlebots/wiki/Atenci%C3%B3n)
* [World Model](https://github.com/gentlebots/gentlebots/wiki/World-Model)
* Percepción
* Navegación
* Manipulación
* Grafo de Conocimiento

## Pruebas de la RoboCup

* Clean Up
* Go get it

