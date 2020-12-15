
<H1 align="center"> Documentación para instalar Wordpress en local </H1>
<H2 align="center"> Guía para Sistema Operativo de Windows 10 64 bits </H2>
<H3 align="center"> UF3A4-wordpress-EricMolina </H3>

Los requisitos para comenzar con la instalación son:

> 1. Tener Windows 10 64 bits
> 1. Poder conseguir la versión de Xampp 7.0 o superior
> 1. Poder conseguir la versión de WordPress 7.0 o superior

Cabe recalcar que la documentación oficial de WordPress en local sólo está disponible en el idioma Inglés y Francés.
1. Para comenzar con la instalación de WordPress en local, primero que debemos hacer es descargar el archivo de WordPress local desde la página web oficial, en mi caso, he instalado la versión 5.5.3.
<p align="center">
<img src="https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/1.JPG"
width="60%" height="60%"
</p>



2. Cuando tengamos el .zip descargado, lo descomprimimos donde queramos y de momento no hacemos nada más con esto.
<p align="center">
<img src="https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/2.JPG"
width="60%" height="60%"
</p>


3. El tercer paso será descargar el ejecutable de Xampp, en mi caso la versión 7.4.13 para Windows 10 64 bits.
<p align="center">
<img src="https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/3.JPG"
width="60%" height="60%"
</p>


4. Para comenzar a instalar Xampp en nuestro Sistema Operativo, ejecutamos el ejecutable instalado previamente.
<p align="center">
<img src="https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/4.JPG"
width="60%" height="60%"
</p>


5. Aquí tenemos todo lo que Xampp nos va a instalar. En un principio lo voy a dejar todo, pero con el phpMyAdmin (versión 7.4.13), el MySQL (versión 7.4.13) y algunos más sería suficiente. El apache que hemos instalado es versión 2.4.46.
<p align="center">
<img src="https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/5.JPG"
width="60%" height="60%"
</p>


6. Llegados a este punto, tenemos que seleccionar la carpeta en dónde queremos instalar la aplicación Xampp.
<p align="center">
<img src="https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/6.JPG"
width="60%" height="60%"
</p>


7. Seleccionamos el idioma, en mi caso he seleccionado el inglés, ya que no existe la opción de español.
<p align="center">
<img src="https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/7.JPG"
width="60%" height="60%"
</p>


8. Continuamos y comenzamos la instalación de esta aplicación.
<p align="center">
<img src="https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/8.JPG"
width="60%" height="60%"
</p>


9. Una vez instalado, ya podremos utilizar y abrir el panel de control de Xampp.
<p align="center">
<img src="https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/9.JPG"
width="60%" height="60%"
</p>


10. Para que WordPress local funcione, debemos cerrar el panel de control de Xampp, iniciarlo como administrador, instalarnos los módulos de Apache y MySQL haciendo clic en las “X” de color rojo para que se conviertan en un tic de color verde y los ejecutamos haciendo clic en el botón de “Start”.
<p align="center">
<img src="https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/10.JPG"
width="60%" height="60%"
</p>


11. Si se nos ha instalado correctamente el Xamp y los dos módulos, al buscar “localhost./dashboard/” en nuestro navegador nos deberá salir esto con nuestra versión de Xampp.
<p align="center">
<img src="https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/11.JPG"
width="60%" height="60%"
</p>


12. Lo siguiente que debemos hacer es entrar en los archivos donde hemos instalado Xampp y entrar en la carpeta “htdocs”, en mi caso la dirección de esta carpeta es "G:\SMX2\Xampp\htdocs". Una vez dentro, creamos una carpeta para simular una página web, en mi caso, he puesto el nombre “testweb”.
<p align="center">
<img src="https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/12.JPG"
width="60%" height="60%"
</p>


13. Lo siguiente que debemos hacer es una base de datos MySQL para la instalación de WordPress. Para hacer esto, hacemos clic en “Admin” en el módulo de MySQL. 
<p align="center">
<img src="https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/13.JPG"
width="60%" height="60%"
</p>


14. Una vez dentro de la base de datos MySQL, tenemos que hacer clic en el botón de arriba llamado “Base de datos” y crear una nueva Base de datos. Introducimos un nombre, en mi caso TestWeb, y la creamos.
<p align="center">
<img src="https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/14.JPG"
width="60%" height="60%"
</p>


15. Una vez creada esta Base de datos, nos dirigimos de nuevo a la carpeta creada dentro de "htdocs" en los archivos de Xampp (en mi caso era testweb) y allí dentro descomprimimos el .zip descargado de la página oficial de WordPress local.
<p align="center">
<img src="https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/15.JPG"
width="60%" height="60%"
</p>


16. Una vez se haya descomprimido, buscamos en nuestro navegador la página “localhost./testweb”, que es la carpeta donde hemos descomprimido el WordPress local y nos tiene que aparecer esto. Hacemos clic en “Vamos a ello” y proseguimos con la instalación.
<p align="center">
<img src="https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/16.JPG"
width="60%" height="60%"
</p>


17. Una vez dentro del menú para comenzar a configurar el WordPress local, en el nombre de la Base de datos introducimos exactamente el mismo nombre de la Base de datos que hemos creado anteriormente en phpMyAdmin. En nombre de usuario ponemos “root” y la contraseña la dejamos en blanco. Los demás campos los dejamos tal cual se encuentran.
<p align="center">
<img src="https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/17.JPG"
width="60%" height="60%"
</p>


18. Si todo ha salido bien, nos tendrá que aparecer esto. Ejecutamos la instalación.
<p align="center">
<img src="https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/18.JPG"
width="60%" height="60%"
</p>


19. Después, nos aparecerán casillas para introducir un par de datos, como tu correo electrónico, hacer una cuenta, etc, aceptamos y ya tendremos instalado correctamente el WordPress local.
<p align="center">
<img src="https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/19.JPG"
width="60%" height="60%"
</p>


20. Cuando salgamos y queramos volver a entrar para continuar editando nuestra página web, debemos abrir Xampp, ejecutar los módulos de Apache y MySQL y buscar en el navegador "localhost" +"/NombreDeTuCarpeta". En mi caso es TestWeb, en mi caso "localhost/TestWeb". 
<p align="center">
<img src="https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/20.JPG"
width="60%" height="60%"
</p>

#

# Glosario

### Back end
Es la parte de la apliación que el usuario no puede ver. Su función es acceder a la información que se solicita, a través de la aplicación, para luego combinarla y devolverla al usuario. En WordPress se podría expresar como los datos HTML que están ocultos solamente para el desarrollador de la página web.

### Front end
Es la parte de una aplicación que interactúa con los usuarios, la parte que estos pueden ver. En WordPress se podría expresar como todo lo que el usuario acaba viendo en la página web.

### Database
Una base de datos permite almacenar mucha información organizadamente para su consulta, realización de búsquedas, nuevo ingreso de datos, etc. En WordPress local sería el MySQL que estamos utilizando gracias a la aplicación XAMPP. 

### htdocs
Es la principal herramienta de trabajo que usa Xampp para que introduzcamos todos los archivos de nuestras páginas web. Si no has cambiado la ruta de instalación de Xampp, la ruta de acceso a esta carpeta es " C:\Xampp\htdocs ".

### PHP
Es un lenguaje de programación que se utiliza para la creación de páginas web dinámicamente. Éste código se ejecuta al lado del servidor y se inserta dentro del código HTML. En WordPress se podría expresar como la programación que se le puede aplicar a los códigos HTML.

### phpMyAdmin
Es una herramienta que se ofrece desde los paneles de control cPanel de los alojamientos web de HOSTINET con la que podremos manejar y administrar nuestras bases de datos MySQL. Se pueden crear, eliminar, modificar bases de datos así como gestionar las tablas de las mismas. 

### Role
Es una función principal de un servidor, en un servidor los administradores pueden instalar uno o varios roles. Cada rol puede incluir uno o varios servicios o elementos de instalación opcionales, que seguramente tengas que usar más de uno de estos mismos para que tu servidor realice la función que desees.

### Web Server
Es un programa que utiliza HTTP para servir los archivos que forman páginas Web a los usuarios, en respuesta a sus solicitudes, que son reenviados por los clientes HTTP de sus ordenadores.

### Widget en WordPress
Te permiten añadir bloques de texto, imágenes, enlaces, menús y demás contenido en la web de una manera rápida y fácil de editar.


# Referencias

> * [how-to-install-wordpress](https://wordpress.org/support/article/how-to-install-wordpress/)
> * [first-steps-with-wordpress](https://wordpress.org/support/article/first-steps-with-wordpress/)