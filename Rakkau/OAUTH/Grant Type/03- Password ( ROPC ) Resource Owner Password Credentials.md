
- No tiene interaccion con el Resource Owner.
- Requiere Client ID y Client Secret.
- La aplicacion es la que obtiene (y conoce) las credenciales del usuario.
- Solicita token con las credenciales del usuario.
- Se usa cuando el Resource Owner confia en la aplicacion y se prioriza usabilidad.

Por ejemplo, si yo me bajo **Gmail** Yo si confio en **Gmail** como Cliente, entonces ahi si pongo mi Usuario y Password.

Entonces aca, directamente la APP pide 

-User 
-Pass
-Client_ID
-Client_Secret

Y con todo eso va y negocia un token y despues vuelve.

El **Authorization Server** no interviene con el usuario.

Este Grant Type se usa cuando hay que priorizar la usabilidad del usuario.

![[Pasted image 20260109120037.png]]

Fijense que el login del **Resource Owner** no lo hace en el **Authorization Server** Si no que pasa directament ene el **Client**.

Lo que pasa aca es que todo la logica de firewall por ejemplo del **AM** como , que pasa si logeo en otro pais, o que pasa si logeo en horarios que no son los mios etc etc.
Bueno todo eso se pierde.
