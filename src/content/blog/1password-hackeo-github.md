---
title: 'Todos miraban el cifrado. A 1Password le entraron por GitHub'
description: 'Mientras internet temía que la IA rompiera el cifrado, a 1Password la atacaron con la cuenta de GitHub de un empleado. Qué enseña sobre dónde está el riesgo real.'
pubDate: 2026-12-01
image: '/blog/1password-github.png'
sources:
  - title: 'Help Net Security: 1Password breached through hijacked employee GitHub account, customer names and emails stolen'
    url: 'https://www.helpnetsecurity.com/2026/11/26/1password-breach-github-customer-records/'
  - title: 'MacRumors: 1Password Security Breach, What Was Accessed and What Wasn''t'
    url: 'https://www.macrumors.com/2026/11/25/1password-security-breach/'
  - title: 'The Next Web: Anthropic’s cryptography result is real but theoretical, cryptographers say'
    url: 'https://thenextweb.com/news/anthropic-cryptography-result-theoretical-not-rsa'
  - title: 'Decrypt: Anthropic’s Rumored Crypto Breakthrough Is Real, But Bitcoin Is Safe, Cryptographer Says'
    url: 'https://decrypt.co/384254/anthropic-crypto-breakthrough-real-bitcoin-safe-cryptography'
faqs:
  - q: '¿Qué pasó con 1Password en noviembre de 2026?'
    a: 'El 25 de noviembre de 2026, 1Password informó que un atacante tomó el control de la cuenta corporativa de GitHub de un empleado. Con ella vio código fuente y subió código malicioso a servicios internos, que descargaron datos administrativos de parte de sus clientes. La empresa empezó a investigar el 19 de noviembre.'
  - q: '¿Se filtraron las contraseñas guardadas en 1Password?'
    a: 'No, según la empresa. El atacante no tuvo acceso a las bóvedas, a las contraseñas guardadas ni a las claves que las protegen. Se llevó nombres, correos de inicio de sesión, identificadores de cuenta, claves públicas y algunos tokens de invitación y recuperación, que por sí solos no permiten entrar a una cuenta.'
  - q: '¿Tengo que hacer algo si uso 1Password?'
    a: '1Password dice que no hace falta cambiar nada en las cuentas. Lo que sí conviene es desconfiar de correos, mensajes o llamadas inesperadas sobre 1Password, porque los datos robados sirven para phishing. La empresa nunca pide la contraseña maestra ni la Secret Key por mensaje.'
  - q: '¿La IA rompió el cifrado de internet?'
    a: 'No. A finales de noviembre de 2026 circularon rumores de que Anthropic había roto la criptografía. Según los criptógrafos que lo comentaron, el resultado es real pero teórico: no afecta a RSA, ni a Bitcoin, ni al cifrado que se usa hoy.'
---

El último fin de semana de noviembre, internet entró en pánico por un rumor: la IA habría roto la criptografía que protege bancos, contraseñas y criptomonedas. Hasta Elon Musk dijo que había "escuchado" algo. Veintiún criptógrafos de MIT, Stanford e IBM armaron en días un grupo para coordinar cómo responder a una posible ruptura.

El lunes llegó la calma. Según los criptógrafos que lo conocían, el resultado, atribuido a un trabajo hecho con Claude, la IA de Anthropic, es real e importante, pero **teórico**. No toca RSA ni Bitcoin, ni el cifrado que usamos hoy. "El cielo de la criptografía no se está cayendo", resumió el criptógrafo Adam Back.

Mientras tanto, pocos días antes, había pasado algo mucho menos espectacular y mucho más útil de entender. **1Password**, uno de los gestores de contraseñas más usados del mundo, informó que lo habían atacado. Nadie rompió su cifrado. **Al atacante le bastó la cuenta de GitHub de un empleado.**

## Qué le pasó a 1Password

- **19 de noviembre.** 1Password empieza a investigar señales de que alguien entró a la cuenta corporativa de GitHub de un empleado. La empresa no ha explicado cómo la consiguió el atacante.
- **Con esa cuenta**, el atacante vio código fuente de repositorios privados, llegó al sistema que compila y despliega el software (CI/CD), donde se guardan secretos de la infraestructura, y **subió código malicioso a servicios internos**. Ese código descargó datos administrativos de parte de los clientes.
- **25 de noviembre.** 1Password lo hace público.

Lo que se llevó: nombres, correos de inicio de sesión, identificadores de cuenta, fechas de creación y de último acceso, claves públicas, parámetros del protocolo de inicio de sesión y algunos tokens de invitación y recuperación de cuenta. La empresa no ha dicho a cuántos clientes afecta.

Lo que **no** se llevó, según 1Password: las bóvedas, las contraseñas guardadas, las claves que las protegen y las Secret Keys. Los tokens robados, por sí solos, no permiten entrar a una cuenta: hace falta además un código que llega por correo. Por si acaso, la empresa alargó ese código de **6 dígitos a 10 caracteres** y dice no haber encontrado ninguna cuenta tomada.

## Nuestra lectura

### 1. Los atacantes no rompen la criptografía. Inician sesión

El contraste de esta semana lo dice todo. Hizo falta un resultado matemático de primer nivel, y una IA, para siquiera rozar la criptografía moderna, y aun así no sirve para atacar nada que esté en uso. A 1Password le bastó con que alguien tuviera la sesión correcta.

Casi todos los grandes incidentes funcionan así. No entran rompiendo la puerta blindada: entran con una llave que alguien perdió. Una contraseña reutilizada, un token olvidado, una sesión robada, un empleado engañado. Es menos cinematográfico que una IA descifrando todo, pero es donde está el riesgo real de tu empresa.

### 2. La cuenta de un desarrollador es una llave de producción

Lo más grave de este caso no son los datos que se perdieron. Es la cadena: **una cuenta de GitHub permitió subir código que terminó ejecutándose en servicios internos**. Eso quiere decir que, al menos en esa ruta, un solo usuario podía llevar código hasta donde había datos de clientes.

En la mayoría de las empresas pasa lo mismo, y nadie lo trata con la seriedad que merece. La cuenta de GitHub de un desarrollador se protege menos que la cuenta del banco de la empresa, cuando a veces abre más puertas.

### 3. El pipeline es la caja fuerte que nadie vigila

El sistema que compila y despliega el código guarda las llaves de todo: la nube, las bases de datos, los servicios de pago. 1Password tuvo que cambiar todos esos secretos después del ataque.

La semana pasada escribimos sobre [las miles de claves que los agentes de IA dejaron expuestas en GitHub](/blog/la-ia-ya-aprueba-tu-codigo/). Esta semana, el mismo lugar aparece como puerta de entrada. GitHub y el pipeline ya no son herramientas de desarrollo: son **infraestructura crítica**, y hay que protegerlos como tal.

### 4. El diseño que funcionó: no guardar lo que no necesitas

Hay que reconocerle algo a 1Password. Su sistema está diseñado para que la empresa **nunca tenga las contraseñas de sus clientes** ni las llaves para abrirlas. Por eso, aunque el atacante llegó hasta sus servidores, no había bóvedas que robar.

Es la mejor lección técnica de la semana. El dato más seguro es el que nunca guardaste. Si tu sistema no necesita la tarjeta completa, el documento o la contraseña en claro, no los guardes. El día que te ataquen, y en algún momento pasará, lo que no está no se puede filtrar.

## Qué hacer esta semana

### Si diriges una empresa

1. **Pregunta quién puede llevar código a producción** y cuántas personas tienen que aprobarlo. Si la respuesta es "uno solo", ahí tienes un riesgo.
2. **Exige llaves físicas o passkeys** para entrar a GitHub, la nube y el correo de quienes tienen acceso a producción. Los códigos por SMS ya no bastan.
3. **Revisa los accesos de quienes ya no están** en la empresa o en el proyecto, incluidos proveedores externos.
4. **Si usas 1Password**, no hace falta cambiar nada, pero avísale a tu equipo que no responda correos ni llamadas inesperadas sobre el gestor de contraseñas.

### Si construyes software

- **Ningún cambio debería llegar a producción con una sola cuenta.** Protege la rama principal y exige revisión de otra persona.
- **Usa tokens de corta duración** y con permisos mínimos, y nunca credenciales permanentes en el pipeline.
- **Separa los secretos por entorno** y cámbialos con regularidad, no solo después de un incidente.
- **Activa alertas sobre comportamientos raros**: un push a una hora inusual, desde un país nuevo o a un repositorio que esa persona nunca toca.
- **Guarda lo mínimo.** Antes de crear un campo en la base de datos, pregúntate si de verdad lo necesitas.

## Nuestra posición

Es tentador preocuparse por los riesgos espectaculares: la IA que rompe el cifrado, el ataque de un gobierno, la computadora cuántica. Son temas reales y vale la pena seguirlos. Pero no son los que van a tumbar a tu empresa este año.

Lo que sí puede hacerlo es mucho más aburrido: una cuenta sin la protección adecuada, un pipeline con demasiados permisos, un dato guardado que nunca hizo falta. La buena noticia es que eso se puede arreglar con disciplina. No necesitas resolver la criptografía del futuro para estar mucho más seguro mañana.
