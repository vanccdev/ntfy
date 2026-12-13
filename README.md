# ntfy con Docker Compose

Este proyecto ejecuta un servidor ntfy con autenticación para administrar y publicar. Los clientes anónimos pueden leer cualquier topic, pero no publicar.

## Iniciar y abrir ntfy

Desde esta carpeta:

```sh
docker compose up -d
docker compose ps
```

Abre <http://localhost:8090>. El puerto `8090` de tu computadora se conecta al puerto `80` del contenedor. La publicación está ligada a `127.0.0.1`, por lo que solo es accesible desde esta computadora.

## Configurar el usuario administrador

Compose lee las variables de `.env`; el archivo está ignorado por Git porque contiene credenciales. La variable `NTFY_AUTH_USERS` requiere este formato:

```text
usuario:hash-bcrypt:rol
```

Para generar el hash, con el servicio iniciado, ejecuta:

```sh
docker compose exec ntfy ntfy user hash
```

Escribe la contraseña cuando ntfy la solicite. Copia el hash bcrypt que imprime. No copies la contraseña en el archivo ni compartas el hash: permite validar la contraseña.

**Importante:** el hash se guarda en `.env`; no se escribe en el campo de contraseña de ntfy. Para iniciar sesión en la web, usa el usuario (`admin`) y la contraseña original que escribiste al generar ese hash. El hash no permite recuperar la contraseña.

También puedes generar el hash en tu computadora local y copiarlo al servidor de despliegue. El hash bcrypt no depende de la máquina donde se generó. En el `.env` del servidor, configura el mismo usuario, el hash completo y el rol; conserva las comillas simples:

```dotenv
NTFY_AUTH_USERS='admin:$2a$10$PEGA_AQUI_EL_HASH:admin'
```

No necesitas copiar la contraseña al servidor. Después de guardar el `.env`, aplica el cambio en el servidor:

```sh
docker compose up -d --force-recreate
```

Crea `.env` a partir de `.env.example` y reemplaza el marcador por tu usuario y hash. Conserva las comillas simples alrededor del valor completo:

```dotenv
NTFY_AUTH_USERS='admin:$2a$10$PEGA_AQUI_EL_HASH:admin'
```

Las comillas simples son necesarias para que Compose no interprete los signos `$` del hash como variables. El rol `admin` puede leer y publicar en todos los topics.

Aplica la configuración recreando el servicio:

```sh
docker compose up -d --force-recreate
docker compose ps
```

Luego inicia sesión en la web con el nombre de usuario y la contraseña que usaste para generar el hash. ntfy crea o actualiza los usuarios declarados en `NTFY_AUTH_USERS` al arrancar. Si quitas de esta lista un usuario provisionado, ntfy lo elimina de su base de autenticación en el siguiente inicio.

Si olvidaste la contraseña, ejecuta otra vez `docker compose exec ntfy ntfy user hash`, escribe una contraseña nueva, reemplaza el hash de `.env` y recrea el servicio. Después inicia sesión con esa nueva contraseña, no con el hash.

## Topics y mensajes

Un topic es un canal identificado por un nombre. Suscríbete, por ejemplo, a `prueba-ntfy-2026` desde la interfaz. Para publicar desde la terminal:

```sh
curl -u admin -d "Hola desde mi computadora" http://localhost:8090/prueba-ntfy-2026
```

`curl` solicita la contraseña. Mantén ntfy limitado a `localhost` mientras aprendes; para exponerlo a otros dispositivos se necesita configurar la red y HTTPS.

### Acceso de clientes sin usuario ni contraseña

El servidor está configurado con `NTFY_AUTH_DEFAULT_ACCESS: read-only`. Esto permite que cualquier cliente, incluida la app Android, se suscriba sin iniciar sesión a cualquier topic, también a los que se creen en el futuro. Los clientes anónimos no pueden publicar. No hace falta ejecutar `ntfy access` para cada topic.

Comparte con cada cliente la dirección del servidor (`https://ntfy.maplenet.com.bo`) y el nombre exacto del topic. Como la lectura anónima aplica a todos los topics, usa nombres difíciles de adivinar si sus mensajes no deben ser visibles para terceros que descubran el nombre.

Para aplicar el cambio en el servidor una vez, actualiza el `compose.yml` desplegado y recrea el servicio:

```sh
docker compose up -d --force-recreate
```

Después, los topics nuevos heredan automáticamente el acceso de solo lectura para anónimos; no hace falta volver a desplegar por cada topic.

## Datos persistentes

Los datos de autenticación viven en el volumen externo `compose_notification_ntfy`. Recrear el contenedor no elimina ese volumen. No uses `docker compose down -v` si quieres conservar esos datos.

## Diagnóstico básico

```sh
docker compose ps
docker compose logs -f ntfy
```

Si el navegador muestra `ERR_CONNECTION_REFUSED`, comprueba primero que `docker compose ps` muestre el servicio como `Up` y que aparezca `127.0.0.1:8090->80/tcp`.
