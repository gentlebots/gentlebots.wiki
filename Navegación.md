# Navegación

El objetivo de este componente es hacer que el robot navegue. Realmente, no hay que implementar este componente, sino los nodos BT que lo usan.

![](https://github.com/gentlebots/gentlebots/blob/main/wiki_figures/Navigation_BTS.png)

| **BT Node**       | **Ports**                              | **Description**                             | **Completado**| 
|---------------|:----------------------------------:|:---------------------------------------:|:--|
|Go2Waypoint           |in: ${wp}<br> [geometry_msgs::msg::PointStamped] | Navega hasta un waypoint  | 90% <br> Sería lo que tenemos ahora en `move` |
|Go2Object           |in: ${pose}<br> [geometry_msgs::msg::PointStamped] | Navega hasta un punto, quedándose a una distancia y orientación adecuada para poder manipularlo  | 0% |
|Go2Person           |in: ${pose}<br> [geometry_msgs::msg::PointStamped]<br><br>in: ${distancia} <br> [double] |Sigue a una persona a una distancia  | 0% (aún no está claro que lo vayamos a usar)|
