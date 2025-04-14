# Proyecto
## ¿Qué hace el cliente?
* Fundación para la Innovación Agraria. www.fia.cl
* Promueven nuevas industrias en Chile y aplicación de tecnología. 
* Operan a través de fondos concursables, hacen giras nacionales.
* Tienen un portal llamado Observatorio para la Innovación Agraria y una Biblioteca Digital.
* Financia proyectos relacionados al mercado agrícola y agroindustrial.
* El cliente realizan consultoría y elaboran  boletines de innovación,reportes, panoramas(informes cientificos) y libros en el área agrícola, que son  manejados por medio de una biblioteca digital. La elaboración de estos informes es el principal foco de nuestro proyecto.
* Para la elaboración de los informes cuentan con una plataforma y donde suben los boletines
*  Los informes se elaboran y se separan en la plataforma base a distintos parámetros como el clima(templado,desértico) la temperatura (frio,lluvioso).
* Cuenta con 3 células de desarrollo de equipos de 4 personas conformadas por agrónomos forestales y/o ambientales
* Deberiamos enfocarnos en por lo menos 10 fuentes de información al inicio. 
* El almacenamiento de la información les resulta barato, lo caro es el procesamiento.
* La elaboración de un informe normalmente empieza con un oficio ministerial, que puede ser un boletín informativo o un panorama(estudio científico), estos oficios suelen hacer por periodos (meses), pero a veces pueden aparecer de forma esporádica según eventos impredecibles como inundaciones o incendios, accidentes ambientales,etc. o también por temas internos del Ministerio de Agricultura.
* Después de que se emite el oficio ocurre una fase en la que se clasifica según los distintos ejes estratégicos del proyecto y se busca cual hace el match mas apropiado, para empezar a armar el arbol de informacion.es decir armar el requerimiento, como si fuera un diagrama de clases. Despues de identificar los principales temas en los que se va a construir el boletin se filtra la busqueda en base a esos temas.
* Despues se publica en la pagina de OFIA

Realizan distintos folletos, libros, informes Realizan vigilancia agraria de alrededor de más 300 y fuentes de información.
5 Bibliotecólogos 
## Organización interna que soporta el proceso
* Boletines Estratégicos: (Plataforma Externa)
* Desarrollo Árbol(es)Tecnológico(s) y validación:
* Selección Fuentes a vigilar:
* Carga Árbol y fuentes la plataforma:
* Desarrollo de  Boletines,validación:
* Publicación de Boletines en OPIA (portal)
## Generación Panoramas:
* Estudios de Vigilancia (supervisión y validación):

## Principales funciones de la Plataforma VIGIFIA
* Administrar de forma integrada distintas fuentes de información (337 actualmente),ordenarlas,clasificarlas y actualizarlas.
* Recuperación de información textual de diferente naturaleza: normativas y legislaciones, informes sectoriales y de mercado, patentes, eventos y seminarios, publicaciones científicas, noticias comerciales, blogs, fuentes sindicadas,estudios de vigilancia y prospectiva,entre otras.
* Tecnologías avanzadas de captura, categorización, indexación y el filtrado de información diversa naturaleza
* Gestiona sus contenidos a través de un sistema jerárquico de clasificación temática compuesto de 4 niveles:Sector, Eje temático,Tópicos Etiquetas(opcional).Ver árbol Tecnológico
* Permite la navegación temática a través de los contenidos de la plataforma para un acceso directo a la información de interés y con ello la posterior generación de boletines para su difusión
* La vigilancia estratégica está focalizada en los 3 lineamientos estratégicos del FIA: 
* Gestión de recursos hídricos
* Mitigación del cambio climático
* Alimentación sostenible

## ¿Qué es lo que busca el cliente?
* Vigilancia e Inteligencia en Innovación. Nombre del proyecto Vigifia
* El sistema de inteligencia y vigilancia,VIGIFIA tiene como objetivo brindar información seleccionada y analizada sobre temas específicos en materia de tecnología , patentes, proyectos, ciencia, mercado,tendencias u otras áreas de relevancia e interés para los lineamientos ministeriales de FIA, prioridades territoriales y productivas,entre otras
* Quiere un algoritmo o forma automática, quizás con Inteligencia artificial, que permita filtrar entre las fuentes de donde obtienen la información.
* Automatización de los criterios para seleccionar las noticias, publicaciones científicas y patentes
* Nuestra solución debe ser capaz de identificar patrones de modo que pueda seleccionar las mejores noticias o las mas relevantes. Quizás puede tomar como referencia los boletines anteriores.
## Actores y usuarios
## Actores Internos
* Administrador:Unidad de Información
* Colaboradores:Equipo U3I, Información, Informática e Inteligencia Artificial.
* Ejecutivos de Innovación de la Unidad de Programas y Proyectos (agrónomos forestales, oceanógrafos y ambientales) ,UPP,
* Unidad de Desarrollo Territorial,UDT. (entrar en Fia para ver representantes regionales, levantan proyectos) 
## **Actores Externos (Énfasis aquí)**
* Usuarios:de la Información generada en Plataforma Y en el Proceso De Vigilancia(Boletines,Estudios y Panoramas)
* Profesionales de los servicios del Minagri(FIA,Inia,Ciren,Conaf,Odepa,Infor,Sag,Indap),Corfo,Min.Ciencias,Universidades,Empresas Consultoras.
## Quienes intervienen en la elaboración de los boletines y panoramas actualmente 
* Primero suele llegar un oficio por parte del Ministerio de Agricultura, en el cual se indica la temática del boletín o el panorama.
* Los informes son tanto periódicos como esporádicos. 
* Luego la Dirección Ejecutiva acota la temática del oficio ministerial a algo más concentro para que los Bibliotecólogos puedan empezar a buscar información. ejemplo: el caso de las inundaciones, que puede ser acotado a inundaciones costeras si es que el ejecutivo entiende el contexto del informe.
* Se presenta el oficio a la Reunión de los Bienes, Reunión de Jefatura. 
* Luego comienza la consulta de fuentes a distintos portales web, universidades
* Luego de que se consultan las fuentes y se elabora el informe hay un proceso de validación  por parte de la Dirección Ejecutiva para juzgar si el informe cumple con los requerimientos del oficio. 
## Requisitos funcionales de nuestro proyecto
* Tener una inteligencia artificial que detecta patrones de mercado para indicar que fuentes son de mayor interés y que filtre las mas importantes para crear los boletines y panoramas.  
* se busca la generación de un boletín. Para ello hay que entrenar el modelo de Machine Learning LLama GPO, Geminis
* se busca maximizar el provecho que se pueda obtener de los informes
* un servidor Balanceador de carga escogido por nosotros, se recomienda uno que pueda procesar mucha información. 
* Se va a trabajar con data estática, a lo mejor se requiere de OCR (Reconocimiento óptico de caracteres)
* un servidor web para la página basado en Linux virtualizado, el cliente recomendó Postgresql, también pueden ser Apache,Tomcat,NGINx. NGINX PLUS on Docker.
* Una base de datos
* 2 Procesadores de 100 GB de almacenamiento, 8 a 16 GB de RAM para cada servidor.
* Plataforma web con acceso multiplataforma
* AWS es barato el almacenamiento, pero lo costoso es el procesamiento, tambien se puede simular servidores físicos. 
* Machine learning y/o inteligencia artificial especializada en modelos agrícolas
* Ambiente de producción Linux.
* Quiere una virtualización híbrida, mitad en la nube mitad física.
* comenzar con 10 fuentes. 
* modalidad híbrida de los servidores, no dejarlo todo en la nube. 
* Se requiere que la página tenga un subsitio para generar el informe y una parte para la publicación de los informes y panoramas que este abierto al público. 
* una de las variables en la búsqueda es la ubicación.
* acotado,claro y con un producto funcional. 
* ingreso de fuentes. 
* hacer matchs correspondientes 
* usar IAs generativas.
* gpt4all. 
## Notas
* Reducir el tiempo en el que se realizan los boletines a por lo menos un mes.
* Que la selección de archivos cuando se quieren hacer los boletines sea como un “Select Anidado”?
* Asumir los requerimientos de los oficios de gobierno ya vienen acotados.
* La “ubicación” es una variable importante para filtrar las búsquedas de recursos.
* Web scrapping
* “Vigilancia e inteligencia en la innovación”. Vigifia.
* upt → representantes regionales → levantan proyectos.
* Arbol tecnologico
* Bioinsumos nutricionales
* OCR
* vigilancia = supervisar fuentes.
* machine learning,deep learning, IA.
* invernaderos 4.0.
* drones 
* algoritmo avanzado, redes




