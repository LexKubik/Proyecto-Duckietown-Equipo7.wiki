En la Semana 1 del proyecto "[Semáforos para Duckietown](https://github.com/LexKubik/Proyecto-Duckietown-Equipo7/wiki/Objetivos-y-Alcances-del-Proyecto)", asistimos a una breve capacitación de Arduino, donde hicimos los siguientes circuitos y programas:
1. Un circuito con un LED y una resistencia, con un programa que prendía y apagaba un LED, 
2. Un circuito con un LED, una resistencia y un potenciómetro, con un programa que encendía el LED si la potencia era sobre un valor, y lo apagaba si era menor.
3. Un circuito con una luz RGB, con un programa que alternaba entre la luz roja, verde y azul.

Además, evaluamos el alcance de la cámara para determinar la mejor posición del semáforo. Concluimos que debía ser al centro de la calle, un semáforo por cada lado (para cada sentido de la calle) en el mismo armazón, por sobre la altura del Duckiebot, tal que la cámara pueda detectarlo.

Adicionalmente, revisamos el código de la Capacitación 6 ([1](https://github.com/LexKubik/desafios_2022/blob/main/src/Cap6_Controller.py), [2](https://github.com/LexKubik/desafios_2022/blob/main/src/Cap6_Joy.py)), y descubrimos que el problema era que el Controller estaba detectando todo el tiempo algo (a pesar de no haber nada que detectar), por lo que el Duckiebot está todo el tiempo frenado, probablemente debido a cómo está definida la distancia antes de la detección (posiblemente es un cero). No alcanzamos a arreglar este problema.

Por otro lado, creamos este repositorio para documentar el proceso de este Proyecto.