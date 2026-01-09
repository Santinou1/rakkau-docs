
OpenID Connect (OIDC) es una “capa arriba” de OAuth 2.0.

- **OAuth 2.0**: sirve para **autorizar** (dar permiso) a una app a acceder a un recurso. Ej: “permito que esta app lea mis contactos”.
    
- **OpenID Connect (OIDC)**: agrega **autenticación** (saber _quién_ es el usuario) usando un token extra llamado **ID Token**.
    

En simple:

- OAuth = **permiso**
    
- OIDC = **login + identidad** (y también puede dar permiso)
    

---

## Ejemplo simple: “Usuario de LinkedIn quiere acceder a Contactos de Google”

Voy a usar “LinkedIn” como _la app_ que quiere algo, y “Google” como _proveedor_ que tiene los contactos.

### Actores

- **Usuario**: vos.
    
- **Cliente (app)**: “LinkedIn” (o una app cualquiera).
    
- **Authorization Server / Identity Provider**: Google (login, consentimiento, tokens).
    
- **Resource Server**: Google People API / Contacts (donde están los contactos).
    

### Qué quiere la app

1. **Saber quién sos** (login) → esto es **OIDC**
    
2. **Leer tus contactos** → esto es **OAuth**
    

### Flujo (Authorization Code + OIDC)

1. En LinkedIn apretás: **“Conectar con Google”**
    
2. LinkedIn te manda a Google con un link tipo:
    
    - `scope=openid email profile` (esto pide OIDC: identidad)
        
    - `scope=... + contacts.readonly` (esto pide permiso OAuth: contactos)
        
3. Google te muestra:
    
    - “¿Querés iniciar sesión?”
        
    - “¿Permitís que LinkedIn lea tus contactos?”
        
4. Aceptás.
    
5. Google redirige a LinkedIn con un **code** (código temporal).
    
6. LinkedIn (backend) canjea ese **code** por tokens:
    
    - **ID Token** (OIDC) → “Este usuario es Santino, email X, etc.”
        
    - **Access Token** (OAuth) → “Permite leer contactos”
        
    - (a veces) **Refresh Token** → para renovar acceso sin reloguear
        
7. LinkedIn usa el **Access Token** para llamar a Google Contacts API y leer tus contactos.
    

### Tokens y para qué sirven

- **ID Token (OIDC, JWT)**: identidad. Es como “documento” del usuario (sub, email, nombre).
    
- **Access Token (OAuth)**: permiso para acceder a recursos (contactos).
    
- **Refresh Token**: renovar access token cuando vence.
    

---

## Grants (grant types) en sencillo + ejemplo

### 1) Authorization Code (recomendado)

**Cuándo**: cuando hay login con redirección (web) o apps modernas (con PKCE).  
**Ejemplo** (el de arriba): LinkedIn redirige a Google, recibe `code`, canjea por tokens.

✅ Seguro, estándar, soporta MFA, consentimientos, refresh tokens.  
📌 Variante moderna para SPA/mobile: **Authorization Code + PKCE**.

---

### 2) Client Credentials (sin usuario)

**Cuándo**: comunicación **server-to-server** (machine-to-machine). No hay “vos” logueado.  
**Ejemplo**: un backend de LinkedIn quiere llamar a un backend de Google para un proceso interno **sin** acceder a datos personales de un usuario.

- LinkedIn usa `client_id + client_secret` y pide un token.
    
- Google devuelve **access token** para recursos no ligados a un usuario.
    

✅ Ideal para microservicios / integraciones B2B.  
❌ No sirve para “leer tus contactos”, porque eso requiere tu consentimiento.

---

### 3) Implicit (legado)

**Cuándo**: antes se usaba en SPAs para obtener tokens directo en el navegador.  
**Ejemplo**: una SPA vieja redirige a Google y Google le devuelve el **access token** directo en la URL.

❌ Hoy se evita: más expuesto, menos seguro.  
✅ Se reemplaza por **Authorization Code + PKCE**.

---

### 4) ROPC (Resource Owner Password Credentials) (muy especial / legado)

**Cuándo**: cuando la app le pide al usuario **su usuario/contraseña de Google** y con eso obtiene token.  
**Ejemplo**: LinkedIn te dice: “Escribí tu email y password de Google acá” para leer contactos.

❌ En la práctica esto es una mala idea (la app ve tu contraseña).  
❌ Muchos providers lo bloquean o lo restringen.  
✅ Solo se considera en entornos muy controlados/legacy (y aun así, casi siempre hay alternativas mejores).

---

## OIDC en 20 segundos (para que te quede claro)

- OIDC = “Login con un proveedor (Google) y recibir un **ID Token** que prueba quién sos”.
    
- OAuth = “Permiso para usar un **Access Token** y leer algo (contactos)”.
    
- En el ejemplo LinkedIn+Google: normalmente usás **OIDC + OAuth juntos**:
    
    - `openid` → identidad (ID Token)
        
    - `contacts.readonly` → permisos (Access Token)