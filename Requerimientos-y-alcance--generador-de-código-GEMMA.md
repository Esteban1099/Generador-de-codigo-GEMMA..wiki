# ¿Cómo va todo hasta ahora?

## ¡Esperamos bien!

Entendido el estado del arte ya estamos completamente sumergidos en el proyecto del generador de código GEMMA, pero como todo en la vida tenemos que proponernos un alcance con eso poder definir que requerimos para llegar a alcanzar lo propuesto.

### ¿Hasta dónde queremos llegar con este proyecto?

![](http://www.cubahora.cu/uploads/imagen/2018/09/02/obtivos.jpg)

Gracias a que pudimos reunirnos con Giacomo Barbieri y David Gutiérrez representantes fundamentales de nuestros stakeholders además de colaboradores en este proyecto (Guiándonos en su conocimiento en la parte de automatización industrial y el patrón de diseño creado por ellos para programar procesos basados en GEMMA para los PLC) como mencionamos en el estado del arte, creamos un Mockup del generador de código GEMMA el cual se diseñó en la presentación que se encuentra en el siguiente link:

https://1drv.ms/p/s!AjY653Y43jljgSnt5_vT0qTrEp94

Luego de ver esta presentación seguro ya tienes una gran idea del alcance del proyecto y los requerimientos del mismo.

A manera de resumen podemos ver lo siguiente:

### Alcance

El proyecto del generador de código GEMMA tiene como objetivos:
* Diseñar una interfaz gráfica interactiva en la cual puedan modelar los Macro OMs, OMs y relaciones entre OM_OM, Macro OM_Macro OM y Macro OM_OM existentes en el GEMMMA.

* La generación de 2 archivos (GVL y GEMMA) además de la generación de un archivo por cada OM seleccionado en el proceso industrial a automatizar.

* La creación de un generador de código que reciba como input la representación gráfica de la instancia  del modelo GEMMA del proceso a automatizar y produzca como output los archivos del literal anterior en un lenguaje ST soportado por los PLCs y que sea en código modular y optimo (Respetando el patrón de diseño creado por Giacomo Barbieri y David Gutiérrez).

### Requerimientos

Los requerimientos se ven plasmados en el siguiente diagrama:

![](https://scontent.fbog2-2.fna.fbcdn.net/v/t1.0-9/72264130_2577131089174368_6020760704007536640_n.jpg?_nc_cat=108&_nc_oc=AQn6ykCInwZ2-hRH1gCRBUgt6yG4kABx_E_7uZpsX4CNFCgs6XHlvXBKHILTdy16Vc4&_nc_ht=scontent.fbog2-2.fna&oh=65a65b6b9bd2be04604788b0d8809583&oe=5E1F1530)
