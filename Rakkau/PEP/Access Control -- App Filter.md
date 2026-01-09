
El ultimo, tiene bastante uso , y es que cuando la logica del Firewall se aplica en la Aplicacion, esto esta 100% en el codigo.

Simplemente es un Controller que atiende las peticiones que llega del navegador y deriba de ahi la siguiente logica correspondeinte con sus guards correspondientes y demas.

![[Pasted image 20260109134925.png]]

No tiene TANTOS cambios en la app , porque se hace un middleware un guard y se le inyecta a cada petitcion http que nosotros querramos.
Por ejemplo tenemos un controlador

GET
/users
Que va a buscar el servicio findAllUsers.
Y a ese controlador le inyectamos el guard que codeamos anteriormente para la seguridad.
