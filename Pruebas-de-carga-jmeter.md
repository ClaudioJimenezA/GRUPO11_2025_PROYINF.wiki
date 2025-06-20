# Pruebas de Carga
<hr>

## Prueba 1: "Bombardeo" de LogIn's

Se implementó esta prueba simulando a 150 usuarios intentando 'logearse' en un plazo de 30 segundos. Para esta prueba se esperaba un tiempo de respuesta promedio de 2 segundos, al ser una request POST.
## _Configuración de la prueba_
![login1](https://github.com/user-attachments/assets/16b61e5a-89b3-4134-a5d5-302816dc5be9)
## _Parámetros de la prueba_
![login2](https://github.com/user-attachments/assets/b5bd983b-33d1-4ea6-ab49-8ae9ff032dff)
## _Gráfico del Average Response Time (ART) a lo largo del plazo definido_
![login 150user 30s](https://github.com/user-attachments/assets/9e07e2f9-78b6-42c8-9806-a592941158b3)
## _Justificación resultados_
Podemos observar que el ART en su mayoría no supera el tiempo esperado, por lo que se puede concluir que el servidor soporta en gran medida una carga total de 150 usuarios logeandose a lo largo de 30 segundos.
<hr>

## Prueba 2: "Bombardeo" de acceso a boletín

Se implementó esta prueba simulando a 100 usuarios intentando acceder a un boletín específico en un plazo de 25 segundos. Para esta prueba se esperaba un tiempo de respuesta promedio de 1 segundo, al ser sólo una request GET.
## _Configuración de la prueba_
![acceder1](https://github.com/user-attachments/assets/7cc68701-9308-4ed6-adea-7a19c9c011e3)

## _Parámetros de la prueba_
![acceder2](https://github.com/user-attachments/assets/7fe7c93c-fcd2-4039-9604-d0019bfe4cd2)

## _Gráfico del Average Response Time a lo largo del plazo definido_
![acceder boletin 100user 25s](https://github.com/user-attachments/assets/ecf708fb-8a5d-42e2-b2f8-1d7c3b474197)

## _Justificación resultados_
Podemos observar que el ART en la primera mitad del plazo no supera el tiempo esperado, sin embargo llega un punto en donde la carga de accesos al endpoint es demasiada, por lo cual el ART comienza a superar el tiempo esperado, entonces se puede concluir que para cargas de 100 usuarios a lo largo de 25 segundos, la página no responde de la manera esperada.

<hr>

## Prueba 3: "Bombardeo" de Upload de fuentes de información

Se implementó esta prueba simulando a 50 usuarios intentando publicar una fuente de información en un plazo de 10 segundos. Para esta prueba se esperaba un tiempo de respuesta promedio de 2 segundos, al ser una request POST.
## _Configuración de la prueba_
![subir1](https://github.com/user-attachments/assets/a4736b93-969e-4ebf-afcc-6a37181f5ab5)
## _Parámetros de la prueba_
![subir2](https://github.com/user-attachments/assets/4241cb78-ffee-4da2-8aa3-75a830c2a55f)
## _Gráfico del Average Response Time a lo largo del plazo definido_
![subir boletin 50user 10s](https://github.com/user-attachments/assets/a430089e-6702-458d-a89a-4ad1a97fe1dc)
## _Justificación resultados_
Podemos observar que el ART no supera el tiempo esperado, por lo que se puede concluir que el servidor soporta perfectamente una carga de 50 usuarios publicando fuentes a lo largo de 10 segundos.

<hr>

## Archivos e imágenes asociadas al proceso de las pruebas de carga

* Todas estas imágenes e incluso el archivo jmx que incluye dichas pruebas, se pueden encontrar [aquí](https://github.com/ClaudioJimenezA/GRUPO11_2025_PROYINF/tree/main/codigo_proyecto/loadtests).