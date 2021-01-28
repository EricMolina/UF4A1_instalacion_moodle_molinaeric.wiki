<H1 align="center"> Documentación para instalar Moodle en local </H1>
<H2 align="center"> Guía para Sistema Operativo de Windows 10 64 bits </H2>
<H3 align="center"> UF4A1-moodle-EricMolina </H3>

Los requisitos para comenzar con la instalación son:

> 1. Tener Windows 10 64 bits
> 1. Poder conseguir la versión de Xampp 7.0 o superior
> 1. Poder conseguir la versión de Moodle 2.7 o superior
> 1. Tener 1GB de RAM
> 1. 500MB de espacio disponible.

Cabe recalcar que la documentación oficial de Moodle en local sólo está disponible en el idioma Inglés.
1. Para comenzar con la instalación de Moodle en local, primero que debemos hacer es descargar el archivo de Moodle local desde la página web oficial, en mi caso, he instalado la versión 3.10.1 versión usuario, ya que existe una variación llamada "developer", la cual no queremos. El archivo lo encontraréis en las descargas de la página oficial (https://download.moodle.org/).
<p align="center">
<img src="https://github.com/EricMolina/UF4A1_instalacion_moodle_molinaeric/blob/main/moodle_01.JPG"
width="60%" height="60%"
</p>

2. Para continuar con la instalación, nos hace falta utilizar la aplicación "Xampp". La instalación de esta aplicación ya la he documentado en un anterior repositorio, el cual puedes encontrar aquí (https://github.com/EricMolina/UF3A4-wordpress-EricMolina/wiki). Está explicada junto a la instalación de WordPress, por si es de utilidad.
<p align="center">
<img src="https://github.com/EricMolina/UF4A1_instalacion_moodle_molinaeric/blob/main/moodle_02.jpg"
width="60%" height="60%"
</p>

3. Lo siguiente que tenemos que hacer es descomprimir el archivo descargado de la página oficial de Moodle en una carpeta que hayamos creado posteriormente dentro de la carpeta de la aplicación de Xampp llamada "htdocs".
<p align="center">
<img src="https://github.com/EricMolina/UF4A1_instalacion_moodle_molinaeric/blob/main/moodle_03.JPG"
width="60%" height="60%"
</p>

4. Lo cuarto que debemos hacer es abrir como administradores la aplicación de Xampp e instalar los servicios de Apache y MYSQL. Una vez instalados, los ejecutamos. Cuando estén ejecutados, vamos a nuestro navegador y escribimos "localhost". Si nos aparece información sobre Xampp, estará instalado correctamente.
<p align="center">
<img src="https://github.com/EricMolina/UF4A1_instalacion_moodle_molinaeric/blob/main/moodle_04.JPG"
width="60%" height="60%"
</p>

5. Lo que debemos hacer ahora es una base de datos MySQL para la instalación de Moodle. Para hacer esto, hacemos clic en “Admin” en el módulo de MySQL. Una vez dentro de la base de datos MySQL, tenemos que hacer clic en el botón de arriba llamado “Base de datos” y crear una nueva Base de datos. Introducimos un nombre, en mi caso TestWeb, y la creamos con el mismo nombre que le hayamos puesto a la carpeta del moodle en la carpeta de "htdocs".
<p align="center">
<img src="https://github.com/EricMolina/UF4A1_instalacion_moodle_molinaeric/blob/main/moodle_05.JPG"
width="60%" height="60%"
</p>

6. Una vez hecho todos los pasos anteriores, buscamos en nuestro navegador la página “localhost./moodle_molinaeric”, que es la carpeta donde hemos descomprimido el Moodle local y nos tiene que aparecer esto. Hacemos clic en “Vamos a ello” y proseguimos con la instalación. Lo primero que tenemos que seleccionar es el idioma en el que queremos instalar Moodle.
<p align="center">
<img src="https://github.com/EricMolina/UF4A1_instalacion_moodle_molinaeric/blob/main/moodle_06.JPG"
width="60%" height="60%"
</p>

7. En el siguiente paso nos pedirá la carpeta donde tenemos instalada la base de datos, ya que las demás direcciones no nos permite cambiarlas. En mi caso, la base de datos la tengo localizada en "G:\SMX2\Xampp\mysql\data\moodle_molinaeric". Le damos a siguiente y esperamos a que se configure todo.
<p align="center">
<img src="https://github.com/EricMolina/UF4A1_instalacion_moodle_molinaeric/blob/main/moodle_07.JPG"
width="60%" height="60%"
</p>

8. En el siguiente paso de la instalación tendremos que decir que tipo de base de datos estamos utilizando, en mi caso y en el vuestro, MYSQL nativo, ya que estamos utilizando los servicios de la aplicación Xampp.
<p align="center">
<img src="https://github.com/EricMolina/UF4A1_instalacion_moodle_molinaeric/blob/main/moodle_08.JPG"
width="60%" height="60%"
</p>

9. El paso que viene ahora es configurar pequeños detalles para que la base de datos y la aplicación Moodle estén totalmente conectados. El "servidor de la base de datos" lo dejamos como "localhost", el "nombre de la base de datos" será el nombre que hemos puesto en nuestra base de datos, en mi caso "moodle_molinaeric". El "usuario de la base de datos" lo dejamos como "root" y lo demás lo dejamos tal cual nos viene por defecto.
<p align="center">
<img src="https://github.com/EricMolina/UF4A1_instalacion_moodle_molinaeric/blob/main/moodle_09.JPG"
width="60%" height="60%"
</p>

10. Lo siguiente que nos pedirá es leer los términos de uso para el Moodle en local. Los leemos por si tenemos cualquier duda y continuamos con la instalación.
<p align="center">
<img src="https://github.com/EricMolina/UF4A1_instalacion_moodle_molinaeric/blob/main/moodle_10.JPG"
width="60%" height="60%"
</p>

11. En el siguiente paso nos saldrá todos los fallos que nos han ocurrido durante la instalación. Lo que debemos hacer es acceder al archivo localizado en los archivos de Xampp en la siguiente ruta "Xampp/htdocs/moodle_molinaeric/config.php". Lo abrimos con un editor de texto, buscamos la línea 7 y reemplazamos manualmente la palabra "mysql" por "mariadb". Guardamos el archivo recién modificado, nos dirigimos a la parte inferior del todo de la página web y recargamos para ver si ese fallo sigue activo. Si no lo está, continuamos con la instalación.
<p align="center">
<img src="https://github.com/EricMolina/UF4A1_instalacion_moodle_molinaeric/blob/main/moodle_11.JPG"
width="60%" height="60%"
</p>

12. Una vez recargada la página, nos aparecerá otro error con el nombre "php_extension". Para arreglar este fallo debemos editar el archivo que está dentro de los archivos de Xampp, ubicado en la localización "Xampp/php/php.ini". Abrimos el archivo con un editor de texto, nos dirigimos a la línea 913, añadimos la línea "extension=php_intl.dll" y descomentamos la línea 922 quitando el punto y coma (;). Guardamos y continuamos con el siguiente paso.
<p align="center">
<img src="https://github.com/EricMolina/UF4A1_instalacion_moodle_molinaeric/blob/main/moodle_12.JPG"
width="60%" height="60%"
</p>

13. Ahora, sin salirnos del archivo "php.ini", nos dirigimos a la línea 1027, escribimos "en_utf8" después de "intl.default_locale=" y descomentamos la línea 1031 eliminando el punto y coma (;). Después de haber realizado estos cambios, guardamos los cambios, cerramos el editor de texto y reiniciamos los servicios de Xampp. Una vez vueltos a iniciar, recargamos la página web y ahora nos dejará continuar con la instalación sin problemas.
<p align="center">
<img src="https://github.com/EricMolina/UF4A1_instalacion_moodle_molinaeric/blob/main/moodle_13.JPG"
width="60%" height="60%"
</p>

14. Al comenzar a instalar el Moodle, no nos aparecerá absolutamente nada. A los 10 minutos, nos comenzará a salir un montón de textos mostrando "éxito" sin parar. Esto puede llegar a tardar severos minutos, tenga paciencia.
<p align="center">
<img src="https://github.com/EricMolina/UF4A1_instalacion_moodle_molinaeric/blob/main/moodle_14.JPG"
width="60%" height="60%"
</p>

15. Cuando ya hayan acabado de aparecer todos los textos, le damos al botón de "Continuar" para proseguir con la instalación.
<p align="center">
<img src="https://github.com/EricMolina/UF4A1_instalacion_moodle_molinaeric/blob/main/moodle_15.JPG"
width="60%" height="60%"
</p>

16. Este es un punto crucial para nuestra instalación de Moodle, ya que en este apartado especificaremos todos los detalles que necesitaremos para que nuestro Moodle funcione como nosotros queremos. Como yo solo lo estoy instalando para realizar esta documentación, rellenaré los campos obligatorios (marcados con una exclamación roja) y continuaré con la instalación.
<p align="center">
<img src="https://github.com/EricMolina/UF4A1_instalacion_moodle_molinaeric/blob/main/moodle_16.JPG"
width="60%" height="60%"
</p>

17. Si al continuar con la instalación le ha salido un error y no le carga absolutamente nada del Moodle local, continúe con este paso. Si lo siguiente que le pide es iniciar sesión, vaya al siguiente paso. Para corregir este error debemos editar el archivo "index.php" localizado en la ruta "Xampp/htdocs/moodle_molinaeric/admin/index.php". Abrimos el archivo con un editor de texto, nos dirigimos a la línea 731 y escribimos dos barras (//) en la parte izquierda de la línea. Guardamos los cambios hechos y cerramos el editor de texto.
<p align="center">
<img src="https://github.com/EricMolina/UF4A1_instalacion_moodle_molinaeric/blob/main/moodle_17.JPG"
width="60%" height="60%"
</p>

18. Ya teniendo todo esto hecho, escribimos en nuestro buscador "localhost/moodle_molinaeric/login/index.php". Introducimos las credenciales escritas anteriormente y nos debe dejar entrar a nuestro Moodle local sin problema alguno.
<p align="center">
<img src="https://github.com/EricMolina/UF4A1_instalacion_moodle_molinaeric/blob/main/moodle_18.JPG"
width="60%" height="60%"
</p>

19. En este punto debemos decir cómo se llama nuestro Moodle local, en mi caso lo he llamado "Moodle SMX MP8". Guardamos los valores introducidos y ya podemos editar a nuestro gusto el Moodle local.
<p align="center">
<img src="https://github.com/EricMolina/UF4A1_instalacion_moodle_molinaeric/blob/main/moodle_19.JPG"
width="60%" height="60%"
</p>

20. Llegados a este punto, ya tenemos instalado totalmente el Moodle en local. Para cerrarlo, simplemente cerramos los servicios del Xampp y cerramos el Xampp. Para volver a abrir el Moodle y poder editarlo, abrimos el Xampp como administradores, ejecutamos los dos servicios que necesitamos e introducimos la dirección en nuestro navegador para poder iniciar sesión (localhost/moodle_molinaeric/login/index.php). Espero que esta guía os haya servido y que recurráis a ella cuando un amigo vuestro necesite instalar Moodle en local.
<p align="center">
<img src="https://github.com/EricMolina/UF4A1_instalacion_moodle_molinaeric/blob/main/moodle_20.JPG"
width="60%" height="60%"
</p>