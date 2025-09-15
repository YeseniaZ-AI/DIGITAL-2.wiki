El proyecto es una grúa robótica programada en MicroPython sobre un ESP32. Utiliza dos servomotores: uno para girar la base y otro para mover el brazo. El sistema tiene tres modos:

Manual → el usuario controla los servos libremente.

Retorno automático → al presionar un botón, la grúa vuelve suavemente a su posición inicial, con aviso por LED y buzzer.

Secuencia automática → la grúa ejecuta una serie de movimientos programados, simulando una rutina de trabajo.

Los LEDs indican el modo activo, el buzzer da retroalimentación sonora y las interrupciones permiten reaccionar rápidamente a los botones sin detener el programa principal.

En conjunto, el proyecto demuestra cómo integrar sensores, actuadores y programación para controlar un sistema robótico sencillo con distintos modos de operación.