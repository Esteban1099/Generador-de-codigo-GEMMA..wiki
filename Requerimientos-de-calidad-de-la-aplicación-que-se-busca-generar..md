# ¿Sera que una aplicación para programar PLCs debe satisfacer algún requerimiento de calidad?

![](http://blogs.upn.edu.pe/ingenieria/wp-content/uploads/sites/4/2015/03/upn_Indicadores.jpg)

La aplicación que buscamos generar es un programa para implementar lógica a los PLCs en los cuales se implementen rutinas de control para procesos industriales que se buscan automatizar, dado esto y tomando en cuenta que la aplicación corre sobre un ambiente de desarrollo especifico (CoDeSys) pudimos notar que deben satisfacer el siguiente requerimiento de calidad:

MANTENIBILIDAD.

![](http://3.bp.blogspot.com/-tZV28YDS5us/VFeeQmcQ69I/AAAAAAAAAC0/m6myz6jxOIk/s1600/foto-tecnologia-ingenieria.jpg)

La idea del programa que implementa las rutinas de control en los PLCs no es que sea simplemente generar código espagueti que sea difícil de leer y mantener a lo largo del tiempo, por el contrario, debemos realizar la generación de código en razón a obtener un código que sea claro, use de la forma más óptima y mantenible las estructuras de control junto con la creación de variables. Esto sumando el hecho que nuestro generador de código GEMMA está basado en un patrón de diseño de código para programar en PLC expuesto por el profesor de la universidad de Los Andes Geacomo Barbieri y su estudiante David Gutiérrez en su paper “A GEMMA-based design pattern for PLC code of Industrial Automation Modules” que pueden encontrar en “estado del arte”, el cual de por sí ya busca satisfacer este requerimiento generando un estilo modular que es bastante mantenible.


¿Sera que existen otros requerimientos de calidad que deba cumplir un programa para PLCs?


La respuesta es no, la verdad al ser un programa que corre desde un escritorio el cual simplemente busca programar valga la redundancia a los PLCs no cuenta con una alta escalabilidad, disponibilidad que tenga dependencia externa al computador donde se ejecute, el desempeño de cierta manera se ve inmerso en la matenibilidad puesto que en si no se programan algoritmos de gran complejidad o búsquedas sobre grandes data sets, simplemente se realizan instrucciones  lógicas básicas para automatización de tareas. En cuanto a la seguridad pues nuestra aplicación destino no requiere de la misma y la interoperabilidad es un requerimiento que ya está cumplido en el ambiente de desarrollo CoDeSys al permitir exportar un PCLopenXML que puede importar cualquier IDE de desarrollo de código para PLC  existentes en la actualidad.
