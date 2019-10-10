# Informe Laboratorio 2
### Introduccion
La experiencia realizada consistió en una introducción al uso de Arduino y programación de codigos simples. Para ello se hizo uso de codigos de ejemplo provistos por la misma plataforma, para el encendido de un LED y la lectura análoga de un Potenciometro.
## Desarrollo de actividades
La actividad se desarrollo en dos fases, la primera consiste en el ensamblado de un circuito simple LED en protoboard, utilizando los pines de Arduino en salida digital para proveer 5V, la corriente del LED debe limitarse con un resistencia adecuada.
### Circuitos LED
En primera instancia se armo el siguiente circuito:

![](https://github.com/Gaesillo/Lab-Robotica/blob/master/Laboratorio%202/Circuitos/BLINK.jpg)

Para ello se hizo uso de un LED rojo, una resistencia de 3,3 Ohm (seleccionada de forma aleatoria), los pines 8 del Arduino en modo de salida digital [pinMode(8,OUTPUT)] y el pin GND como tierra para cerrar el circuito. El circuito se armo sobre una protoboard de la siguiente manera:

![](https://github.com/Gaesillo/Lab-Robotica/blob/master/Laboratorio%202/Diagramas/Blink.png)
