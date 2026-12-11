# SISTEMA DE CONTROL DE INGRESOS Y SALIDAS
## Villa El Ensueño

### 1. Descripción del proyecto

Aplicación web desarrollada como proyecto de título para el control y registro de ingresos y salidas de personas en Villa El Ensueño.

El sistema permite gestionar los movimientos de acceso, consultar registros y administrar información relacionada con viviendas, personas y autorizaciones de trabajos.

### 2. Tecnologías utilizadas

- Python
- Django
- SQLite
- HTML
- CSS
- JavaScript

### 3. Funcionalidades principales

- Registro de ingresos de personas.
- Registro de salidas.
- Consulta de movimientos registrados.
- Administración de viviendas y personas.
- Gestión de autorizaciones de trabajos mediante el panel administrativo de Django.

### 4. Requisitos

- Python instalado.
- Dependencias incluidas en el archivo requirements.txt.

### 5. Instalación y ejecución

1. Descomprimir la carpeta del proyecto.
2. Abrir una terminal dentro de la carpeta principal.
3. Crear un entorno virtual:

   `python -m venv .venv`

4. Activar el entorno virtual:

   `.venv\Scripts\activate`

5. Instalar las dependencias:

   `pip install -r requirements.txt`

6. Ejecutar las migraciones:

   `python manage.py migrate`

7. Iniciar el servidor:

   `python manage.py runserver`

8. Abrir el navegador e ingresar a:

   `http://127.0.0.1:8000/`

### 6. Base de datos

El proyecto utiliza SQLite como sistema de almacenamiento de información.

La base de datos se encuentra en el archivo `db.sqlite3`, incluido en la entrega.

### 7. Acceso al panel administrativo

El sistema dispone de un panel administrativo desarrollado con Django, desde el cual se pueden gestionar los registros y datos del sistema.

Para acceder, ingresar a:

`http://127.0.0.1:8000/admin/`

**Credenciales de acceso de prueba:**

- Usuario: `admin`
- Contraseña: `admin123`

Estas credenciales permiten ingresar al panel administrativo y realizar pruebas de gestión de datos.

### 8. Autor

Proyecto desarrollado como parte del proceso de titulación de Técnico de Nivel Superior en Programación.





