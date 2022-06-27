![image](https://user-images.githubusercontent.com/37675968/175797817-6b5cd50b-ceac-4723-be17-27292b70a6c0.png)
# Contenido
* [1. Introducción](https://github.com/Proyecto-ACA/FrontEnd-ACA/wiki/Manual-T%C3%A9cnico/_edit#1-introducci%C3%B3n)
* [2. Objetivos](https://github.com/Proyecto-ACA/FrontEnd-ACA/wiki/Manual-T%C3%A9cnico/_edit#2-objetivos)
   * [2.1 Objetivo general](https://github.com/Proyecto-ACA/FrontEnd-ACA/wiki/Manual-T%C3%A9cnico/_edit#21-objetivo-general)
   * [2.2 Objetivos específicos](https://github.com/Proyecto-ACA/FrontEnd-ACA/wiki/Manual-T%C3%A9cnico/_edit#22-objetivos-espec%C3%ADficos)
* [3. Alcance](https://github.com/Proyecto-ACA/FrontEnd-ACA/wiki/Manual-T%C3%A9cnico/_edit#3-alcance)
* [4. Requerimientos técnicos](https://github.com/Proyecto-ACA/FrontEnd-ACA/wiki/Manual-T%C3%A9cnico/_edit#4-requerimientos-t%C3%A9cnicos)
   * [4.1 Software](https://github.com/Proyecto-ACA/FrontEnd-ACA/wiki/Manual-T%C3%A9cnico/_edit#41-software)
   * [4.2 Hardware](https://github.com/Proyecto-ACA/FrontEnd-ACA/wiki/Manual-T%C3%A9cnico/_edit#42-hardware)
* [5. Herramientas y lenguajes utilizados para el desarrollo](https://github.com/Proyecto-ACA/FrontEnd-ACA/wiki/Manual-T%C3%A9cnico/_edit#5-herramientas-y-lenguajes-utilizados-para-el-desarrollo)
* [6. Ejecución del programa](https://github.com/Proyecto-ACA/FrontEnd-ACA/wiki/Manual-T%C3%A9cnico/_edit#6-ejecuci%C3%B3n-del-programa)
* [7. Diagrama Entidad-relación](https://github.com/Proyecto-ACA/FrontEnd-ACA/wiki/Manual-T%C3%A9cnico/_edit#7-diagrama-entidad-relaci%C3%B3n)
# 1. Introducción
El siguiente manual se ha desarrollado con la finalidad de dar a conocer la información necesaria para que posteriormente los desarrolladores que quieran seguir mejorando la página puedan editarlo de una manera apropiada, así como poder realizarle el debido mantenimiento y exploración a la página @Lessa, la cual consta de diferentes actividades para que los usuarios puedan aprender el lenguaje de señas.
# 2. Objetivos
## 2.1 Objetivo general
Este documento se ha creado con el propósito de mostrar cómo fue diseñada la página web, así como dar referencias de cómo se interactúa con el programa, para que este pueda ser actualizado y darle mantenimiento en caso de que falle. Se diseñó con el propósito de guiar a los programadores como se hizo, código fuente, etc.
## 2.2 Objetivos específicos 
* Mostrar el código fuente para posibles mejoras o actualizaciones en un futuro.
* Requisitos para la ejecución de la página web.
* Describir herramientas utilizadas en el desarrollo.
# 3. Alcance
El presente documento fue diseñado para explicar el funcionamiento de la página @Lessa junto con la base de datos y demás tecnologías. Puede ser tomado como referente para futuros proyectos semejantes.
# 4. Requerimientos técnicos
## 4.1 Software
* **Navegador web:** Google Chrome, Mozilla Firefox, Opera, etc. Para el manejo de la aplicación.
* **Gestor de base de datos:** Postgres (pgAdmin), para la administración de los registros almacenados.
* **Aplicación para desarrollo:** Visual Studio Code, para la modificación o actualización del código fuente junto al diseño.
## 4.2 Hardware
Requerimientos mínimos para hardware
* **Procesador:** 1.6 GHz o superior
* **Memoria RAM:** 3 GB
* **Disco duro:** 500 GB
# 5. Herramientas y lenguajes utilizados para el desarrollo
* **Visual Studio Code:** Visual Studio Code es un que permite trabajar con diversos lenguajes de programación, admite gestionar tus propios atajos de teclado y refactorizar el código. Es gratuito, de código abierto y nos proporciona una utilidad para descargar y gestionar extensiones con las que podemos personalizar y potenciar esta herramienta. Las extensiones de Visual Studio Code nos otorgan infinidad de opciones, como colorear tabulaciones, etiquetas o recomendaciones de autocompletado. También hay extensiones que nos ayudan con el lenguaje de programación que vayamos a usar, como por ejemplo para Python, C / C++, JavaScript, etc.
* **Postgresql (pgAdmin):** pgAdmin 4 es la principal herramienta de gestión de código abierto para Postgres. pgAdmin está diseñado para monitorear y administrar múltiples servidores de bases de datos PostgreSQL y EDB Advanced Server, tanto locales como remotos, a través de una sola interfaz gráfica que permite la fácil creación y administración de objetos de bases de datos, así como una serie de otras herramientas para administrar sus bases de datos. pgAdmin se puede instalar en dos modos: modo de escritorio y servidor. El modo de escritorio se instala como una aplicación independiente que utiliza el mismo usuario del sistema operativo, mientras que se puede acceder al modo de servidor a través de la red, lo que permite que lo utilicen varios usuarios.
* **Github:** GitHub es una plataforma de desarrollo colaborativo de software para alojar proyectos utilizando el sistema de control de versiones Git. GitHub aloja tu repositorio de código y te brinda herramientas muy útiles para el trabajo en equipo. Además de eso, puedes contribuir a mejorar el software de los demás. Para poder alcanzar esta meta, GitHub provee de funcionalidades para hacer un fork que es simplemente clonar un repositorio ajeno (Repositorio original de @Lessa a un nuevo repositorio), para eliminar algún bug o modificar cosas de él. Para @Lessa, se maneja un repositorio público el cual se contribuye diferentes commits con ajustes o cambios que se realizan en el software, haciendo así un trabajo en equipo en el desarrollo del aplicativo.
* **Docker:** Envuelven una pieza de software en un sistema de archivos completo que contiene todo lo necesario para funcionar: código, tiempo de ejecución, herramientas del sistema, las bibliotecas del sistema, cualquier cosa que se puede instalar en un servidor. Esto garantiza que el software se ejecutará siempre la misma, independientemente de su medio ambiente. Se usa Docker para poder desarrollar de una manera más cómoda, ya que este software contiene millones de librerías y herramientas para poder codificar.
* **JavaScript:** JavaScript es un lenguaje de programación que se utiliza principalmente para crear páginas web dinámicas. Permite a los programadores implementar funciones complejas en las páginas web para añadirles  más interactividad.
* **NodeJS:** NodeJS es un entorno de código abierto (Open Source), multiplataforma y que ejecuta el código Javascript fuera de un navegador. NodeJS  es un entorno de ejecución de Javascript que se orienta a eventos asíncronos (los eventos no dependen de que otros se hayan ejecutado previamente) y que puede construir aplicaciones en red escalables.
# 6. Ejecución del programa
La página web está alojada localmente.
* Como primer paso debemos de clonar el Frontend y Backend alojados en el siguiente repositorio https://github.com/Proyecto-ACA
* Posteriormente creamos un archivo .env en el Backend y dentro copiamos la información que está dentro del archivo .env_example para poder hacer la conexión con pgAdmin.
# ![image](https://user-images.githubusercontent.com/37675968/175798748-4a690f34-823d-4a3f-9948-d2ae94f972c9.png)
Luego instalamos npm en nuestro proyecto con el siguiente comando 
# ![image](https://user-images.githubusercontent.com/37675968/175830621-095e83d4-a2ac-4e4b-a0ea-3f6272d9cdbd.png)
Abrimos la aplicación de pgAmin, creamos un usuario llamado Lessa, con contraseña root y con todos los privilegios
# ![image](https://user-images.githubusercontent.com/37675968/175830644-380296b8-9f31-45c7-8c88-e4feec28c9ad.png)
Luego creamos una base de datos llamada Lessa con Owner Lessa creado anteriormente
# ![image](https://user-images.githubusercontent.com/37675968/175830664-c1c930dc-c44c-4647-8330-20fce91d75fd.png)
En el backend existe una carpeta llamada sql donde hay un archivo llamado FillDB.sql donde están los inserts que necesitamos
# ![image](https://user-images.githubusercontent.com/37675968/175830681-4712d7ff-d628-4a2f-b2ac-64e17b23488a.png)
En pgAdmin creamos un nuevo script copiamos y pegamos los inserts para posteriormente correrlos e insertar la información
# ![image](https://user-images.githubusercontent.com/37675968/175830697-2fe9ffcf-0279-4057-9618-2f954f39aa1a.png)
Después ejecutamos con el siguiente comando para ejecutar
# ![image](https://user-images.githubusercontent.com/37675968/175830761-bbb2e945-db06-4809-bc4e-07921b67fe53.png)
Y si no da ningun error, con todo eso ya podemos ver nuestra página web en el localhost con la siguiente url: [Lessa](http://localhost:3000/login)
# 7. Diagrama Entidad-relación
![image](https://user-images.githubusercontent.com/37675968/175830815-b8ef2698-d29e-488d-8190-e0def1dec260.png)










