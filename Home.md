#Deslizador Lineal UTN
######Autor: [Ernesto Palacios](https://www.youtube.com/channel/UCf0lYw_2mCJs24QBADc4J2w "Canal de YouTube") - [Universidad Técnica del Norte](http://utn.edu.ec/ "UTN - Ibarra")

![Deslizador Lineal UTN](https://drive.google.com/uc?export=view&id=0BzB5OwrsWbU7UzFVc2o4NmlLZ1k)

##Introducción

El presente trabajo de grado describe el diseño e implementación de un sistema modular para realizar prácticas de servomecanismos y control, el cual brinda a los estudiantes de la Facultad de Ingeniería en Ciencias Aplicadas tener mayor flexibilidad a la hora de realizar sus proyectos.

El circuito electrónico permite controlar el servomotor, esto permite que la comunicación con el controlador del motor se realice de una manera muy fácil, y aún más, estas librerías cuentan con tres
niveles de abstracción, liberando al estudiante de los detalles de implementación del sistema, y de esta manera permitiéndole centrarse en el desarrollo de su aplicación.

A la hora de realizar prácticas de control ya que se pueden utilizar diferentes tipos de programación, el control puede ser implementado utilizando LabVIEW, Matlab o un microcontrolador, y ser desplegado en el deslizador de una manera rápida. Es posible modificar el código del controlador y volverlo a ejecutar de una manera rápida, si el servomotor estuviera controlado por un PLC se necesitaría volver a programar el dispositivo con cada cambio del programa, en cambio al utilizar este sistema eso no es necesario ya que el control del sistema lo realiza el programa del estudiante directamente.

### Configuración Inicial

* [Instalar las librerías](https://github.com/ernestopalacios/deslizadorUtn/wiki/librerias)
* [Configurar la comunicación serial](https://github.com/ernestopalacios/deslizadorUtn/wiki/serial)
* [Configurar la comunicación Ethernet](https://github.com/ernestopalacios/deslizadorUtn/wiki/ethernet)

### Distribución del proyecto

Se ha distribuido el proyecto en carpetas que representan cada subsistema.

[IMAGEN CARPETAS]

* [Documentación](https://github.com/ernestopalacios/deslizadorUtn/wiki/Documentacion)
* [Subsistema Mecánico](https://github.com/ernestopalacios/deslizadorUtn/wiki/Subsistema-Mec%C3%A1nico)
* [Subsistema Electrónico](https://github.com/ernestopalacios/deslizadorUtn/wiki/Subsistema-Electr%C3%B3nico)
* [Subsistema de Control](https://github.com/ernestopalacios/deslizadorUtn/wiki/Subsistema-de-Control)

### Funcionamiento

####Anteproyecto:
<a href="http://www.youtube.com/watch?feature=player_embedded&v=ixD93ARN_CQ
" target="_blank"><img src="http://img.youtube.com/vi/ixD93ARN_CQ/0.jpg" 
alt="PRESENTACION DEL ANTEPROYECTO" width="240" height="180" border="10" /></a>

####Funcionamiento
<a href="http://www.youtube.com/watch?feature=player_embedded&v=rciYwd7sMjk
" target="_blank"><img src="http://img.youtube.com/vi/rciYwd7sMjk/0.jpg" 
alt="FUNCIONAMIENTO DEL DESLIZADOR" width="240" height="180" border="10" /></a>




