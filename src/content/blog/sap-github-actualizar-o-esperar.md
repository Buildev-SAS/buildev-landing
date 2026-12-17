---
title: 'Atacaron el GitHub de SAP. ¿Actualizas o esperas?'
description: 'Intrusos alteraron código en el GitHub de SAP y, a la vez, explotan un fallo de gravedad máxima en NetWeaver. El dilema de confiar en los parches y qué hacer.'
pubDate: 2026-12-17
image: '/blog/sap-github.png'
sources:
  - title: 'GCN: SAP confirms security incident after reports hackers stole employee tokens to alter GitHub code'
    url: 'https://gcn.com/sap-confirms-security-incident-after-reports/23735/'
  - title: 'Hackread: SAP Investigates Security Incident After Reports of GitHub Code Tampering'
    url: 'https://hackread.com/sap-security-incident-github-code-tampering/'
  - title: 'ERP Today: SAP December 2026 Patch Day and the GitHub Incident'
    url: 'https://erp.today/sap-december-2026-patch-day-github-incident/'
  - title: 'Security Affairs: Attackers exploit max-severity SAP NetWeaver flaw to forge administrator logins'
    url: 'https://securityaffairs.com/205717/uncategorized/attackers-exploit-max-severity-sap-netweaver-flaw-to-forge-administrator-logins.html'
  - title: 'Infobae: Hackers explotan una falla de gravedad máxima en SAP NetWeaver para suplantar a administradores'
    url: 'https://infobae.com/tecno/2026/12/17/hackers-explotan-una-falla-de-gravedad-maxima-en-sap-netweaver-para-suplantar-a-administradores'
  - title: 'TechCrunch: A new kind of cyberattack is targeting coding agents'
    url: 'https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/'
faqs:
  - q: '¿Qué pasó con SAP en diciembre de 2026?'
    a: 'A finales de noviembre, Der Spiegel informó que atacantes usaron tokens robados a empleados de SAP para copiar y alterar código en su GitHub. SAP confirmó un incidente de seguridad y dijo no haber encontrado acceso a datos de negocio de sus clientes. En diciembre, además, la firma Onapsis detectó ataques contra un fallo de gravedad máxima en SAP NetWeaver.'
  - q: '¿Qué es el fallo CVE-2026-120017 de SAP NetWeaver?'
    a: 'Es una vulnerabilidad de gravedad 10 sobre 10 en el inicio de sesión SAML 2.0 de SAP NetWeaver AS ABAP. En ciertas configuraciones, el sistema no verifica la firma de los mensajes de autenticación, y un atacante puede entrar como cualquier usuario, incluso administradores, sin contraseña. SAP lo corrigió el 10 de noviembre de 2026.'
  - q: '¿Debo seguir instalando los parches de SAP después del incidente?'
    a: 'Sí, según los expertos consultados. Ningún parche de diciembre se ha relacionado con el incidente, y aplazarlos deja abiertos fallos que ya se están explotando. Lo recomendable es instalarlos desde los canales oficiales, verificar su integridad y llevar un registro de qué se instaló y cuándo.'
  - q: '¿Cómo saber si mi sistema SAP fue atacado por el fallo de NetWeaver?'
    a: 'Onapsis recomienda buscar ráfagas de peticiones SAML hacia el servicio de inicio de sesión, revisar los inicios de sesión de cuentas privilegiadas como DDIC y SAP*, y buscar usuarios nuevos o cambios de roles y permisos que nadie haya pedido.'
---

Si tu empresa usa SAP, diciembre te puso frente a un dilema incómodo.

A finales de noviembre, la revista alemana Der Spiegel publicó que unos atacantes habían usado **tokens robados a empleados de SAP** para entrar a su GitHub, copiar código y **modificarlo**. SAP confirmó un "incidente de seguridad". Dos semanas después, la firma de seguridad Onapsis avisó que estaban atacando un fallo de **gravedad máxima, 10 sobre 10**, en SAP NetWeaver, que permite entrar como administrador sin contraseña.

La primera noticia invita a desconfiar de lo que viene de SAP. La segunda exige instalar ya lo que viene de SAP. Y muchas empresas están en medio, con el parche descargado y la duda de si confiar en él.

## Lo que pasó en el GitHub de SAP

- **26 de noviembre.** Der Spiegel informa, con base en una nota interna, que atacantes usaron tokens de empleados, una especie de llave que reemplaza la contraseña para trabajar con GitHub, para copiar y alterar código. Sus fuentes sugieren que pudieron usar agentes de IA. SAP no lo ha confirmado.
- **27 de noviembre.** SAP le dice a Reuters que, según su investigación, **no ha encontrado acceso no autorizado a datos de negocio de sus clientes**.
- **Según Handelsblatt**, la empresa restringió el acceso a GitHub, pausó procesos automáticos de desarrollo y cambió sus llaves de firma de software.

Lo que no se sabe: qué repositorios fueron afectados, si el código alterado era interno o de proyectos públicos, desde cuándo estaban dentro y si algún cambio llegó a una versión que recibieron los clientes. Los reportes **no muestran** que eso haya pasado. Pero SAP tampoco ha dicho que no.

## El fallo que ya están explotando

El 10 de noviembre, SAP publicó la corrección de **CVE-2026-120017**. En ciertas configuraciones del inicio de sesión SAML 2.0 de NetWeaver, el sistema no verifica la firma de los mensajes de autenticación. Al atacante le basta con conocer el nombre de un usuario, como las cuentas de administrador DDIC o SAP*, para fabricar una respuesta falsa y **entrar como ese usuario, sin contraseña**.

Un mes después del parche, Onapsis detectó los primeros ataques: herramientas automáticas que revisan si el sistema es SAP, descargan su configuración y envían respuestas falsas en ráfaga intentando entrar como administrador. No hay un exploit público; los atacantes **construyeron sus propias herramientas**. Según SecurityWeek, Onapsis no observó inicios de sesión exitosos, pero la puerta está abierta en cualquier sistema sin parche que exponga ese servicio a internet, algo común en empresas que dan acceso a SAP Fiori a empleados, socios o proveedores.

## Nuestra lectura

### 1. Tercera vez en un mes: el GitHub de los proveedores es el nuevo blanco

Hace dos semanas escribimos sobre [el ataque a 1Password](/blog/1password-hackeo-github/), que empezó con la cuenta de GitHub de un empleado. Ahora es SAP, con tokens de empleados. Y esta misma semana, la firma Air Security describió un gusano, "AI-Hulud", que se esconde en los archivos de configuración de los agentes de IA y ya infectó **385 repositorios** de 50 cuentas.

No es casualidad. Los atacantes entendieron algo que muchas empresas todavía no: entrar al lugar donde se fabrica el software es más rentable que atacar a cada cliente por separado. Si alteras el código en la fuente, el proveedor lo distribuye por ti.

### 2. El dilema es falso: el riesgo de no actualizar es real; el otro, hipotético

Es comprensible querer esperar a que SAP aclare todo antes de instalar algo. Pero hay que comparar los dos riesgos con honestidad. Que un parche de diciembre esté alterado es, hoy, una posibilidad sin evidencia: ningún analista ni SAP ha relacionado esos parches con el incidente. Que un sistema sin parchear sea atacado ya no es una posibilidad: **está pasando**.

Joris van de Vis, de la firma SecurityBridge, lo dijo mejor que nadie: aplazar los parches por un riesgo no confirmado crearía uno real. La respuesta correcta no es dejar de actualizar. Es **actualizar verificando**.

### 3. Un mes es todo lo que tienes

El fallo de NetWeaver se corrigió el 10 de noviembre y se empezó a explotar en la segunda semana de diciembre. Muchas empresas tienen ciclos de actualización de SAP de un trimestre o más, con razón: es el sistema que mueve la facturación, la nómina y el inventario, y nadie quiere tocarlo.

Pero los atacantes ya no esperan a que exista un exploit público; lo construyen en semanas. **Un ciclo de parches de tres meses hoy es una ventana de dos meses abierta.** Las empresas necesitan una vía rápida para los parches críticos, probada y lista antes de que haga falta.

### 4. Confía en el proveedor, pero sabe qué instalaste

El incidente de SAP deja una pregunta que pocas empresas pueden responder: **¿qué versión exacta de cada componente de SAP tienes instalada, de dónde vino y cuándo llegó?** Si mañana SAP anuncia que una versión estuvo comprometida, la empresa que lleva ese registro sabrá en una hora si le afecta. La que no, tendrá que adivinar.

## Qué hacer esta semana

### Si tu empresa usa SAP

1. **Instala el parche de CVE-2026-120017** (nota de SAP 3849308) si no lo has hecho. Es la prioridad.
2. **Si no usas inicio de sesión SAML 2.0**, no expongas esos servicios a internet.
3. **Revisa los inicios de sesión de las cuentas DDIC, SAP\* y demás administradores**, y busca usuarios nuevos o cambios de roles que nadie haya pedido.
4. **Instala los parches de diciembre** solo desde los canales oficiales de SAP y verifica su integridad antes de desplegarlos.
5. **Lleva un registro de lo instalado**: versión, fecha, origen y quién lo aprobó.
6. **Acuerda con tu equipo o tu proveedor un procedimiento para parches críticos** que se pueda aplicar en días, no en meses.

### Si construyes o integras software

- **Trata los tokens de GitHub como llaves de producción**: de corta duración, con permisos mínimos y revocables en minutos.
- **Fija las versiones de tus dependencias** y revisa los cambios antes de actualizarlas.
- **Revisa los archivos de configuración de tus agentes de IA** (`CLAUDE.md`, `AGENTS.md` y similares) igual que revisas el código: se ejecutan cada vez que el agente arranca.
- **Firma lo que distribuyes y verifica lo que recibes.** Si tu software se instala en sistemas de clientes, ellos deberían poder comprobar que viene de ti y no fue alterado.

## Nuestra posición

El ataque a SAP no es una razón para desconfiar de SAP más que de cualquier otro proveedor. Es una razón para dejar de confiar a ciegas en cualquiera. Todos los fabricantes de software, grandes y pequeños, nosotros incluidos, son hoy un blanco por el valor de lo que distribuyen.

La salida no es dejar de actualizar ni dejar de usar herramientas de terceros. Es saber qué tienes instalado, poder verificar de dónde viene y ser capaz de actualizar rápido cuando hace falta. Esas tres capacidades no dependen de SAP. Dependen de cada empresa.
