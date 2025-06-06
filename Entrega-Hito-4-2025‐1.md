## Identificación de Concerns
En base al trabajo realizado hasta el hito N°3, logramos identificar los siguientes _concerns_ en base a lo que nuestro cliente solicito en las historias usuario y que podrían estar afectando la calidad de nuestro proyecto y las decisiones de arquitectura:
* concern N°1: "Como colaborador quiero facilitar la colaboración en la creación de boletines mediante una edición simultánea controlada,
Para que varios integrantes del equipo puedan contribuir sin generar conflictos o pérdida de información"
* concern N°2: "Como colaborador Quiero crear y personalizar el contenido del boletín desde una interfaz visual para que se facilite su diseño sin necesidad de conocimientos técnicos"
* concern N°3: "Como colaborador quiero insertar visualizaciones de datos y adaptar el contenido a distintos idiomas
Para que se mejore la comprensión del boletín y se facilite su publicación en diferentes contextos.
Esos son los principales concerns de nuestro cliente que identificamos en base a las historias de usuarios que trabajamos en nuestro proyecto.
## Impacto en los atributos de calidad
* rendimiento (perfomance): este atributo se ve afectado por el concern N°1, ya que como no sabemos si es posible tener a mas de un colaborador a la vez ni hasta cuantos colaboradores van a trabajar en simultaneo en nuestra aplicación, el rendimiento de esta se podría ver afectado si es que hay muchas personas conectadas al mismo tiempo.
* usabilidad: este atributo se ve afectado por el corcern N°2, ya que al querer tener un editor visual dentro de la aplicación, tuvimos que buscar aquellos que fueran compatibles con nuestro framework, tal fue el caso de tinymce, que fue el framework mas accesible y que nos permitió implementar las funcionalidades solicitadas por el cliente, pero algunas funciones estan restringidas a versiones premium, por lo que si bien hemos podido superar estas deficiencias, la interfaz no sea la más sencilla y/o intuitiva de operar, por lo que la usabilidad se ven afectada por esta decisión de diseño.
* mantenabilidad: la mantenibilidad se ve afectada por el corcern de adaptar el contenido a distintos idiomas, ya que si no tenemos una forma de manejar la traducción de forma automática, que es nuestro caso actualmente, implicaría que para idioma que soporte de nuestra aplicación tendremos que hacer cambios cada que le hagamos mantenimiento, lo que también afecta la escalabilidad de nuestro proyecto si es que queremos seguir incorporaron soporte a más idiomas.

## Impacto en las decisiones en la arquitectura

