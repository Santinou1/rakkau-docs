
Este Grant Type es el mas comun Actualmente.

Es el mas Utilizado en aplicaciones Web con BACKEND.

Requiere Client ID y Client Secret para clientes confidenciales.

La aplicacion obtiene un codigo y luego un token a partir de ese codigo.

El Resource Owner otorga el acceso en el Authorization Server. (Mediante el BACKEND, no se expone en el front debido que si no seria inseguro)

La aplicacion nunca conoce las credenciales del usuario.

Es el mecanismo MAS seguro.


El flujo seria el siguiente.

![[Pasted image 20260109113243.png]]

Este flujo tenemos por ejemplo el

Resource Owner : Nosotros
Client : Linkedin
Authorization Server : Google
Resource Server : Google


Si vemos al inicio del flujo, vemos que el Cliente le manda el **Authorization Code Request** que esa request se necesita enviar el

Client_ID || Redirect_URI || response_type= code, scope, state

Una vez que el Client hace la peticion, el **Authorization Server** le pregunta al **Resource Owner** Si vos queres compartir los contactos, nombres etc con el Client **Linkedin** , entonces eso se llama  Login & Consent.


Una vez que das el consentimiento, El **Authorization Server** lo que hace es enviarle la respuesta al Cliente.

Y despues el **Cliente** cuando obtiene la respuesta, lo que va a hacer es crear una peticion para cambiar el Codigo que nos dio el  **Authorization Server** y nosotros recibir un **Acces Token**


Lo que le envia es

- client_id
- secret
- redirect_uri
- grant_type : authorization_code, code

Por ultimo, el flujo para obtener los datos del cliente quedaria asi (UNA VES YA TENIENDO EL **Acces Token**)

El **Resource Owner** Quiere ver los contactos de google en el **Client** de Linkedin. (YA LOGEADO)
Bueno ahi el **Client** Hace una peticion HTTP un  GET para obtener todos los Contactos del **Resource Owner** y le inyecta el **Access Token** , que llega eso al **Authorization Server**. Google, lo valida y si esta bien, nos deja pasar al **Resource Server** , que eso lo que nos va a hacer es dar la response del endpoint que nosotros ejecutamos anteriormente para ver todos los contactos.


En resumen y muy importante.

> **El Authorization Code existe para que el Access Token solo viva donde debe vivir: en el backend.**

A que hago referencia ,que si en ves del Authorization Code, google te manda de una el Acces Token, viajaria por el navegador y seria facil de interceptar.

