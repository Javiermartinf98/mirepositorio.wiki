# Enviar MAILs con SonarQube

Una vez realizado nuestro analisis en SonarQube tenemos la posibilidad de recibir un mail en el correo electrónico con los datos del analisis.

Lo primero que tendremos que hacer es crear los usuarios. 
Desde el usuario "admin" accedemos a "Administracion > Seguridad > User - Crear usuario"

![image](https://user-images.githubusercontent.com/50212620/212783670-438b00f9-d17f-4708-9f49-6d40a80eac21.png)

Rellenamos los siguientes campos:

![image](https://user-images.githubusercontent.com/50212620/212783693-227e98a5-ec1d-4b6d-ab20-945ab72b6e40.png)

A continuación tendremos que crear un grupo. En este grupo añadiremos a todos los miembros del proyecto que queramos dar permiso de notificación. 
Desde el usuario "admin" accedemos a "Administracion > Seguridad > Grupo- Crear grupo"

![image](https://user-images.githubusercontent.com/50212620/212783726-cfdf26b8-6cf0-4f2d-a2f7-92230b4e8f8e.png)

Rellenamos el campo nombre y descripción.
Pulsamos en el icono del proyecto creado y añadimos a los usuarios.

![image](https://user-images.githubusercontent.com/50212620/212783787-9b48054b-0667-4343-8186-e943c9a49bf3.png)

Una vez hecho lo anterior, cada usuario deberá acceder a su cuenta y dar permisos de notificaciones para poder recibir mails. Seleccionaremos los tipos de notificación que nos interese recibir en el mail(Estado, errores, etcétera) en este caso seleccionaremos todas.

![image](https://user-images.githubusercontent.com/50212620/212783814-e5169673-4a26-4c90-9f20-50503b72921b.png)

Volvemos a la cuenta de "admin" y tendremos que rellenar los siguientes parametros. **Desde la pantalla principal accedemos a "Administración > Configuración" y buscamos el apartado "Email"** (Dentro de un proyecto no aparece este menú).
Rellenamos los siguientes campos :

 - Email prefix : Asunto del mail.
 - From address : Dirección desde la que se mandará el email.
 - From name : Nombre de la dirección email.
 - SMTP host : Tipo de mail.(HPE se usa smtp3.hpe.com) (Si fuese GMAIL - smtp.gmail.com)
 - SMTP port : Puerto para conectar con el servidor mail. 
   - Test Configuration : Lo usamos para hacer una prueba y confirmar si está bien configurado y llegan los mail.

![image](https://user-images.githubusercontent.com/50212620/212783857-199454e2-691f-4fe9-9637-192af0ec9652.png)

![image](https://user-images.githubusercontent.com/50212620/212783881-c22827b2-18b2-4f5f-a53b-1a2e5388bcd5.png)

![image](https://user-images.githubusercontent.com/50212620/212783940-7cf21de5-47a5-49ad-902b-9b22a79c16b6.png)

Desde el perfil "admin" accedemos al proyecto que queremos notificar los mails.
Dentro del proyecto accedemos a "Administración > Permisos". Una vez aquí buscamos nuestro grupo creado anteriormente y le damos los permisos que deseemos. (Con los permisos "Administer issues" y "Execute analysis" sería suficiente para recibir mails)

![image](https://user-images.githubusercontent.com/50212620/212783964-efc550e1-02ce-4d4c-bcc7-4d0605fd2f08.png)
 
**SI NO HAY CAMBIOS EN EL PROYECTO AL HACER EL ANALISIS NO ENVÍA UN NUEVO MAIL**