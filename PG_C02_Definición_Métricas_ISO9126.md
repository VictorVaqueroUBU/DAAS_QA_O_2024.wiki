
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
| Tipo medida          |  X = count A                                                                  |
| Fuente de medición   |  Información obtenida por la documentación de la herramienta                  | 


| Nombre medida 3      |  Herramienta independiente o sólo accesible desde servicio on cloud |
|----------------------|--------------------------|
| Propósito            |  Indicar el tipo de hosteo de la aplicación                         |
| Método de aplicación |  Buscar la información en la documentación oficial                  |
| Medición fórmula     |  [Cloud\|Local\|Ambos]                                              |
| Interpretación       |  Relativa a necesidades. Si incluye ambas opciones, mejor           |
| Tipo escala          |  Nominal                                                            |
| Tipo medida          |  Valores nominales: [Cloud\|Local\|Ambos]                           |
| Fuente de medición   |  Documentación oficial de la herramienta                            |


| Nombre medida 4      |  Número de métricas(Lines of Code, Bugs Vulnerabilities, Code Smell, Coverage, Duplications)|
|----------------------|--------------------------|
| Propósito            |  ¿Cuantos métricas de código tiene la herramienta?|
| Método de aplicación |  Contar el número de métricas                     |
| Medición fórmula     |  X = A donde A es el número de métricas           |
| Interpretación       |  0 < X. Mejor cuando mayor sea X                  |
| Tipo escala          |  Absoluta                                         |
| Tipo medida          |  X = count A                                      |
| Fuente de medición   |  Documentación oficial y herramienta.             |


| Nombre medida 5      |  Número de características (Reliability, Security, Maintainability...) |
|----------------------|--------------------------|
| Propósito            |  Contabilizar el total de características que la aplicación puede medir|
| Método de aplicación |  Búsqueda en la documentación oficial de la herramienta y conteo       |
| Medición fórmula     |  X = A donde A es el número de características                         |
| Interpretación       |  0 < X. Mejor cuando mayor sea X                                       |
| Tipo escala          |  Absoluta                                                              |
| Tipo medida          |  X = count A                                                           |
| Fuente de medición   |  Documentación oficial y herramienta.                                  |


| Nombre medida 6      |  Configuración de reglas/issue/heurísticas de calidad|
|----------------------|--------------------------|
| Propósito            |  ¿Permite la plataforma la configuración de reglas/issue/heurísticas de calidad?  |
| Método de aplicación |  Búsqueda en la documentación oficial de la herramienta o en la propia herramienta|
| Medición fórmula     |  X = Sí, se puede configurar. X = No, no se puede configurar                      |
| Interpretación       |  [Sí\|No]                                                                         |
| Tipo escala          |  Nominal                                                                          |
| Tipo medida          |  Valores nominales: [Sí\|No]                                                      |
| Fuente de medición   |  Documentación oficial y herramienta.                                             |

| Nombre medida 7      |  Exportación de resultados (cvs/html/xml)    				         |
|----------------------|--------------------------|
| Propósito            |  ¿Permite exportación la herramienta?                            |
| Método de aplicación |  Búsqueda en la documentación oficial de la herramienta o en la propia herramienta|
| Medición fórmula     |  X = Sí, se puede exportar. X = No, no se puede exportar                          |
| Interpretación       |  [Sí\|No]                                                                         |
| Tipo escala          |  Nominal                                                                          |
| Tipo medida          |  Valores nominales: [Sí\|No]                                                      |
| Fuente de medición   |  Documentación oficial y herramienta                                              |

| Nombre medida 8      |  Número de indicadores gráficos con los que trabaja |
|----------------------|--------------------------|
| Propósito            |  ¿Cuántos indicadores gráficos ofrece la herramienta?                            |
| Método de aplicación |  Búsqueda y conteo en la documentación oficial de la herramienta o en la propia herramienta|
| Medición fórmula     |  X = A donde A es el indicadores gráficos|
| Interpretación       |  Cuantos más indicadores gráficos, mejor |
| Tipo escala          |  Absoluta                                |
| Tipo medida          |  X = count A                             |
| Fuente de medición   |  Documentación oficial y herramienta     |

| Nombre medida 9      |  ¿Analiza la deuda técnica? |
|----------------------|--------------------------|
| Propósito            |  Observar si analiza la deuda técnica   |
| Método de aplicación |  Búsqueda en la documentación oficial de la herramienta o en la propia herramienta|
| Medición fórmula     |  X = Sí, se puede exportar. X = No, no se puede exportar                          |
| Interpretación       |  [Sí\|No]                                                                         |
| Tipo escala          |  Nominal                                                                          |
| Tipo medida          |  Valores nominales: [Sí\|No]                                                      |
| Fuente de medición   |  Documentación oficial y herramienta


| Nombre medida 10      |  ¿Gestiona las revisiones manuales y falsos positivos detectados por la aplicación? |
|----------------------|--------------------------|
| Propósito            |  Observar si la herramienta revisa manuales y falsos positivos                    |
| Método de aplicación |  Búsqueda en la documentación oficial y en la propia herramienta                  |
| Medición fórmula     |  X = Sí, revisa manuales y falsos positivos. X = No, no revisa manuales ni falsos positivos                          |
| Interpretación       |  [Sí\|No]                                                                         |
| Tipo escala          |  Nominal                                                                          |
| Tipo medida          |  Valores nominales: [Sí\|No]                                                      |
| Fuente de medición   |  Documentación oficial y herramienta

| Nombre medida 11     |  ¿Qué tipo de licencia tiene la aplicación?                                       |
|----------------------|--------------------------                                                         |
| Propósito            |  Observar el tipo de licenciamiento de la aplicación                              |
| Método de aplicación |  Búsqueda en la opción de pricing de la herramienta                               |
| Medición fórmula     |  [Pago\|Gratuita\|Gratuita y de pago]                                             |
| Interpretación       |  Si la herramienta es gratuita, mejor                                             |
| Tipo escala          |  Nominal                                                                          |
| Tipo medida          |  Valores nominales: [Pago\|Gratuita\|Gratuita y de pago]                          |
| Fuente de medición   |  Apartado de princing de la herramienta