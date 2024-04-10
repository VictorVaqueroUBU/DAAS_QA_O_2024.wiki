## Conclusiones intervalos de medidas y valores anómalos del grupo 1
Para el caso de mi proyecto, estas son las conclusiones a las que he llegado en relación a los resultados de mis métricas y las ponderadas:

* Métricas de Paquete:
> Para el proyecto "Ahorcado", las métricas de paquete están dentro de los valores recomendados en términos de TLOC y NA, lo que indica un buen tamaño y estabilidad. Sin embargo, el número de clases y métodos es algo bajo, lo que podría señalar un diseño más monolítico o menos modular.

* Métricas de Clase:
> Las clases del "Ahorcado" mantienen una complejidad y acoplamiento moderado, alineados con los valores recomendados, lo que sugiere una buena calidad en el diseño de las clases. La cohesión y la herencia son bajas, lo que podría apuntar a un estilo de diseño más simple y menos jerárquico.

* Métricas de Método:
> Los métodos en el "Ahorcado" se ajustan a los valores recomendados en cuanto a complejidad y tamaño, lo que refleja una buena práctica de codificación que favorece la mantenibilidad y la legibilidad. Sin embargo, hay espacio para incrementar la complejidad si fuera necesario sin exceder los límites recomendados.


## Conclusiones intervalos de medidas y valores anómalos para Ajedrez
En mi caso, una vez halladas las medias ponderadas de los valores, que nos da una estimación de lo que se recomienda obtener, llego a las siguientes
conclusiones:
* Métricas de paquete:
> Todos los valores entran en el rango aproximado que se recomienda, a excepción de la métrica NCL que debería reducirla un poco de cara a una mejor optimización del código y la métrica TLLOC la cual ocurre lo contrario y es que debería aumentarla ligeramente.
* Métricas de clase:
> El WMC está estable por lo que el mantenimiento de las clases es sencillo. El DIT nos indica que se tiene un árbol de una profundidad moderada y el RFC que la compresión de las clases es sencillo y el numero de fallos óptimo.
* Métricas de métodos:
> Constamos de una complejidad ciclomática leve por lo que en cada método se tienen pocas rutas de control de flujo.

## Conclusiones intervalos de medidas y valores anómalos para TicTacToe
Comparando la solución del proyecto TicTacToe contra las medias ponderas obtenidas de los valores de los cuatro proyectos podemos observar, que:
* Métricas de paquete:
> Podemos observar que las métricas están más cerca de los umbrales más bajos de la media ponderada. Eso puede ser debido a que el proyecto de TicTacToe es de los más pequeños.
* Métricas de clase:
> Al comparar con las medias ponderadas, a nivel de clase podemos encontrar que el proyecto TicTacToe se encuentra encuadrado correctamente en los percentiles generados.
* Métricas de métodos:
> Al igual que las métricas de clase, al comparar con las medias ponderadas, podemos encontrar que el proyecto TicTacToe se encuentra correctamente en los rangos de los percentiles generados.

## Conclusiones intervalos de medidas y valores anómalos para SuperMarioJava
Basándonos en la relación entre los valores del proyecto SuperMarioJava, así como los valores recomendados, podemos sacar las siguientes conclusiones:
* Métricas de paquete:
> Las métricas de paquete del proyecto SuperMarioJava muestran una distribución similar en términos de número de atributos y clases en comparación con los valores recomendados. Sin embargo, el número de métodos por paquete y el total de líneas de código lógico por paquete del proyecto son significativamente mayores en comparación con los valores recomendados, lo que sugiere áreas de posible mejora en términos de tamaño y complejidad del código.
* Métricas de clase:
> Las métricas de clases del proyecto SuperMarioJava muestran una mayor variabilidad en comparación con los valores recomendados en términos de la cantidad de métodos ponderados por clase, la complejidad de las clases, el acoplamiento entre objetos y la falta de cohesión en los métodos. Los valores del proyecto están fuera del rango de los valores recomendados en varias métricas, lo que sugiere áreas de posible mejora en la estructura y diseño del código.
* Métricas de métodos:
> Las métricas de métodos del proyecto SuperMarioJava muestran una variabilidad adecuada en comparación con los valores recomendados en términos de complejidad ciclomática y tamaño de los métodos. Aunque hay una ligera discrepancia en la complejidad ciclomática, los valores del proyecto están dentro de los límites aceptables y no se consideran anómalos.

## Conclusión de general convergencia

1. ¿Convergen los estadísticos Q1 y Q3 en los diferentes proyectos seleccionados? ¿Ocurre lo mismo con la media aritmética y la mediana? 

Hay métricas como LCOM5, DIT, NOC, NA, McCC, TLLOC que, sí que se podría llegar a decir que convergen, destacando la complejidad ciclomatica de McCabe. 

El comportamiento con las medias y medianas es bastante similar. 

Al mirar el resto de las métricas de Q1 y Q3 en los diferentes proyectos, no parece haber una convergencia clara. Los rangos varían significativamente entre proyectos. 

2. ¿Es posible la evaluación automatizada de un proyecto a través de valores estadísticos de sus métricas? 

   - Sí, es posible la evaluación automatizada de un proyecto utilizando valores estadísticos de sus métricas. Estos datos pueden proporcionar herramientas de análisis estático de código, que pueden interpretarse para evaluar la calidad del código, la complejidad, y otros factores importantes de un proyecto de software. 

3. ¿Los valores de las métricas pueden depender de los tipos de software? 

   - Absolutamente, los valores de las métricas pueden variar según los tipos de software. Por ejemplo, un software de sistemas embebidos puede requerir una robustez y eficiencia que resultaría en diferentes métricas de complejidad o rendimiento en comparación con una aplicación de negocio. 

4. ¿El proceso puede influir en la calidad del producto? ¿Crees que sería interesante añadir al estudio métricas de proceso? ¿Cuáles? 

   - El proceso de desarrollo de software tiene un impacto directo en la calidad del producto final. Incorporar métricas de proceso puede ser muy valioso para comprender cómo las prácticas de desarrollo afectan el resultado. Algunas métricas de proceso relevantes podrían incluir: 

     - Tiempo de respuesta a fallos. 

     - Frecuencia de integración de código. 

     - Tiempo de ciclo desde el compromiso de código (commit) hasta la producción. 

     - Porcentaje de cobertura de pruebas automáticas. 

   - Velocidad del equipo de desarrollo (por ejemplo, puntos de historia completados por sprint). 

     - Nivel de satisfacción del equipo. 

Incluir estas métricas de proceso puede proporcionar una visión más completa de la salud del proyecto, incluyendo aspectos como la eficiencia, la eficacia y la moral del equipo de desarrollo, lo cual es tan importante como la calidad del código en la entrega de un software de alta calidad. 

Los intervalos han sido hallados en [la siguiente hoja de cálculo.](https://universidaddeburgos-my.sharepoint.com/:x:/r/personal/vvm1002_alu_ubu_es/_layouts/15/Doc.aspx?sourcedoc=%7B71691422-7cae-4c7f-a35e-f2308ef4e110%7D&action=default) 