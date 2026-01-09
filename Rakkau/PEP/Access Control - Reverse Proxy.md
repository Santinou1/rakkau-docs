
Los beneficios de la opcion 1 es decir del Proxy reverso, que esta por fuera del Application Server e intercepta cada llamada ANTES de entrar al APP Server.

Los beneficios de esto son

- Cambios minimos en la aplicacion.
- Inyeccion de identidad en cabecera HTTP
- Veto de accesos directos a AppServer
- Transparente de tecnologia de Aplicacion

Es decir, Cambios minimos en la app, porque se hace con una infraestructura externa.

El reverse proxy esta fuera y puede pedir lo que sea, ya sea el SCOPE del Access Token, si esat vencido, etc etc


![[Pasted image 20260109131307.png]]

