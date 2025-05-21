# Entrega Hito 3

En esta sección dejamos consolidado todo el trabajo realizado para la entrega del **Hito 3** del proyecto. Cada uno de los apartados pedidos se ha trabajado en la Wiki, y aquí agrupamos los accesos directos a cada uno para su fácil revisión.
## Sobre las HUs trabajadas

En esta entrega trabajamos en las HUs 3.1, 3.2 y 5 concretamente en los siguientes criterios:

* criterio de aceptaciòn Nº1 de la HU 3.1: CA1: Selección de plantillas personalizables
* criterio de aceptación Nº3 de la HU 3.2: Previsualización del boletin.
* criterio de aceptación Nº1 de la HU º5: Asignación de roles y permisos.

<hr>

## Donde esta lo trabajado en esta entrega y como se usa

- **Cambios H3.1 y HU 3.2:** estos se encuentran en la aplicacion de editor, al darle a crear nuevo boletin o editar, te lleva al editor visual de boletines ahi se encuentra los criterios trabajados de esta historias.
Para la previsualizacion(CA3) es un boton que se encuentra dentro del editor visual y que te muestra el estado en el que esta el boletin en el que estas trabajando actualmente. Para las plantillas(templates) en la lista de boletines, que es lo que aparece al abrir la app editor,aparece la opcion de usar como base. Tambien dentro del editor visual,que es lo que se abre al darle a editar en la lista de boletines borradores, puedes marcar como es plantilla y luego guardar para generar nuevas plantillas y por ultimo para usar plantillas ya definidas, aparte del metodo de usar como base que aparece al principio, tambien se puede hacer dentro del mismo editor
presionando Insert en la barra de tareas, luego Insert templates y ahi se abre una ventana con una barra donde se puede seleccionar las plantillas disponibles. Por ultimo, al guardar un boletin recien creado o al abrir un boletin viejo no publicado, si le das a guardar te aparece un boton para publicar, que al presionarlo guarda el contenido del boletin como PDF en la aplicacion Gestor PDFs en la parte de "Buscar PDF", desde ahi se pueden descargar los articulos publicados.
 

- **Cómo ver distintas vistas según el rol**: Para acceder a las diferentes vistas según el rol, se pueden utilizar los usuarios de prueba *admin1*, *lector1* y *editor1*, con contraseñas *admin1*, *lector1* y *editor1*, respectivamente. También es posible registrarse como nuevo usuario a través del login, siguiendo el formulario que ahí se encuentra.

<hr>

## Casos de prueba
- Descripciones y detalles de cada caso de prueba utilizado para probar las funcionalidades del sistema: [Ver entrada](Casos-de-prueba-Hito-3-2025-1)
- Capturas de pantallas de los resultados obtenidos al ejecutar cada test: ![resultados_tests_1-2](https://github.com/user-attachments/assets/ab87c403-f170-4ddc-bbf3-21075fcb703b)
<hr>

## Como ejecutar los tests

- En la carpeta test hay dos tests1.py y tests2.py , que se corren con el comando 'python3 manage.py test tests.tests1' y 'python3 manage.py test tests.tests2' respectivamente estando en la carpeta 'codigo_proyecto', y para que funcione tests2.py tiene que tener un usuario lector y uno editor para que funcione ademas de rellenar los campos como corresponda en el tests2.py.

- **Código desarrollado**: [Ver entrada](https://github.com/ClaudioJimenezA/GRUPO11_2025_PROYINF/tree/main/codigo_proyecto/tests)

<hr>

## Otros puntos importantes
- **Como correr el codigo**: [Ver entrada](Como-correr-el-codigo-del-proyecto-2025‐1)

<hr>

