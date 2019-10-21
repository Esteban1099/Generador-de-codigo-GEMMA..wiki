# Como ya nos hemos empapado sobre este proyecto y sabemos cuál es nuestro objetivo podemos ahora bien analizar a fondo la arquitectura destino.

![](https://sc2.elpais.com.uy/files/article_main/uploads/2019/03/07/5c811e1193f9b.jpeg)

Para empezar quisiéramos contarles que existen diferentes ambientes de desarrollo para programar rutinas de control en diferentes PLCs. Para nutro generador de código GEMMA el IDE sobre el cual trabajaremos es CoDeSys, este es un entorno para desarrollar lógica sobre PLCs de referencia: IEC 61131-3.
Si desean descargarlo e interactuar con el mismo ustedes directamente en el link a continuación lo podrán descargar:

https://www.dropbox.com/s/03geq56grv4dd27/Setup_CODESYSV35SP9Patch4.exe?dl=0 

Ahora bien podemos encontrar que este IDE permite crear un nuevo proyecto donde se implementan las rutinas de control de cada PLC, al crear un nuevo proyecto en blanco notamos que se genera la siguiente estructura en CoDeSys.

![](https://scontent.fbog2-2.fna.fbcdn.net/v/t1.0-9/73399863_2588864781334332_6426009070456537088_n.jpg?_nc_cat=107&_nc_oc=AQml9p19HHewNxvJtw7HFmHdpxbNC-Z-ymRtlr4GLMlsOnQzPwhexo7ji6RJadvrlHE&_nc_ht=scontent.fbog2-2.fna&oh=9ccc1e4f66814028be83f76b7c34c45f&oe=5E5C7064)
 
Acá observamos que crea como raíz una objeto (En CoDeSys todo es un objeto) la cual tiene identificador el nombre del proyecto, seguido podemos ver que se encuentra adjunto a este objeto raíz un objeto dispositivo, el cual representa al PLC sobre el cual programaremos la rutina, adjunto al dispositivo encontramos un objeto “agrupador” denominado Lógica PLC el cual contiene el ultimo objeto identificado como Application.
Es de recalcar que para todos los proyectos se genera la misma estructura en CoDeSys, continuando nos encontrábamos en la Application, esta al ampliarla se ve de la siguiente manera:

![](https://scontent.fbog2-1.fna.fbcdn.net/v/t1.0-9/74455374_2588868358000641_5404805485444464640_n.jpg?_nc_cat=101&_nc_oc=AQkpE_qFUJK5KAHuyMqjpjsEpmpVDgd-jL4GCofDXXkwgsFnLbcg9U8llBBL4M5stwQ&_nc_ht=scontent.fbog2-1.fna&oh=4049996860750e9628d45ec3cf0cdde4&oe=5E5E2451)
 
Acá es donde se crea la magia, en primera se encuentran las librerías que debe usar CoDeSys para desplegar lógica a los PLCs sobre este objeto no vamos a realizar ninguna modificación, sumado a esto se crea un objeto POU en lenguaje ST que están representando el programa quien contienen la lógica de la rutina, este es: PLC_PRG. Este POU también se encuentra en la última parte que son: Configuración de tareas y Main Task, estos objetos simplemente son usados para poder exponer que una rutina sea cíclica es decir la lógica o los POUs que se encuentren en este Main Task se va a repetir de forma cíclica en un intervalo de tiempo establecido por cada programador en el Main Task. También, en la capa de Application podemos crear objetos Lista de variables locales, el cual se vería así:
 
![](https://scontent.fbog2-3.fna.fbcdn.net/v/t1.0-9/74534447_2588869288000548_4022553557822603264_n.jpg?_nc_cat=111&_nc_oc=AQlbXldyP_mn-FMaF-3sKpfW7WAV06FavlyR6qzS2r_9ByjijAzAP570eO99ozs3Fr4&_nc_ht=scontent.fbog2-3.fna&oh=24b4ad508ea2a393cdcd9bb5ea6419c6&oe=5E2D9A3E)
  
Con esto claro observamos que nuestro generador de código GEMMA debe crear POUs y el objeto Lista de variables locales, esto según lo especificado en el alcance del proyecto (Pueden volver a ver la presentación en la página “Requerimientos y alcance generador de código GEMMA”). Puesto que se desea construir lo siguiente:

![](https://scontent.fbog2-2.fna.fbcdn.net/v/t1.0-9/75375539_2588870848000392_6293355629675282432_n.jpg?_nc_cat=103&_nc_oc=AQlzxX9KzB4jQok9RmqMG1yJATwExfiQmawZYEeJnvhKluBSblFeeki0S9cFdND21qQ&_nc_ht=scontent.fbog2-2.fna&oh=6c4359c0348df3bb331d33b24315b035&oe=5E5CDADD)
 
Esto en CoDeSys se vería de la siguiente manera:

![](https://scontent.fbog2-3.fna.fbcdn.net/v/t1.0-9/73346480_2588871234667020_7381395623141965824_n.jpg?_nc_cat=109&_nc_oc=AQmHTmj_lmdh21ZLq6kudyPYb9gOdvMdGl1cS-wb2aj8MxMwe4W1FjmmkDfwf3eEqZM&_nc_ht=scontent.fbog2-3.fna&oh=1172436318664fe0f6ff8187eb7a1430&oe=5E57E01A)
 
Bien, entonces acá nace la siguiente pregunta ¿estos objetos en el explorador der archivos se deben ver con alguna extensión especial o cómo?, pues lastimosamente no es así, CoDeSys realiza para cada proyecto un archivo .project el cual comprime todos estos objetos anteriormente explicados, lo vemos así:

![](https://scontent.fbog2-2.fna.fbcdn.net/v/t1.0-9/73404081_2588872574666886_2010616414804639744_n.jpg?_nc_cat=108&_nc_oc=AQmjOHY1Jd1mkPzIdFYeLrTp5KGVcv1Qo4rmPwudYllNYrLi2uhQnDE0223Ft4epYXw&_nc_ht=scontent.fbog2-2.fna&oh=f383f4b7dda68e36bafad9646809c015&oe=5E5DF339)
 
El cual se puede abrir como un XML que por el momento nos encontramos estudiando si podemos generarlo, se tiene la tesis de poder generar un PLCopenXML que pueda importar CoDeSys con la estructura antes vista (Esperamos tener clara esta idea sobre el 22/10/2019).

Sin embargo por ahora dado que ya se ha adelantado la generación de código automático en lenguaje ST para el archivo GVL (el objeto “Lista de variable locales”) se generó un texto normal (en ST) impreso en consola para poder realizar copy and paste y de este modo probar que el código producido no es basura y se encuentra correcto.
El avance de como ya genera este código de forma automática lo vemos a continuación:

![](https://scontent.fbog2-2.fna.fbcdn.net/v/t1.0-9/74614117_2588873098000167_8828135621424840704_n.jpg?_nc_cat=104&_nc_oc=AQk1U1JdhRSkY9c4waetQgcqF_w_MRIg0QIXylpxiFKz7zMK1YW0gy7Kim9VamJuLyQ&_nc_ht=scontent.fbog2-2.fna&oh=32c002ae1a60222bbda15fc4421454a2&oe=5E60B625)