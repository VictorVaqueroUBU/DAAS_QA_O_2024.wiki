
| Nombre medida 1      |  Lenguaje de programación sobre los que trabaja  |
|----------------------|--------------------------|
| Propósito            |  Indicar con cuántos lenguajes de programación es compatible la herramienta  |
| Método de aplicación |  Buscar y contar en la doc oficial el número de lenguajes compatibles        |
| Medición fórmula     |  X = A donde A es el número de lenguajes con los que trabaja                 |
| Interpretación       |  Preferencia a más lenguajes                                                 |
| Tipo escala          |  Absoluta                                                                    |
| Tipo medida          |  X = count A                                                                 |
| Fuente de medición   |  Sitio oficial y wiki de las herramientas                                    |



| Nombre medida 2      |  Integración con repositorios de gestión de proyectos (Github, Bitbucket, GitLab)|
|----------------------|--------------------------|
| Propósito            |  ¿Cuantos repositorios de gestión de proyectos que soporta la herramienta?    |
| Método de aplicación |  Buscar y contar el número de repositorios de gestión de proyectos soportados |
| Medición fórmula     |  X = A donde A es el número de repositorios de gestión de proyectos soportados|
| Interpretación       |  0 < X. Mejor cuando mayor sea X                                              |
| Tipo escala          |  Absoluta                                                                     |
| Tipo medida          |  X = count A                                                                    |
| Fuente de medición   |  Información obtenida por la documentación de la herramienta                  | 


| Nombre medida 3      | Herramienta independiente o sólo accesible desde servicio on cloud  |
|----------------------|--------------------------|
| Propósito            | Indicar el tipo de hosteo de la aplicación                           |
| Método de aplicación | Buscar la información en la documentación oficial                    |
| Medición fórmula     | [Independiente\|Local\|Ambos]                                          |
| Interpretación       | Relativa a necesidades. Si incluye ambas opciones, mejor             |
| Tipo escala          | Nominal                                                              |
| Tipo medida          | Valores nominales: [Independiente\|Local\|Ambos]                       |
| Fuente de medición   | Documentación oficial de la herramienta                              |


| Nombre medida 4      |  Número de métricas(Lines of Code, Bugs Vulnerabilities, Code Smell, Coverage, Duplications)|
|----------------------|--------------------------|
| Propósito            | ¿Cuantos métricas de código tiene la herramienta?|
| Método de aplicación |  Contar el número de métricas                    |
| Medición fórmula     |  X = número de métricas                          |
| Interpretación       |  0 < X. Mejor cuando mayor sea X                 |
| Tipo escala          |  Absoluta                                        |
| Tipo medida          |  X = count                                       |
| Fuente de medición   |  Documentación oficial de la aplicación          |


| Nombre medida 5      | Número de características (Reliability, Security, Maintainability...)  |
|----------------------|--------------------------|
| Propósito            | Contabilizar el total de características que la aplicación puede medir |
| Método de aplicación | Búsqueda en la documentación oficial de la herramienta y conteo        |
| Medición fórmula     |  X = número de características                                         |
| Interpretación       |  0 < X. Mejor cuando mayor sea X                                       |
| Tipo escala          |  Absoluta                                                              |
| Tipo medida          |  X = count                                                             |
| Fuente de medición   |  Documentación oficial de la herramienta                               |


| Nombre medida 6      |  Configuración de reglas/issue/heurísticas de calidad|
|----------------------|--------------------------|
| Propósito            |  ¿Permite la plataforma la coniguración de reglas/issue/heurísticas de calidad? |
| Método de aplicación |  X = verdadero o falso                                                          |
| Medición fórmula     |  X = Sí, se puede configurar. X = No, no se puede configurar                    |
| Interpretación       |  [Sí\|No]                                                                        |
| Tipo escala          |  Nominal                                                                        |
| Tipo medida          |  Valores nominales: [Sí\|No]                                                     |
| Fuente de medición   |  Documentación oficial de la herramienta                                        |

| Nombre medida 7     | Exportación de resultados (cvs/html/xml)    				         |
|----------------------|--------------------------|
| Propósito            | ¿Cuántos formatos de exportación permite la herramienta?                            |
| Método de aplicación | Búsqueda y conteo en la documentación oficial de la herramienta o en la propia herramienta                         |
| Medición fórmula     | X = A donde A es el número de formatos |
| Interpretación       | Cuantos más formatos, mejor                         |
| Tipo escala          | Absoluta                        |
| Tipo medida          | X = count A                         |
| Fuente de medición   | Documentación oficial y herramienta                         |