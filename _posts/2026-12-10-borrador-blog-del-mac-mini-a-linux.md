---
layout: post
title: "Del Mac mini a Linux con mi skill para escribir el blog"
tags: [codex, writing-style, jekyll, mac, linux]
---

En mi Mac mini tengo un skill de Codex para esos momentos en que termino de resolver algo y pienso «de aquí sale un post». Se llama `borrador-blog`. Le pido un borrador en el mismo chat donde trabajé y así tengo a mano lo que probé, lo que funcionó y lo que todavía me queda por averiguar. Quería ocuparlo también en Linux y aprovechar el cambio para que el borrador se pareciera un poco más a lo que yo escribiría.

Pegué el `SKILL.md` del Mac en una conversación con Codex y le pedí a `$skill-creator` que lo adaptara y que usara Writing Style. El archivo ya tenía las instrucciones editoriales. La primera que había que cambiar era bastante menos literaria.

## Dónde quedó el blog

Si tengo abierto el repositorio del blog, Codex puede trabajar ahí mismo. La ruta importa cuando estoy en otro proyecto. En el Mac, el skill buscaba el blog en un disco externo. En Linux lo tengo en otra parte, así que tuve que cambiar esa instrucción.

Ahora puedo indicarle qué copia del repositorio quiero usar. Si ya estamos en el blog, trabaja en la copia abierta. La ruta de Linux queda para cuando le pido el post desde otro proyecto. Antes de guardar, lee el archivo `CNAME` y comprueba que diga `jorgevargas.io`. Así puedo terminar una conversación sobre una API y dejar el Markdown en la carpeta de borradores del blog.

## Qué le pedí a Writing Style

El skill del Mac ya leía entradas anteriores para encontrar temas relacionados y ver cómo está armado el sitio. Para incorporar Writing Style había que decirle en qué momento usarlo y qué mirar en un texto mío. Esta frase quedó en el `SKILL.md`.

> Fíjate en cómo Jorge abre una explicación, cuándo pasa de la anécdota al detalle técnico y qué palabras usa al contar una duda o un hallazgo.

Si le doy a Writing Style una entrada como modelo, parte por esa. Si dejo la elección abierta, busca textos míos que se parezcan al encargo por idioma, tema y público. De ahí puede tomar la manera de abrir una explicación o de contar por qué elegí una herramienta. Para decir qué hice y cómo resultó, tiene que volver al chat y a los archivos del proyecto. Si la búsqueda aporta poco, todavía tiene mis palabras en la conversación para trabajar.

## La primera prueba

Codex instaló el skill como parte de mi configuración personal. El validador de `skill-creator` devolvió `Skill is valid!`. Con el archivo en su lugar, quedaba probar el encargo para el que lo quería. Seguí en el mismo chat con este pedido.

> $borrador-blog arma un borrador con esta conversación sobre cómo adapté el skill de mi Mac mini para usarlo acá con Writing Style.

De ese pedido salió esta entrada. Quedó en `_drafts/`, donde puedo leerla con el mismo layout que uso en el blog. Desde la raíz del repositorio puedo levantar el sitio con los borradores incluidos.

```sh
bundle exec jekyll serve --drafts --future
```

Me gusta que la prueba termine ahí, con un archivo que puedo abrir y corregir. Para saber si encontró el repositorio basta con mirar la ruta. Para saber si una frase suena a algo que yo escribiría, todavía tengo que leerla.
