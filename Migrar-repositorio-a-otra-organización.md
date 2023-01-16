# Migracion Repositorio

Se pueden migrar repositorios a organizaciones o cuentas de usuario.
Las organizaciones son equipos de personas en Github. Cualquiera que tenga acceso a la organización tendrá permisos para todos los repositorios de la misma.

Dado que funciona como un nuevo usuario, deberá transferir los repositorios existentes a la organización. Este proceso funciona igual si está moviendo el repositorio a otra cuenta de usuario. Simplemente tendrás que ingresar el nombre de la cuenta u organización que recibirá el control del repositorio. Se transferirá inmediatamente para que esté a su nombre y sea accesible desde su cuenta.

Hay que tener en cuenta que las automatizaciones existentes pueden romperse si dependen de la URL de Github, ya que reubicar el repositorio lo colocará en una nueva cuenta de usuario. Afortunadamente, Github continuará reenviando algunas solicitudes al antiguo repositorio, pero si haces una nueva con el mismo nombre, se detendrá por completo.

[[Cambiar URL|https://github.hpe.com/hpe/CTGDevopsProgram/wiki/Migrar-repositorio-a-otra-organizaci%C3%B3n#cambiar-url-al-migrar]]

**IMPORTANTE PARA EVITAR PERDIDA DE DATOS, TENER UNA COPIA DISPONIBLE DEL REPOSITORIO A MIGRAR.**

Ir a la configuración del repositorio a migrar.

Para ello dentro de nuestro repositorio clicaremos en la pestaña de settings:

![Capturemig1](https://media.github.hpe.com/user/66452/files/bb668d6d-168b-437b-8f05-80d1f24b765a)

En la parte de abajo tenemos la opción Transfer Ownership, seleccionamos esta opción:

![Capturemig2](https://media.github.hpe.com/user/66452/files/53bd52ae-ef25-4559-a7b0-f482f521d368)

Escribimos al usuario u organización al que queremos mover el repositorio:

![Capturemigra](https://media.github.hpe.com/user/66452/files/468c5828-de40-4cfa-b195-53821f97bf1f)

Una vez transferido aparecerá un mensaje avisándonos de que la migración esta en curso:

![Capturemig3](https://media.github.hpe.com/user/66452/files/5455bf8c-40a9-4b90-af03-a742aad60cd5)

Comprobamos que la operación ha terminado accediendo al destino de la migración para comprobar que el repositorio está ahí:

![Capturemig5](https://media.github.hpe.com/user/66452/files/0e05d84c-1462-4ee9-908f-02c8067d9d92)

# Crear un equipo.

Para realizar la creación de un equipo, dentro de la organización a la que la hemos llamado "PruebaMigraciones", nos dirigiremos al apartado Teams, y una vez dentro pulsaremos en 'New Team'

![Capture](https://media.github.hpe.com/user/66452/files/0eb74ff4-0ce5-4da3-a7ad-3c31c5e64bc4)

Ahora simplemente rellenaremos los campos, asignaremos un nombre de equipo y una breve descripción. A la hora de ver la visibilidad del equipo, elegiremos la opción recomendada para que todos los miembros del equipo puedan visualizar el contenido. Finalmente pulsaremos en 'Create team'.

![Capture2](https://media.github.hpe.com/user/66452/files/25b32447-5e98-4077-bb19-040081a02496)

Creado el equipo, nos dispondremos a añadir a los miembros y nos dirigiremos a la esquina superior derecha, pulsaremos sobre setting. 

![Capture3](https://media.github.hpe.com/user/66452/files/2584fcd9-3cbf-4e0b-a1bc-7e73d207c680)

Una vez dentro, pulsaremos donde pone 'Add member' y tendremos que poner nuestro usuario de GitHub, pulsamos en invite donde le llegará una 
notificación al miembro del equipo.

![Capture4](https://media.github.hpe.com/user/66452/files/b9e1f116-320b-4784-b6f1-deccf5b01dab)

Visualizamos en esta captura a todos los integrantes del equipo ya invitados.

![Capture1](https://media.github.hpe.com/user/66452/files/bf73a135-f875-490e-a823-da8f1249e263)

En esta última captura daremos permisos a los integrantes del equipo que se han añadido a ese repositorio, en este caso hemos dado permiso de admin a todos los miembros para que tengan total libertad en dicho repositorio.

![Capture6](https://media.github.hpe.com/user/66452/files/f3bf4085-f5fb-4940-bfcc-1ed041f0f3e5)

# Solicitar la unión de personas a organización HPE

Para solicitar la entrada de nuevas personas a una organización debemos clicar en **Issues ** ,** New Issues** y crear un nuevo comentario pidiendo el acceso a las nuevas personas que queramos incluir:

[[URL DIRECTA|https://github.hpe.com/GitHub/IssueTracking/issues]]

![Capture7](https://media.github.hpe.com/user/66453/files/4f5ef816-04f0-4e2d-b9b8-10fd82b51184)

# Cambiar URL al migrar

Una vez ha realizado la migración, y el repositorio esté dentro de la organización hpe con su correspondiente url, se puede seguir accediendo desde la URL antigua debido a que git hace un redireccionamiento a la nueva URL. Aunque puede que esto sea temporal...  Por lo que se recomienda hacer los siguientes pasos:

 
Pasos para hacer el cambio de url:

1. En la web de github del repositorio copiamos la url del repo (la que usamos para hacer el clone).

[1](https://media.github.hpe.com/user/66455/files/c77df2c5-773f-488a-b396-d65039249d6d)

2. En caso de que utilicéis un GUI de git tendréis que modificar la url que conectaba con el repositorio. Ejemplo del sourcetree, que es el más famoso:

![2](https://media.github.hpe.com/user/66455/files/2b407c02-db9d-4ea9-9c61-2e020524b617)

3. Por último, editar los ajustes de repositorio:

![3](https://media.github.hpe.com/user/66455/files/1026d337-6539-4dd9-a666-99f68b249924)

![4](https://media.github.hpe.com/user/66455/files/91d4b50d-1e2b-48ab-a4d7-c094cbb3b58e)