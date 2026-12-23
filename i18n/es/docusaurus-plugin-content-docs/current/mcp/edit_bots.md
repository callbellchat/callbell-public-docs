---
sidebar_position: 6
---

# Editar bots con un asistente de IA

Con el acceso a los bots, el asistente puede leer tus bots y automatizaciones y preparar cambios en ellos. Por ejemplo:

- "¿Cuáles de nuestros bots están activados y qué hace el bot de bienvenida?"
- "En el bot de bienvenida, pide el número de pedido antes de asignar el chat al equipo de Soporte."
- "Añade al bot de bienvenida un mensaje para los clientes que escriben fuera de nuestro horario de atención."
- "¿Por qué no se puede publicar el bot de ventas? Corrige lo que puedas."

El asistente nunca cambia la versión publicada de un bot. Guarda sus cambios en un borrador del bot que solo tú ves, y tú decides en Callbell si lo publicas.

## Antes de empezar

- Tu usuario de Callbell necesita acceso a los bots.
- Al conectar la aplicación de IA, marca **Permitir que ... gestione bots** en la página de consentimiento de Callbell. También funciona con el acceso de solo lectura: el acceso a los bots no permite al asistente enviar mensajes ni cambiar contactos.
- Si la aplicación ya está conectada sin acceso a los bots, desconéctala y vuelve a conectarla (consulta [Gestionar las conexiones](./manage_connections.md)).

## Cómo funciona {#how-it-works}

1. Pide el cambio al asistente en tu aplicación de IA. El asistente lee el bot y guarda sus cambios en tu borrador del bot.
2. Abre el bot en Callbell. Una ventana **Nueva versión de este bot** te indica que la aplicación ha creado una versión más reciente que la que ves:
    - **Mostrar** abre el borrador en el editor de bots.
    - **Descartar** elimina el borrador.
    - **Ahora no** cierra la ventana y guarda el borrador para más tarde.
3. Revisa el bot en el editor. Para volver a tu versión, haz clic en **Deshacer**.
4. Haz clic en **Publicar borrador**. Si el bot aún no está activado, actívalo como de costumbre (consulta [Empezando](../bot/getting_started.md)).

Cuando publicas la versión que has mostrado, Callbell elimina el borrador del asistente. Si el asistente ha vuelto a cambiar el borrador mientras tanto, Callbell te ofrece la versión más reciente la próxima vez que abras el bot.

Cada usuario de Callbell tiene sus propios borradores: tus compañeros no ven los cambios que el asistente ha preparado para ti, y tú no ves los suyos. Si alguien publica el bot después de que el asistente empezara tu borrador, la ventana te indica que el borrador se creó a partir de una versión anterior y no incluye lo que se ha publicado desde entonces.

## Comprobaciones en cada cambio

El asistente sigue las mismas reglas que el editor de bots. Un cambio que incumple alguna de ellas se rechaza, y tu borrador se queda como estaba. El asistente también ve los errores que impiden publicar, los mismos que muestra el editor de bots, para corregirlos o avisarte.

## Credenciales {#credentials}

Callbell oculta las credenciales que encuentra en un bot, como las claves de API y los tokens de las acciones de webhook, antes de que el asistente lo lea. En su lugar, el asistente ve un marcador como `HIDDEN_SECRET_1a2b3c4d`, y Callbell vuelve a poner el valor real al guardar el borrador. El asistente puede conservar o eliminar una credencial oculta, pero nunca ve su valor.

:::tip
Para añadir una nueva credencial a un bot, escríbela en el editor de bots y no en el chat: todo lo que escribes en el chat se envía a la aplicación de IA.
:::

## Lo que el asistente no puede hacer

- Crear, renombrar o eliminar un bot.
- Publicar un borrador, o activar o desactivar un bot.
- Editar un bot creado en un formato antiguo, o un bot de más de 1 MB.
- Iniciar o detener el bot en una conversación.

Hazlo directamente en Callbell.
