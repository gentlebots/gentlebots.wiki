# Percepción

El objetivo de este componente es recopilar la información de diferentes fuentes de información (Yolact, DOPE, ...) e insertarlos en el grafo de conocimiento, **introduciéndolo en el nodo contenedor correcto**.

![](https://github.com/gentlebots/gentlebots/blob/main/wiki_figures/Percepcion_arch.png)

Los nodos BT asociados a este componente consultarán directamente el grafo:

![](https://github.com/gentlebots/gentlebots/blob/main/wiki_figures/Perception_bts.png)


| **BT Node**       | **Ports**                              | **Description**                             | **Completado**| 
|---------------|:----------------------------------:|:---------------------------------------:|:--|
|GetNearObject           |out: ${object_pose} <br> [geometry_msgs::msg::PointStamped]                | Devuelve la posición del objeto más cercano al robot  | 0% |
|GetObject          |in: ${object_id}<br> [string]<br><br>out: ${object_pose} <br> [geometry_msgs::msg::PointStamped]  | Devuelve la posición de un objeto, dado su id | 0% |
|GetPerson          |in: ${person_id}<br> [string]<br><br>out: ${object_pose} <br> [geometry_msgs::msg::PointStamped]  | Devuelve la posición de una persona, dado su id | 0% <br> no es necesario, por ahora|
