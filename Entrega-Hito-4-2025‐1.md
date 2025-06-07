## Identificación de _Concerns_
En base al trabajo realizado hasta el hito N°3, logramos identificar los siguientes _concerns_ en base a lo que nuestro cliente solicito en las historias usuario y que podrían estar afectando la calidad de nuestro proyecto y las decisiones de arquitectura:
* **_concern_ N°1:** "Como colaborador quiero facilitar la colaboración en la creación de boletines mediante una edición simultánea controlada,
Para que varios integrantes del equipo puedan contribuir sin generar conflictos o pérdida de información"
* **_concern_ N°2:** "Como colaborador Quiero crear y personalizar el contenido del boletín desde una interfaz visual para que se facilite su diseño sin necesidad de conocimientos técnicos"
* **_concern_ N°3:** "Como colaborador quiero insertar visualizaciones de datos y adaptar el contenido a distintos idiomas
Para que se mejore la comprensión del boletín y se facilite su publicación en diferentes contextos.
<br><br>Esos son los principales _concerns_ de nuestro cliente que identificamos en base a las historias de usuarios que trabajamos en nuestro proyecto.
## Impacto en los atributos de calidad
* **Rendimiento (Perfomance):** Este atributo se ve afectado por el _concern_ N°1, ya que como no sabemos si es posible tener a mas de un colaborador a la vez ni hasta cuantos colaboradores van a trabajar en simultaneo en nuestra aplicación, el rendimiento de esta se podría ver afectado si es que hay muchas personas conectadas al mismo tiempo.
* **Usabilidad:** Este atributo se ve afectado por el corcern N°2, ya que al querer tener un editor visual dentro de la aplicación, tuvimos que buscar aquellos que fueran compatibles con nuestro framework, tal fue el caso de _tinymce_, que fue el _framework_ mas accesible y que nos permitió implementar las funcionalidades solicitadas por el cliente, pero algunas funciones están restringidas a versiones premium, por lo que si bien hemos podido superar estas deficiencias, la interfaz no sea la más sencilla y/o intuitiva de operar, por lo que la usabilidad se ven afectada por esta decisión de diseño.
* **Mantenibilidad:** La mantenibilidad se ve afectada por el _corcern_ de adaptar el contenido a distintos idiomas, ya que si no tenemos una forma de manejar la traducción de forma automática, que es nuestro caso actualmente, implicaría que para idioma que soporte de nuestra aplicación tendremos que hacer cambios cada que le hagamos mantenimiento, lo que también afecta la escalabilidad de nuestro proyecto si es que queremos seguir incorporaron soporte a más idiomas.

## Impacto en las decisiones en la arquitectura
El estilo de arquitectura que mejor define nuestro proyecto es la arquitectura de microservicios, ya que cada componente de esta son pequeños servicios desplegados en forma independiente. Nuestra arquitectura tambien se puede ver afectada por nuestros concerns sobretodo por el rendimiento, ya que al desplegar estos servicios, dependiendo de como se gestionen los recursos de software y como funcione nuestro código si es que varios usuarios trabajan en simultaneo existe la posibilidad de que el rendimiento se vea afectado, otro factor es la usabilidad, ya que si bien es más comodo tener las funciones separadas en distintas partes, dependiendo del flujo de trabajo de nuestro cliente, puede que acceder a ciertas partes tome más clicks de los necesarios para llegar a todos los servicios que se quieren usar dentro de un dia, por lo que puede que esto afecte en la comodidad a la hora de usar nuestra aplicación.
## Como nuestra aplicación y nuestras decisiones de diseño abordan los _concerns_
Vamos a analizar para cada _concern_ de forma independiente:
* **_concern_ N°1:** Este concern no lo abordamos completamente, ya que por un lado tenemos nuestro editor visual implementado y un sistema para manejar borradores de boletines que nos podría ayudar a evitar la perdida de información, pero no hemos testeado la que dos o más usuarios editen en simultaneo. Los cambios que podríamos hacer por la parte de evitar la perdida de información es implementar un sistema que permita volver a una versión anterior al boletín antes de que se perdiera la información, como un respaldo y por el lado de la edición en simultaneo ver si existen medios para testear esto y si no tendríamos que dejar este concern incompleto.

** Cambios:
* Añadir un modelo 'Version' que guarde las versiones de cada X cambios o cada cierto tiempo.
* Usar una API para listar y restaurar versiones.
* Incorporar un control de conflictos, por ejemplo un campo que sea _version-number_ en el boletin y comprobacion al guardar
* Mostrar en la interfaz de usuario un menu desplegable "Historial" con un boton de restaurar que llame a la API, donde solo un admin podria hacerlo.
* Guardar estas versiones de manera remota, para su respaldo y no de manera local.

* **_concern_ N°2:** Este concern si lo hemos abordado en nuestras historias de usuario y en el código trabajado. Lo que podriamos mejorar es la usabilidad, buscando que pasos en la elaboración de boletines se pueden simplificar en nuestro editor, como por ejemplo, elegir dentro una lista de plantillas siempre que se cree un nuevo boletín en vez de tener la opción en dos vistas.

** Cambios:
* Al momento de crear un boletín se tendría que elegir primero una plantilla para luego escribir sobre ella, haciendo el uso de esta, así nos ahorramos el adaptar lo ya escríto a una plantilla.
* Agregar botónes predeterminados para su despliegue según el rol del usuario, mostrandose automóticamente según la configuración.


* **_concern_ N°3:** Este concern esta incompleto porque falta la parte de la traducción, por lo que un posible cambio seria implementar este elemento que falta.

** Cambios:
* Se podría agregar el uso de django.utils.translation para la implementación de traducciones manuales.
* Agregar {% trans "Texto" %} a los templates que queramos traducir.
* Agregar botónes en el header de los templates para la traducción al idioma elegido.

## _trade-offs_ necesarios de nuestra solución y potenciales riesgos asociados.

Algunos _trade-offs_ claves para atender estos _concerns_:

* **_trade-off_ N°1** Edición en tiempo real de colaboradores: El implementar esta función aumentaría la eficiencia de los colaboradores a la hora de editar o redactar boletines, lo que le daría un buen plus al proyecto, pero se corren riesgos de que si lo dejas solo con borradores y versiones manuales dos usuarios pueden sobreescribir el trabajo del otro, además, si se implementa bien, el sistema será más pesado y costoso de mantener.

* **_trade-off_ N°2** Soporte multilenguaje: La implementación de soporte multilenguaje manual traería la traducción de toda la página, aumentando la usabilidad de este para más usuarios, pero su mantención sería laboriosa y poco óptima, ya que cada palabra sería traducida mano a mano, lo que aumentaría trabajo para futuros avances. Ahora, hablando de un soporte multilenguaje automático, sería un buen avance para la usabilidad de clientes, pero esto traería una dependencia de un tercero y el resultado puede requerir revisión.

* **_trade-off3_ N°3** Arquitecturas de microservicios: El tener una arquitectura de microservicios independientes facilita el escalado puntual de cada módulo, como lo pueden ser la edición, búsqueda y exportación, pero complica el despliegue, latencia interna y monitoreo del software.

