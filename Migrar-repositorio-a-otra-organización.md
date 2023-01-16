# Migracion Repositorio

Se pueden migrar repositorios a organizaciones o cuentas de usuario.
Las organizaciones son equipos de personas en Github. Cualquiera que tenga acceso a la organización tendrá permisos para todos los repositorios de la misma.

Dado que funciona como un nuevo usuario, deberá transferir los repositorios existentes a la organización. Este proceso funciona igual si está moviendo el repositorio a otra cuenta de usuario. Simplemente tendrás que ingresar el nombre de la cuenta u organización que recibirá el control del repositorio. Se transferirá inmediatamente para que esté a su nombre y sea accesible desde su cuenta.

Hay que tener en cuenta que las automatizaciones existentes pueden romperse si dependen de la URL de Github, ya que reubicar el repositorio lo colocará en una nueva cuenta de usuario. Afortunadamente, Github continuará reenviando algunas solicitudes al antiguo repositorio, pero si haces una nueva con el mismo nombre, se detendrá por completo.

[[Cambiar URL|https://github.hpe.com/hpe/CTGDevopsProgram/wiki/Migrar-repositorio-a-otra-organizaci%C3%B3n#cambiar-url-al-migrar]]

**IMPORTANTE PARA EVITAR PERDIDA DE DATOS, TENER UNA COPIA DISPONIBLE DEL REPOSITORIO A MIGRAR.**

Ir a la configuración del repositorio a migrar.

Para ello dentro de nuestro repositorio clicaremos en la pestaña de settings:

![image](https://user-images.githubusercontent.com/50212620/212781793-0d4ffeb6-b1d3-4d2f-a1ab-7327d0960b68.png)

En la parte de abajo tenemos la opción Transfer Ownership, seleccionamos esta opción:

![image](https://user-images.githubusercontent.com/50212620/212781827-a2ff339d-9440-428f-a984-078d9d983c07.png)

Escribimos al usuario u organización al que queremos mover el repositorio:

![image](https://user-images.githubusercontent.com/50212620/212781850-d131ab0f-bc2d-47b8-bf6d-b16928d1ccdb.png)

Una vez transferido aparecerá un mensaje avisándonos de que la migración esta en curso:

![image](https://user-images.githubusercontent.com/50212620/212781942-9a15ce83-6d6a-460a-baed-77ede23b1697.png)

Comprobamos que la operación ha terminado accediendo al destino de la migración para comprobar que el repositorio está ahí:

![image](https://user-images.githubusercontent.com/50212620/212781963-ae8e3875-ba36-4602-9a3c-2726a2562527.png)

# Crear un equipo.

Para realizar la creación de un equipo, dentro de la organización a la que la hemos llamado "PruebaMigraciones", nos dirigiremos al apartado Teams, y una vez dentro pulsaremos en 'New Team'

![image](https://user-images.githubusercontent.com/50212620/212781995-7e91117c-06fb-43af-8238-7b59d3c43cb0.png)

Ahora simplemente rellenaremos los campos, asignaremos un nombre de equipo y una breve descripción. A la hora de ver la visibilidad del equipo, elegiremos la opción recomendada para que todos los miembros del equipo puedan visualizar el contenido. Finalmente pulsaremos en 'Create team'.

![image](https://user-images.githubusercontent.com/50212620/212782049-47cca30e-3f9c-4e34-8b4e-c7de0e3d9371.png)

Creado el equipo, nos dispondremos a añadir a los miembros y nos dirigiremos a la esquina superior derecha, pulsaremos sobre setting. 

![image](https://user-images.githubusercontent.com/50212620/212782078-a6e0a2ee-01aa-4ff0-b33f-d0844d189f7e.png)

Una vez dentro, pulsaremos donde pone 'Add member' y tendremos que poner nuestro usuario de GitHub, pulsamos en invite donde le llegará una 
notificación al miembro del equipo.

![image](https://user-images.githubusercontent.com/50212620/212782109-0e841113-5e30-424b-803c-8847a9506e97.png)

Visualizamos en esta captura a todos los integrantes del equipo ya invitados.

![image](https://user-images.githubusercontent.com/50212620/212782139-5696c436-6efa-4a6e-94ef-df51e9259724.png)

En esta última captura daremos permisos a los integrantes del equipo que se han añadido a ese repositorio, en este caso hemos dado permiso de admin a todos los miembros para que tengan total libertad en dicho repositorio.

![image](https://user-images.githubusercontent.com/50212620/212782171-4d0ab9cf-292a-4735-b718-b65b2b69a576.png)

# Solicitar la unión de personas a organización HPE

Para solicitar la entrada de nuevas personas a una organización debemos clicar en **Issues ** ,** New Issues** y crear un nuevo comentario pidiendo el acceso a las nuevas personas que queramos incluir:

[[URL DIRECTA|https://github.hpe.com/GitHub/IssueTracking/issues]]

![image](https://user-images.githubusercontent.com/50212620/212782203-d7b35d18-30db-4e82-bf9d-23bc1b6a4e98.png)

# Cambiar URL al migrar

Una vez ha realizado la migración, y el repositorio esté dentro de la organización hpe con su correspondiente url, se puede seguir accediendo desde la URL antigua debido a que git hace un redireccionamiento a la nueva URL. Aunque puede que esto sea temporal...  Por lo que se recomienda hacer los siguientes pasos:

 
Pasos para hacer el cambio de url:

1. En la web de github del repositorio copiamos la url del repo (la que usamos para hacer el clone).

![image](https://user-images.githubusercontent.com/50212620/212782230-ec4626ff-2a1d-40af-8c41-12f4a07cd60c.png)

2. En caso de que utilicéis un GUI de git tendréis que modificar la url que conectaba con el repositorio. Ejemplo del sourcetree, que es el más famoso:

![image](https://user-images.githubusercontent.com/50212620/212782254-0f6960a9-7dd3-4d5e-94e8-2fa8441a0eca.png)

3. Por último, editar los ajustes de repositorio:

![image](https://user-images.githubusercontent.com/50212620/212782273-262bc3c5-e49d-4ff6-b4ea-0890c3b0150e.png)
