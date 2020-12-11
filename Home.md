# Documentación WordPress Local
### UF3A4-wordpress-EricMolina

1. Para comenzar con la instalación de WordPress en local, primero que debemos hacer es descargar el archivo de WordPress local desde la página web oficial, en mi caso, he instalado la versión 5.5.3.
<p align="center">
<img src="https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/1.JPG"
</p>



2. Cuando tengamos el .zip descargado, lo descomprimimos donde queramos y de momento no hacemos nada más con esto.
![Imagen2](https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/2.JPG)



3. El tercer paso será descargar el ejecutable de Xampp, en mi caso la versión 7.4.13 para Windows 10 64 bits.
![Imagen3](https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/3.JPG)



4. Para comenzar a instalar Xampp en nuestro Sistema Operativo, ejecutamos el ejecutable instalado previamente.
![Imagen4](https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/4.JPG)



5. Aquí tenemos todo lo que Xampp nos va a instalar. En un principio lo voy a dejar todo, pero con el phpMyAdmin, el MySQL y algunos más sería suficiente.
![Imagen5](https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/5.JPG)



6. Llegados a este punto, tenemos que seleccionar la carpeta en dónde queremos instalar la aplicación Xampp.
![Imagen6](https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/6.JPG)



7. Seleccionamos el idioma, en mi caso he seleccionado el inglés, ya que no existe la opción de español.
![Imagen7](https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/7.JPG)



8. Continuamos y comenzamos la instalación de esta aplicación.
![Imagen8](https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/8.JPG)



9. Una vez instalado, ya podremos utilizar y abrir el panel de control de Xampp.
![Imagen9](https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/9.JPG)



10. Para que WordPress local funcione, debemos cerrar el panel de control de Xampp, iniciarlo como administrador, instalarnos los módulos de Apache y MySQL haciendo clic en las “X” de color rojo para que se conviertan en un tic de color verde y los ejecutamos haciendo clic en el botón de “Start”.
![Imagen10](https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/10.JPG)



11. Si se nos ha instalado correctamente el Xamp y los dos módulos, al buscar “localhost./dashboard/” en nuestro navegador nos deberá salir esto con nuestra versión de Xampp.
![Imagen11](https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/11.JPG)



12. Lo siguiente que debemos hacer es entrar en los archivos donde hemos instalado Xampp y entrar en la carpeta “htdocs”, en mi caso la dirección de esta carpeta es "G:\SMX2\Xampp\htdocs". Una vez dentro, creamos una carpeta para simular una página web, en mi caso, he puesto el nombre “testweb”.
![Imagen12](https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/12.JPG)



13. Lo siguiente que debemos hacer es una base de datos MySQL para la instalación de WordPress. Para hacer esto, hacemos clic en “Admin” en el módulo de MySQL. 
![Imagen13](https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/13.JPG)



14. Una vez dentro de la base de datos MySQL, tenemos que hacer clic en el botón de arriba llamado “Base de datos” y crear una nueva Base de datos. Introducimos un nombre, en mi caso TestWeb, y la creamos.
![Imagen14](https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/14.JPG)



15. Una vez creada esta Base de datos, nos dirigimos de nuevo a la carpeta creada dentro de "htdocs" en los archivos de Xampp (en mi caso era testweb) y allí dentro descomprimimos el .zip descargado de la página oficial de WordPress local.
![Imagen15](https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/15.JPG)



16. Una vez se haya descomprimido, buscamos en nuestro navegador la página “localhost./testweb”, que es la carpeta donde hemos descomprimido el WordPress local y nos tiene que aparecer esto. Hacemos clic en “Vamos a ello” y proseguimos con la instalación.
![Imagen16](https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/16.JPG)



17. Una vez dentro del menú para comenzar a configurar el WordPress local, en el nombre de la Base de datos introducimos exactamente el mismo nombre de la Base de datos que hemos creado anteriormente en phpMyAdmin. En nombre de usuario ponemos “root” y la contraseña la dejamos en blanco. Los demás campos los dejamos tal cual se encuentran.
![Imagen17](https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/17.JPG)



18. Si todo ha salido bien, nos tendrá que aparecer esto. Ejecutamos la instalación.
![Imagen18](https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/18.JPG)



19. Después, nos aparecerán casillas para introducir un par de datos, como tu correo electrónico, hacer una cuenta, etc, aceptamos y ya tendremos instalado correctamente el WordPress local.
![Imagen19](https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/19.JPG)



20. Cuando salgamos y queramos volver a entrar para continuar editando nuestra página web, debemos abrir Xampp, ejecutar los módulos de Apache y MySQL y buscar en el navegador "localhost" +"/NombreDeTuCarpeta". En mi caso es TestWeb, en mi caso "localhost/TestWeb". 
![Imagen20](https://github.com/EricMolina/UF3A4-wordpress-EricMolina/blob/main/20.JPG)


### Glosario