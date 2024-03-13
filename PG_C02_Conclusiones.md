## Conclusiones SonarCloud

SonarCloud es una herramienta web que funciona como SaaS, es el contrapunto a la herramienta Sonarqube de la misma compañía la cual funciona en modo On-Premise. Soporta hasta 33 lenguajes de programación https://docs.sonarsource.com/sonarqube/latest/analyzing-source-code/languages/overview/ y se puede conectar con las 4 plataformas de DevOps más importantes: Github, GitLab, Bickbuck y Azure DevOps. La inclusión de un proyecto dentro de la herramienta se realiza de manera sencilla y la propia plataforma guía paso a paso sobre el proceso. Tiene una serie de lenguajes más fáciles de conectar que otros. En nuestro caso, era más sencillo integrar Java si estábamos usando Maven. Ofrece muchísimas métricas de manera sencilla y además permite una configuración ágil de las quality gates.


## Conclusiones Codebeat
Esta herramienta de tipo web no tienen un instalador para usarla localmente, luego es de tipo cloud. Soporta hasta 15 lenguajes de manera eficiente pudiendo realizar una integración tanto desde GitHub como Bitbuket y GitLab. Slack y HipChat son herramientas con las que podemos colaborar en caso de querer notificar algo y con SwiftLint podriamos validar el codigo de lenguaje Swift.

Sus metricas no son las mejores pero para cubrir las necesidades basicas da de sobra. Realiza el analisis ciclomatico, la complejidad total del repositorio, numero de lineas de codigo,...

Nos calcula una nota en funcion de la calidad de nuestro codigo desde 0 hasta 5 con su algoritmo avanzado.

Nos ofrece plugins para poder analizar los archivos de test tambien, y añadir y editar los diferentes badgets que indiquen el nivel de calidad en el README de nuestro repositorio.


## Conclusiones Codacy
Codacy es una plataforma cloud que realiza análisis estático de código para identificar problemas de calidad del código, como errores, vulnerabilidades de seguridad, code smells y duplicaciones de código, siendo compatible con más de 40 lenguajes de programación, incluyendo Java, JavaScript, Python, Ruby, PHP, Kotlin, Swift, Go…

Esta herramienta se integra con sistemas de control de versiones (VCS) como GitHub, GitLab y Bitbucket, permitiendo gestionar falsos positivos y revisiones manuales, lo que mejora la precisión del análisis y reduce la carga de trabajo asociada con la revisión de problemas no válidos. 

Tambien ofrece informes detallados sobre la calidad del código, incluyendo métricas de calidad, tendencias de código, distribución de problemas y cobertura de pruebas.

Codacy ofrece una variedad de opciones de licencia, incluidas licencias gratuitas y licencias de pago, lo que permite adaptarse a las necesidades de diferentes tipos de usuarios y organizaciones, siendo una herramienta que ayuda a los equipos de desarrollo en la mejora de la calidad del código, automatizando procesos de análisis estático y garantizando la entrega de software de calidad.

## Conclusiones Code Climate
Code Climate es una herramienta diseñada para evaluar y mejorar la calidad del código fuente en proyectos de software. Se peude destacar que Code Climate soporta 11 lenguajes de programación y ofrece integración con un repositorio, lo que nos sugiere que es capaz de trabajar con diversos proyectos y equipos de desarrollo.

La herramienta es basada en la nube (cloud), lo que indica que puede ser utilizada sin instalaciones complejas y es accesible desde diferentes dispositivos y lugares. Con 10 métricas de código, Code Climate ofrece un análisis detallado y multifacético del código, cubriendo posiblemente aspectos como la mantenibilidad, la complejidad, y otros factores clave que pueden influir en la calidad y el rendimiento del código.

Además, el análisis de la deuda técnica y la gestión de revisiones manuales y de los puntos de función (FP) muestran que Code Climate no solo se enfoca en el código en sí, sino también en los procesos de desarrollo a largo plazo, ayudando a los equipos a identificar y abordar tempranamente los problemas que podrían convertirse en obstáculos más adelante.


## Conclusión de general 
Las herramientas de análisis de código SonarCloud, Codebeat, Codacy y Code Climate ofrecen soluciones en la nube para evaluar y mejorar la calidad del código en proyectos de software. 

SonarCloud destaca por su fácil integración con múltiples lenguajes de programación y plataformas de DevOps, ofreciendo métricas detalladas y una configuración ágil de las quality gates. 

Codebeat, aunque no ofrece instalación local, soporta varios lenguajes y plataformas, proporcionando métricas básicas y una puntuación de calidad del código. 

Por otro lado, Codacy es compatible con más de 40 lenguajes, integra revisiones manuales y gestión de falsos positivos, y ofrece informes detallados sobre la calidad del código. 

Finalmente, Code Climate destaca por su enfoque en la evaluación multifacética del código, incluyendo aspectos como la mantenibilidad y la gestión de la deuda técnica, además de ofrecer análisis detallado y gestión de revisiones manuales. Estas herramientas, cada una con sus características específicas, son útiles para equipos de desarrollo en la mejora continua de la calidad del código y la eficiencia en el desarrollo de software.