## El mapa mental (PEP / PDP / PAP / PIP) bien simple

- **PEP (Policy Enforcement Point)**  
    El “portero” que **intercepta** la request y **hace cumplir** la decisión (deja pasar o rechaza).
    
- **PDP (Policy Decision Point)**  
    El “cerebro” que **decide** si se permite o no, evaluando políticas.
    
- **PAP (Policy Administration Point)**  
    Donde **definís/administrás** las políticas (UI, config, repositorio de políticas).
    
- **PIP (Policy Information Point)**  
    Fuentes de datos para decidir: grupos, roles, atributos, IP, geo, riesgo, estado del dispositivo, etc.
    

En tu historia: el **Access Manager** suele ser **PDP + PAP** (y a veces integra PIP), y también puede emitir tokens (OAuth/OIDC).

---

## Tus 3 opciones, traducidas a “dónde está el PEP”

### Opción 1: **PEP en un Reverse Proxy / Gateway** (Access Manager “en el medio”)

**Qué es:** el proxy intercepta TODO antes de llegar al App Server.  
**PEP:** el proxy/gateway.  
**PDP:** Access Manager (o el mismo gateway si tiene policy engine).

**Pros**

- Cambios mínimos en apps (muy real).
    
- Centralizás autenticación, scopes, expiración, rate limit, WAF, logging.
    
- Excelente para bloquear bypass si la red está bien (AppServer solo accesible desde el proxy).
    
- Es agnóstico de tecnología.
    

**Contras / matices importantes**

- Ideal para **autorización “por endpoint”** (coarse-grained).  
    Para autorización “por recurso” (fine-grained) a veces necesitás contexto del negocio que vive en la app.
    
- Si inyectás identidad por headers, tenés que asegurar **confianza**: el AppServer no debe aceptar headers “del mundo”; el proxy debe limpiarlos y setearlos, y la red debe impedir acceso directo.
    

**Cuándo elegirla**

- Muchísimos servicios / tecnologías mezcladas.
    
- Querés control central y rápido.
    
- Necesitás seguridad perimetral fuerte y observabilidad.
    

---

### Opción 2: **PEP en el App Server (agente/filtro/plugin)** que valida contra Access Manager

**Qué es:** un componente en el servidor (por ejemplo un “agent”) intercepta requests a la app y consulta/valida con el Access Manager.  
**PEP:** agente del App Server.  
**PDP:** Access Manager.

**Pros**

- Seguís con enforcement centralizado, pero más “cerca” de la app.
    
- Suele integrarse mejor con sesiones/SSO corporativo en stacks clásicos.
    
- Puede aplicar políticas por app/virtual host con buena granularidad.
    

**Contras**

- Dependés del tipo de App Server (Java, IIS, Apache, etc.). No siempre hay agente para todo.
    
- Deployment/upgrade del agent agrega complejidad operativa.
    
- Si tenés microservicios modernos, a veces se vuelve un “mix raro” comparado con gateway.
    

**Cuándo elegirla**

- Entornos enterprise con App Servers tradicionales.
    
- Necesitás SSO/políticas sin tocar mucho código, pero el gateway no alcanza o no existe.
    

---

### Opción 3: **PEP dentro de la propia Aplicación (código)** consultando al Access Manager

**Qué es:** la app valida tokens, llama a introspección/policy endpoint, o usa SDK/librería para enforcement.  
**PEP:** tu código (middlewares/guards).  
**PDP:** Access Manager.

**Pros**

- Máxima flexibilidad para **fine-grained auth**: por recurso, por tenant, por reglas de negocio.
    
- Podés combinar políticas del IAM con lógica local (ABAC + checks de ownership).
    
- Mejor para “decisiones con contexto” (ej: “solo si el usuario es dueño del crédito X”).
    

**Contras**

- Cambios en cada app + mantenimiento + riesgo de inconsistencias entre servicios.
    
- Requiere disciplina: librerías compartidas, standards, tests.
    
- Si te olvidás de proteger un endpoint, se filtra (riesgo humano).
    

**Cuándo elegirla**

- Necesitás autorización por recurso muy específica.
    
- Microservicios donde cada uno conoce su dominio y ownership.
    
- Querés control exacto de latencia y comportamiento.
    

---

## Lo más “real” en empresas: combinación (defense in depth)

Lo típico y más sólido:

- **Gateway/Reverse Proxy como PEP 1 (perímetro)**: valida token, exp, aud, scopes básicos, rate limit, WAF.
    
- **App como PEP 2 (dominio)**: valida lo mínimo y aplica **fine-grained** (ownership/tenant/reglas).
    

Esto evita el “si bypasséan el proxy, cagamos” y te permite políticas de negocio correctas.

---



> “El Access Manager actúa como **PDP** (y normalmente PAP). El **PEP** puede estar en el **gateway**, en el **app server**, o en la **aplicación**. La elección define cuánto centralizás vs cuánta granularidad de negocio necesitás. En práctica se combina gateway + app para _defense in depth_.”