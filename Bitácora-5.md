Como de costumbre la capacitación inició con la noticia semanal. Esta trató del uso de IA en vehículos para guerra como drones o un submarino capaz de detectar naves no identificadas (posibles naves enemigas). Fue un tema bastante interesante pues existe la posibilidad de que se vean impactadas vidas inocentes. Un ejemplo de esto es que una IA fuese programada para identificar y destruir tanques podría erróneamente identificar un bus como un tanque provocando muertes de inocentes. 

Luego de la conversación generada por el tema mencionado de la noticia se realizó un recuerdo de algunas áreas de matemática como coordenadas 2D y 3D y algo de álgebra lineal mencionando temas como rotaciones. A continuación se vio cómo era posible definir una aproximación de la distancia de un objeto a la cámara. Es una aproximación pues el lente de muchas cámaras, como la que estamos ocupando, distorsiona la imagen (distorsión radial positiva en nuestro caso). Para corregir lo anterior se calibran las cámaras. 

Junto con mis compañeros de equipo nos dedicamos una buena parte de los bloques a corregir el rango de HSV que habíamos definido. En el proceso notamos que no teníamos la máscara por lo que también fue necesario corregir eso en el código. Una vez logrado eso pudimos comenzar con los desafíos semanales que correspondían (en el orden correspondiente):

1. Estimar la distancia del robot al objeto destacado
2. Mejorar el detector para más tipos de objetos o colores
3. Calibrar la cámara del robot

De esos tres puntos solo alcanzamos a realizar el primero pero no hubo inconvenientes en el proceso por lo que ese punto fue bastante rápido. Sin embargo deberemos trabajar algo más rápido en las siguientes clases para lograr ponernos al corriente y no retrasarnos más. 

Además de la falta de tiempo no considero que hayamos tenido muchas dificultades. El recordatorio de conceptos matemáticos fue bastante útil para esto pues evitó que perdiéramos más tiempo por no recordar estos. Creo que los dos principales aprendizajes que obtuve fueron un mejor manejo en el espectro HSV y hacer que se estime la distancia del robot a un objeto a través de la cámara.