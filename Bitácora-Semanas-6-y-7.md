En las Semanas 6 y 7 del proyecto "Semáforos para Duckitown", terminamos de soldar las luces para los semáforos. Tuvimos que hacerlo dos veces, pues la primera vez se quemaron. Decidimos cambiar el circuito original: ahora los dos semáforos no están conectados entre sí, sino que ambos llegan directamente al Arduino. Esto se debió a que en el circuito original se alimentaban 6 luces LED con un solo pin del Arduino, lo cual no era suficiente. Con la configuración actual, cada pin alimenta 3 LEDs en paralelo, y el delay entre los dos semáforos es imperceptible.

También terminamos los cambios en el [código](https://github.com/LexKubik/Proyecto-Duckietown-Equipo7/blob/main/src/proyecto1.py) mencionados en la bitácora de la [Semana 5](https://github.com/LexKubik/Proyecto-Duckietown-Equipo7/wiki/Bit%C3%A1cora-Semana-5).

Además, terminamos de imprimir todas las piezas de los semáforos. Una vez montado y conectado el semáforo, hicimos las pruebas finales de la detención automática. No es totalmente consistente, probablemente debido al cambio de iluminación, objetos en el mismo rango de color que el semáforo, entre otros.

Finalmente, presentamos nuestro proyecto a les inversionistas, y recibimos 17k patodolares!

![20221215_144513](https://user-images.githubusercontent.com/90801009/208289866-4369da53-2577-4e03-85c2-a247fbdfddb8.jpg)
![20221214_193812](https://user-images.githubusercontent.com/90801009/208289953-cf3c2364-03c7-4e8b-972c-eb8690a93232.jpg)

