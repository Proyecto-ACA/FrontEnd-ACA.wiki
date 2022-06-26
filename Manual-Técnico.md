![image](https://user-images.githubusercontent.com/37675968/175797817-6b5cd50b-ceac-4723-be17-27292b70a6c0.png)
# Contenido
# 1. Introducción
#### El siguiente manual se ha desarrollado con la finalidad de dar a conocer la información necesaria para que posteriormente los desarrolladores que quieran seguir mejorando la página puedan editarlo de una manera apropiada, así como poder realizarle el debido mantenimiento y exploración a la página @Lessa, la cual consta de diferentes actividades para que los usuarios puedan aprender el lenguaje de señas.
# 2. Objetivos
## 2.1 Objetivo general
#### Este documento se ha creado con el propósito de mostrar cómo fue diseñada la página web, así como dar referencias de cómo se interactúa con el programa, para que este pueda ser actualizado y darle mantenimiento en caso de que falle. Se diseñó con el propósito de guiar a los programadores como se hizo, código fuente, etc.
## 2.2 Objetivos específicos 
* Mostrar el código fuente para posibles mejoras o actualizaciones en un futuro.
* Requisitos para la ejecución de la página web.
* Describir herramientas utilizadas en el desarrollo.
# 3. Alcance
#### El presente documento fue diseñado para explicar el funcionamiento de la página @Lessa junto con la base de datos y demás tecnologías. Puede ser tomado como referente para futuros proyectos semejantes.
# 4. Requerimientos técnicos
## 4.1 Software
* Navegador web: Google Chrome, Mozilla Firefox, Opera, etc. Para el manejo de la aplicación.
* Gestor de base de datos: Postgres (pgAdmin), para la administración de los registros almacenados.
* Aplicación para desarrollo: Visual Studio Code, para la modificación o actualización del código fuente junto al diseño.
## 4.2 Hardware
#### Requerimientos mínimos para hardware
* Procesador: 1.6 GHz o superior
* Memoria RAM: 3 GB
* Disco duro: 500 GB
# 5. Herramientas y lenguajes utilizados para el desarrollo
* **Visual Studio Code:** Visual Studio Code es un que permite trabajar con diversos lenguajes de programación, admite gestionar tus propios atajos de teclado y refactorizar el código. Es gratuito, de código abierto y nos proporciona una utilidad para descargar y gestionar extensiones con las que podemos personalizar y potenciar esta herramienta. Las extensiones de Visual Studio Code nos otorgan infinidad de opciones, como colorear tabulaciones, etiquetas o recomendaciones de autocompletado. También hay extensiones que nos ayudan con el lenguaje de programación que vayamos a usar, como por ejemplo para Python, C / C++, JavaScript, etc.
* **Postgresql (pgAdmin):** pgAdmin 4 es la principal herramienta de gestión de código abierto para Postgres. pgAdmin está diseñado para monitorear y administrar múltiples servidores de bases de datos PostgreSQL y EDB Advanced Server, tanto locales como remotos, a través de una sola interfaz gráfica que permite la fácil creación y administración de objetos de bases de datos, así como una serie de otras herramientas para administrar sus bases de datos. pgAdmin se puede instalar en dos modos: modo de escritorio y servidor. El modo de escritorio se instala como una aplicación independiente que utiliza el mismo usuario del sistema operativo, mientras que se puede acceder al modo de servidor a través de la red, lo que permite que lo utilicen varios usuarios.
* **Github:** GitHub es una plataforma de desarrollo colaborativo de software para alojar proyectos utilizando el sistema de control de versiones Git. GitHub aloja tu repositorio de código y te brinda herramientas muy útiles para el trabajo en equipo. Además de eso, puedes contribuir a mejorar el software de los demás. Para poder alcanzar esta meta, GitHub provee de funcionalidades para hacer un fork que es simplemente clonar un repositorio ajeno (Repositorio original de @Lessa a un nuevo repositorio), para eliminar algún bug o modificar cosas de él. Para @Lessa, se maneja un repositorio público el cual se contribuye diferentes commits con ajustes o cambios que se realizan en el software, haciendo así un trabajo en equipo en el desarrollo del aplicativo.
* **Docker:** Envuelven una pieza de software en un sistema de archivos completo que contiene todo lo necesario para funcionar: código, tiempo de ejecución, herramientas del sistema, las bibliotecas del sistema, cualquier cosa que se puede instalar en un servidor. Esto garantiza que el software se ejecutará siempre la misma, independientemente de su medio ambiente. Se usa Docker para poder desarrollar de una manera más cómoda, ya que este software contiene millones de librerías y herramientas para poder codificar.
* **JavaScript:** JavaScript es un lenguaje de programación que se utiliza principalmente para crear páginas web dinámicas. Permite a los programadores implementar funciones complejas en las páginas web para añadirles  más interactividad.
* **NodeJS:** NodeJS es un entorno de código abierto (Open Source), multiplataforma y que ejecuta el código Javascript fuera de un navegador. NodeJS  es un entorno de ejecución de Javascript que se orienta a eventos asíncronos (los eventos no dependen de que otros se hayan ejecutado previamente) y que puede construir aplicaciones en red escalables.
# 6. Ejecución del programa
#### La página web está alojada localmente.
* Como primer paso debemos de clonar el Frontend y Backend alojados en el siguiente repositorio https://github.com/Proyecto-ACA
* Posteriormente creamos un archivo .env en el Backend y dentro copiamos la información que está dentro del archivo .env_example para poder hacer la conexión con pgAdmin. 
#### ![image](https://user-images.githubusercontent.com/37675968/175798748-4a690f34-823d-4a3f-9948-d2ae94f972c9.png)




