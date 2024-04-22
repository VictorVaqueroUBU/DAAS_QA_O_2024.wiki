En este apartado se presentan un conjunto de entidades de código con defectos identificadas. 
Para la identificación de defectos se utilizan herramientas específicas (InCode y PMD), herramientas de medición y valores umbrales (SourceMeter y RefactorIT) e inspecciones de código manual.

Por cada instancia del defecto identificada se debe crear una fila con la siguiente información:
C1: Nombre del defecto.
C2: Tipo de la entidad [subsistema|clase|método].
C3: Nombre único (cualificado) de la entidad anómala. Un mismo defecto puede involucrar varias entidades, una fila por cada una. 
C4: Rango de líneas de código donde aparece e hiperenlace al código fuente de la entidad del repositorio público  
C5: Conjunto de métricas e intervalos utilizados para su identificación si existen.
C6: Otras consultas aplicadas para la detección.

### Paquetes con defectos
|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
                         
### Clases con defectos


**Defectos dentro de clases- Medibles**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |

**Defectos dentro de clases- Complejidad innecesaria**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| God Class  | Class     |  Player     | [Toda la clase](https://github.com/ProgrammingHeroes/SuperMarioJava/blob/master/src/com/blogspot/programmingheroes/supermariojava/Player.java)         |   SIX y DIT                      |  InCode y PMD                  |
| God Class  | Class     |  Sprite.java  | [Toda la clase](https://github.com/ProgrammingHeroes/SuperMarioJava/blob/master/src/com/blogspot/programmingheroes/supermariojava/Sprite.java)| WMC=75, ATFD=58, TCC=31.127% | PMD  
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |



**Defectos dentro de clases -  Duplicación**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|Duplicated Code| método  |CoinBox.collision|[Línea 95](https://github.com/ProgrammingHeroes/SuperMarioJava/blob/master/src/com/blogspot/programmingheroes/supermariojava/CoinBox.java#L95)| |  InCode  |
|Duplicated Code| método  |Brick.collision|[Línea 96](https://github.com/ProgrammingHeroes/SuperMarioJava/blob/master/src/com/blogspot/programmingheroes/supermariojava/Brick.java#L96)| |  InCode  |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |



**Defectos dentro de clases -  Lógica condicional**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| SimplifiedTernary | Método | Sprite.setPreferredSize | [Línea 270](https://github.com/ProgrammingHeroes/SuperMarioJava/blob/master/src/com/blogspot/programmingheroes/supermariojava/Sprite.java#L270)| |  PMD       |
| SimplifyBooleanReturns | Método      | Sprite.setPreferredSize            |  [Línea 270](https://github.com/ProgrammingHeroes/SuperMarioJava/blob/master/src/com/blogspot/programmingheroes/supermariojava/Sprite.java#L270)        |    |  PMD                   |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases - Datos**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Data Class |   Clase   |    Coin     | [Toda la clase](https://github.com/ProgrammingHeroes/SuperMarioJava/blob/master/src/com/blogspot/programmingheroes/supermariojava/Coin.java)						   |   WMC, LCOM y NOA  |   InCode y PMD                 |
| Data Clump |   Clase   |ImagesEffects.paintRotatedImg | [Línea 98](https://github.com/ProgrammingHeroes/SuperMarioJava/blob/master/src/com/blogspot/programmingheroes/supermariojava/ImagesEffects.java#L98) |                 	|   InCode                       |
| Data Clump |   Clase   |ImagesEffects.paintShearImg | [Línea 88](https://github.com/ProgrammingHeroes/SuperMarioJava/blob/master/src/com/blogspot/programmingheroes/supermariojava/ImagesEffects.java#L88)   |                 	|   InCode                       |
| Data Clump |   Clase   |ImagesEffects.paintAlphaImg | [Línea 27](https://github.com/ProgrammingHeroes/SuperMarioJava/blob/master/src/com/blogspot/programmingheroes/supermariojava/ImagesEffects.java#L27)   |                 	|   InCode                       |
| Data Clump |   Clase   |ImagesEffects.paintAlphaImg (Polymorph) | [Línea 35](https://github.com/ProgrammingHeroes/SuperMarioJava/blob/master/src/com/blogspot/programmingheroes/supermariojava/ImagesEffects.java#L35) |       	|   InCode                       |
|            |           |             |          |                         |                    |


**Defectos entre clases – Herencia**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Tradition Breaker           | Clase          | Main            | [Toda la clase](https://github.com/ProgrammingHeroes/SuperMarioJava/blob/master/src/com/blogspot/programmingheroes/supermariojava/Main.java)         |  NLOC LCOM NOA NOM WMC                       |  inCode y PMD                  |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases – Responsabilidad**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|  Schizophrenic Class          |  Clase         |  Player           | [Toda la clase](https://github.com/ProgrammingHeroes/SuperMarioJava/blob/master/src/com/blogspot/programmingheroes/supermariojava/Player.java)         |                         |    inCode y PMD                |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases- Adecuación al cambio**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases- Biblioteca de clases**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |



### Métodos con defectos

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
