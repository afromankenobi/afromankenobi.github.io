---
layout: post
title: "Por culpa de un token en la URL terminé escribiendo un adapter de SAP"
tags:
  - sap
  - sap-integration-suite
  - java
  - http
---

Me tocó integrar una API que exigía mandar el token en el query string. Ojalá quien diseñó ese contrato hubiera pasado un turno en soporte. ¿Qué es lo primero que le pides a alguien cuando falla una llamada HTTP? Yo le pido la URL. En este caso, con ese gesto tan inocente ya le habría pedido también la credencial. Antes de que eso pasara, quise ver qué guardaba SAP Integration Suite cuando la llamada salía mal.

En DEV puse un valor de mentira en el parámetro `token`, provoqué un error en la llamada de prueba y abrí el monitor. HTTP 500. En el *Message Processing Log* (MPL), la propiedad `RealDestinationUrl` contenía la URL de salida con mi marcador completo. El nivel de log era **Info**. Ni siquiera tuve que activar Trace.

Si la API fuera mía y usara un bearer token, lo recibiría en el header `Authorization`. Para los access tokens de OAuth, la recomendación vigente va más lejos y descarta pasarlos en la query. Lamentablemente, leerle el RFC a un servidor ajeno no hace que empiece a aceptar headers. A mí me tocaba escribir el cliente. [RFC 9700, sección 4.3.2](https://datatracker.ietf.org/doc/html/rfc9700#section-4.3.2)

## El secreto sí estaba bien guardado

La credencial vivía en el almacén seguro de SAP. El flujo podía obtenerla en tiempo de ejecución sin que hubiera que pegarla en un script. Ya había hecho algo parecido con un token de GitHub Packages y el Keychain de macOS. Lo que me faltó mirar esta vez fue el paso siguiente. Apenas armaba la petición, la URL entera pasaba a ser tan sensible como el token. [Cómo guardo los tokens de npm en el Keychain]({% post_url 2023-08-30-secure-npmrc %})

La primera solución fue un adapter receptor hecho para esa integración. La consulta funcionó y el marcador desapareció del log. ¿Iba a escribir otro adapter cada vez que a alguien se le ocurriera llamar a su credencial `api_key` en vez de `token`? Además, un documento de identidad puede venir en el JSON de un POST sin haber pasado jamás por un almacén de secretos. Para quien está mirando el log, da lo mismo de dónde salió.

Ahí me acordé de Rails. Ya en la guía de Rails 3 se podía agregar `:password` a `config.filter_parameters`. El usuario seguía pudiendo iniciar sesión y en el log aparecía `[FILTERED]`. Yo quería poder escribir una lista así en el canal de SAP y olvidarme del asunto. [Filtrado de logs en la guía de seguridad de Rails](https://edgeguides.rubyonrails.org/security.html#log-filtering)

## Estuve a punto de escribir una regex

Mi primera idea para generalizarlo fue recorrer el log línea por línea y buscar algo como `token=` o `authorization:`. La query que elegí para la demo muestra por qué descarté la idea.

```text
case=dev-demo&token=demo-query-a&%74oken=demo-query-b
```

Ese `%74` es una `t`. Una vez decodificado el nombre, el parámetro aparece dos veces. Un reemplazo que busque literalmente `token=` tapa el primero y deja el segundo a la vista. Y todavía falta el JSON, donde un nombre de campo puede venir escapado y su valor puede ser un objeto entero.

En **RedactingHttp** dejé dos listas configurables por canal. En `hiddenQueryFields` puedo poner `token` y en `hiddenJsonFields`, por ejemplo, `dni,email`. Da igual si el DNI viene dentro de un objeto o si el JSON es un arreglo de personas. El adapter decodifica el nombre de cada parámetro para decidir si debe ocultarlo. Para el body recorre la estructura del JSON.

Cuando activo el log de detalle, que viene apagado por defecto, esas reglas se aplican a la copia que va al log. El cliente HTTP envía la query original y los bytes del body. Si el JSON llega mal formado, en el diagnóstico queda `[OMITTED]`. Mostrar el body completo justo cuando falla el parser habría sido una manera bastante creativa de volver al problema original.

## El servidor respondió 200 y todavía me faltaba media prueba

Agregué una rama de diagnóstico al flujo que ya usábamos en DEV. Un POST autenticado disparaba un PUT con datos ficticios a un servidor de eco bajo nuestro control. El servidor devolvía la query cruda y el body tal como le habían llegado. Así podía comprobar incluso si el cliente había cambiado ese `%74` por una `t` en el camino.

La primera vuelta devolvió el eco exacto. Abrí ese mismo mensaje en el monitor de SAP para compararlo con el log del adapter y la pestaña de adjuntos estaba gris. Tenía evidencia de que la petición llegaba bien. De lo que iba a ver la persona de soporte, todavía nada.

En la siguiente versión, el adapter dejó las dos líneas que ya había filtrado en propiedades internas del mensaje. Un paso Groovy después del PUT las guardó como adjuntos del MPL y limpió esas propiedades. El script nunca necesitó abrir el body del eco para reconstruir el log. Repetí la llamada a nivel Info y esta vez pude descargar ambos archivos. [Cómo adjuntar texto al MPL desde un script en SAP](https://help.sap.com/docs/cloud-integration/sap-cloud-integration/create-mpl-attachments-in-scripts)

Esto es parte de lo que comparé en esa segunda ejecución. Todos los valores son ficticios.

| Campo | El servidor recibió | El adjunto de la solicitud mostró |
| --- | --- | --- |
| Query `case` | `dev-demo` | `dev-demo` |
| Query `token` | `demo-query-a` | `[REDACTED]` |
| Query `%74oken` | `demo-query-b` | `[REDACTED]` |
| JSON `person.active` | `true` | `true` |

El identificador ficticio que iba dentro de `person` también llegó intacto al servidor y quedó enmascarado en el adjunto. El adjunto de respuesta decía, entero, `HTTP response method=PUT status=200`. Volví a ejecutar la consulta habitual del flujo y obtuve el mismo resultado que antes del cambio.

Dejé el adapter, el iFlow de ejemplo, el servidor de eco y los tests en GitHub. Para probarlo en tu tenant, usa el iFlow, el servidor y el verificador de la misma versión. Guarda el eco como `echo.json` y descarga `RedactingHttp.request` y `RedactingHttp.response` **del mismo mensaje**. Desde la raíz del repo, con Python 3, puedes repetir la comparación. [RedactingHttp y la guía de la demo](https://github.com/afromankenobi/redacting-http/tree/main/examples/dev)

```sh
python3 examples/dev/verify_demo.py echo.json RedactingHttp.request RedactingHttp.response
```

El verificador falla tanto si un valor ficticio se cuela en el log como si al servidor le llega un impecable `[REDACTED]` en el lugar donde esperaba el dato. Ese segundo caso también merecía un test.

Sigo prefiriendo que me dejen mandar la credencial en un header. El servidor sigue recibiendo la URL completa. Un proxy que termina la conexión HTTPS puede registrarla, y SAP Trace puede capturar el mensaje en otros pasos del flujo. Al menos en el log que escribo yo puedo decidir qué queda. Y al próximo que me pregunte «¿mandaste el token dos veces?» le puedo mostrar las dos apariciones. Me gusta bastante más ese final que andar rotando una credencial porque alguien pidió la URL en un ticket.
