# Manipulación

El objetivo de este componente es hacer que el robot manipule objetos. Realmente, no hay que implementar este componente, ya que llama a MoveIt, sino los nodos BT que lo usan.

![](https://github.com/gentlebots/gentlebots/blob/main/wiki_figures/Manipulation_BTs.png)

| **BT Node**       | **Ports**                              | **Description**                             | **Completado**| 
|---------------|:----------------------------------:|:---------------------------------------:|:--|
|Pick           |in: ${pose}<br> [geometry_msgs::msg::PointStamped] <br><br>in: ${class} <br> [string]| Coge un objeto de una determinada clase | 0%|
|Place           |in: ${pose}<br> [geometry_msgs::msg::PointStamped] | Deja el objeto que tiene agarrado en una posiciñon | 0% |
|CheckGrabbed           | |Chequea que ha cogido un objeto  | 0% (aún no está claro que lo vayamos a usar)|
