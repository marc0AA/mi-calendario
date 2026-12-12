# Mi calendario

Calendario personal para apuntar lo que tengo en la semana y el mes. Es una página HTML de un solo archivo (`index.html`) publicada como artifact de Claude e instalada como app de escritorio de Windows desde la app de Claude.

## Funciones

- Vista mensual y semanal, con navegación y botón "Hoy".
- Eventos con título, fecha, hora o todo el día, categoría de color (Trabajo, Personal, Estudio, Salud, Otro), notas y repetición semanal o mensual.
- Buscador, panel del día seleccionado y lista de próximos eventos.
- Deshacer al borrar.
- Atajos: ← → para moverse, T para hoy, N para un evento nuevo.
- Avisos cuando a un evento le quedan 2 días y 1 día: en la propia página y como notificaciones de Windows en la app instalada.
- Icono en la bandeja del sistema con menú (Abrir calendario, Nuevo evento) e icono que muestra el día de hoy.
- Opción de ocultarse en la bandeja al abrirse.

## Dónde se guardan los datos

- Dentro de Claude: en la base de datos del artifact, en la parte privada de cada usuario (`data/users/<id>/cal/events`).
- Abierto fuera de Claude (por ejemplo, el archivo en un navegador), sin sesión iniciada, o por alguien que no puede guardar en la base de datos del artifact (como un visitante de fuera por el enlace público): en `localStorage` de ese navegador. La app cambia sola a este modo si la base de datos rechaza el guardado.

Este repositorio guarda solo el código, no los eventos.

## Publicación

- Artifact: https://claude.ai/artifact/BEMjZNV9AKQjgfDmHMhZdi
- Capacidades declaradas: `db`, `user` y `desktop`. Los permisos de escritorio (`notifications`, `menu-bar`) van en la etiqueta `claude-artifacts-manifest` del HTML.

## Arranque con Windows

Para que la app se abra al iniciar sesión hay un acceso directo en la carpeta de Inicio de Windows:

`%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup\Mi calendario.lnk`

Es una copia del acceso directo que crea la app de Claude al instalarla (`Start Menu\Programs\Claude Apps\Mi calendario.lnk`), con la ventana configurada para abrirse minimizada.

## Licencia

MIT. Consulta el archivo [LICENSE](LICENSE).
