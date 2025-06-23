# Resultados de la inspección
Luego de realizar la inspección usando Sonarqube obtuvimos el siguiente resultado respecto a la calidad de nuestro proyecto:

![quality_issues](https://github.com/user-attachments/assets/9fb01076-25a9-41b8-bc09-cc42dfca13a8)

Lo que la imagen muestra es que nuestro proyecto obtuvo una calificación E en seguridad (Security) y una C en confiablidad (Reliability).
# ¿A qué se deben estos resultados?
##  **Quality issue 1:** Seguridad
Por el lado de la seguridad tenemos que, al revisar el resumen que hace Sonarqube podemos notar que el problema esta en el archivo settings.py, concretamente en la variable SECRET_KEY, esto supone un problema de seguridad, ya que esta variable puede estar expuesta si el repositorio es público, como es nuestro caso, lo que supone una vulnerabilidad a la aplicación.

![security_issue](https://github.com/user-attachments/assets/7c149926-9174-4d7b-8ac2-28656cbcb771)
## **Quality issue 2:** Confiabilidad
Por el lado de la confiabilidad, tenemos que Sonarqube nos sugiere cambiar varios archivos HTML para que sean más fáciles de leer y sigan las buenas prácticas. Por ejemplo, en el archivo boletin_form.html se nos sugiere agregarle un título a la página, mientras que en otros archivos HTML se nos sugiere agregar el campo "alt" a las etiquetas de imágenes, lo que en el navegador se traduce a darle una descripción textual a las imágenes en caso de que estas no carguen.

![reliability_issue](https://github.com/user-attachments/assets/9ca7a063-bc42-4746-b208-cf6f95cde7e1)

![reliability_issue02](https://github.com/user-attachments/assets/cbe7fd65-0e13-40e2-95b1-e5a48a92e35b)
# ¿Qué podemos hacer al respecto?
## Seguridad
Para el problema de seguridad podríamos borrar la clave y definir una clave que sea propia del ambiente en el que se ejecute la aplicación, tal que exista una función que busque, lea la clave en el ambiente y fije esa clave a la variable correspondiente cuando se ejecute la aplicación, pero de momento no haremos nada, porque aun estamos en fase de desarrollo o Debug y no en fase de producción, por lo que no es necesario cambiarlo de momento, es por esto que en Sonarqube pusimos el issue en el estado de "Aceptado", como se ve en la imagen a continuación.

![fix_security_issue](https://github.com/user-attachments/assets/e7ebbf1d-84fd-40e5-92c9-1ebfe4d16d6c)
## Confiabilidad
Para la confiabilidad, como son problemas muy simples decidimos cambiar los HTMLs y hacer los cambios sugeridos por SonarQube.

![correccion_reliability](https://github.com/user-attachments/assets/21d62280-21c4-4e55-9c2b-048c4dcddc48)

# Diagnostico de calidad final
A continuación se muestran los resultados que nos entrega la inspección de Sonarqube luego de atender los issues.

![status_issues_after_fix](https://github.com/user-attachments/assets/adb01968-6971-478a-8fa1-d080d289bd78)
# Actualización: arreglo de issues de mantenabilidad
Luego de arreglar los issues anteriores, también atendimos los issues de mantebillidad, que en su mayoria se trataba de código duplicado, codigo comentado y funciones y clases que no se usaban.
Aqui tenemos el status antes de los arreglos:
![mantenability issues](https://github.com/user-attachments/assets/b8f43bee-f837-4d57-a93e-9ba8607e96b9)
Aqui hay evidencia de uno de los arreglos al eliminar una clase redundante (GestorFuentes):
![fix mantenability](https://github.com/user-attachments/assets/4da05772-79db-45dd-bad6-f41e4f72d942)
Y aqui el status final de la inspección final del proyecto:
![status_issues_final](https://github.com/user-attachments/assets/485395bb-0a55-4e24-be11-88300226db31)
