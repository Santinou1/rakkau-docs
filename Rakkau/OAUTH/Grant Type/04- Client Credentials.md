
- El Client es el Resource Owner.
- Requiere Client ID y Client Secret.
- Solicita tokens con los datos del Cliente unicamente.
- Generalmente utilizado con cuentas de Servicio.

En todos los grant type anteriores, hubo autenticacion con el Usuario y con el Usuario.
Osea se autenticaba la aplicacion con el Client Id y Client Secret, y posteriormente hubo una autenticacion del Cliente con el Authorization Server.

El ultimo Grant Type, este el **Client Credentials** , es cuando quiero autenticar la aplicacion y no me importa el usuario.


Se usa mucho para que las apps puedan consumir servicios.

![[Pasted image 20260109120559.png]]

Fijense que el **Cliente** tambien es el **Resource Owner** y lo que sirve es para obtener capaz una Api Key por ejemplo


