Otro metodo de Access Control, es el modo de agente.
Este era muy comun hace 10 años atras aprox.

Consta de que el componente del firewall este afuera del App Server., esta dentro del App Server PERO esta afuera de la Application.

Los beneficios de este metodo es

- Cambios minimos en la aplicacion
- Inyeccion de identidad en sesion App
- Proteccion desde el AppServer
- Depende de la tecnologia de la aplicacion.

Lo bueno de esto es que al estar dentro del App Server, puede inyectar identidad en la sesion de la APP.

![[Pasted image 20260109134820.png]]