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
### Concern N°1: Edición simultánea controlada
- **Descripción:** Actualmente tenemos un sistema de borradores, pero no hemos testeado la edición concurrente.
- **Cambios propuestos:**
  - Añadir un modelo `Version` que guarde snapshots cada X cambios o cada cierto tiempo.
  - Crear una API:
    - `GET /api/boletin/<id>/versiones/` para listar versiones.
    - `POST /api/boletin/<id>/revertir/` con `{ version_number }` para restaurar.
  - Incorporar control de conflictos:
    - Campo `version_number` en el modelo `Boletin`.
    - Comprobación antes de guardar para detectar divergencias.
  - UI “Historial”:
    - Desplegable con las versiones.
    - Botón **Restaurar** (visible solo para administradores).
  - Almacenar versiones en un servicio externo para respaldo.

---

### Concern N°2: Interfaz visual de plantillas
- **Descripción:** Ya contamos con un editor WYSIWYG, pero el flujo de plantillas puede mejorar.
- **Cambios propuestos:**
  - En el modelo `Boletin`, añadir campo `plantilla` (FK a `Plantilla`).
  - En `agregar_boletin.html`:
    - Mostrar un `<select>` de plantillas **antes** de arrancar el editor.
  - En el formulario de creación:
    - Mover `plantilla` al inicio y hacerlo obligatorio.
  - Control por rol:
    - Envolver botones avanzados en `{% if request.session.supabase_class != 'lector' %}`.
  - Toolbar dinámica:
    - Definir en configuración qué botones ve cada rol.

---

### Concern N°3: Traducción automática
- **Descripción:** Falta la capa de traducción automática de los boletines y la UI.
- **Cambios propuestos:**
  - Modelo `BoletinTranslation`:
    - Campos: `boletin` (FK), `language_code`, `contenido_html`, `status`.
  - Tarea asíncrona (Celery):
    - `translate_boletin(boletin_id, lang)` llama a un API externo y guarda traducción.
  - Señal `post_save` de `Boletin` que dispare la tarea para cada idioma.
  - Selector de idioma en `base.html`:
    - `<select name="language">` que haga POST a `{% url 'set_language' %}`.
  - Fallback:
    - Si `status == 'pending'`, mostrar “Traducción en curso” y servir original.

## _trade-offs_ necesarios de nuestra solución y potenciales riesgos asociados.

Algunos _trade-offs_ claves para atender estos _concerns_:

* **_trade-off_ N°1** Edición en tiempo real de colaboradores: El implementar esta función aumentaría la eficiencia de los colaboradores a la hora de editar o redactar boletines, lo que le daría un buen plus al proyecto, pero se corren riesgos de que si lo dejas solo con borradores y versiones manuales dos usuarios pueden sobreescribir el trabajo del otro, además, si se implementa bien, el sistema será más pesado y costoso de mantener.

* **_trade-off_ N°2** Soporte multilenguaje: La implementación de soporte multilenguaje manual traería la traducción de toda la página, aumentando la usabilidad de este para más usuarios, pero su mantención sería laboriosa y poco óptima, ya que cada palabra sería traducida mano a mano, lo que aumentaría trabajo para futuros avances. Ahora, hablando de un soporte multilenguaje automático, sería un buen avance para la usabilidad de clientes, pero esto traería una dependencia de un tercero y el resultado puede requerir revisión.

* **_trade-off3_ N°3** Arquitecturas de microservicios: El tener una arquitectura de microservicios independientes facilita el escalado puntual de cada módulo, como lo pueden ser la edición, búsqueda y exportación, pero complica el despliegue, latencia interna y monitoreo del software.

