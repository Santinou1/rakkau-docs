
- Mas comun en aplicaciones Web Single Page (Sin Backend)
- Requiere solo Client Id (Ya que el Client Secret quedaria expuesto)
- El Resource Owner otorga el acceso en el Authorization Server
- La aplicacion NUNCA conoce las credenciales del usuario
- El Accesss Token queda expuesto al Resource Owner (Mas Inseguro)
- Es utilizado cuando el Desarrollador del Client es le mismo del Authorization Server.


El flujo seria este

Es muy similar al anterior , la diferencia es que no se negocia un **Authorization Code**, para usarlo del backend para despues usarlo para hacer la peticion para obtener el **Acces Token**, no existe esa capa.
Porque?
Porque no existe backend, entonces directamente le manda al navegador el **Acces Token**

![[Pasted image 20260109114859.png]]