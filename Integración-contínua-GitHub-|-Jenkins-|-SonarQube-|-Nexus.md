# Integración contínua GitHub | Jenkins | SonarQube | Nexus

Para poder comenzar a trabajar con estas herramientas sera necesario intalar algunos puligns en Jenkins a parte de los predetermindaos.
  - SonnarQube  scanner for Jenkins
  - Maven integration 

Alguno de los errores que nos podemos encontrar serán:
  - Enlazar sonar con jenkins (token)
  - Apuntar al servicio de kubernetes de Sonar en vez de a la URL de sonar
  - Generar credenciales jenkins <-> git (ssh-keygen desde el pod)
  - Para hacer la compilacion en jenkins a traves de git SCM necesitamos generar un deploy key desde el repo que quieres clonar en el cual estan los 
    Jenkins files y configurarlo desde la configuración del job.

Una vez hecho lo anterior, el objetivo de la Integración Continua es de automatizar todas las tareas que son repetitivas (compilar, ejecución de pruebas, construcción, desplegar proyectos, documentación... etc). Estas tareas deben ser ejecutadas lo más a menudo posible y de manera automática para así poder detectar fallos cuanto antes.

Lo primero que tendremos que realizar sera la Deploy Key que sirve para lanzar proyectos desde un repositorio en GitHub.com a su servidor usando una clave SSH que otorga acceso a un solo repositorio, en el siguiente enlace se muestra como hacerlo: [como crear una deploy key ](https://github.hpe.com/hpe/CTGDevopsProgram/wiki/Deploy-keys).

Para este ejemplo usaremos un proyecto que está en GitHub, se hará un analisis con Sonarqube y se subirá de nuevo a un repositorio de nexus,
todo esto orquestado por Jenkins.

Tambien hay que crear una credencial en jenkins, entrando en **Manage Jenkins > Credentials > System > Global Credentials**, haremos click en "Add Credentials".

![image](https://user-images.githubusercontent.com/50212620/212779647-87d992b2-b409-43c5-9abf-8b45f5cc98c1.png)

Apareceran varias opciones:
- Kind: seleccionaremos 'SSH Username with private key' 
- ID: pondremos el nombre que queramos dar a la clave, importante marcar la casilla 'Enter direcly' donde tendremos que pegar la **clave privada** de nuestra deploy key creada en el apartado anterior, una vez terminado clicamos en "Create".

![image](https://user-images.githubusercontent.com/50212620/212779724-0b4f5d71-7eac-4c3c-90ba-c772f6d97e39.png)

Una vez finalizado los pasos anteriores abrimos SonarQube, en el apartado **Administration > Security > Users** podremos crear el token o clave que necesitaremos más adelante para tener permisos de acceso.

![image](https://user-images.githubusercontent.com/50212620/212779761-57699db5-72ce-4def-a911-c7c1da902f46.png)

Clicamos en el icono resaltado en la imagen, para empezar a crear nuestro token.

![image](https://user-images.githubusercontent.com/50212620/212779800-8495ce12-1e1f-401f-96c5-681c62ed44f1.png)

Elegimos el nombre y clicaremos en "Generate", guardaremos el dígito que nos genera para usarlo mas adelante.

![image](https://user-images.githubusercontent.com/50212620/212779837-44e961b1-5fa2-4c5d-b265-2a3e01160266.png)

Para añadir el token que hemos generado en SonarQube, nos dirigiremos de nuevo a **Manage Jenkins > Credentials > System > Global Credentials** y haremos click en "Add Credentials".

- kind seleccionaremos 'Secret text', donde insertaremos la clave que nos generó automaticamente el sonar al crear el token.
- por útimo daremos un nombre a la credencial que contiene el token de sonar, para finalizar hacemos click en "Create".

![image](https://user-images.githubusercontent.com/50212620/212779895-609321a7-8de3-48b2-8c88-4f81dc37c824.png)

El siguiente paso es informar a Jenkins donde se encuentra el servidor de sonar, para ello vamos a la siguiente seccion:  **Manage Jenkins > Configure System ** y buscaremos el apartado de SonarQube servers, tenemos que añadir uno nuevo. "Add SonarQube".

Hay que añadir el servidor de sonar a Jenkins:
- ID: Le daremos un nombre.
- URL: hay que pegar la direccion http que corresponda a nuestro server de Sonar.
- Authentication token: se debe añadir el token creado anteriormente en Sonar para dicho proyecto. 
Salvamos los cambios.

![image](https://user-images.githubusercontent.com/50212620/212779954-49013abd-e0b5-4422-85f1-2fb840ffb2a8.png)

Al igual que hemos añadido a Jenkins nuestro server de Sonar, tenemos que añadir tambien nuestra versión de Maven.
Nos dirigirnos a **Manage Jenkins > Global Tool Configuration** y allí buscaremos la sección de Maven, añadimos una nueva, "Add Maven".

Para crear un nombre de la versión que luego usaremos más adelante en el Pipeline, en el apartado name pondremos LATEST y marcaremos la casilla de 
instalar automáticamente y allí tendremos que elegir la versión de maven que queramos emplear, utilizaremos la versión 3.8.6 y al final pulsaremos 
sobre "Save".

![image](https://user-images.githubusercontent.com/50212620/212779998-093ab90c-733e-4b52-a937-3ff5add828fb.png)

A continuación entraremos en Nexus, crearemos un repositorio para ello, seleccionaremos el engranaje y clicaremos en "Repository", por último clickaremos en "create repository". Usaremos la opción que dice **maven2(hosted)**.

![image](https://user-images.githubusercontent.com/50212620/212780036-259d3bac-0dd0-4391-b10c-addaede50494.png)

Pondremos un nombre al repositorio, el tipo de artefacto que almacena nuestro repositorio será de tipo **"Mixed"**. Los demás ajustes serán por defecto. 

![image](https://user-images.githubusercontent.com/50212620/212780066-5f0424ec-cdbe-4b39-9d03-5a317f9522ab.png)

Una vez creado nuestro repositorio podremos visualizar los ajustes, etcétera. Necesitaremos copiar nuestra URL que más adelante tendremos que insertar en nuestro "Pipeline de Jenkins" y "POM.xml".

![image](https://user-images.githubusercontent.com/50212620/212780108-11f6160c-5c34-424d-94c1-eab6f8b8eb9c.png)

Crearemos un fichero "settings.xml" dentro de jenkins para analizar el código del proyecto. Para ello, nos dirigiremos a "Manage Jenkins > Managed Files" clickaremos en "Add a New Config". Marcaremos la casilla de **Maven settings.xml** El archivo creado tendrá un ID que usaremos más adelante en el Pipeline.

![image](https://user-images.githubusercontent.com/50212620/212780139-0cae06f1-5574-4c7f-9522-85567d81484a.png)

Modificaremos el archivo "settings.xml". En el fragmento "<mirror>" indicaremos un "id" y una "URL".
La "URL" será nuestra URL del repositorio de nexus.

![image](https://user-images.githubusercontent.com/50212620/212780177-4428a6ab-82c7-4171-90bb-a82aefb39d5b.png)

En el fragmento <server> pondremos en "id" el nombre de nuestra clave de nexus, "user" nuestro usuario de nexus y "password" nuestra contraseña.

![image](https://user-images.githubusercontent.com/50212620/212780223-a35dbca2-a269-45f5-9a36-3fd428862868.png)

Modificaremos el "POM.xml" de nuestro proyecto maven. 
Para tener acceso al repositorio de nexus y poder subir el proyecto, deberemos indicar la url de nexus en el archivo pom.xml. 

Para ello tendremos que crear la etiqueta <distributionmanagement>. Esta etiqueta de utiliza para buscar el "POM.XML" de Maven cuando lanzamos un Maven deploy y deberá ir dentro de la etiqueta <project>.
Dentro de esta etiqueta crearemos otra donde indicaremos tanto el id, como la URL de nuestro repositorio nexus.
La etiqueta id hará referencia a nuestro token de nexus.

![image](https://user-images.githubusercontent.com/50212620/212780253-9ba7281a-b236-4e08-8c8f-b1f1498ad053.png)

Volveremos de nuevo a SonarQube para crear esta vez un proyecto sonar, pulsaremos en **+** que aparece al lado de la barra de búsqueda y pulsaremos en "crear nuevo proyecto" dandole un nombre a nuestro proyecto, pulsaremos en "Set Up".

![image](https://user-images.githubusercontent.com/50212620/212780303-4660dfd6-76cb-4b92-aad3-5c386c8c8066.png)

Pulsaremos en "Generate" seleccionaremos Java como lenguaje de proyecto y Maven como tecnología de compilación.
Copiaremos el codigo proporcionado por Sonarqube para añadirlo al pipeline de nuestro proyecto de Jenkins.

![image](https://user-images.githubusercontent.com/50212620/212780329-6086b36e-31f3-4274-a241-7752d3c955bb.png)

Crearemos el pipeline en jenkins. Para ello seleccionaremos "new item" daremos un nombre a la tarea. Utilizaremos la opción de **Pipeline**.

![image](https://user-images.githubusercontent.com/50212620/212780350-5451ac08-548f-4695-8654-9e5b1390f8b1.png)

Una vez creado nos vamos a su configuración. Buscaremos la sección de script y escribiremos nuestro código.

![image](https://user-images.githubusercontent.com/50212620/212780388-e7ef2430-8c3f-4fe9-8e51-737350daa391.png)

En este caso tendremos que referenciar:
 - Tools: Referenciamos la versión de "maven" que creamos anteriormente. (LATEST)
 - Stages: 
  * GetCode (Lo usamos para la descarga del repositorio de git.
    * Git branch: Es la rama del repositorio de git. (Por defecto master o main)
    * CredentialsId: La deploykey SSH privada generada anteriormente en jenkins.
    * Url : La dirección del repositorio.

 * SonarQube analysis:
   *  Dir: Es la ruta del repositorio de maven donde se encuentra el "pom.xml".
   *  ConfigFileProvider (Configuración del archivo settings.xml)
     * fileId: ID que nos proporciona jenkins al crear el archivo "settings.xml".
     * variable: Creamos una variable del fichero "settings.xml" para referenciarlo.
   * WithSonarQubeEnv : Token del proyecto generado de Sonarqube.

 * sh : Comando a realizar.
   * -X: Se utiliza para sacar mas información por consola.
   * -s: Se utiliza para llamar al setting + $NOMBRE_VARIABLE_SETTINGS
   * sonar:sonar ...: Copiamos el código generado por SonarQube.
   
![image](https://user-images.githubusercontent.com/50212620/212780423-e71c9e0b-1749-4054-9372-24fe9a9d138d.png)

Una vez finalizemos podremos lanzar el pipeline desde jenkins.

![image](https://user-images.githubusercontent.com/50212620/212780454-6ffab570-2544-4d5e-8a98-18229c57e6ff.png)

