Cuando se menciona Federacion se refiere a confiar de comun acuerdo en un tercero, el proceso de autenticacion y/o autorizacion de una identidad.
A que se va con esto?
A que los datos basicos en vez de pedirselo uno por uno al usuario, se logea con Google por ejepmlo y Google nos provee toda esa data.
Este seria con un protocolo llamada OAUTH 2.0 el echo de realizar la federacion.

-----


#### Un Esquema Basico de Federacion podria ser.

![[Pasted image 20260109021213.png]]
En este caso, el Consumidor , va a ser un usuario, el Servicio es a donde quiere acceder y el Identy Provider, seriamos nosotros que vamos a usar federacion con google por ejemplo.

![[Pasted image 20260109021302.png]]
#### El flujo este funciona de la siguiente manera.

**Paso 1** : El usuario inicia sesion con google.
**Paso 2** : Google le devuelve al usuario (a su navegador) un token  , que certifica que es quien dice ser.
**Paso 3** : El usuario va con ese token a consumir el servicio que desee
**Paso 4** : El servicio hace una validacion contra el proveedor (google) para validar el token que le brindo el usuario a ver si esta todo bien
**Paso 5** : El IDM Corrobora que esta todo bien y devuelve un 200 de confirmacion

----------

#### Ejemplo de Analogia en la vida real.

Imaginemos que vamos a otro pais y nos recibe la Aduana.
La aduana necesita que presentemos algo para que nos deje entrar.
No nos pide el Analisis de Sangre, registro de huella dactilar, etc etc.
Nos va a pedir SOLAMENTE el pasaporte, y el pasaporte ya se encargo de validar que sos quien dice ser.
Entonces la Aduana confia en la entidad que creo y valido tu pasaporte

![[Pasted image 20260109021647.png]]


#### Actores Principales de los Modelos de Federacion

![[Pasted image 20260109022005.png]]

**Resource Owner** : Seria el Usuario, quien es el que va a acceder a visualizar el recurso
**Client** : Seria por ejemplo quien es el que se va a delegar la federacion que app.
Si queres por ejemplo consumir los contactos de Google en Linkedin. 
Te vas a logear por google, Entonces el Resource Owner Serias vos, y el Client Linkedin porque es la APP que quiere visualizar datos de google.
**Authorization Server** : Bueno en el ejemplo de arriba, seria google, es quien se encarga de hacer la federacion y verificar el token y todos el algoritmo
**Resource Server** : Esto seria quien provee los datos de los contactos, en este caso seria Google tambien.

---

#### Terminologia Importante

**Client ID** : El Client ID hace referencia al ID de QUIEN esta solicitando la informacion, de quien esta intentando autenticar a un usuario.
Por ejemplo en el ejemplo de arriba de Entrar a linkedin , y darle acceso a linkedin para que lea los contactos de Google.
Ahi el cliente es Linkedin porque el esta pidiendo un token para acceder a la informacion de Google.
Osea Linkedin le dio a Google su Client ID para ir y pedirle informacion del Usuario

**Client Secret** : Es la clave secreta que brinda Google por ejepmlo para corroborar que el cliente es quien dice ser.
Osea es una capa mas de abstaccion porque esta pidiendole que a la APP donde el usuario quiere ver informacion (Linkedin) tenga su client secret, para poder ejecutar la federacion correctamente.

En resumen seria la contraseña del Client ID

**Grant Type** : Esto es fundamental. 
Esto quiere decir , **de que forma** voy a obtener ese token.

**Acces Token** : Este es el token que nos brinda por ejemplo google ya al final cuando la validacion esta bien y pasamos todas las medidas de seguridad y corroboran que somos quien decimos ser, para poder usarlo como entrada en cualquier lado. 
Es como nuestra llave que nos dio google que nos certifica que somos nosotros.
(Este token lo genenera siempre el Authorization Server)

**Refresh Token** : La logica del Refresh Token, es poder renovar el Access Token SIN la necesidad de la intervencion del cliente.
Que quiere decir esto?
Imaginemos que tenemos google en el telefono, nosotros no estamos todo el dia logeandonos en google.
¿Porque pasa esto? ¿Porque no se cierra sesion?
Gracias al Access Token, pero usualmente el Access Token tiene una baja, es decir menor a 12 horas casi siempre, entonces si no usas el telefono por mas de 12 horas como puede ser que el Access Token funcione? Si ya vencio.
Recordemos que el Access Token era nuestra llave para poder usar toda la app con los roles y privilegios que nos brindo google.
Bueno lo podemos usar, gracias al Refresh Token, que tiene una duracion MUCHISIMO mayor que al Access Token, entonces cuando se vence el Access Token y tenes un Refresh Token activo, lo que hace es actualizar el Access Token y generar uno nuevo.
Esto es por temas de seguridad, si vos me robas el Access Token, no mas tenes un par de horas para usarlo antes que quede caducado.
(Este token lo genenera siempre el Authorization Server)

**Id Token** : Es un JWT, que nos brinda  del Resource Owner, osea tiene informacion de quien genero el Access Token
(Este token lo genenera siempre el Authorization Server)

**Scopes** : Son los permisos otorgados por el Authorization Server sobre el token que se emitio

**Redirect URI** : El Redirect Uri es a donde vuelve el usuario una vez finalizado la Autenticacion.
Porque la autenticacion y todo esta por manos de Google por ejepmlo con la UI del login de google y demas.
Entonces una vez que terminas toda la UI de google digamos y se termina el ciclo de AUTH, el Redirect URI es donde tiene que ir el usuario si es Succesful la operacion o rejected.



------
