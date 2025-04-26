* Primero hay que clonar el código del proyecto,sobretodo la carpeta codigo_proyecto, en el equipo o descargar los archivos nuevos o que fueron modificados en caso de ya tener el código en el equipo. Para esto se recomienda el uso de Github Desktop para gestionar las descargas cada que ocurre un nuevo cambio.

Luego tiene que abrir la carpeta codigo_proyecto y desde ahi abrir la terminal para correr el còdigo en su computador

---

##  1. Versión de Python recomendada

El proyecto está basado en **Django 5.1.3**, por lo tanto la **versión recomendada de Python** es:

```bash
Python 3.10.x o 3.11.x
```

Evita por ahora Python 3.12, ya que algunas bibliotecas (como TensorFlow) aún pueden no ser totalmente compatibles.

---

##  2. Crear entorno virtual (opcional pero **muy recomendable**)

Esto aísla tus dependencias del sistema y evita conflictos.

```bash
# Crea el entorno virtual
python3 -m venv venv

# Activa el entorno virtual
source venv/bin/activate  # En Linux/Mac
venv\Scripts\activate      # En Windows
```

---

##  3. Instalar los requisitos

Ya con el entorno virtual activo:

```bash
pip install --upgrade pip setuptools wheel  ###opcional
pip install -r requirements.txt
```

---


## 4. Aplicar migraciones

Esto crea o actualiza las tablas en tu base de datos según los modelos de tus apps Django.

```bash
python manage.py makemigrations
python manage.py migrate
```

---
También, si esta en Linux, puede ejecutar bash manage.bash donde se encuentra en estos mismos comandos
## 🚀 7. Levantar el servidor de desarrollo

```bash
python manage.py runserver
```

Abre en tu navegador:  
[http://127.0.0.1:8000/](http://127.0.0.1:8000)

---


## ♻️ BONUS: Atajos útiles

```bash
# Salir del entorno virtual
deactivate


---