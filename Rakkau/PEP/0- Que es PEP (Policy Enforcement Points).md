Imaginemos que tenemos una APP que esta dentro de un App Server, y nosotros tenemos un Usuario y quiere acceder a la APP dentro del App Server.
Y tambien tenemos un **Access Manager** un **IDP** Identy Provider que puede hacer 2 cosas
Emitir Access Token
O ademas de eso, tener un Modulo de Autorizacion.

El modulo de Autorizacion , nos permite definir politicas que si se cumplen x "condiciones" te dejo pasar, O si se cumple x "condiciones" te rechazo el acceso.

Labura como un Firewall, El Access Manager se pone en el medio de las conexiones como un proxy reverso para validar todo.

![[Pasted image 20260109130927.png]]

Despues hay otra opcion que es que me paro en el APP Server, y freno todas las peticiones que va a ir a la Aplicacion, para validarlas contra el Access Manager

![[Pasted image 20260109131029.png]]

Y por ultimo, la tercera es Codigo en la propia aplicacion.
Se puede hacer que de la propia Aplicacion, hhaga consultas al Access Manager.

![[Pasted image 20260109131055.png]]


Osea en resumen PEP el  “portero” que **intercepta** la request y **hace cumplir** la decisión (deja pasar o rechaza).