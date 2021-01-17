## Resumen ejecutivo

El fork de **decide** del grupo **Guadalquivir** consiste en una serie de mejoras enfocadas en el apartado de visualización, concretamente el subsistema a desarrollar será "Visualización de resultados". 

Nuestro proyecto está enfocado en la visualización de los resultados con el uso de gráficas para facilitar su interpretación y añadir la posibilidad de compartir los resultados ya sea mediante el uso de botones para compartir en redes sociales o la generación de un código QR para entrar en la vista de forma inmediata al escanearlo.

Concretamente, las funcionalidades implementadas han sido las siguientes:

- Generación de gráficas mediante Google Chart: Se genera una gráfica mediante una llamada a la api de Google, permitiendo así una interpretación de los resultados más visual e intuitiva.
- Mostrar porcentaje del censo en las votaciones: Se mostraría el porcentaje de censo que habría ejercido el voto en una votación en concreto.
- Generación automática de código QR: Se genera en la propia vista un QR con la dirección de la vista de los resultados que se esté visitando en el momento, siendo una forma útil de poder compartir la dirección además de abrir la URL en un dispositivo móvil de forma rápida y ahorrando la escritura.
- Botones de compartir en redes sociales: Se añaden un botón para Facebook y otro para Twitter, permitiendo compartir la vista de los resultados en estas redes sociales de forma simple y rápida para generar un mayor alcance en las votaciones.
- Envío de e-mail con el resultado de los votaciones: Se envía un correo electrónico al correo del usuario de forma que este pudiera consultar en su bandeja de entrada en un correo entrante los resultados de la votación en cuestión.

Todo este trabajo adquiere relevancia para nosotros debido a que consideramos muy importante que a la hora de visualizar unos resultados, estos sean fáciles de interpretar para la persona que lo consulta, además de tener en cuenta que en una sociedad cada vez más arraigada a las redes sociales y a compartir el contenido que visitan, es esencial añadir facilidad para ello, ya sea mediante el uso de sus redes sociales habituales o con formas rápidas y dinámicas de acceder a un contenido para compartirlo con el medio más habitual de consulta de los usuarios, el smartphone.

En **EGC-Guadalquivir**, una vez comprometidos con nuestra finalidad en la aportación a **decide**, procedimos a organizar la ejecución de nuestras propuestas, asignando una funcionalidad a cada miembro del grupo, teniendo además cada uno de ellos que agregar el correspondiente test para lo que hayan implementado, todo ello siguiendo las buenas prácticas proporcionadas por la asignatura, desde la generación de código hasta el tratamiento de este y el cuidado del repositorio, su correcta organización y la implementación de prácticas como la integración continua.

Por último, añadir que todo el desarrollo se ha hecho con el framework proporcionado por la plataforma **decide**, Django, se ha realizado desde entornos virtuales de Ubuntu y nos hemos apoyado en ciertas funcionalidades en el uso de Javascript para la implementación de ellas.

### Indicadores del proyecto

| Miembro del equipo                                           | Horas | Commits | LoC  | Test | Issues | Incremento                                         |
| ------------------------------------------------------------ | ----- | ------- | ---- | ---- | ------ | -------------------------------------------------- |
| [Martínez Rossell, Julio](https://github.com/jumaro3112)     | 33    | 12      | 164  | 0    | 3      | Mostrar porcentaje del censo en las votaciones     |
| [Martín Ramírez, Moisés](https://github.com/moi97)           | 35    | 6       | 167  | 1    | 5      | Generación de gráficas mediante Google Chart       |
| [Melgar Fernández, Ismael](https://github.com/ismaelmelgar)  | 32    | 4       | 79   | 1    | 6      | Generación automática de código QR                 |
| [Alcón Granado, Álvaro](https://github.com/AlvaroAg1995)     | 31    | 5       | 42   | 1    | 5      | Botones de compartir en redes sociales             |
| [González Mancilla, José Manuel](https://github.com/josgonman) | 32    | 2       | 201  | 0    | 1      | Envío de e-mail con el resultado de los votaciones |
| **TOTAL**                                                    | 163   | 29      | 653  | 3  | 20    | Añadidos en  visualización                         |

### Descripción del sistema

En este apartado vamos a mostrar la parte funcional del subsistema seleccionado por el equipo Decide-single-guadalquivir-visualizacion, que como su nombre indica, el subsistema elegido es el de visualización. Además, como también indica en su nombre, se trata de un proyecto en el que solo participa un equipo, es decir, no colabora con ningún otro subsistema.

A continuación, vamos a mostrar los diferentes incrementos realizados por el equipo, así como la finalidad de cada uno de éstos.

- **Mostrar los resultados de la votación**

![Texto  Descripción generada automáticamente](file:////Users/ismaelmelgar/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip_image001.png)

Con el código anterior lo que hacemos es compartir los resultados de una votación que previamente haya sido creada mediante un gráfico.

- **Generar QR con los resultados**

![Texto  Descripción generada automáticamente](file:////Users/ismaelmelgar/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip_image002.jpg)

Con este código generamos un código QR en el que mostramos los resultados de la votación.

- **Compartir los resultados**

![Texto  Descripción generada automáticamente](file:////Users/ismaelmelgar/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip_image003.jpg)

Con el código anterior lo que conseguimos es compartir el resultado de las votaciones a través de las redes sociales de Facebook y Twitter.

### Visión global del proceso de desarrollo

Nuestro desarrollo se ha enfocado en la votación, más concretamente en la representación de los datos que debe mostrar esta sección. Bien es cierto que, en momentos puntuales hemos necesitado utilizar los modelos de censo y autenticación, aunque, siempre por motivos de dependencias con la sección de la votación.

Para la organización de nuestro equipo, fue designado un jefe de equipo encargado de repartir y asignar las tareas. Como medios de comunicación se usó un grupo en Discord para las reuniones telemáticas y también un grupo de Whatssap usado principalmente para concretar las reuniones del equipo. Para el desarrollo colaborativo se ha usado la plataforma Github. En un primer momento se hizo un fork del repositorio base disponible para este proyecto, después cada miembro clona en su máquina el repositorio anteriormente. Las tecnologías utilizadas por cada miembro del equipo se decidieron que fueran comunes y que fueran las que el proyecto traía ya de base. Se decidió homogeneizar la forma de realizar los commits, con el fin de hacer más entendible los cambios que implica cualquier commit. De la misma manera sucede con las ramas, todas han de seguir un formato que permita entender que tarea contiene cada rama.

A partir de un proyecto base en la rama principal se han ido creando ramas para cada una de las tareas asignadas por el jefe de equipo que, por otro lado, también es el encargado de mergear las ramas cuando se considere que la tarea está completada satisfactoriamente. También se ha elegido Github para administrar las tareas asignando cada una de ellas a un miembro del equipo, de manera análoga ocurre con las incidencias que se vayan encontrando durante el desarrollo. Cabe destacar que en el github del equipo se incluye una wiki donde se incluye la documentación necesaria para entender y realizar el proyecto de manera exitosa. Todo el proceso de documentación también ha sido dividido en tareas (incluidas en el tablero de tareas) y han sido asignadas a cada uno de los miembros del equipo. Todas estas tareas tienen que ser revisadas por el jefe de equipo en una última instancia con el fin de garantizar la concordancia entre las mismas.

Se han incluido las siguientes herramientas además de las que incluía inicalmente el proyecto:

- Para la integración continua se ha usado **Travis**, este nos permite ejecutar una serie de pruebas cada vez que se sube un cambio a nuestra rama remota master. Esto nos permite reducir la posibilidad de introducir un error en esta rama (Mirar codacy). Por tanto, los incrementos producen menos conflictos y menor pérdida de tiempo en la resolución de un posible conflicto.
- Los "bad smells" pueden producir a la larga errores en el código, para solucionar este problema, hemos usado la herramienta **Codacy.** Codacy nos ayuda a aumentar la calidad de nuestro código evitando pérdida de tiempo por errores futuros. El código se analiza después de un número determinado de "mergeos" a master que es indicado por el jefe de equipo. 
- Para el despliegue de la aplicación se ha usado la herramienta **Heroku**, usando la rama master ya previamente testeada por Travis y con todo el desarrollo añadido a ella. Enlace del despliegue: https://egc-guadalquivir-vis.herokuapp.com/.

A continuación, se detallará el protocolo de actuación seguido, si se propone y realiza un cambio en el sistema que se está desarrollando. Suponiendo que el cambio sea añadir notificaciones en el navegador, el procedimiento será el siguiente.

- Primeramente, el jefe de proyecto del equipo se encargará de dividir el trabajo en tareas para posteriormente asignarlas a cada uno de los miembros del equipo. 
- Después de tener definido el trabajo y tareas a realizar, se realizará una reunión por Discord con todos los miembros del equipo. El fin de esta reunión es conocer las posibles herramientas soluciones por las que optaría cada miembro del equipo, así como sus preferencias por una tarea u otra en función de sus habilidades.
- El jefe de proyecto incluirá las tareas de nuestro equipo en el tablero de tareas de Github, para su posterior asignación.
- Los miembros del grupo de trabajo se informarán de sus tareas asignadas en el tablero de tareas y marcarán una de ellas como en progreso.
- Cada miembro del equipo creará una rama en Github (por miembro) siguiendo el formato anteriormente mencionado. Una vez que este considere la tarea como terminada hará un commit a su rama personal y después un push. Si el push es realizado con éxito el miembro indicará como terminada esta tarea en el tablero de tareas de Github.
- Además del commit se deberá generar un pequeño informe que describa de manera más detallada la solución por la que se ha optado para realizar esa tarea, este debe ser entregado al jefe de equipo, por alguno de los canales de comunicación anteriormente mencionados.
- Un miembro del equipo se encargará de desarrollar las pruebas de integración continua que se consideren oportunas.
- Cuando una tarea aparece como terminada, el jefe de equipo se encargará de "mergear" la rama a master.
- En caso de tener exito tras realizar esta acción y pasar las pruebas de integración continúa realizadas por Travis se incluirá de manera definitiva a master. De lo contrario se informará al miembro del equipo de la necesaria revisión de su tarea esta deberá aparecer de nuevo como en progreso.
- Tras esto el jefe de proyecto decidirá si cree conveniente utilizar la herramienta Codacy para controlar los "bad smells".
- Una vez terminadas todas las tareas y de haber pasado las pruebas de integración continua, se valorará si los incrementos realizados cumplen con el objetivo esperado. Para tal fin se realizará una reunión entre los encargados de los incrementos y el jefe de proyecto si este lo considera necesario.
- En caso de que los incrementos no cumplan el objetivo se definirán los cambios a realizar. Después se informará a los miembros implicados en los cambios. Por último empezará de nuevo todo el proceso con la asignación de tareas.
- Se realizará una prueba del funcionamiento de manera local. Tras esta prueba se crearán los archivos necesarios para el despliegue en Heroku.
- El sistema será desplegado en Heroku. En caso de algún fallo se abrirá una incidencia  que será asignada a algún miembro por el jefe de proyecto.
- Una vez desplegado sin incidencias se creará el entregable con el formato correspondiente.



### Entorno de desarrollo

En nuestro equipo EGC-Guadalquivir decidimos realizar todos el desarrollo en un mismo entorno para facilitar así la configuración de éste, así como facilitar la identificación y tratamiento de errores ya que, al encontrarnos todo bajo el mismo entorno, se facilitaría esta tarea. La decisión fue usar una máquina virtual de Ubuntu 18.04 bajo el software de virtualización VirtualBox. Ha de señalarse que, al realizarse esta configuración del entorno en un sistema Linux, un miembro del equipo replicó la instalación en su sistema macOS (basado en Unix), pudiendo ejecutar todo el sistema en local de forma exitosa además de en VirtualBox.

Para realizar el proceso de instalación del entorno de desarrollo, se han seguido las guías proporcionadas en las prácticas de la asignatura, las cuales han sido muy útiles ya que explicaban como tener el sistema funcional para desarrollo partiendo desde cero.

Han sido de especial importancia las prácticas relacionadas con el uso de git, ya que el equipo de desarrollo estaba familiarizado con GUI y no con el uso de git a través de la terminal, habiendo sido una curva de aprendizaje bastante suave y en definitiva, habiendo acabado valorando las bondades de esta forma de usarlo.

En orden de sucesos, en primer lugar se procede a la creación de un entorno virtual y activarlo habiéndonos situado en él:

`python3 -m venv nombreentornovirtual`

`source nombreentornovirtual/bin/activate`

A continuación, se procede a clonar nuestro repositorio de GitHub, hacer un pull de las ramas remotas y nos situamos y/o creamos en la que deseemos trabajar (siguiendo la estructura de creación de ramas de nuestro equipos):

`git clone https://github.com/jumaro3112/decide.git`

`git pull origin`

`git checkout rama_elegida`

En siguiente lugar, se ha de instalar el archivo requirements.txt en el que se incluyen todos los módulos a descargar para el correcto funcionamiento de **decide**.

 `pip install -r requirements.txt`

Una vez acabada la instalación de los módulos, creamos una base de datos de postgres con permisos de superusuario para poder realizar cambios en ella.

`sudo su - postgres`

Estando dentro del intérprete de postgres, ejecutamos las siguientes instrucciones.

```
psql -c “create user decide with password ‘decide’”
psql -c “create database decide owner decide”
psql -c “ALTER ROLE decide CREATEDB”
psql -c “ALTER USER decide CREATEDB”
```

A continuación, se crea un superusuario, realizar las migraciones necesarias y ya por último, podremos ejecutar el comando para la ejecución en local de **decide**.

`python3 ./manage.py createsuperuser`

`python3 ./manage.py makemigrations`

`python3 ./manage.py migrate`

`python3 ./manage.py runserver`

El proceso hasta este punto nos asegura el correcto funcionamiento del entorno de desarrollo en local, a continuación, indicamos los pasos que seguimos para el despliegue en Heroku.

En primer lugar, instalamos Heroku en nuestra máquina

 `curl https://cli-assets.heroku.com/install.sh | sh`

Después, iniciamos sesión, creamos la aplicación y le añadimos un nuevo remoto, para concluir con hacerle push de nuestra rama master de nuestro fork de **decide**:

`heroku login -i`

`heroku create "app name"`

`heroku git:remote -a "app name"`

`git push heroku master`

Para finalizar y realizar el despliegue, ejecutamos un comando en el que no solo nos conectamos a Heroku para hacer un run, sino que creamos un superusuario para nuestro sistema desplegado.

`heroku run -a YOUR APP NAME "sh -c 'cd decide && python manage.py createsuperuser'"`

Concluir señalando que el IDE empleado para el desarrollo del código ha sido VS Code, el cual se descarga directamente desde: https://code.visualstudio.com/Download

### Gestión de incidencias

La gestión de incidencias que ha seguido el equipo durante el desarrollo de las diferentes funciones incrementales se han gestionado de la siguiente manera. Cabe destacar que este equipo no ha desarrollado otras módulos de decide con otros equipos, por lo que la gestión de incidencias sólo ha sido de manera interna, es decir, entre nosotros.

Hemos considerado una incidencia cualquier tipo de inconveniente con el desarrollo de las funcionalidades. Algunos de estos tipos que hemos considerado son: desconocimiento de la tecnología, problemas con el código que no se le encuentre solución y se necesite ayuda de otros miembros o por parte de los tutores de la asignatura como último recurso, también con la documentación a realizar, etc.

Cuando uno de los integrantes del grupo ha tenido alguna incidencia ha tenido que actuar de la siguiente manera, desde la creación pasando por la gestión y terminando por el cierre de la incidencia.

1. Se comunica la incidencia al jefe de equipo/proyecto del equipo, Julio Martínez Rossell. Esto se comunica por los canales de comunicación que hemos utilizado, sea Whatsapp o Discord. En este comunicado se expresa brevemente la incidencia siguiendo la siguiente plantilla.  El jefe de equipo es el encargado de comunicar esta incidencia al resto del equipo, para que estén enterados en todo momento de qué pasa en el proyecto. Gracias a esto cualquier compañero puedo ayudar al que tiene el problema en caso de que la necesite. Si el jefe del quipo es el que tiene la incidencia, ya que forma parte del equipo de desarrollo también, sólo tendría que comunicar al equipo el imprevisto.

   | Id Incidencia              | Se especificará una Id para la incidencia siguiendo la numeración si existiesen en GitHub |
   | -------------------------- | ------------------------------------------------------------ |
   | Creador de la incidencia   | Miembro del equipo que ha tenido la incidencia.              |
   | Motivo de la incidencia    | Breve descripción de la incidencia.                          |
   | Sección de código afectada | Se especificará el módulo afectado y la línea de código afectada. |
   | Propuesta de solución      | Si tiene una solución el propio creador de la incidencia, la expondrá aquí, sino se dejará en blanco. |

2. El generador de la incidencia debe hacer una "issue" en la plataforma de GitHub una vez haya hecho el paso anterior.  En esta "issue" debe ser lo más explicativa posible. 

3. Este paso puede ser realizado junto con el anterior. El jefe del equipo deberá convocar una reunión para la explicación de la incidencia. En esta reunión se expondrá el problema y entre todos debemos de dar una solución ante la incidencia. En esta reunión quedará expuesto quien de los compañeros pasa a ayudar al integrante con el problema.

   | Fecha de la reunión            | Fecha en la que se hace la reunión                           |
   | ------------------------------ | ------------------------------------------------------------ |
   | Asistentes                     | Listado de asistentes a la reunión                           |
   | Descripción de la incidencia   | Descripción detallada de la incidencia por parte del creador de la incidencia. |
   | Propuesta de solución          | Los asistentes expondrán una posible solución al problema    |
   | Miembros asignados al problema | Listado de miembros encargado de dar solución al problema.   |

4. Los encargados de realizar la solución del problema, se pondrán de acuerdo para trabajar de manera conjunta y en la que deben de crear una rama de "hotfix" de la rama afectada en la que se harán los cambios pertinentes para dar solución. También son los encargados de poner en marcha la "issue" en GitHub.

5. A la hora de realizar la solución podremos encontrarnos en dos tesituras:

   - El problema se ha solucionado.

     1. Se debe añadir los cambios al repositorio de código y se generará un pequeño informe en el que se especificará los cambios producidos, la id de la incidencia, la fecha de resolución y el tiempo empleado. Este informe se entregará al jefe de proyecto para que revise la solución mediante uno de los canales de comunicación, descritos anteriormente.

        | Fecha de la resolución | Fecha en la que se ha completado la solución del problema    |
        | ---------------------- | ------------------------------------------------------------ |
        | Tiempo empleado        | Tiempo real que se ha empleado en dar solución al problema.  |
        | Solución implementada  | Descripción de la solución tomada para resolver el problema. |
        | Cambios en el código   | Los cambios en el código realizado.                          |

        

     2. El jefe de proyecto comunicará a los otros integrantes del grupo de la resolución del conflicto.

     3. Finalmente, el jefe de proyecto pasará la "issue" creada para la incidencia en el tablero de tareas a la columna de "Completada" para que quede constancia de ello.

   - El problema sigue sin tener solución.

     1. Si después de un tiempo no se consigue dar con la solución o a petición de los encargados con la solución del problema, se procederá a hacer una tutoría con los tutores de la asignatura EGC para que se encuentre una solución al problema.

     2. La tutoría se pedirá mediante las pautas generadas por el coordinador de la asignatura y se concertará una cita vía online para la tutoría. La tutoría la pedirá el tutor de la incidencia.

     3. Una vez realizada la consulta, se procederá al relleno de una plantilla para que quede constancia de la tutoría y de los aspectos de los que se ha hablado y esto se enviará a los demás integrantes para que tengan constancia de lo que está sucediendo.

        | Fecha de la tutoría   | Fecha en la que se realiza la tutoría con el profesor        |
        | --------------------- | ------------------------------------------------------------ |
        | Propuesta de solución | Propuesta de solución por parte del profesor, si procede     |
        | Comentarios           | Comentarios que se consideren importantes de la reunión con el profesor para la mejora del proyecto. |

     4. Una vez implementada la solución expuesta en la tutoría se deben hacer los pasos anteriormente descritos "El problema se ha solucionado".

### Gestión del código fuente

Para decidir como íbamos a gestionar el código fuente, hicimos una reunión telemática en la que estuvimos presente los cinco miembros del equipo de visualización. En ella, discutimos cuales iban a ser los procedimientos generales para administrar nuestro código fuente en el caso de que algún integrante realizara un incremento.

Lo primero que se decidió en la reunión fue la estrategia que usaríamos para gestionar el flujo de trabajo. La decisión se tomó en muy poco tiempo, ya que en la mayoría de las asignaturas de la carrera en la que se ha necesitado compartir código hemos usado GitFlow. Además, en esta misma asignatura hay una práctica dedicada solo a la gestión del código fuente en la que se enseña a usar git, por lo que no fue una decisión muy difícil de tomar. Para ello, se necesitaría que una persona clonara el repositorio base de EGC. Como eso lo tenía que hacer todo el equipo para poder hacer un fork y trabajar en las prácticas de la asignatura, elegimos quien sería el encargado de tener el repositorio base del equipo.

A partir de ahí, el encargado forkeó el repositorio original de decide de EGC. A partir de la rama master creada, se creó una develop. Esta última rama es aquella donde se juntas todas las otras ramas en las que cada integrante ha desarrollado las tareas correspondientes. En cambio, la rama master es nuestra rama principal. En ella no se hacen cambios, ya que es la que contendrá la versión final del trabajo y así se evitan conflictos.

Como se ha dicho antes, se crean diferentes ramas por cada tarea que se realiza en nuestro proyecto. Estas ramas nacen a partir de la rama develop. En la reunión también se acordó como llamar a cada rama, ya que es muy importante que no haya confusiones y se pierda parte del trabajo por culpa de ello. Cada rama que se cree se nombrará de la siguiente forma: usuarioDeGithub-nombreDeLaTarea. De esta forma queda muy claro de quien es la rama y que se está haciendo en ella, ya que nuestra política es la de una persona, una tarea.

Una vez que cada miembro esté trabajando en su tarea, nuestro objetivo es que el código esté lo más organizado y claro posible, asegurándose el encargado de escribirlo que no hay fallos y que no va a afectar a todo el sistema. Con esto conseguimos que cuando se junten las ramas no haya conflictos que nos hagan perder mucho tiempo o incluso, que nos hagan tener que empezar de nuevo parcial o totalmente. Además, como medida que nos garantice que no va a haber ningún conflicto, a parte de lo contado anteriormente, cuando el responsable de una tarea haya revisado su código, se lo comunicará al resto del equipo y un integrante se encargará también de revisar que esté todo bien. Así tenemos una doble garantía de que no va a suceder nada grave.

Cuando se haya terminado todo este proceso de chequeo, se hará el commit correspondiente. Como se ha visto en clase, se recomienda que cada commit tenga una estructura y esté pautada para que quede claro que cambio se ha hecho. El mensaje del commit se compondrá de dos partes diferenciadas. La primera parte será una sola palabra (Al principio hemos escrito Título: antes de poner la palabra, pero como la primera línea es el título en sí, hemos cambiado el procedimiento y ahora solo ponemos la palabra). La intención es que se indique que tipo de cambio ha sucedido, si una corrección, si un incremento, si un borrado. La segunda parte, se compondrá de una descripción para dar una idea qué es lo que se ha subido. Como la explicación será bastante general, está será bastante concisa. El commit quedará tal que así: "Primera parte - segunda parte". Se ha creado un archivo .gitmessage para facilitar que se pueda escribir el mensaje tal y como se ha planteado. Como la rama de las tareas solo la usa una persona, el último commit siempre va a ser la última versión de esa rama.

En cada repositorio local personal se hará el add . para añadir los documentos que se hayan creado nuevos, el commit con la pauta explicada anteriormente y el push para subirlo. Este push se hará a la rama personal en la que se esté trabajando la tarea del miembro del grupo. Cuando todo esto se haya hecho y el responsable haya revisado su código, antes de mergear, se procederá a la doble revisión que hemos nombrado antes. Esto lo hacemos para no ensuciar la rama develop con errores y conflictos que podrían llevar a un desastre. Seguidamente de esta revisión, se le comunicará al encargado del repositorio que la tarea está terminada y que se tiene que mergear la rama a develop. Este, mediante github o su consola, como prefiera, mergeará la rama de la tarea a la de develop.

Cuando tengamos ya el proyecto terminado, se mergeará la rama develop a master. Si surge un pequeño error antes de entregar, se crearán nuevas ramas desde master llamadas hotfix. En ella, se intentará solucionar cualquier bug o error en el menor tiempo posible. En esta rama si podrá trabajar más de una persona a la vez, siempre y cuando estén comunicándose para evitar que se pisen sus trabajos. Cuando esté solucionado, el encargado de abrir la rama la mergeará a master, no hará falta que el encargado del repositorio lo haga. Al momento qe no haya ningún fallo, se creará una release.

### Gestión de la construcción e integración continua

En el apartado de gestión de la construcción e integración continua, vamos a comentar y explicar las diferentes herramientas que el equipo ha utilizado para llevar acabo dicho proceso, las cuales son: GitHub, Travis, Heroku y Codacy.

**GitHub**

En esta parte vamos a explicar de como se ha gestionado y utilizado el repositorio del código implantado en la herramienta de GitHub.

En primer lugar, siguiendo lo explicado en las prácticas, creamos un proyecto a partir de un “FORK” sobre el proyecto base de DECIDE, proporcionado por la organización de la asignatura.

En el equipo hemos ido siguiendo la política de ramas, concretamente, hemos decidido crear una rama para cada incremento funcional, para intentar evitar posibles conflictos a la hora de realizar el merge. Concretamente el procedimiento seguido ha sido el siguiente, cuando un miembro de equipo ha realizado los cambios correspondientes a su incremento funcional, éste subía su proyecto a la rama correspondiente a su tarea en el repositorio. Tras esto se informaba al coordinado de que dicha tarea ya estaba subida en la rama correspondiente y el coordinador es el encargado de realizar el merge con la rama develop del proyecto. Por último si el merge no ha dado ningún tipo de conflicto, la persona que ha realizado el incremento funcional hará un pull de la rama develop para tener el proyecto completamente actualizado.

**Travis**

Con respecto a la herramienta de Travis, vamos a explicar como se ha configurado y el como hemos usado y gestionado dicha tarea.

Para comenzar todos los integrantes del equipo estuvimos presentes en una reunión virtual, para acordar el cómo íbamos a integrar y usar la herramienta de travis en el proyecto.

Una vez acordada la configuración de travis, se establecieron una serie de pasos para que al realizar los diferentes push al repositorio remoto y que éstos “generaran” nuevas build en la web de travis.

Los pasos que se acordaron seguir comentados anteriormente son los siguientes:

- Al realizar una subida al repositorio remoto, se deberá comprobar que la build que realiza travis es la correcta.
- Si al subir el código al repositorio se detecta que al hacer la build en travis se ha producido algún error, hay que corregir el fallo del repositorio en la rama en la que se hubiese subido el código.
- Tras solucionar un posible error que haya provocado el error en la build de travis, hay que realizar una nueva subida en la que en el mensaje del commit especificaremos que se ha solucionado el error de la subida anterior.
- Una vez que ya se ha solucionado el error, el paso anterior dará como resultado una nueva build en travis, que aparentemente ya será correcta, tras comprobar que ya es correcta se procederá ha subir los cambios a la rama develop.

Con respecto a las build que se van a ejecutar en travis, éstas están configuradas de tal manera que se crean las bases de datos necesarias para que la aplicación funcione correctamente y para que se lancen todas las pruebas de código implementadas en la correspondiente rama.

También es necesario comentar que las builds que genera Travis están configuradas para que lancen un análisis de la calidad del código que será realizado por la herramienta Codacy, que comentaremos mas adelante en este apartado.

**Heroku**

Dentro de este apartado, vamos a comentar como se ha configurado el despliegue de la aplicación utilizando la herramienta de Heroku.

De la misma manera que con Travis, mediante una reunión entre todos los miembros del equipo y teniendo en cuenta que ha sido la herramienta utilizada en las practicas de la asignatura, se decidió que la herramienta a usar para el despliegue seria Heroku.

La configuración que hay que realizar para desplegar la aplicación con la herramienta Heroku es la siguiente:

`heroku login -i`

`heroku create "app name"`

`heroku git:remote -a "app name"`

`git push heroku master`

`heroku run -a YOUR APP NAME "sh -c 'cd decide && python manage.py createsuperuser'"`

Una vez que ya tenemos la aplicación desplegada en Heroku correctamente, todos los miembros del equipo podrán realizar las “pruebas” en la web para comprobar que sus incrementos funcionales se han realizado correctamente y cumplen con lo esperado.

Si una vez comprobado el funcionamiento correcto de la aplicación ya desplegada en Heroku, se decide realizar nuevas funcionalidades habría que realizar un nuevo despliegue de la aplicación realizando los pasos anteriormente citados.

**Codacy**

En esta última sección del apartado, vamos a explicar como hemos configurado y gestionado la herramienta de control de calidad de código que el equipo ha usado, como es Codacy.

Al igual que se hizo con todas y cada unas de las herramientas anteriores citadas en esta sección, la herramienta usada para el control de calidad del código se decidió en una reunión virtual entre todos los miembros del equipo y visto que la herramienta que se usa en las prácticas de la asignatura es Codacy, por unanimidad se decidió usar dicha herramienta.

Como ya hemos dicho anteriormente en la sección dedicada a la herramienta Travis, al realizar una build en dicha herramienta se realiza un análisis del código fuente sobre la rama a la que ha sido subido el código con la herramienta Codacy.

Tras realizar la configuración de la herramienta y probar que su funcionamiento era el correcto, se establecieron una serie de normas para que se considerara válida la build y se cumpla con unos determinados criterios de calidad.

**“METER LOS CRITERIOS QUE SE ESTABLEZCAN”**

De igual manera que se ha realizado con la herramienta de travis, si tras realizar una subida ésta no cumple con los criterios que el equipo había determinado, habría que corregir los aspectos que estuviesen causando problemas y volver a realizar una subida para ver si ya se cumple con los requisitos establecidos.



### Gestión de liberaciones, despliegue y entregas

**Proceso de liberación** 

Para decidir si nuestro software es libre o no nos hemos basado en las cuatro libertades esenciales que cumple cualquier software libre. Este software puede ser descargado por cualquiera desde Github con la posibilidad de hacer las modificaciones que considere oportunas, bien sea para mejorar una funcionalidad o crear una nueva. También puede cambiar por completo el objetivo del software. Tampoco hay ninguna limitación en el propósito de ejecución del sistema, por tanto, cualquier corporación o usuario puede hacer uso de él. En conclusión, se puede considerar que nuestro software cumple con la libertad de ejecutar el programa como se desee (libertad 0).

Cualquier persona puede acceder a Github y consultar el código de nuestro programa y no solo eso sino también descargarlo con el propósito que desee ya sea para entender el funcionamiento de este, añadir una funcionalidad y/o crear una nueva. Se permite también el cambio de objetivo del sistema por completo. No hay tampoco ninguna parte del código fuente que no sea accesible desde Github. Por tanto, se puede considerar que se cumple la libertad esencial número uno que asegura que cualquier individuo tiene la libertad para estudiar cómo funciona el programa y cambiarlo para que haga lo que el individuo quiera.

Dado que el proyecto parte de un repositorio base desde el que se realizó un fork y que nuestro repositorio también lo permite, cualquier individuo puede tener una copia de nuestro código. O simplemente guardar una copia del código para posteriormente trabajar sobre él o desplegarlo. En consecuencia, una persona externa a nuestro equipo puede sacar una nueva versión de nuestro software o aportar ideas, en definitiva, propicia que la comunidad mejore el software beneficiando a todos. Se por cumplida la libertad número dos que asegura que nuestro software se redistribuye para ayudar a otros. 

En lo respectivo a la licencia de software es de tipo (GPL-Like) ya que se promueven las libertades colectivas y obliga al destinatario a devolver mejoras a la comunidad. Por tanto, dado que se cumple todas las libertades se puede considerar que nuestro proyecto es un software libre tal y como indica FLOSS.

**Proceso de despliegue**

Para un despliegue en una máquina local no se sigue el orden de las fases del desarrollo del software. Este tipo de despliegue se usa como herramienta de desarrollo ya que su fin es detectar errores o incrementos necesarios para añadir nuevas funcionalidades. Para realizar este tipo de despliegue el miembro del equipo debe clonar en su máquina su rama de desarrollo (**git clone** URL rama carpeta destino). Una vez tenga ya en su máquina el repositorio, debe realizar los incrementos que considere oportuno (o solución de bugs). Tras esto necesitará activar el entorno virtual, configurado en la fase inicial de proyecto (**source** mi directorio/**actívate),** finalmente arrancará el servidor de nginx de manera local en el puerto deseado (**./manage.py** **runserver** **localhost**:puerto).Este tipo de despliegue tiene el inconveniente de depender de la máquina que use cada miembro del equipo, por tanto, pueden aparecer errores relacionados con las versiones de las herramientas utilizadas en esa máquina. Por otro lado, tiene la gran ventaja de permitir un despliegue rápido y fácil. Para el despliegue local es necesario el uso del uso del sistema operativo Linux ya sea de manera virtualizada o instalado directamente sobre la máquina. Decidimos que todos los miembros del equipo debían usar la versión de Ubuntu 20.04, en una primera instancia algunos miembros optaron por la versión de servidor sin interfaz gráfica, aunque después por comodidad, todos los miembros decidieron usarla versión con interfaz gráfica.

Para que nuestro software esté disponible para su uso público primeramente ha de haber terminado todo el proceso de implementación y verificación mencionado en apartados anteriores. Llegado a este punto se puede proceder al despliegue de manera remota. A diferencia del despliegue local este se realiza en un servidor en internet con una configuración única para todos los usuarios, al ser remoto depende de unos servicios externos y por tanto si este servicio sufre algún tipo de cambio puede afectar al despliegue realizado por el equipo. Es un despliegue más costoso y difícil de configurar. Durante la configuración se han de realizar modificaciones que adapten el proyecto al servicio externo. El servicio externo elegido fue Heroku este servicio requiere una serie de cambios en nuestro proyecto, cambios en el archivo requirements, crear un archivo Procfile, cambiar la url de despliegue por defecto etc. Todos estos cambios necesarios para el despliegue aparecen detallados en anteriores apartados.

**Proceso de entregas**

Hasta el Milestone 2 el proceso de entregas consistía en la realización individual de las tareas a cada miembro una vez terminadas se “comiteaban” a su rama y después de esto se “pusheaban”. Tras realizar un número determinado de tareas el jefe de proyecto se encargaba de mergear cada una de las ramas a la rama principal master. Es esta rama master es la que se consideraba como entregable. 

Para el Milestone 3 las ramas de cada uno de los integrantes del grupo no serán “mergeadas” hasta que todas las tareas hayan sido completadas y el equipo este seguro de que se hayan realizado correctamente. Para dicha comprobación se crearán las pruebas que así lo garanticen. Tanto los incrementos como las pruebas o la documentación tendrán una fecha interna de realización, que garantice cumplir el plazo para el Milestone 3. Una vez realizados todos los incrementos y pruebas necesarias el jefe de proyecto se encargará de proceder a mergear todas las ramas. Tras esto se realizará el proceso de despliegue en Heroku anteriormente definido. Finalmente se generarán los archivos que fuesen necesarios para completar la entrega con éxito. 

**Política de nombrado e identificación de los entregables**

En la fase inicial del proyecto no fue definida ninguna política para el nombrado e identificación de los entregables. Se decidió unificar el formato para el resto d ellos entregables restantes ya que éramos conscientes de la necesidad de dar formato a los entregables se llegó a un consenso para futuros entregables en el cual se definió que parámetros eran importantes en la identificación. Tras llegar a un consenso el patrón incluía lo siguiente (Entregable-Fecha-Versión). Con este patrón evitamos envíos de entregables erróneos, ya sea por estar desactualizados o no ser la versión correcta. A continuación, se detallarán cada uno de los parámetros elegidos para este formato y el porqué de su utilización:

**Versión:** Para la versión se ha seguido el siguiente formato X.Y, donde X identifica el Milestone objetivo. E Y que identifica el número de incrementos que incluye el entregable.

**Fecha:** Identifica la fecha en la que se da por finalizada la versión a entregar 

**Entregable:** Identifica el entregable a entregar Ejemplo: M3(Milestone 3).

### Conclusiones y trabajo futuro
