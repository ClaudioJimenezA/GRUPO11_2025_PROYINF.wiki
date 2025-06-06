## Identificación de Concerns
En base al trabajo realizado hasta el hito N°3, logramos identificar los siguientes _concerns_ en base a lo que nuestro cliente solicito en las historias usuario y que podrían estar afectando la calidad de nuestro proyecto y las decisiones de arquitectura:
* concern N°1: "Como colaborador quiero facilitar la colaboración en la creación de boletines mediante una edición simultánea controlada,
Para que varios integrantes del equipo puedan contribuir sin generar conflictos o pérdida de información"
* concern N°2: "Como colaborador Quiero crear y personalizar el contenido del boletín desde una interfaz visual para que se facilite su diseño sin necesidad de conocimientos técnicos"
* concern N°3: "Como colaborador quiero insertar visualizaciones de datos y adaptar el contenido a distintos idiomas
Para que se mejore la comprensión del boletín y se facilite su publicación en diferentes contextos.
Esos son los principales concerns de nuestro cliente que identificamos en base a las historias de usuarios que trabajamos en nuestro proyecto.
## Impacto en los atributos de calidad
* rendimiento (perfomance)
* que tan facil es de testear testeable (testeability)
* mantenabilidad: la mantenibilidad se ve afectada por el corcern de adaptar el contenido a distintos idiomas, ya que si no tenemos una forma de manejar la traducción de forma automatica, que es nuestro caso actualmente, implicaria que para idioma que soporte de nuestra aplicación tendremos que hacer cambios cada que le hagamos mantenimiento, lo que también afecta la escalabilidad de nuestro proyecto si es que queremos seguir incorporaron soporte a más idiomas.

## Impacto en las decisiones en la arquitectura

