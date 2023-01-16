GitHub Actions es una herramienta que permite reducir la cadena de acciones necesaria para la ejecución de código, mediante la creación de un de flujo de trabajo encargado del Pipeline. Siendo configurable para que GitHub reaccione a ciertos eventos de forma automática según nuestras preferencias.

Por lo tanto, GitHub Actions permite crear workflows que se puedan utilizar para compilar, testear y desplegar código. Además, da la posibilidad de crear flujos de integración y despliegue continuo dentro de nuestro repositorio. **También se puede utilizar para automatizar la gestión de la tareas (issues) de los proyectos.** 


GitHub Actions no está habilitado para GitHub Enterprise Server de manera predeterminada. Actualmente se encuentra en pruebas dentro de la instancia del [Github Empresarial de HPE](https://github.hpe.com). Para habilitarlo es necesario enviar un correo solicitando la activación para un repositorio en particular a scm_ghe_admins@groups.ext.hpe.com. Una vez habilitadas las Github Actions en tu repositorio puedes habilitar las Github Actions en tu repositorio pero limitando las acciones que un flujo de trabajo puede ejecutar. Para ello accede a los Settings del repositorio a la sección Actions.

 Dentro de la instancia de Github de HPE se permiten únicamente la ejecución de acciones locales o creadas por Github.

![image](https://user-images.githubusercontent.com/50212620/212780786-df7bd507-c92e-4586-92a9-52996f713977.png)

***
## Migración de Github Actions desde github.com a la instancia de Github Empresarial de HPE

A continuación se explica como utilizar Github Actions existentes en el [Marketplace de Github.com](https://github.com/marketplace) de forma local en la instancia de Github Empresarial de HPE, para ello es necesario migrar el repositorio de la Github Action desde github.com a github.hpe.com. Utilizaremos como ejemplo la Github Action [GitHub Issue Due Dates Action](https://github.com/marketplace/actions/due-dates). 

* Descargar el repositorio de la Github Action desde github.com

![image](https://user-images.githubusercontent.com/50212620/212780850-658c16d2-a3f5-40cc-bb8e-0dae3f3296f8.png)

* Crear un repositorio **público** en la instancia del Github Empresarial de HPE, en la organización 'HPE'.

![image](https://user-images.githubusercontent.com/50212620/212780896-3c233169-a30e-4304-b8f3-730062106f67.png)

* Subir el código de la Github Action descargada de github.com al nuevo repositorio creado en el Github Empresarial de HPE:

```
cd github-issue-due-dates-action
rm -rf .git
git init
git add *
git commit -m "Init"
git branch -M main
git remote add origin git@github.hpe.com:hpe/github-issue-due-date-action.git
git push -u origin main
```

* [Crear una release](https://docs.github.com/es/enterprise-server@3.5/repositories/releasing-projects-on-github/managing-releases-in-a-repository) en el repositorio de la Github Action



***
## Configuración de la Github Action en nuestro repositorio

Puedes configurar un flujo de trabajo de Github Actions para que se active cuando se produzca un evento en tu repositorio, como la apertura de pull request o la creación de un issue. Tu flujo de trabajo contiene uno o más trabajos que pueden ejecutarse en orden secuencial o en paralelo. 
Debes alojar tus propias máquinas virtuales de Linux, Windows o macOS para ejecutar flujos de trabajo para tu instancia de GitHub Enterprise Server. Los ejecutores autohospedados pueden ser físicos, virtuales, en un contenedor, locales o en una nube. En nuestro caso hemos utilizado la infraestructura de kubernetes del lab para poder usar los runners del repo.

### Configuración de un Runner

* Creamos un nuevo "Self-hosted Runner"

![image](https://user-images.githubusercontent.com/50212620/212781012-216df900-4210-4068-9dfb-97c574f0e52d.png)

* Proporcionamos a la persona del lab que cree el recurso en kubernetes los comandos de instalación del runner, o el token devuelto por Github

![image](https://user-images.githubusercontent.com/50212620/212781088-1141dcf6-0188-4eef-b786-27430b51ab3e.png)

### Configuración del Workflow

Un flujo de trabajo es un proceso automatizado configurable que ejecutará uno o más jobs. Los flujos de trabajo se definen mediante un archivo de YAML que se verifica en tu repositorio y se ejecutará cuando lo active un evento dentro de este o puede activarse manualmente o en una programación definida.

Los flujos de trabajo se definen en el directorio .github/workflows de un repositorio y un repositorio puede tener varios flujos de trabajo, cada uno de los cuales puede realizar un conjunto diferente de tareas. Por ejemplo, puedes tener un flujo de trabajo para crear y probar las solicitudes de cambio, otro para desplegar tu aplicación cada que se cree un lanzamiento y todavía otro más que agregue una etiqueta cada que alguien abra una propuesta nueva.

Para más información acerca de la sintáxis de los ficheros de Workflows consultar la documentación de Github:  [Uso de flujos de trabajo](https://docs.github.com/es/enterprise-server@3.5/actions/using-workflows)

Si una acción está definida en un repositorio diferente al de su archivo de flujo de trabajo, como será nuestro caso, puede hacer referencia a la acción con la sintaxis `{propietario}/{repo}@{ref}` en su archivo de flujo de trabajo. En nuestro caso, todas las referencias a Github Actions deben de estar vinculadas a la organización 'hpe' (ej. `hpe/github-issue-due-dates-action@1.1.0`), ya que sera donde se encuentren los repositorios de las Github Actions que utilizaremos.

La acción debe estar almacenada en un repositorio público o en un repositorio interno que esté configurado para permitir el acceso a los flujos de trabajo.

Creamos un fichero YAML dentro del directorio `.git/workflows` con el nombre identificativo de la Github Action

![image](https://user-images.githubusercontent.com/50212620/212781127-d094a46e-68b5-49d2-8dc7-5e1ba7475b7c.png)

Pegamos el contenido del fichero workflow perteneciente a la Github Action que queramos configurar, en nuestro caso es el siguiente:

```
name: Issue Due Dates Action
on:
  schedule:
    - cron:  '0 0 * * *'
  workflow_dispatch:
env:
  GH_TOKEN: "${{ secrets.GH_TOKEN }}"
jobs:
  Ubuntu:
    name: Add labels to issues
    runs-on: self-hosted
    steps:
      - name: GitHub Issue Due Dates Action
        uses: hpe/github-issue-due-dates-action@1.1.0
        with:
          GH_TOKEN: "${{ secrets.GH_TOKEN }}"
```

En este caso la Github Action se ejecutará una vez al día a la 00:00:

```
  schedule:
    - cron:  '0 0 * * *'
```

o de forma manual

```
  workflow_dispatch:
```

### Creación de secrets

En el caso de la Github action utilizada de ejemplo es necesario configurar un secret token. Los [secrets](https://docs.github.com/es/enterprise-server@3.5/actions/security-guides/encrypted-secrets) son variables de entorno encriptadas que creas en una organización, repositorio o entorno de repositorio. Las secrets que creas están disponibles para su uso en los flujos de trabajo de las Github Actions.

* En GitHub, navega a la página principal del repositorio.
* Bajo el nombre de tu repositorio, haz clic en la pestaña "Settings".
* En la barra lateral izquierda, haz clic en "Secrets".
* En la barra de la derecha, haz clic en "New Repository secret"

![image](https://user-images.githubusercontent.com/50212620/212781177-6c903637-b3b6-4d2f-a8c7-c3e62429d9c1.png)

* Escribe un nombre del secret en la caja de entrada "Nombre". Para nuestra Github Action se llamará `GH_TOKEN`
* Escribe el valor del secret. En nuestro caso el valor del secret será un [token de acceso personal](https://docs.github.com/es/enterprise-server@3.5/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token)

### Gestión de las ejecuciones de los Workflows

Con los pasos anteriores ya estaría configurada y lista para su ejecución la Github Action. Para ver las diferentes ejecuciones de los Workflows configurados o lanzarlos manualmente (en el caso de que estén configurados de forma manual) seguiremos los siguientes pasos:

* En GitHub.com, navega a la página principal del repositorio.

* En el nombre del repositorio, haga clic en "Actions".

![image](https://user-images.githubusercontent.com/50212620/212781212-e024415c-8b0b-4b4e-9f82-3b8a5ba11aa3.png)

* En la barra lateral izquierda, haga clic en el Workflows que deses ver o ejecutar.

![image](https://user-images.githubusercontent.com/50212620/212781248-dadfd1cd-aefd-4906-b952-8ffb55b6bca7.png)

* Sobre la lista de ejecuciones del workflow, selecciona "Run workflow".

* Utiliza el desplegable Rama para seleccionar la rama del flujo de trabajo. Haga clic en "Run workflow".

![image](https://user-images.githubusercontent.com/50212620/212781281-553e578e-c0c4-4e5b-a2fd-fc627dda1609.png)
 
***
## TIPS

### Api Github

En algunos casos, desde el código de la action se invoca el api de github.com. En este caso es necesario realizar un análisis de código para identificar donde se invoca al api de github, y modificarlo por el api de la instancia empresarial de Github HPE.

### Referencias a otras Github Actions

Algunas Actions hacen referencias a otras Actions. Es el caso de las Action [`hpe/cleanup-disabled-workflows`](https://github.hpe.com/hpe/cleanup-disabled-workflows), esta action se encarga de eliminar las ejecuciones de los Workflows en deshabilitados. 

Esta action desde el fichero action.yml invoca la action `actions/github-script@v6` alojada en [github.com](https://github.com/).

```
...
runs:
  using: "composite"
  steps:

    - uses: actions/github-script@v6
      with:
        github-token: ${{ inputs.github-token }}
        script: |
          const githubContext = {
            owner: context.repo.owner,
            repo: context.repo.repo,
          }
...
```
Como ya hemos indicado, la instancia empresarial de Github HPE solamente permite las action alojadas localmente en la instancia empresarial de HPE. Deberemos de migrar a la instancia empresaria toda action a la cual haga referencia la Github Action la action que queremos ejecutar, y cambiar la referencia interna a la action a la organización HPE.

```
...
runs:
  using: "composite"
  steps:

    - uses: hpe/github-script@v6
      with:
        github-token: ${{ inputs.github-token }}
        script: |
          const githubContext = {
            owner: context.repo.owner,
            repo: context.repo.repo,
          }
...
```