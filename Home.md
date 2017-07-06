Welcome to the CatalogoDePeliculasSDLopcionPHP wiki!

Es un sistema diseñado en lenguaje PHP para publicar información de películas y realizar comentarios acerca de ellas por parte de los usuarios del sitio. El sitio está dividido en un Frontend y en un Backend.

La página de inicio (se llama index.php y está en la raíz del sitio) contiene un listado de películas en el que se puede visualizar los siguientes datos:
 una imagen del poster
 el nombre
 la sinopsis
 el año de estreno
 el género
 el promedio de la calificación que le dieron los usuarios del sitio en una escala de 1 a 5 estrellas (donde 5 es lo mejor y 1 lo peor).
Dicho listado está paginado de a 5 películas por página y permite:
a) Ordenar alfabéticamente por nombre de la película o por año de estreno.
b) Realizar búsquedas por año de estreno, género o nombre (que puede ser parcial, por ejemplo, si se busca por la palabra “ojo” aparecerá la película “El secreto de tus ojos”).
Además, haciendo clic en el poster o el nombre de la película se va ir a otro script que muestra información de dicha película. La información que se muestra es:
 la imagen del poster
 el nombre
 la sinopsis
 el año de estreno
 el género
 el promedio de la calificación que le dieron los usuarios del sitio en una escala de 1 a 5 estrellas
 listado ordenado por fecha (desde la más reciente a la más antigua) de todos
los comentarios que recibió dicha película. De cada comentario se  muestra:
o -cantidad de estrellas
o . el nombre y apellido del usuario autor del comentario
o . el comentario

Backend
Por otro lado la página de inicio tiene un enlace para que los usuarios que quieran comentar sobre las películas se registren. Sólo los usuarios registrados podrán comentar las películas. En el registro hay un formulario que solicita al usuario el apellido, el nombre, un nombre de usuario y una clave (que debe ingresarse dos veces, para validar del lado del cliente que esté bien escrita). Del formulario se valida (tanto del lado del cliente cómo del lado del servidor) que el nombre y apellido no sean vacíos y que solo tengan caracteres alfabéticos, que el nombre de
usuario tenga por lo menos 6 caracteres y que sean alfanuméricos y que la clave tenga por los menos 6 caracteres y que tenga letras (mayúsculas y minúsculas) además de por lo menos un número o un símbolo (ej, $, @, etc). Del lado del servidor se verifica que el nombre de usuario elegido no exista previamente en la base de datos.
Además de los usuarios que pueden realizar comentarios en las películas, existen usuarios administradores, los cuales pueden crear, editar y eliminar películas. Para el acceso de los usuarios que comentan películas y para los usuarios
administradores, existe un único inicio de sesión (pidiendo el nombre de usuario y la clave). Se valida del lado del cliente que ambos campos tengan por lo menos 6 caracteres y que el nombre de usuario tenga solo caracteres alfanuméricos. Luego del envío de los datos, se valida contra los datos previamente almacenados en la base de datos, que exista un usuario con dicho nombre de usuario y si existiese se debe validar que la clave coincida con la ingresada. En caso de éxito se redirige a la página de inicio indicando que el usuario está logueado y en caso de falla informar que el nombre de usuario o clave es incorrecto.
Por último, se implemento un único cierre de sesión, tanto para los usuarios que comentan películas como para los usuarios administradores. En caso de que el usuario que inicia la sesión sea un usuario administrador entonces
aparecerá en la página principal un enlace para poder hacer la gestión de las películas. Se verifica que el usuario que edita las películas sea un usuario administrador. También se verifica que haya un usuario logueado para poder
comentar y calificar películas.

