# Resultados de la inspección
Luego de realizar la inspección usando Sonarqube obtuvimos el siguiente resultado respecto a la calidad de nuestro proyecto:
![quality_issues](https://github.com/user-attachments/assets/9fb01076-25a9-41b8-bc09-cc42dfca13a8)
Lo que la imagen muestra es que nuestro proyecto obtuvo una calificación F en seguridad y una C en confiablidad (Realibility)
# ¿Ha qué se debe estos resultados?
Por el lado de la seguridad tenemos que al revisar el resumen que hace Sonarqube podemos notar que el problema esta en el archivo settings.py concretamente en la variable SECRET_KEY, esto supone un problema de seguridad, ya que esta variable puede estar expuesta si el repositorio es público, como es nuestro caso, lo que supone una vulnerabilidad a la aplicación.
![security_issue](https://github.com/user-attachments/assets/7c149926-9174-4d7b-8ac2-28656cbcb771)
