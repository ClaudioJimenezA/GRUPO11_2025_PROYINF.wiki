# Resultados de la inspección
Luego de realizar la inspección usando Sonarqube obtuvimos el siguiente resultado respecto a la calidad de nuestro proyecto:
![quality_issues](https://github.com/user-attachments/assets/9fb01076-25a9-41b8-bc09-cc42dfca13a8)
Lo que la imagen muestra es que nuestro proyecto obtuvo una calificación F en seguridad y una C en confiablidad (Realibility)
# ¿Ha qué se debe estos resultados?
## Seguridad
Por el lado de la seguridad tenemos que al revisar el resumen que hace Sonarqube podemos notar que el problema esta en el archivo settings.py concretamente en la variable SECRET_KEY, esto supone un problema de seguridad, ya que esta variable puede estar expuesta si el repositorio es público, como es nuestro caso, lo que supone una vulnerabilidad a la aplicación.
![security_issue](https://github.com/user-attachments/assets/7c149926-9174-4d7b-8ac2-28656cbcb771)
## Confiabilidad
Por el lado de la confiabilidad, tenemos que Sonarqube nos sugiere cambiar varios archivos HTML para que sean más fáciles de leer como boletin_form.html al que nos sugiere agregarle un titulo un a varios HTML donde nos sugiere agregar el campo "alt" a las etiquetas de imagenes, como se ve en la segunda imagen, lo que en el navegador se traduce a darle una descripción textual a las imagenes.
![reliability_issue](https://github.com/user-attachments/assets/9ca7a063-bc42-4746-b208-cf6f95cde7e1)

![reliability_issue02](https://github.com/user-attachments/assets/cbe7fd65-0e13-40e2-95b1-e5a48a92e35b)
# ¿Qué podemos hacer al respecto?
## Seguridad
Para el problema de seguridad podríamos borrar la clave y definir una clave que sea propia del ambiente en el que se ejecute la aplicación y que existe una función que busque y lea la clave en el ambiente y fije la variable a esa clave cuando se ejecute la aplicación, pero de momento no haremos nada, porque aun estamos en fase de desarrollo o Debug y no en fase de producción, por lo que no es necesario cambiarlo de momento ,por lo que en Sonarqube pusimos que al issue el estado "Aceptado" como se vera en la imagen.
![fix_security_issue](https://github.com/user-attachments/assets/e7ebbf1d-84fd-40e5-92c9-1ebfe4d16d6c)
## Confiabilidad
Para la confiabilidad, como son problemas muy simples decidimos cambiar los HTMLs y hacer los cambios que sugeria SonarQube
![correccion_reliability](https://github.com/user-attachments/assets/21d62280-21c4-4e55-9c2b-048c4dcddc48)

# Diagnostico de calidad final
Estos fueron los resultados que nos dio Sonarqube luego de atender los issues
![status_issues_after_fix](https://github.com/user-attachments/assets/adb01968-6971-478a-8fa1-d080d289bd78)
