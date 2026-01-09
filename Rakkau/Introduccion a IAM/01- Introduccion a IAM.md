# Introducción IAM

En IAM (más específicamente en **Identity Management / IGA**) el enfoque clásico es partir de una **fuente autoritativa**, normalmente **RRHH**.  
Hace más de 20 años, un patrón común fue tomar los datos que RRHH guardaba en su **base de datos** y **sincronizarlos** hacia un **Identity Manager** mediante conectores (por ejemplo, un conector **JDBC**).

El objetivo de esa sincronización es que el Identity Manager tenga el **“registro maestro”** para administrar el **ciclo de vida de la identidad**:

- ✅ **Altas** (joiner)
- 🔁 **Cambios** (mover)
- ⛔ **Bajas** (leaver)

---

## 1) Correlación: ¿cómo identifica el Identity Manager a la persona?

Antes de automatizar acciones, hay que definir cómo el Identity Manager **identifica y correlaciona** a cada persona de forma confiable.  
Esto se resuelve con **reglas de negocio** y una **clave única**.

### ✅ Clave recomendada
Un ejemplo típico es usar un identificador interno, como:

- `legajo`
- `employeeId`
- `personId`

### ⚠️ Usar DNI como clave: consideraciones
A veces se intenta usar el **DNI**, pero en la práctica hay que contemplar:

- DNI **faltante**
- DNI con **formatos distintos**
- DNI **duplicado** por errores de carga o datos mal administrados

### ⚠️ Usuario tipo "primera letra + apellido": colisiones
También se suele proponer un “usuario” tipo:

- `j` + `perez` → `jperez`

Pero ese valor **no sirve como identificador único** porque puede colisionar:

- “Juan Pérez” → `jperez`
- “Javier Pérez” → `jperez`

Por eso, el Identity Manager necesita reglas claras de:

- **Unicidad** (qué atributo es la clave principal)
- **Respaldo** (qué atributos se usan si falta el principal)
- **Colisión** (qué se hace si dos registros chocan en el naming o parecen el mismo)

---

## 2) Fuentes externas: RRHH no siempre tiene todos los datos

Aunque RRHH sea la fuente principal, **no siempre posee todos los atributos necesarios** para operar en la organización.  
En muchos escenarios, el Identity Manager se alimenta de **múltiples fuentes** (internas o de terceros), y cada una completa “partes” del perfil.

### Ejemplo (con tu caso)
RRHH típicamente aporta datos base como:

- `nombre`
- `apellido`
- `fechaNacimiento`
- `documento` (si aplica)
- `alta/baja` laboral
- `sector` / `puesto` / `centroDeCosto`

Pero hay atributos operativos que pueden vivir en otros sistemas. Por ejemplo:

- El **número de interno telefónico** puede estar en **Telefónica / Telecomunicaciones**, no en RRHH.

En ese caso, el Identity Manager puede tener campos adicionales (por ejemplo `phoneExtension` / `interno`) que:

- Se **completan** desde esa fuente externa
- Se **actualizan** cuando la fuente cambia
- Se usan luego en reglas de aprovisionamiento, directorios internos, etc.

### Implicancia
Esto obliga a definir:

- **precedencia por atributo** (qué sistema “manda” sobre cada campo)
- **validaciones** (qué pasa si llega vacío/inconsistente)
- **frecuencia de sincronización** (evento vs batch)
- **conflictos** (qué ocurre si dos fuentes quieren escribir el mismo atributo)

---

## 3) ¿Cómo se entera el Identity Manager de que “algo pasó”?

Para automatizar el ciclo de vida, el Identity Manager necesita detectar cambios en las fuentes (por ejemplo RRHH).  
Existen varios mecanismos, pero el más común históricamente es el concepto de **reconciliación**.

### 3.1) Reconciliación (pull) — el enfoque más común
La **reconciliación** significa que el Identity Manager:

1. Va a la **DB de RRHH** y obtiene la lista/estado de empleados.
2. Consulta su propia **DB del Identity Manager**.
3. Hace una **comparación** y a partir de esa diferencia **deduce operaciones**.

Ejemplos de deducciones típicas:

- “Este usuario en RRHH existe y en el IdM no” → **lo agrego** (alta)
- “Este usuario cambió la fecha de baja” → **lo actualizo** (cambio)
- “Este usuario ya no está activo / está dado de baja” → **lo deshabilito o lo trato según política** (baja)
- “Este usuario cambió de sector/rol” → **ajusto atributos y accesos** (mover)

En este enfoque, el IdM actúa como un motor que **interpreta diferencias** y ejecuta acciones consistentes con las reglas definidas.

### 3.2) Notificaciones (push) — eventos / webhooks
Otra alternativa es que, en lugar de “ir a buscar”, el IdM reciba un evento cuando ocurre una actualización.

Por ejemplo:

- Exponer en el IdM un **endpoint tipo webhook**
- Configurar el sistema/DB de empleados (o un servicio intermedio) para que **llame al IdM** cada vez que hay un alta/cambio/baja

Este enfoque reduce latencia (enterarse “casi en tiempo real”), pero depende de que la fuente tenga capacidad de emitir eventos o de que exista un componente que los genere.

> En la práctica, muchas implementaciones combinan ambos:
> - **Push** para inmediatez (cuando se puede)
> - **Reconciliación** como control y “red de seguridad” para detectar desvíos


## 3.3) Optimización de reconciliación: reconciliación incremental por timestamp

Un problema típico de la **reconciliación completa** es el costo: si RRHH tiene miles de empleados, comparar **toda** la tabla en cada ejecución puede ser lento e innecesario.

Una optimización frecuente es usar un **timestamp de última modificación** en la fuente, por ejemplo una columna:

- `updated_at`
- `last_modified`
- `modified_timestamp`

### ¿Qué significa?
Que cada registro de empleado guarda **cuándo fue la última vez que se modificó**.

### ¿Cómo se usa en reconciliación?
El Identity Manager guarda la marca de tiempo de la última corrida (por ejemplo `last_recon_run_at`) y, en la siguiente ejecución, en lugar de leer toda la tabla, trae solo los registros que cambiaron desde entonces:

- “Dame empleados donde `updated_at > last_recon_run_at`”.

Esto transforma la reconciliación en **incremental**, porque procesa únicamente:

- usuarios nuevos,
- usuarios modificados,
- usuarios con cambios de estado (por ejemplo fecha de baja, cambio de sector, etc.)

### Ejemplo lógico
1. Corrida anterior: `last_recon_run_at = 2026-01-06 10:00`
2. Corrida actual: traer solo empleados con `updated_at > 2026-01-06 10:00`
3. El IdM compara esos registros contra su DB y deduce operaciones:
   - si no existe → **alta**
   - si cambió algún atributo → **update**
   - si cambió estado/fecha de baja → **baja/deshabilitación según política**

### Consideración importante
Este mecanismo funciona bien si:

- el `timestamp` se actualiza **siempre** ante cualquier cambio relevante, y
- se define qué pasa si un registro se elimina físicamente (porque con solo `updated_at` no siempre “se ve” el borrado).

En la práctica, se usa reconciliación incremental por timestamp para el día a día y se programa una reconciliación completa ocasional como control.


---

## 4) Aprovisionamiento: crear cuentas en sistemas destino

Una vez resueltas las reglas de identificación/correlación, múltiples fuentes y el mecanismo de detección de cambios, el Identity Manager puede ejecutar **aprovisionamiento** hacia sistemas destino usando conectores específicos.

En términos prácticos:

1. **RRHH** da de alta o modifica un usuario.
2. El Identity Manager se entera por:
   - **reconciliación** (pull), o
   - **evento/webhook** (push)
3. El IdM consolida el perfil (incluyendo atributos de terceros, por ejemplo el **interno telefónico**).
4. El IdM ejecuta acciones automáticas para crear/actualizar cuentas.

### Ejemplo (usando tus casos)
- Crear automáticamente un buzón en **Microsoft Exchange**
- Generar un **usuario y contraseña** en el **sistema contable interno**

---

## 5) Integraciones y conectores: por qué son costosos en tiempo

Integrar aplicaciones mediante conectores **lleva tiempo** y no es solo “conectar y listo”.  
Hacer un conector suele ser caro: puede llevar **4 a 6 semanas** incluso si todo sale “ultra bien”.

### ¿Por qué?
1. **Encontrar dueños del sistema y acceso técnico**  
   Entender cómo es RRHH, cómo es el sistema contable, y qué herramientas reales existen para conectarse (API, DB, archivos, colas, etc.).

2. **Entender modelo de datos y lógica real del negocio**  
   Ejemplo de baja por fin de contrato:  
   - ¿Se borra la cuenta?  
   - ¿Se deshabilita?  
   - ¿Se mueve de contenedor?  
   - ¿Se deshabilita y a los 90 días se borra?  
   Definir esto consume tiempo porque requiere política, validación y pruebas.

3. **Construcción y pruebas end-to-end**  
   Incluye reintentos, manejo de errores, reconciliación, auditoría, despliegue y operación.

---

## 6) Access Manager (AM): gestión de acceso y federación (distinto del IDM)

Además del Identity Manager (IdM/IGA), suele existir otro producto: el **Access Manager (AM)**.

### 6.1) Diferencia clave con el Identity Manager
- **Identity Manager (IdM / IGA)**:
  - Administra **identidades** y su **ciclo de vida** (altas, cambios, bajas).
  - Integra sistemas mediante **conectores** (JDBC, APIs, etc.) para aprovisionar/desaprovisionar cuentas.

- **Access Manager (AM)**:
  - Administra **autenticación y acceso** (SSO, sesiones, emisión de tokens).
  - **No usa conectores** para aprovisionar cuentas en sistemas.
  - Confía en un **repositorio** (identity store) para validar identidades.

### 6.2) Repositorio en el que confía
El AM normalmente confía en un repositorio central, por ejemplo:

- Un directorio/DB corporativa (LDAP/AD o una DB)
- Frecuentemente, **el mismo repositorio** que mantiene el IdM (la “DB unificada” o identity store)

La idea es:
- El **IdM** mantiene/normaliza la identidad y atributos.
- El **AM** usa ese repositorio para autenticar y construir el *contexto de acceso* (claims/tokens).

---

## 6.3) Federación (SSO): ejemplo con “Juan” y el sistema contable

**Escenario:** Juan quiere acceder al **sistema contable** desde un navegador.

1. Juan entra al sistema contable.
2. El sistema contable detecta que Juan **no tiene sesión** (el browser no trae contexto válido).
3. El sistema contable **redirige** a Juan al **Access Manager** para autenticación.
4. Juan ingresa **email y contraseña** (u otro método: MFA, etc.).
5. El Access Manager valida contra su repositorio confiable (por ejemplo la **misma DB unificada** del IdM).
6. Si la autenticación es correcta, el Access Manager emite un **token** (por ejemplo un **Access Token**) con información de Juan (claims).
7. El sistema contable recibe ese token, lo valida y establece la sesión.
8. A partir de ahí, Juan puede volver a entrar sin reautenticarse hasta que expire la sesión/token.

### ¿Qué puede pasar al volver al sistema contable?
- **Caso A: Juan ya existe en el sistema contable**  
  El sistema contable lo identifica (por el identificador/claims del token) y muestra sus datos.

- **Caso B: Juan NO existe en el sistema contable**  
  En un diseño “ideal”, el sistema contable puede:
  - **autoprovisionar** el perfil mínimo de Juan al primer login (*just-in-time provisioning*),
  - aprovechando que el Access Manager ya validó a Juan y que el sistema contable puede leer atributos desde la **misma DB unificada** (o desde un servicio/directory compartido).

> Nota de consistencia: el AM no “crea” cuentas mediante conectores como el IdM.  
> Lo que ocurre en este caso es un *onboarding* al sistema contable basado en identidad ya validada (JIT), usando el repositorio compartido o servicios internos.

---

## 6.4) Protocolos/estándares típicos de federación
Los estándares más usados para federación y SSO son:

- **SAML**
- **OAuth 2.0**
- **OpenID Connect (OIDC)**

En términos simples, **federación** significa que:
- Las aplicaciones (ej. sistema contable) **no tienen la responsabilidad principal de autenticar** al usuario.
- Delegan esa autenticación a un tercero confiable: el **Access Manager**.
- La aplicación confía en el resultado (token/assertion) emitido por ese tercero.

---

## 6.5) Analogía del pasaporte (mapeo de roles)
Una analogía útil es el viaje internacional con pasaporte:

- **Usuario**: Juan (la persona que viaja)
- **Access Manager**: el “Ministerio del Interior” (la autoridad que emite el pasaporte / prueba de identidad)
- **Sistema contable**: “Migraciones” del otro país (la aplicación que necesita verificar identidad pero confía en la autoridad emisora)

Migraciones no “re-investiga” toda tu identidad desde cero:  
**confía** en la autoridad que emitió un documento verificable.

## 6.6) Aplicaciones móviles y Access Manager (AM): autenticación adaptativa y emisión de token

En **aplicaciones móviles** (por ejemplo un HomeBanking), el uso del **Access Manager** se mantiene, pero el flujo suele ser diferente al del navegador por dos motivos:

- La app puede guardar **estado local** (sesión, refresh token, device binding).
- El AM puede aplicar **políticas de riesgo** (contexto del dispositivo, ubicación, IP, comportamiento) para decidir el nivel de desafío.

---

### Escenario: Juan abre su app de HomeBanking

1. Juan abre la app.
2. La app inicia autenticación contra el **Access Manager**.
3. El AM evalúa el **contexto** y decide qué pedir (esto depende de cuán “inteligente” sea el AM y de cómo esté integrada la app).

---

### Autenticación adaptativa (risk-based authentication)

El AM puede usar señales como:

- ¿Es el **mismo dispositivo** de siempre?
- ¿Juan se autenticó **ayer** o recientemente?
- ¿Es una **IP habitual** o una ubicación habitual?
- ¿Hay cambios bruscos de geolocalización / patrón de uso?

Según el resultado, el AM puede aplicar distintas exigencias:

#### Caso A: contexto “normal” (bajo riesgo)
Ejemplo:
- mismo celular
- misma zona / IP habitual
- sesión reciente

Posibles comportamientos:
- no pide **usuario y contraseña** completos
- pide solo **contraseña**, o incluso permite acceso si hay una sesión válida + refresh token (según política)

#### Caso B: contexto “anómalo” (más riesgo)
Ejemplo:
- Juan viaja a otro país
- cambia de IP / geolocalización
- dispositivo nuevo o no reconocido

En ese caso, ya no alcanza con user/pass y el AM puede exigir **step-up authentication**, por ejemplo:

- **OTP** (ej. código por WhatsApp/SMS o app autenticadora)
- **biometría** (FaceID/TouchID u otra verificación biométrica)
- combinación de factores (MFA)

---

### Resultado: token para acceder a los sistemas
Cuando el AM valida correctamente (sea con user/pass o con MFA/biometría), entrega a la app un **token** (por ejemplo un **Access Token**) con la identidad y claims necesarios.

A partir de ahí:
- la app usa ese token para consumir APIs/sistemas internos,
- y mientras el token/sesión sea válido, no requiere repetir todo el login (hasta que expire o la política lo fuerce).

> En móviles, este patrón se suele complementar con **refresh tokens** y controles de seguridad (rotación, expiración, revocación), pero el concepto base es: **autenticación centralizada en AM → emisión de token → acceso a recursos**.


## 6.7) Uso del Access Token dentro de la app: llamar a un endpoint (ej. “Ver saldo”)

Una cosa es **loguearse** (obtener identidad + token) y otra es **usar ese token** para consumir funcionalidades dentro de la app.

### Escenario: Juan ya está dentro de la app y quiere “Ver saldo”

1. Juan toca el botón **“Ver saldo”**.
2. La app hace una request al backend, por ejemplo:

- `GET /saldo` (o `GET /accounts/balance`)

### ¿Qué pasa si la request no incluye nada?
Si la app llama al endpoint **sin credenciales**, el backend no tiene forma de saber quién es Juan.  
Resultado típico:

- `401 Unauthorized`

### ¿Qué pasa si la app incluye el Access Token?
Cuando Juan se autenticó, el Access Manager emitió un **Access Token**.  
La app lo envía en cada request protegida, generalmente en el header:

- `Authorization: Bearer <access_token>`

### Validación en el backend (API)
Cuando el backend recibe la request a **“Ver saldo”**:

1. Captura el header `Authorization`.
2. Extrae el token (Bearer token).
3. Valida el token contra el **Access Manager** (o usando su mecanismo de validación).

Hay dos formas comunes de validación:

- **Validación local**: el backend valida firma/expiración/claims del token (si es JWT y tiene claves configuradas).
- **Validación remota**: el backend consulta al Access Manager (por ejemplo un endpoint de *introspection*) preguntando:  
  “¿Este access token es válido?”

### Resultado
- Si el token es **válido**:
  - el backend identifica a Juan (por `sub`, `userId`, `email`, etc. dentro del token)
  - aplica autorizaciones (si corresponde)
  - devuelve el saldo

- Si el token es **inválido** (expirado, revocado, mal firmado):
  - responde `401 Unauthorized` (o `403 Forbidden` si el usuario existe pero no tiene permiso)

En resumen:
- **Access Manager** autentica y emite el token.
- **La app** adjunta el token en cada request.
- **El backend** valida el token (localmente o contra el AM) y decide si permite ejecutar el endpoint (ej. “Ver saldo”).

---

## 6.8) API Manager / Reverse Proxy e Identity Gateway (ForgeRock): control de acceso a nivel tráfico

Además del Access Manager (AM) y del backend, suele existir una capa delante de las APIs: un **API Manager** o **Reverse Proxy**.  
En el ecosistema de ForgeRock, ese rol puede cumplirlo **Identity Gateway (IG)**.

### ¿Qué problema resuelve?
En lugar de que **cada API** implemente toda la lógica de seguridad, se centralizan controles en una capa de **gateway** que se ubica “en el medio” entre:

- **Cliente** (app mobile / web)
- **APIs internas** (backend “Ver saldo”, “Movimientos”, etc.)
- **Access Manager** (AM) y servicios de identidad (ej. Ping Identity / ForgeRock)

### ¿Qué hace Identity Gateway (IG)?
Identity Gateway actúa como un **reverse proxy inteligente** con capacidades de identidad. Puede:

- **Interceptar** requests a endpoints protegidos
- Verificar que exista `Authorization: Bearer <token>`
- **Validar tokens** (por firma, expiración, claims) o **consultar** al AM para validar (*introspection*)
- Aplicar **políticas** antes de llegar a la API (rutas permitidas, scopes, roles, MFA requerido, etc.)
- En algunos casos, **enriquecer** la request (agregar headers con identidad/claims ya validados)
- Registrar auditoría y métricas de acceso de forma centralizada

### Funciona como un “firewall” de APIs (enforcement)
Puede pensarse como un **firewall lógico** para tus APIs, porque filtra tráfico en base a requisitos de identidad y autorización.  
No se limita a “chequear que haya un token”, sino que valida condiciones típicas como:

- **¿El token es válido?**
  - Firma correcta (si corresponde)
  - Emisor/audiencia esperados (`iss`, `aud`)
  - Token no revocado (si se usa introspección o listas de revocación)

- **¿El token expiró?**
  - Validación de `exp` (timestamp de expiración)
  - Rechazo si venció (y, según el caso, forzar refresh/login)

- **¿El token tiene permisos suficientes para este endpoint?**
  - Validación de **scopes**: el endpoint requiere un scope y el token debe incluirlo
    - Ejemplo: `scope: accounts:read` para `GET /saldo`
  - Validación de **roles** o **claims**: el token debe cumplir el rol requerido
    - Ejemplo: `role: customer` o `role: admin` según la ruta

- **¿El endpoint pedido está dentro del alcance del token?**
  - Si el token tiene un scope “menor”, no puede acceder a uno “mayor”
  - Ejemplo: un token con `accounts:read` no debería permitir `accounts:write`

- **Controles adicionales (según implementación)**
  - Políticas por IP/geo/dispositivo
  - Rate limiting / protección contra abuso
  - Reglas por método HTTP (GET vs POST)
  - Validación de headers obligatorios y formato

### Flujo típico con “Ver saldo” usando Gateway
1. La app llama `GET /saldo` con el access token.
2. La request llega primero al **Identity Gateway** (no directo al backend).
3. El IG valida el token y aplica políticas:
   - validez + expiración + scopes/roles requeridos para ese endpoint
4. Si pasa todo:
   - deja pasar la request al backend de “Ver saldo” (posiblemente con headers ya normalizados)
5. Si falla algo:
   - corta la request y devuelve `401 Unauthorized` o `403 Forbidden` según el caso

### Beneficio operativo
- Las APIs quedan más enfocadas en lógica de negocio (“calcular saldo”) y menos en repetir validaciones complejas.
- Las políticas se administran de forma centralizada (en gateway/AM) y no endpoint por endpoint.

> En resumen: muchas funcionalidades vinculadas a **API Manager / Reverse Proxy** (validación de tokens, enforcement de políticas, routing protegido) pueden delegarse a un producto como **ForgeRock Identity Gateway**, que se integra con el **Access Manager** y actúa como una capa tipo “firewall” para decidir si un request entra o no a las APIs.


## Resumen rápido de IdM vs AM
- **IdM (IGA)**: sincroniza fuentes (RRHH + terceros), correlaciona identidades y aprovisiona cuentas con conectores.
- **AM**: autentica, emite tokens y habilita SSO/federación confiando en un repositorio (frecuentemente el mismo que alimenta el IdM).



## Resumen del flujo (responsabilidades)

- **RRHH** define: *“quién es la persona”* y su estado.
- **Fuentes externas** aportan: atributos que RRHH no tiene (ej. interno telefónico).
- **Identity Manager** consolida: perfil, correlación, reglas y deduce operaciones (por reconciliación o eventos).
- **Conectores** ejecutan: altas/cambios/bajas en sistemas destino (ej. Exchange, sistema contable).
- **Integrar por conectores** requiere tiempo por acceso, entendimiento del modelo, definición de políticas y pruebas operativas.
