---
title: "Correo profesional con tu dominio: opciones y errores típicos"
seoTitle: "Correo con dominio propio: opciones y errores"
description: "Por qué un hola@tuempresa.es transmite más que un Gmail, qué diferencia hay entre un buzón y un reenvío, y qué hay que configurar."
pubDate: 2026-12-10
keyword: "correo con dominio propio"
tags: ["Diseño web", "Guía"]
tone: "deep"
emoji: "✉️"
read: "7 min"
cover: "/img/blog-web.webp"
faqs:
  - q: "¿Hace falta un correo con dominio propio si ya tengo Gmail?"
    a: "No es obligatorio, pero no es lo mismo. Un hola@tuempresa.es usa el mismo nombre que tu web y da otra imagen que un Gmail o un Hotmail personal. Además, para enviar a cuentas de Gmail, Google pide desde febrero de 2024 que el dominio de envío tenga autenticación (SPF o DKIM). Con una cuenta @gmail.com eso lo resuelve Google; con tu dominio, hay que configurarlo."
  - q: "¿Qué diferencia hay entre un buzón y un reenvío?"
    a: "Un buzón es una bandeja de verdad en hola@tuempresa.es: entras, lees y respondes desde esa dirección. Un reenvío solo manda lo que llega a esa dirección hacia tu Gmail u otro correo personal. Es más cómodo, pero Google advierte que los mensajes reenviados a menudo no superan la autenticación SPF, y Microsoft dice que el SPF deja de funcionar en un reenvío del lado del servidor. Si además contestas desde Gmail, el otro suele ver tu cuenta personal, no la profesional."
  - q: "¿Qué son SPF, DKIM y DMARC?"
    a: "Tres registros que se añaden al dominio y que los servidores de correo comprueban al recibirte. SPF lista qué servidores pueden enviar en tu nombre; DKIM firma el mensaje para comprobar que no se ha alterado; DMARC indica qué hacer si esas comprobaciones fallan y puede enviarte informes. Google recomienda configurar los tres. Sin ellos, el mensaje tiene más probabilidades de acabar en spam o de ser rechazado: no hay una garantía de que, con ellos, entre siempre en la bandeja de entrada."
  - q: "¿Tú configuras el correo? ¿Cuánto cuesta?"
    a: "Sí: lo dejo configurado como un servicio aparte, no va incluido en los planes de la web. El precio depende de cuántas cuentas necesites y de dónde vaya el correo; te lo digo cerrado antes de empezar."
  - q: "Si el correo está en el mismo sitio que la web, ¿qué pasa si cambio de proveedor?"
    a: "Que el correo también se mueve, o se queda a medias si no se planifica. Conviene saber de antemano dónde vive el buzón y quién tiene el acceso. Y, antes que eso, que el dominio esté a tu nombre: de la propiedad del dominio, el alojamiento y los accesos hablo en el post sobre de quién es tu web cuando la pagas."
---

Cuando entrego una web a un autónomo o a una pyme de Cantabria, casi siempre se repite la misma escena: el sitio se ve bien, el dominio ya está listo y el correo de contacto sigue siendo algo como `juangarcia.logopeda@gmail.com`. El contraste se nota el día que mandas un presupuesto. La otra persona ve una web profesional y, abajo, una cuenta personal.

Un **correo con dominio propio** es, simplemente, una dirección que usa tu `.es` o tu `.com`: `hola@tuempresa.es` en lugar de un Gmail, un Hotmail o un Yahoo. No es lo mismo que ser el titular del dominio. De eso ya hablé en [de quién es tu web cuando la pagas](/blog/de-quien-es-tu-web/). Aquí va lo otro: cómo usar ese dominio para escribir y recibir, qué opciones hay y dónde se suele fallar.

## Por qué importa más de lo que parece

No es un capricho estético. El correo es, para muchos negocios pequeños, el sitio donde se pide un presupuesto, se envía una factura o se confirma una cita. Si ese hilo sale de una cuenta personal, la web y el mensaje no dicen lo mismo.

Tampoco es solo imagen. Desde el 1 de febrero de 2024, [Google pide](https://support.google.com/mail/answer/81126?hl=es) que quien envíe correos a cuentas personales de Gmail (`@gmail.com`) tenga autenticación en el dominio de envío. Con una cuenta `@gmail.com` se ocupa Google. Con `hola@tuempresa.es`, hay que dejarlo configurado en tu dominio. Si no, el mensaje tiene más probabilidades de acabar en spam o de ser rechazado. Eso no significa que, con la autenticación bien puesta, el correo entre siempre en la bandeja de entrada: Google habla de reducir la probabilidad, no de garantizarla.

## Buzón o reenvío: no es lo mismo

Esta es la encrucijada que más se salta.

**Un buzón** es una bandeja de verdad en `hola@tuempresa.es`. Entras (por webmail, por Outlook o desde el móvil), lees y contestas desde esa dirección. El servidor que envía está autorizado a hacerlo en nombre de tu dominio.

**Un reenvío** solo toma lo que llega a `hola@tuempresa.es` y lo manda a tu Gmail personal. Es cómodo: sigues leyéndolo todo en el mismo sitio. El problema es lo que le pasa a la autenticación por el camino. Google, en sus [prácticas para reenviar correos a Gmail](https://support.google.com/mail/answer/175365?hl=es), dice que a menudo los mensajes reenviados no superan el SPF, y por eso recomienda configurar también DKIM. Microsoft lo dice aún más claro: [el SPF deja de funcionar](https://learn.microsoft.com/es-es/defender-office-365/email-authentication-about) cuando el mensaje pasa por un reenvío del lado del servidor, porque el servidor que reenvía no está autorizado a enviar en nombre del dominio original. DKIM sí puede seguir valiendo si nadie altera el mensaje por el camino.

Hay otro efecto, más visible: si contestas desde Gmail, el otro suele ver tu cuenta personal, no la profesional. El `hola@tuempresa.es` se queda en una puerta de entrada.

Un reenvío puede valer como arreglo temporal. No es lo mismo que tener un correo profesional de verdad.

## SPF, DKIM y DMARC, en palabras normales

No hace falta aprenderse las siglas de memoria. Sí hace falta que estén bien puestas si envías desde tu dominio. Son líneas de texto (registros DNS) que se añaden al dominio y que el servidor del destinatario consulta cuando le escribes.

- **SPF** lista los servidores que pueden enviar correo en nombre de tu dominio. Tiene que incluirlos todos: el del buzón y, si los hay, el del formulario de la web, de las reservas o de la newsletter. [Google avisa](https://support.google.com/a/answer/33786?hl=es) de que, si dejas fuera a un remitente, es más probable que sus mensajes se marquen como spam. También dice que la autenticación SPF puede tardar **hasta 48 horas** en empezar a funcionar.
- **DKIM** firma el mensaje. El destinatario puede comprobar que lo ha enviado quien dice ser y que no se ha modificado por el camino.
- **DMARC** indica qué hacer si fallan el SPF y el DKIM: entregarlo, ponerlo en cuarentena o rechazarlo. También puede enviarte informes de lo que se manda (o se finge mandar) con tu dominio. [Google pide](https://support.google.com/a/answer/2466580?hl=es) tener antes SPF, DKIM o ambos, y **esperar 48 horas** después de configurarlos antes de activar DMARC. Si lo enciendes antes, es probable que tus propios mensajes tengan problemas para entregarse.

¿Hace falta los tres si eres un autónomo y no mandas miles de correos al día? Para las cuentas personales de Gmail, Google exige SPF o DKIM a todos los remitentes, y los tres (SPF, DKIM y DMARC) a quien envía más de 5.000 mensajes al día. Aun así, recomienda configurar siempre los tres. En un negocio pequeño de Cantabria, lo habitual no es llegar a ese volumen; lo razonable, de todas formas, es dejarlos puestos desde el principio.

## Errores típicos

Los que más veo no son fallos raros de servidor. Son atajos:

1. **El dominio ya está y sigues enviando desde Gmail.** La web dice una cosa y el correo, otra.
2. **Solo un reenvío, y dar el asunto por cerrado.** Recibes en el Gmail de siempre y, al responder, se ve la cuenta personal. Además, como queda arriba, el reenvío suele romper el SPF.
3. **Un SPF a medias.** Se configura el buzón y se olvida el formulario de la web, las citas o la newsletter. Esos mensajes salen «desde tu dominio» sin estar autorizados.
4. **Activar DMARC demasiado pronto**, antes de que SPF y DKIM estén funcionando. El que acaba bloqueado puedes ser tú.
5. **No saber a nombre de quién está el dominio ni dónde vive el correo.** Si un día cambias de proveedor, te encuentras sin llaves. La titularidad y los accesos los dejo en [de quién es tu web cuando la pagas](/blog/de-quien-es-tu-web/), para no repetirlos aquí.

## Cómo lo dejo yo

No hay un único proveedor «correcto». A veces el buzón va en el mismo alojamiento que la web; a veces se monta con Google Workspace o con Microsoft 365. Lo que importa es que puedas escribir y recibir desde tu dominio, que la autenticación esté puesta y que sepas dónde vive el correo si un día te mudas.

Yo **configuro el correo con tu dominio** y lo cobro como un servicio aparte. No va incluido en los planes de la web (en la [página de precios](/precios/) tienes, como extras opcionales, el dominio y el alojamiento). El precio depende de cuántas cuentas necesites y de dónde vaya el correo; te lo digo cerrado antes de empezar.

Si estás comparando presupuestos, pregunta si el correo se configura de verdad (buzón, accesos y registros) o si solo te dejan un reenvío. En [qué debe incluir un presupuesto de página web](/blog/presupuesto-pagina-web/) tienes las preguntas que conviene hacer antes de firmar, también sobre lo que se paga cada año.

Y si quieres pasar de un Gmail a un `hola@tuempresa.es`, **te lo dejo configurado**. Cuéntame tu caso en [diseño web en Cantabria](/diseno-web-cantabria/) y lo vemos.
