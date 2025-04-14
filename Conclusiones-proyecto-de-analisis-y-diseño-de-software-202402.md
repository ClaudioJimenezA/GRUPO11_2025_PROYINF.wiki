## Aspectos que lograron ser trabajado

* Una aplicación con una interfaz relativamente fácil de navegar y sencilla
* Un sistema para resumir noticias y texto para la elaboración de boletines
* Un sistema de clasificación e ingreso de fuentes de información
* Un aplicación para la clasificación de PDFs para que sea mas fácil buscar y descargarlos.

### Historias de usuario
* 1) Como miembro de la UPP, yo quiero filtrar las fuentes de información en base a uno de los ejes temáticos (cambio climático,alimentación sostenible y recursos hídricos) de VIGIFIA, para así consultar las fuentes mas relevantes para nuestros usuarios finales
* 2) Como Bibliotecologo,quiero extraer y formatear el contenido de las fuentes de información en base a plantillas predefinidas, para poder reducir el tiempo de elaboración de panoramas.

* 3) Como profesional agrícola, quiero poder acceder a boletines y panoramas de la plataforma VIGIFIA, filtrados por la ubicación geográfica,eje temático,fecha,etc; para obtener información relevante a mi área de trabajo y tomar decisiones informadas.

### Criterios de éxito

* 1) Dado un miembro de la UPP, cuando ingrese una entrada de texto e indique ciertos filtros para una búsqueda en el sistema, entonces el sistema debe mostrar las fuentes y que cumple con esos criterios de búsqueda y la ubicación (paginas web o archivos) de estas si es que existen.
* 2) Dado un Bibliotecologo/a ,cuando seleccione un tipo de plantilla (boletín o panorama) e ingreso uno o mas archivos con información(fuentes), entonces se debe generar otro archivo que utilice la información y la formatee según la plantilla de forma de modo que respete el formato de la plantilla y el resultado sea coherente, es decir se entienda lo que quiere decir.
* 3) dado un profesional agrícola usuario de la página VIGIFIA, cuando este busque algún boletín y/o panorama según algún criterio como la ubicación geográfica,eje temático, fecha,etc,entonces deben aparecer en la pagina solo aquellos archivos que cumplen que los criterios de búsqueda del usuario
## Trazabilidad

* La aplicación plantillas, que se encarga de resumir el texto de noticias y para la elaboración de boletines se relaciona con la historia de usuario Nº2, relacionada con los bibliotecologos/as 
* La aplicación gestor_pdfs, se encarga de clasificar los PDFs en etiquetas para que sea mas fácil de buscar para los usuarios externos a FIA, por lo que se asocia la historia de usuario Nº3
* Por ultimo, la aplicación buscador_fuentes, que se encarga de almacenar fuentes y clasificarlas con etiquetas, permite identificar las fuentes mas relevantes según los ejes temáticos de FIA que son la Alimentación Sostenible, los Recursos Hídricos y el Cambio Climático. Esta aplicación se asocia a la historia de usuario Nº1 sobre los miembros de la Unidad de Programas y Proyectos
### Objetivos proyecto

* generar una aplicación que sean capaz de indicar que fuentes son las de mayor interés,siguiendo patrones de mercado, antes de elaborar los boletines e informes.
* automatizar el proceso de generación de boletines y panoramas en base a plantillas generadas por el usuario.
* Integrar nuestra solución a la infraestructura del portal web de nuestro cliente por medio de un servidor, un balanceador de carga y una base de datos

### Criterios de éxito objetivos

*  Reducir los tiempos de generación de boletines y panoramas de FIA a un mes en vez de 3 meses.
* Entregar una plataforma o aplicación web estable que cumpla con los requerimientos de nuestro usuario.
* Que nuestra solución sea capaz de generar un informe o panorama en base al contenido de una fuente y que cumpla con un formato basado en plantillas según el tipo de documento que generemos.

### Resultados objetivos

* El objetivo de generar una aplicación que indique cuales fueron las mayores fuentes de interés, según patrones de mercado consideramos que esta parcialmente logrado, ya que si bien no conectamos nuestra aplicación a una fuente internet o un modelo que permita encontrar dichas fuentes, durante la elaboración de nuestro proyecto notamos que el cliente recurre a las mismas fuentes con bastante frecuencia, por lo que consideramos que un sistema que permitiera almacenar y clasificar estas fuentes, le permitiría identificar a nuestro cliente cuales son las fuentes mas importantes con las que trabaja y gestionar esta información por su cuenta.
* De forma análoga, también consideramos que la elaboración de plantillas para la creación de informes esta parcialmente logrado, ya que usando un modelo de procesamiento del lenguaje natural como Bert-large de Facebook, este sistema puede resumir lo mas importante del texto que es el cuerpo de la noticia o de cualquier texto que se le ingrese  y que sumado a otros sistemas de procesamiento de información por código, creemos que se pueden disminuir los tiempos de elaboración de informes.
* Por ultimo, lo de entregar una aplicación web estable y que se pueda integrar con el sistema del usuario, consideramos que este objetivo si se logró gracias a uso de herramientas como Django, que nos permiten cierta flexibilidad a la hora de portar nuestra solución, eso sumado a que dividimos nuestras aplicaciones en varios microservicios independientes entre si, creemos que la portabilidad es algo relativamente fácil de conseguir, quizás incluso ni siquiera sea necesario el uso de contenedores de Docker, ya que todas las dependencias corren en Linux como nos indico nuestro cliente. Por lo que podemos concluir que en mayor medida pudimos lograr los objetivos que nos propusimos a lo largo de nuestro proyecto.
### Principales puntos que influyeron en el proyecto
* Por el lado de lo influencio positivamente a nuestro proyecto, la toma de requerimientos y la elaboración de modelos e historias de usuarios facilitaron la elaboración de la parte del código cuando llegamos a la parte de desarrollar la aplicación.
* el stack tecnológico, es decir el framework Django y  Bootstrap, facilitaron nuestro trabajo en las partes mas complejas del desarrollo al poder contar con la comodidad que ofrecen las librerías de Python para ofrecer soluciones a distintos problemas del desarrollo web y el procesamiento de texto, que es lo que principalmente realiza nuestra aplicación.
* En cuanto a lo negativo, la complejidad de automatizar la elaboración de informes por medio de plantillas resulto bastante complejo debido a las limitaciones técnicas de los equipos con los que trabajamos, sufriendo de varios crasheos durante la elaboración de la misma. Es por ello que nos tuvimos que decantar por un sistema de resumenes mas limitado y directo, sin embargo, esto tuvo el añadido de que logramos elaborar una aplicación ligera y estable con tiempos de respuesta razonables.
