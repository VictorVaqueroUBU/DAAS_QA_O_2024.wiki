# 1. ¿Es objetiva la identificación de defectos mediante reglas de detección? ¿Puede la regla de detección identificar falsos positivos en las entidades de código? 

La identificación de defectos mediante reglas de detección no es completamente objetiva debido a que estas reglas están basadas en definiciones y criterios que pueden no aplicarse universalmente a todos los contextos o escenarios de programación. Aunque las reglas están diseñadas para identificar patrones que comúnmente indican problemas, pueden surgir falsos positivos. Un falso positivo ocurre cuando una regla identifica un defecto en un código que en realidad no compromete su funcionamiento ni viola las mejores prácticas de manera significativa. Por ejemplo, una regla podría señalar como defecto el uso de ciertas prácticas que en un contexto particular son aceptables o necesarias. 

 

# 2. ¿Ayudan las métricas a localizar defectos de código? 

Sí, las métricas ayudan significativamente a localizar defectos de código al proporcionar una cuantificación objetiva de aspectos específicos del código, como la complejidad ciclomática, el acoplamiento entre objetos, o la cohesión de las clases. Estas métricas pueden indicar áreas del código que son especialmente complejas o mal estructuradas, lo que a menudo se correlaciona con la presencia de defectos o áreas que requieren atención para la mejora. 

 

# 3. ¿Todos los defectos de código pueden ser localizados con métricas de código? Indica algún ejemplo de los obtenidos después de realizar la práctica. 

No todos los defectos de código pueden ser localizados con métricas de código. Algunos tipos de defectos, como los errores lógicos o problemas de diseño que dependen del contexto específico del dominio de aplicación, pueden no reflejarse claramente en las métricas. Un ejemplo obtenido en la práctica podría ser un defecto de diseño como un "God Object" (objeto que acumula demasiadas responsabilidades), que puede no tener métricas extremadamente negativas en todos los casos, pero que representa un problema serio de diseño. 

 

# 4. Respecto a la herramienta InCode, ¿qué fortalezas y debilidades identificas en su funcionalidad relacionada con la detección de defectos de código? 

Fortalezas: 

- InCode puede ser muy útil para identificar automáticamente "code smells" o malas prácticas en el código que a menudo preceden a defectos más serios. 

- Facilita la integración con entornos de desarrollo, lo que permite una revisión continua del código durante el desarrollo. 

Debilidades: 

- Dependiendo de la configuración y del catálogo de defectos, puede generar falsos positivos o pasar por alto ciertos tipos de defectos que no están bien definidos en su catálogo. 

- Su eficacia puede variar según el lenguaje de programación y el estilo de codificación. 

# 5. Respecto a la herramienta PMD, ¿qué fortalezas y debilidades identificas en su funcionalidad relacionada con la detección de defectos de código? 

Fortalezas: 

- PMD soporta una amplia gama de reglas que cubren muchos aspectos comunes de errores de codificación y puede ser personalizado para añadir reglas específicas. 

- Es ampliamente utilizado y reconocido, lo que proporciona una base comunitaria sólida para soporte y actualizaciones. 

Debilidades: 

- Al igual que con otras herramientas, puede generar alertas de falsos positivos, especialmente en configuraciones predeterminadas que no se han ajustado a las especificidades del proyecto. 

- Las reglas de PMD no cubren todos los posibles defectos de diseño, especialmente aquellos que son más abstractos o dependientes del contexto, como problemas arquitectónicos específicos. 
