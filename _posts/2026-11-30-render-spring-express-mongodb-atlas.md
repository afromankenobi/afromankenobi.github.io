---
layout: post
title: "El build pasó, pero Express todavía no escuchaba en Render"
date: 2026-11-30 22:00:00 -0300
tags: [express, spring, mongodb, docker, render]
mermaid: true
---

El primer despliegue de mi API de películas llegó hasta `npm install` sin problemas. Render ejecutó `node server.js` y el proceso terminó con `MongoServerSelectionError`. El siguiente despliegue, con el mismo commit, terminó sirviendo *Matrix* y *Una mente brillante*. Entre los dos registré en MongoDB Atlas los rangos de salida de Render para Frankfurt.

Estaba llevando a Render dos proyectos que ya había probado desde Emacs. En uno guardo artistas y discos con Spring. En el otro guardo películas y actores con Express. El taller pedía desplegar Discográfica en Virginia y Cine en Frankfurt. Esa separación geográfica terminó importando más que la diferencia entre Java y JavaScript. [La API de discografías]({% post_url 2026-11-09-discografia-api-emacs %}) · [La API de películas]({% post_url 2026-11-23-cine-api-express-mongodb-emacs %})

## Lo que cada servicio tiene que arrancar

En Discográfica, Gradle decide cómo se llama el archivo que voy a ejecutar. El proyecto se llama `discografia`, la versión en `build.gradle` es `1` y la tarea `bootWar` deja `build/libs/discografia-1.war`. Ese nombre tiene que coincidir con el que copia Docker. Este es el Dockerfile que desplegué.

```dockerfile
FROM gradle:8.8-jdk21 AS build
WORKDIR /app
COPY build.gradle settings.gradle ./
COPY src ./src
RUN gradle --no-daemon bootWar

FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/build/libs/discografia-1.war app.war
ENTRYPOINT ["java", "-jar", "app.war"]
```

El segundo `FROM` empieza una imagen limpia. La instrucción `COPY --from=build` es el punto donde el WAR cruza de una etapa a la otra. Así puedo compilar con el JDK 21 y dejar solo el runtime de Java y la aplicación en la imagen final. [Dockerfile de Discográfica](https://github.com/afromankenobi/iplacex-discografica-api-jorge_vargas/blob/main/Dockerfile) · [Compilaciones en varias etapas de Docker](https://docs.docker.com/build/building/multi-stage/)

En Cine usé el entorno Node de Render. Dejé `npm install` como comando de build y `node server.js` como comando de inicio. También quité `--watch` del script `start`. Me servía en el Mac para recargar al editar un archivo. En Render, una versión nueva entra por un despliegue desde Git. Los dos servicios toman de `PORT` el puerto donde deben escuchar. [Configuración y código de Cine](https://github.com/afromankenobi/iplacex-cine-api-jorge_vargas)

## Por qué fui a buscar el error antes del puerto

Cuando apareció el error, ya sabía que Node había encontrado el punto de entrada. La pista estaba en el orden que le di al arranque de Express. En `server.js`, el programa espera a que termine `connect()` antes de llamar a `app.listen()`. Y dentro de `connect()` hago dos operaciones.

```js
await client.connect();
await client.db('admin').command({ ping: 1 });
```

Si la conexión falla, el bloque `catch` registra el nombre del error, cierra el cliente y termina el proceso. Por eso, en este proyecto, buscar primero un problema con el número de puerto me habría llevado al lugar equivocado. Este es el recorrido de un arranque que llega a recibir peticiones. [Arranque de Express](https://github.com/afromankenobi/iplacex-cine-api-jorge_vargas/blob/main/server.js)

<pre class="mermaid">
flowchart TD
  start["Render ejecuta node server.js"] --> connect["Conectar a MongoDB Atlas"]
  connect --> ping["Enviar ping"]
  ping --> listen["Abrir el puerto de Express"]
  listen --> get["Atender GET /api/peliculas"]
</pre>

## Vista desde Atlas, la conexión sale de Frankfurt

Yo entro a la API con una URL pública de Render. Cuando esa API consulta una película, abre una segunda conexión y Atlas ve una dirección de salida de Render. Autorizar la IP de mi Mac me servía mientras corría Node en el Mac. Ahora necesitaba las redes del servicio que corría Node en Frankfurt.

Abrí el servicio de Cine en Render y fui a **Connect → Outbound**. Copié los dos rangos completos al proyecto de Atlas que contiene la base de Cine, en **Database & Network Access → IP Access List**. Conservé el prefijo `/24` de cada entrada. Render puede salir por distintas direcciones dentro de un rango y comparte esas redes entre servicios de la misma región. Para Discográfica repetí la consulta desde su propio servicio en Virginia y registré sus rangos en el proyecto de Atlas correspondiente. La aplicación siguió usando la credencial guardada en `MONGODB_URI`. [Direcciones de salida de Render](https://render.com/docs/outbound-ip-addresses) · [Conexión de Render con Atlas](https://render.com/docs/connect-to-mongodb-atlas)

`MongoServerSelectionError` por sí solo no identifica qué falló en la conexión. Lo que pude comprobar en este caso fue que Atlas mostraba activas las dos entradas de Frankfurt. Pedí a Render que desplegara de nuevo el mismo commit y esta vez Express llegó a escuchar peticiones.

En GitHub dejé un detalle para quien quiera repetirlo. El `.env.example` de cada servicio lleva el host de su clúster y la base que le corresponde. Al copiarlo a `.env` reemplazo solo el usuario y la clave de ejemplo. Para desplegarlo guardo el valor completo en Render. [Ejemplo de Discográfica](https://github.com/afromankenobi/iplacex-discografica-api-jorge_vargas/blob/main/.env.example) · [Ejemplo de Cine](https://github.com/afromankenobi/iplacex-cine-api-jorge_vargas/blob/main/.env.example)

## La prueba que me interesaba hacer

Cine tiene un `GET /` de bienvenida. Para cerrar el despliegue preferí pedir la lista de películas, porque así también ejercito la consulta a la colección. Desde el Mac ejecuté estas dos lecturas contra los servicios publicados.

```sh
curl -i https://iplacex-cine-api-jorge-vargas.onrender.com/api/peliculas
curl -i https://iplacex-discografica-api-jorge-vargas.onrender.com/api/artistas
```

Las dos devolvieron HTTP 200 y JSON. En Cine aparecieron *Matrix* (1999) y *Una mente brillante* (2001). En Discográfica volvió «Banda de prueba Emacs», un registro cuyo nombre delata desde dónde probé la API la primera vez.

[![Chrome muestra Matrix y Una mente brillante en la respuesta JSON del servicio de Cine.]({{ '/assets/images/render-atlas/cine.png' | relative_url }})]({{ '/assets/images/render-atlas/cine.png' | relative_url }})

Para comprobar de dónde venían los datos, también consulté directamente las colecciones en Atlas. El identificador, el nombre y el año coincidieron en los tres registros. Me quedo con esa última prueba porque atraviesa todo lo que acababa de mover. Para ver *Matrix* de nuevo, Render tuvo que arrancar mi proceso y ese proceso tuvo que llegar hasta la colección de películas en Atlas.
