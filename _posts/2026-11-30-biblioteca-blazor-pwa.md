---
layout: post
title: "Instalar un catálogo Blazor como PWA en macOS"
tags: [csharp, dotnet, blazor, pwa, bootstrap, sqlserver, mac]
---

Después de hacer el [catálogo de la Biblioteca William Wallace]({% post_url 2026-11-10-biblioteca-blazor-sql-server %}), para el examen me tocó abrirlo desde el escritorio. Si cambiaba un libro en esa ventana, ¿aparecería el mismo cambio al volver a consultar SQL Server? Hice la prueba en el Mac, con Chrome, ASP.NET Core en local y SQL Server en Docker.

## Qué instala Chrome

En `App.razor` enlacé el manifiesto y registré el service worker. El manifiesto contiene el nombre, el icono y `display: standalone`. Chrome usa esos datos para ofrecer la instalación. Después de instalar Biblioteca, la abrí desde la carpeta Chrome Apps en Finder y apareció en su propia ventana.

[![Chrome confirma que Biblioteca William Wallace quedó instalada en macOS]({{ '/assets/images/biblioteca-pwa/instalacion.jpg' | relative_url }})]({{ '/assets/images/biblioteca-pwa/instalacion.jpg' | relative_url }})

El formulario sigue ejecutándose en Blazor WebAssembly. Al guardar un libro, envía la petición a `api/Libro`. ASP.NET Core sigue atendiendo esa ruta y escribiendo en SQL Server, así que para usar el catálogo necesito tener levantado el servidor y disponible la base.

## Qué cambia al publicar en Release

La publicación usa una versión del service worker que lee `service-worker-assets.js`. El worker usa la versión del manifiesto para nombrar la caché y guarda los recursos estáticos a medida que se solicitan. La navegación y las peticiones a la API pasan al servidor. Pulsar **Actualizar lista** vuelve a consultar la base, y el catálogo depende de la conexión aunque la app esté instalada.

La primera publicación falló con `NETSDK1152` porque el cliente y el servidor intentaban copiar sus `packages.lock.json` al mismo destino. Conservé los dos archivos para la restauración de NuGet y desactivé su copia a la carpeta de publicación con `CopyToPublishDirectory="Never"` en ambos proyectos. Después comprobé que la publicación Release servía tanto el manifiesto de la app como el de recursos del service worker.

## De 824 a 825 páginas

Para la prueba registré tres libros desde la ventana instalada. En *El ojo del mundo* cambié 824 por 825 y pulsé **Actualizar**. La pauta pedía una espera de tres segundos al guardar o editar y de dos al eliminar. Durante la espera, el formulario deshabilita los botones. Al terminar la petición, Blazor Bootstrap cierra el indicador de carga y muestra la alerta correspondiente.

[![El ojo del mundo figura con 825 páginas junto a la alerta amarilla de actualización]({{ '/assets/images/biblioteca-pwa/actualizacion.jpg' | relative_url }})]({{ '/assets/images/biblioteca-pwa/actualizacion.jpg' | relative_url }})

Volví a consultar la lista y el libro seguía con 825 páginas. Después eliminé *Juego de tronos* y consulté la tabla directamente en SQL Server. Quedaban *El ojo del mundo* y *Orgullo o prejuicio*. Ese fue el recorrido que quería comprobar al abrir Biblioteca desde Finder.

## Referencias

- [Aplicaciones web progresivas en Blazor para .NET 8](https://learn.microsoft.com/en-us/aspnet/core/blazor/progressive-web-app/?view=aspnetcore-8.0)
- [Componente Preload de Blazor Bootstrap](https://docs.blazorbootstrap.com/components/preload)
