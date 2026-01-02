# Forja de Artilugios

Este proyecto es un sitio web para "Forja de Artilugios", una carpintería de autor especializada en productos artesanales. Permite gestionar un catálogo de productos, incluyendo imágenes, categorías y mensajes de contacto. Ganador del concurso de la primera web.

## Descripción del Proyecto

Forja de Artilugios es una plataforma web que exhibe productos de carpintería artesanal. Incluye una galería de productos destacados, información sobre la empresa, integración con redes sociales (Instagram) y formularios para contacto y subida de imágenes.

### Características Principales
- **Catálogo de Productos**: Visualización de productos con imágenes, descripciones y categorías.
- **Gestión de Imágenes**: Subida y asociación de imágenes a productos y mensajes.
- **Sistema de Mensajes**: Formularios para que los usuarios envíen consultas o pedidos.
- **Interfaz Responsiva**: Diseñada con Bootstrap para una experiencia móvil y de escritorio.
- **Integración con Redes Sociales**: Embeds de Instagram para mostrar publicaciones recientes.

## Tecnologías Utilizadas

- **Backend**: PHP 7+ con PDO para conexiones a base de datos.
- **Base de Datos**: MySQL.
- **Frontend**: HTML5, CSS3, JavaScript.
- **Framework CSS**: Bootstrap 5.3.3.
- **Librerías JavaScript**:
  - SweetAlert2 para alertas.
  - Bootstrap Icons para iconos.
- **Servidor Local**: XAMPP (Apache, MySQL, PHP).

## Requisitos del Sistema

- PHP 7.0 o superior.
- MySQL 5.7 o superior.
- Servidor web (Apache recomendado, incluido en XAMPP).
- Navegador web moderno (Chrome, Firefox, Edge).

## Instalación

1. **Clonar el Repositorio**:
   ```bash
   git clone https://github.com/Codelium-team/forjadeartilugios.git
   ```

2. **Colocar en el Directorio del Servidor**:
   - Copia la carpeta del proyecto en `htdocs` (XAMPP) o `www` (WAMP).

3. **Configurar la Base de Datos**:
   - Abre phpMyAdmin (incluido en XAMPP) en `http://localhost/phpmyadmin`.
   - Crea una base de datos llamada `forjadeartilugios`.
   - Importa el archivo `forjadeartilugios.sql` para crear las tablas y datos iniciales.

4. **Configurar Conexión a BD**:
   - Edita `conexiones.php` si es necesario (por defecto usa localhost, root, sin contraseña).

5. **Instalar Dependencias**:
   - Las librerías externas (Bootstrap, SweetAlert2) se cargan desde CDN, no requieren instalación local.

## Configuración

- **Variables de Entorno**: Las credenciales de BD están hardcodeadas en `conexiones.php`. Para producción, considera usar variables de entorno.
- **Subida de Imágenes**: Asegúrate de que la carpeta `assets/img/` tenga permisos de escritura.

## Estructura del Proyecto

```
forjadeartilugios/
├── assets/
│   ├── css/
│   │   ├── estilos.css
│   │   ├── galeria.css
│   │   ├── home.css
│   │   └── mostrarestilos.css
│   ├── font/
│   ├── img/
│   └── js/
│       └── main.js
├── controllers/
│   ├── productos.php
│   └── validar.php
├── views/
│   ├── detalle_producto.php
│   ├── formulario.php
│   ├── formularioImg.php
│   ├── galeria.php
│   └── components/
│       ├── btn-wsp.php
│       ├── footer.php
│       └── header.php
├── conexiones.php
├── forjadeartilugios.sql
├── index.php
├── upload_imag.php
└── README.md
```

- **assets/**: Archivos estáticos (CSS, JS, imágenes, fuentes).
- **controllers/**: Lógica de negocio y APIs (manejo de productos, validaciones).
- **views/**: Plantillas HTML/PHP para las páginas.
- **conexiones.php**: Configuración de conexión a BD.
- **forjadeartilugios.sql**: Script SQL para la base de datos.

## Cómo Ejecutar el Proyecto

1. Inicia XAMPP y activa Apache y MySQL.
2. Abre tu navegador y ve a `http://localhost/forjadeartilugios/`.
3. La página principal cargará mostrando productos destacados.

### API Endpoints

El proyecto incluye una API REST básica para productos en `controllers/productos.php`:

- **GET /controllers/productos.php**: Obtiene todos los productos.
- **GET /controllers/productos.php?id={id}**: Obtiene un producto específico por ID.
- **POST /controllers/productos.php**: Crea un nuevo producto.
- **PUT /controllers/productos.php?id={id}**: Actualiza un producto.
- **DELETE /controllers/productos.php?id={id}**: Elimina un producto.

Los endpoints devuelven datos en formato JSON.

## Consideraciones para trabajar en GitHub

1. **Clonar este repositorio en tu entorno local**  
   Clona el repositorio dentro de la carpeta `htdocs` (XAMPP) o `www` (WAMP).

    ```bash
    git clone https://github.com/Codelium-team/forjadeartilugios.git
    ```

2. **Cada tarea debe tener una rama creada**

    ```bash
    git checkout -b nombre_de_la_rama
    ```

3. **Al crear cada rama actualizar los cambios que puedan existir en la rama develop**   

    ```bash
    git pull origin develop
    ```

4. **El formato para la creación de tareas es el siguiente idtarea_nombreInicialApellido_tipodetarea(feat o fix)**   

    Ej: git checkout -b 01_fabianD_feat

5. **Los commits que sean lo mas claros y descriptivos posibles**   

6. **Subir tu rama a github, no a la rama develop. Luego accedo al repositorio y genero mi pull request**   

    ```bash
    git push -u origin nombre_de_la_rama
    ``` 

7. **Todos los pull request se realizaran a la rama develop, una vez que exista una version estable se generará el merge a main**

## Consideraciones del proyecto

1. **El archivo de conexiones.php solo se trabajara con credenciales locales**

2. **Implementar Base de datos con el archivo forjadeartilugios.sql**

3. **Respetar distribución de carpetas para la organización del codigo**

## Librerias a utilizar

1. **Mensajes de alertas en pantalla**

https://sweetalert2.github.io/

2. **Biblioteca de Iconos**

https://icons.getbootstrap.com/

## Contribución

Para contribuir al proyecto:

1. Crea una rama para tu tarea siguiendo el formato especificado.
2. Realiza tus cambios y commits descriptivos.
3. Sube tu rama y crea un Pull Request a `develop`.
4. Espera revisión y aprobación antes del merge.

## Licencia

Este proyecto está bajo la Licencia MIT. Consulta el archivo LICENSE para más detalles.








