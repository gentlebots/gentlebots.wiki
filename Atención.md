# Atención

La función de este componente es que el robot dirija la cámara hacia los puntos del espacio relevantes para realizar su tarea. 

El componente de atención recibe puntos de atención que organiza para generar los comandos de movimiento al cuello del robot.

![](https://github.com/gentlebots/gentlebots/blob/main/wiki_figures/Attention.png)

Los puntos son enviados usando mensajes `gb_attention_msgs::msg::AttentionPoints]`, que incluyen un tiempo de vida y el tiempo que deben estar en cada punto de atención.
```
string instance_id
builtin_interfaces/Duration lifeness
builtin_interfaces/Duration time_in_point
geometry_msgs/PointStamped[] attention_points

```

Existen los siguientes nodos BT de atención, cuya función en crear y enviar los puntos de atención al componente de la atención:

![](https://github.com/gentlebots/gentlebots/blob/main/wiki_figures/Atencion_BTs.png)

| **BT Node**       | **Ports**                              | **Description**                             | **Completado**| 
|---------------|:----------------------------------:|:---------------------------------------:|:--|
|Scan           |in: ${mode} <br> [String]                | Mueve la cabeza escaneado los alrededores del robot. <br>modos disponibles: [floor_near]  | 30% <br> Faltarían algunos modos |
|Track          |in: ${point}<br> [geometry_msgs::msg::PointStamped] | Mueve la cabeza siguiendo un punto | 100%|
