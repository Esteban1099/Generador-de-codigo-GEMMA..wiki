# ¿Qué tal el abre bocas del proyecto?

## Esperamos les gusto tanto como a nosotros.

![](https://st2.depositphotos.com/1724125/7061/v/950/depositphotos_70613595-stock-illustration-cool-kid.jpg)

Ahora entonces empecemos por describir el problema al que estamos dando solución en este proyecto. Para entender claramente el problema debemos contextualizarnos, en la actualidad las industrias cada vez más manejan módulos de producción automática (automatización industrial) los cuales cuentan con ayuda de software para programar las tareas que cada módulo debe realizar.

El software que utilizan para programar las tareas en automatización industrial se llama PLC (podemos verlos como Arduinos industriales), en resumen es una mini computadora programable donde se programan de las rutinas de control (tareas) de los módulos de automatización. La automatización de procesos industriales sigue un estándar en cuanto al sistema de automatización del proceso que se conoce como GEMMA, este estándar ayuda a modelar el proceso en diferentes modos de funcionamiento como: casos de emergencia, recuperación, en marcha y demás.

Un ejemplo, el proceso de sellado y empaque de botellas de agua  varía de acuerdo al modo de funcionamiento en el que la máquina que automatiza el proceso se encuentre, puesto que la rutina de control del funcionamiento “parada de emergencia” es completamente diferente al funcionamiento en “marcha normal”. Ahora bien, el GEMMA estandarizo los modos operacionales que se pueden presentar en los procesos industriales y las transiciones entre estos modos operacionales y luego los agrupo en 3 grupos, lo que se plasmó en el siguiente gráfico:

![](https://scontent.fbog2-1.fna.fbcdn.net/v/t1.0-9/71766903_2577024035851740_7218799920935862272_n.jpg?_nc_cat=110&_nc_oc=AQlQXTV7R3FGtbLcLY27zf54kuwdlS7QywE8FHaiOn2juruyJY_tyyIriefPe1sFJvg&_nc_ht=scontent.fbog2-1.fna&oh=9217cc5cd5fc409d33a489d71d9fe7cc&oe=5E358FAF)

En esta imagen podemos ver como existen modos operacionales (OMs) son los rectángulos que tienen etiquetas con la letra A, B y C sumado a números entre 1 y 7, estos OMs se agruparon en modos operacionales macro (Macro OMs) los cuales se ven como rectángulos pintados en color (amarillo, rojo y verde) y finalmente las transiciones que pueden existir entre OMs y Macro OMs que son las flechas en azul.
Si desean conocer más profundamente el GEMMA pueden leer el artículo en el siguiente link:

https://www.researchgate.net/publication/282152113_GEMMA_Una_Herramienta_Universal_para_la_Automatizacion_de_Procesos

Teniendo claro el GEMMA, entendemos que es un modelo el cual se puede instanciar de acuerdo a las particularidades del proceso que se desee automatizar, esto quiere decir que no todos los procesos tienen los mismos OMs o que deben tener estrictamente todos los OMs del GEMMA; simplemente el proceso X que deseemos automatizar debe respetar los estándares del GEMMA es decir contar únicamente con los OMs que el GEMMA propone y de igual manera respetar las transiciones entre los mismos.

Se preguntaran, si la rutina de control cambia con cada OM entonces ¿Por cada OM se debe programar una tarea particular?, pues ¡sí!

Las rutinas de control que se programan en cada OM en este proyecto no es código que el generador que se va a crear produzca como salida, esto dado a que son rutinas que varían de acuerdo al proceso, sin embargo ya existen generadores de código para plasmar estar rutinas  si les pasan como entrada diagramas en GRAFCET (lenguaje para modelas tareas secuenciales) que modelen las mismas. El problema que si va a cubrir nuestro generador de código es la codificación del modelo GEMMA de un proceso industrial X que se desee automatizar, dado que no importa el proceso que se desee programar en el PLC el código que modela el GEMMA es muy repetitivo y una tarea que se podría generar de forma automática ahorrando tiempo de codificación para quienes programan los procesos en los PLCs (en su gran mayoría ingenieros mecánicos) y disminuyendo la posibilidad de errores en el código.

La causa de este problema es principalmente que no existía un patrón de diseño de software programable en PLC el cual estuviera basado en el GEMMA, por lo tanto al momento de programar los procesos industriales y sus diferentes modos funcionales se realizaban de forma secuencial, lo cual causaba un código no modular propenso a errores y poco legible. El patrón de diseño de código para PLC que permite programar procesos industriales basados en el GEMMA, permitiendo modularidad y mejor entendimiento del código lo desarrollaron hasta este año (2019) el profesor de la universidad de Los Andes Giacomo Barbieri y su estudiante David Andrés Gutiérrez, este patrón de diseño es sobre el cual se basa el generador de código GEMMA.

Para conocer a profundidad sobre este patrón de diseños de software para la automatización industrial leer el paper en el siguiente link:

//link

### ¡Ya tenemos claro el problema! 

![](https://d3njjcbhbojbot.cloudfront.net/api/utilities/v1/imageproxy/https://coursera-course-photos.s3.amazonaws.com/06/706a90e8a411e6beb521d6b7344c25/solucion_problemas_curso_4.png?auto=format%2Ccompress&dpr=2.625)

### Pero, ¿Quiénes serán los stakeholders que se ven involucrados en este problema?

Analizando el contexto del problema identificamos los siguientes stakeholders:

* Los dueños de las plantas de producción industrial automatizada, estos desean aumentar la eficiencia de quienes programan los procesos industriales en los PLCs (sus trabajadores). Dado que el generador de código permite ahorrar tiempo y evitar errores en la labor de programación de los procesos en la planta  implican que se aumente la eficiencia de quienes se encargan de realizar esta labor.

* El gremio perteneciente a la automatización de procesos industriales, estos tienen como objetivo la inclusión de nuevas tecnologías como MDE para los procesos industriales lo cual se implementado en una herramienta tecnológica como un generador de código. 

* Los ingenieros mecánicos quienes se encargan de programar los procesos industriales en los PLCs, estos quieren que el generador de código que crearemos les ahorre tiempo en codificación de tareas repetitivas y que implementen el patrón de diseño de código para la automatización industrial basada en el GEMMA (Patrón nombrado anteriormente).

### ¿Sera que ya existe alguna solución a este problema?

Realizando un estudio de como se ha relacionado ingeniería basada en modelos (MDE) en la automatización industrial, identificamos que desde los años 70’s existe un fuerte lazo entre la MDE y la automatización industrial gracias a que desde esa época existía la pregunta ¿Qué modelo debe seguir una línea de producción automática y cuál sería la mejor forma de representarlo? Desde ese entonces surgieron ideas como las redes de Petri, el lenguaje GRAFCET y finalmente el GEMMA; con esto podemos ver que la automatización industrial desde un inicio se ha visto basada en modelos al igual que MDE. 

Esta fuerte relación ha generado un amplio campo de desarrollo de software para potencializar y ayudar en el proceso de automatización en las plantas industriales, esto lo podemos ver primeramente en la creación de los PLCs para poder programar tareas que debe realizar los procesos que se desean automatizar.
También en el desarrollo de un framework que desarrolla un generador de código para PLCs (Código en lenguaje ST) que toman como entrada un modelo en GRAFCET y devuelven un código que tiene de forma automática la rutina de control que se le dio como input, esto bastante ligado a MDE. Este framework se llama MeiA (Metodología para ingeniería de automatización) si desean conocer más sobre esta metodología y su funcionamiento pueden leer el artículo en el siguiente link:

https://ocw.ehu.eus/pluginfile.php/12754/mod_resource/content/4/Metodologia%20MeiA%20OCW%202106-05-6.pdf

Sin embargo hasta ahora no ha existido un desarrollo de MDE que aborde nuestro problema en particular, esto debido a dos razones. En primer lugar nuestro problema de código repetitivo en la programación de procesos industriales que se desean automatizar basados en los estándares del GEMMA se crea hasta este año (2019) puesto que nace con el patrón de diseño que crearon el profesor Giacomo Barbieri y el estudiante David Gutiérrez ambos pertenecientes a la facultad de ingeniería mecánica de la universidad de Los Andes, gracias a que su patrón logro identificar que existía una forma de generar código modular y que contenía una parte de código repetitiva para cualquier proceso X que se deseaba plasmar en el PLC. La última razón es debido a que la ingeniería de automatización industrial se enfocó en manejar un estilo de modelamiento secuencial (GRAFCET) para poder representar rutinas de control, lo cual pues es magnífico, pero nunca se preocuparon por ver el GEMMA que es nuestro enfoque en particular con nuestra solución (Nuestro generador de código se basa en  modelar el GEMMA en la programación de los procesos en los PLCs), lo cual nos brinda la diferencia con cualquier otro desarrollo de MDE en el campo de la automatización industrial.

En este punto te das cuenta que nuestro proyecto está basado en otro proyecto es decir la creación de una patrón de diseño de software para la automatización industrial basado en el GEMMA con el objetivo de ayudarlo a generar de manera automática el código repetitivo que este patrón genera, por lo tanto te invitamos si no leíste el paper que explicaba de manera detallada este patrón expuesto anteriormente a que lo hagas.

Ya contemplados los stakeholders, las soluciones existentes a este problema y la posibilidad de hablar con los creadores del patrón de diseño de software basado en GEMMA para módulos de automatización industrial (Giacomo Barbieri y David Gutiérrez) podemos pensar en los requerimientos que debe satisfacer nuestro generador de código  GEMMA.

Los requerimientos los puedes ver en la página “Requerimientos y alcance generador de código GEMMA”

