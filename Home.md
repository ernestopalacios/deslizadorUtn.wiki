#Deslizador Lineal UTN
######Autor: [Ernesto Palacios](https://www.youtube.com/channel/UCf0lYw_2mCJs24QBADc4J2w "Canal de YouTube") - [Universidad Técnica del Norte](http://utn.edu.ec/ "UTN - Ibarra")

![Deslizador Lineal UTN](https://drive.google.com/uc?export=view&id=0BzB5OwrsWbU7UzFVc2o4NmlLZ1k)

##Introducción

El presente trabajo de grado describe el diseño e implementación de un sistema modular para realizar prácticas de servomecanismos y control, el cual brinda a los estudiantes de la Facultad de Ingeniería en Ciencias Aplicadas mayor flexibilidad a la hora de realizar sus proyectos.

A la hora de realizar prácticas de control se pueden utilizar diferentes tipos de programación, el control puede ser implementado utilizando LabVIEW, Matlab o un microcontrolador, y ser desplegado en el deslizador de una manera rápida. Es posible modificar el código del [microcontrolador](http://developer.mbed.org/ "mbed.org"), si el servomotor estuviera controlado por un PLC se necesitaría volver a programar el dispositivo con cada cambio del programa, en cambio al utilizar este sistema eso no es necesario ya que el control del sistema lo realiza el programa del estudiante directamente.

### Configuración Inicial

* [Instalar las librerías](https://github.com/ernestopalacios/deslizadorUtn/wiki/Instalaci%C3%B3n-de-Librerias)
* [Configurar la comunicación serial](https://github.com/ernestopalacios/deslizadorUtn/wiki/Comunicaci%C3%B3n-Serial)
* [Configurar la comunicación Ethernet](https://github.com/ernestopalacios/deslizadorUtn/wiki/Comunicaci%C3%B3n-Ethernet)

### Distribución del proyecto

Se ha distribuido el proyecto en carpetas que representan cada subsistema.

![Carpetas del Proyecto](http://drive.google.com/uc?export=view&id=0BzB5OwrsWbU7bkY1NEJsaUMyY00)

* [Documentación](https://github.com/ernestopalacios/deslizadorUtn/wiki/Documentacion)(-> deslizadorlineal)
* [Subsistema Mecánico](https://github.com/ernestopalacios/deslizadorUtn/wiki/Subsistema-Mec%C3%A1nico)(-> deslizador)
* [Subsistema Electrónico](https://github.com/ernestopalacios/deslizadorUtn/wiki/Subsistema-Electr%C3%B3nico)(-> mbed)
* [Subsistema de Control](https://github.com/ernestopalacios/deslizadorUtn/wiki/Subsistema-de-Control)(-> labview)

### Funcionamiento

####Anteproyecto:
<a href="http://www.youtube.com/watch?feature=player_embedded&v=ixD93ARN_CQ
" target="_blank"><img src="http://img.youtube.com/vi/ixD93ARN_CQ/0.jpg" 
alt="PRESENTACION DEL ANTEPROYECTO" width="240" height="180" border="10" /></a>

####Funcionamiento:
<a href="http://www.youtube.com/watch?feature=player_embedded&v=rciYwd7sMjk
" target="_blank"><img src="http://img.youtube.com/vi/rciYwd7sMjk/0.jpg" 
alt="FUNCIONAMIENTO DEL DESLIZADOR" width="240" height="180" border="10" /></a>

####Otros tipos de deslizador:
<a href="http://www.youtube.com/watch?feature=player_embedded&v=JBuuvsSqFFk
" target="_blank"><img src="http://img.youtube.com/vi/JBuuvsSqFFk/0.jpg" 
alt="TIPOS DE DESLIZADOR" width="240" height="180" border="10" /></a>

