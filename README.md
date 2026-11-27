# Mi GPS (PWA para iPhone)

App web instalable que muestra tu GPS en vivo usando la API de Traccar Server.

## 1. Servidor Traccar con HTTPS
La PWA solo funciona sobre HTTPS, así que tu servidor Traccar también debe tener HTTPS
(por ejemplo, con un dominio gratuito + Caddy o Nginx con Let's Encrypt, o un túnel de Cloudflare).

## 2. Permitir que la PWA se conecte (CORS)
En `traccar.xml` agrega, cambiando el dominio por el de tu PWA:

    <entry key='web.origin'>https://TU-USUARIO.github.io</entry>

Reinicia Traccar. (Para pruebas puedes usar `*`, pero luego déjalo con tu dominio.)

## 3. Publicar la PWA gratis
Sube estos archivos tal cual a uno de estos servicios:
- GitHub Pages
- Cloudflare Pages
- Netlify

## 4. Instalar en el iPhone
1. Abre la URL de tu PWA en **Safari**.
2. Toca Compartir → **Añadir a pantalla de inicio**.
3. Ábrela, escribe la URL de tu servidor Traccar, tu correo y contraseña.

## 5. Conectar el GPS
Configura el GPS (por SMS, según su manual) para enviar datos a la IP y puerto de tu servidor
Traccar, y registra el dispositivo en Traccar con su IMEI como identificador.

## Notas
- La posición se actualiza cada 5 segundos.
- Se recomienda crear en Traccar un usuario de solo lectura para esta app.
- Las credenciales se guardan solo en el almacenamiento local de tu iPhone.
