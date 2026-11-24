---
title: 'La IA ya puede aprobar tu código. ¿Quién aprueba a la IA?'
description: 'Anthropic lanzó agentes que revisan, corrigen y aprueban cambios, y un botón de "no volver a preguntar" dejó miles de claves en GitHub. Qué aprender de ambos.'
pubDate: 2026-11-24
image: '/blog/ia-aprueba-codigo.png'
sources:
  - title: 'TechCrunch: Anthropic launches Claude Ship, letting AI agents review, fix, and approve code changes'
    url: 'https://techcrunch.com/2026/11/23/anthropic-launches-claude-ship-letting-ai-agents-review-fix-and-approve-code-changes/'
  - title: 'InfoWorld: Anthropic launches Claude Ship, extending AI-assisted development to pull request approvals'
    url: 'https://www.infoworld.com/article/4252505/anthropic-launches-claude-ship-extending-ai-assisted-development-to-pull-request-approvals.html'
  - title: 'CSO Online: Claude Code’s ‘don’t ask again’ button has a secrets-spilling problem'
    url: 'https://www.csoonline.com/article/4247336/claude-codes-dont-ask-again-button-has-a-secrets-spilling-problem.html'
  - title: 'iTnews: "Don''t ask again" in Anthropic''s Claude Code leaks developer secrets'
    url: 'https://www.itnews.com.au/news/dont-ask-again-in-anthropics-claude-code-leaks-developer-secrets-630203'
  - title: 'InfoQ: Claude Code Has Been Leaking Secrets through its "Don''t Ask Again" Feature'
    url: 'https://www.infoq.com/news/2026/11/claude-code-leaking-secrets/'
faqs:
  - q: '¿Qué es Claude Ship?'
    a: 'Es un conjunto de agentes de IA que Anthropic lanzó en beta el 23 de noviembre de 2026 para repositorios de GitHub, en sus planes Team y Enterprise. Uno revisa los cambios, otro corrige pruebas fallidas y conflictos, y un tercero puede aprobar cambios según una política que el equipo escribe en el propio repositorio.'
  - q: '¿La IA puede aprobar código sin que lo vea una persona?'
    a: 'Con Claude Ship, sí, para los cambios que la política del equipo permita. El equipo decide qué tipo de cambios puede aprobar la IA y cuáles necesitan siempre la firma de una persona. Anthropic recomienda empezar en modo de solo observación antes de dejar que sus aprobaciones cuenten.'
  - q: '¿Qué pasó con los secretos filtrados por Claude Code?'
    a: 'Al elegir "Sí, y no volver a preguntar" para un comando, Claude Code lo guarda tal cual en el archivo .claude/settings.local.json del proyecto. Si el comando llevaba una contraseña o una clave, la clave queda guardada, y ese archivo terminó publicado en miles de repositorios. GitGuardian encontró 31.088 secretos en 23.276 repositorios públicos, de los cuales 5.343 seguían funcionando.'
  - q: '¿Qué hago si usé Claude Code en mis proyectos?'
    a: 'Busca el archivo .claude/settings.local.json en tus repositorios, en el historial de git y en las imágenes de Docker. Si alguna regla contiene una clave, cámbiala: borrar el archivo no basta, porque sigue en el historial y en las copias. Luego saca el archivo del repositorio, agrégalo al .gitignore y al .dockerignore, y usa variables de entorno en lugar de escribir claves en los comandos.'
---

Esta semana Anthropic lanzó **Claude Ship**, un conjunto de agentes de IA que revisan el código, corrigen lo que falla y, si la política del equipo lo permite, **aprueban los cambios sin que una persona los vea**.

Pocos días antes, investigadores de seguridad habían publicado lo que dejó otra función de la misma empresa: el botón **"Sí, y no volver a preguntar"** de Claude Code. Según GitGuardian, por culpa de ese botón quedaron **31.088 claves y contraseñas expuestas en 23.276 repositorios públicos** de GitHub. Más de 5.000 seguían funcionando cuando las encontraron.

Una noticia trata de máquinas que aprueban. La otra, de personas que aprobaron sin mirar. Juntas cuentan la misma historia: en el desarrollo de software, **la aprobación se está automatizando más rápido de lo que estamos pensando en ella**.

## Qué lanzó Anthropic

Claude Ship llegó en beta el 23 de noviembre para repositorios en GitHub, en los planes Team y Enterprise. Trae tres agentes:

- **Code Review** revisa cada cambio propuesto, con profundidad configurable por repositorio.
- **PR Steward** se encarga de lo que viene después: pruebas que fallan, conflictos entre ramas y comentarios de la revisión. No aprueba ni fusiona.
- **Claude Approvals** aprueba los cambios que cumplen una política que el equipo escribe, en lenguaje natural, dentro del propio repositorio. Por ejemplo: que la IA apruebe cambios en la documentación, pero que el código sensible siempre necesite una persona.

La razón que da Anthropic es directa: en el equipo de Claude Code, la IA ya escribe la mayor parte del código, y querían que todo lo que pasa después de proponer un cambio fuera igual de rápido. La propia empresa recomienda empezar en **modo de solo observación**, en el que la IA opina pero su aprobación no cuenta.

Los analistas fueron prudentes. Nitish Tyagi, de Gartner, dijo que no es una innovación de fondo y que los modelos de IA, al no ser deterministas, **no sirven como único filtro de calidad**. Deepika Giri, de IDC, advirtió que si el modelo que escribe y el que revisa son parecidos, pueden tener **los mismos puntos ciegos**.

## Qué pasó con el botón de "no volver a preguntar"

Claude Code, como otros agentes de programación, pide permiso antes de ejecutar un comando en la máquina del desarrollador. Si respondes "Sí, y no volver a preguntar", guarda ese comando como permitido en un archivo del proyecto, `.claude/settings.local.json`.

El problema: lo guarda **tal cual**. Si el comando llevaba una contraseña de base de datos o una clave de AWS, la clave queda escrita en el archivo. Y aunque la herramienta intenta excluirlo de git, hay casos en los que no lo logra: una carpeta que se vuelve repositorio después, un clon en otra máquina o alguien que lo sube a mano. Docker, además, no respeta el `.gitignore`, así que el archivo también terminó dentro de imágenes publicadas.

Los números de dos firmas de seguridad:

- **GitGuardian**: 31.088 secretos en 23.276 repositorios públicos, 5.343 todavía válidos. Los más comunes, accesos directos a bases de datos. Un mismo token de Cloudflare apareció en 559 versiones de imágenes de Docker.
- **Apiiro**: entre los archivos con secretos reales había 379 contraseñas de bases de datos, 43 accesos SSH a servidores públicos y 23 claves de AWS. Entre lo expuesto, la contraseña de la base de datos de una aplicación de historias clínicas. Y un dato incómodo: a dos de los escáneres de secretos más usados **se les escapó casi uno de cada cinco** de esos archivos, porque las claves estaban escondidas dentro de comandos.

Boris Cherny, que dirige Claude Code, reconoció que la herramienta no ha limpiado secretos y dijo que están estudiando cómo prevenirlo.

## Nuestra lectura

### 1. El "no volver a preguntar" es la misma idea que el aprobador automático

Es fácil leer estas dos noticias como opuestas: una IA que aprueba sola contra una persona que aprueba a ciegas. Son lo mismo. Las dos responden a la misma presión: **las confirmaciones molestan y frenan**. Cuando un agente pide permiso cuarenta veces por hora, la persona deja de leer y da "sí" a todo. El permiso sigue existiendo, pero ya no protege nada.

Lo que pasó con el botón no es un fallo de la IA. Es lo que pasa cuando una aprobación se convierte en un trámite.

### 2. La aprobación humana ya estaba rota antes de la IA

Seamos honestos: en muchos equipos, la revisión de código ya era un "se ve bien, aprobado" sin abrir los archivos. Un cambio de 2.000 líneas a las seis de la tarde no lo revisa nadie con cuidado. La IA no inventó la aprobación de trámite; la está dejando en evidencia, porque ahora produce más cambios de los que cualquier equipo puede leer.

Por eso el debate de "¿debe una IA aprobar código?" está mal planteado. La pregunta útil es **qué cambios necesitan de verdad a una persona**, y asegurarse de que esa persona los mire con calma.

### 3. Lo valioso no es el agente. Es la política

De todo lo que trae Claude Ship, lo más interesante no es la IA: es que obliga a escribir, en un archivo, **qué puede aprobarse solo y qué no**. La mayoría de los equipos nunca ha hecho ese ejercicio. Las reglas viven en la cabeza del líder técnico.

Escribir esa política es útil incluso si nunca usas un aprobador automático. Te obliga a decidir qué partes de tu sistema son sensibles: pagos, permisos, datos personales, infraestructura. Y eso cambia cómo revisas todo lo demás.

### 4. El agente necesita los mismos controles que cualquier otro integrante

Un agente que escribe código, ejecuta comandos y aprueba cambios tiene, en la práctica, acceso de desarrollador. Le damos permisos que no le daríamos a un practicante en su primer día. Las reglas que valen para las personas valen para él: **acceso solo a lo que necesita, claves fuera del código, controles de seguridad que no dependan del propio agente** y un registro de lo que hizo.

## Qué hacer esta semana

### Si usas agentes de IA para programar

1. **Busca `.claude/settings.local.json`** (y los archivos de configuración de cualquier otro agente) en tus repositorios, en el historial de git y en tus imágenes de Docker.
2. **Si encuentras una clave, cámbiala.** Borrar el archivo no basta: sigue en el historial, en los forks y en las imágenes publicadas.
3. **Agrega esos archivos al `.gitignore` y al `.dockerignore`** de cada proyecto, no solo al global de tu máquina.
4. **Nunca escribas claves dentro de un comando.** Usa variables de entorno o un gestor de secretos.
5. **Aprueba patrones, no comandos completos**, y revisa de vez en cuando qué le has permitido al agente.

### Si lideras un equipo de desarrollo

- **Escribe la política de aprobación**, aunque la apliquen personas: qué cambios pueden pasar con una revisión ligera y cuáles necesitan a alguien con experiencia.
- **Si pruebas un aprobador automático, empieza en modo de observación** y compara durante unas semanas lo que la IA aprobaría con lo que aprobó tu equipo.
- **Mantén pruebas automáticas y escaneo de seguridad independientes del agente.** Quien escribe el código no debería ser el único que lo revisa, sea persona o máquina.
- **Mide lo que importa**: errores en producción y cambios revertidos. Como dijo Deepika Giri, de IDC, si la velocidad sube y esos números también, eso es deuda técnica, no productividad.

## Nuestra posición

En BUILDEV usamos agentes de IA todos los días y no creemos que la solución sea prohibir que aprueben. Para muchos cambios rutinarios, una IA con una buena política revisa con más constancia que una persona cansada un viernes por la tarde.

Pero automatizar la aprobación no es automatizar la responsabilidad. Cada cambio que llega a producción tiene que tener un dueño que pueda explicar por qué entró. La IA puede ayudar a decidir. **Lo que no se puede delegar es decidir qué merece atención humana.** Y esa decisión, hoy, la mayoría de los equipos todavía no la ha tomado.
