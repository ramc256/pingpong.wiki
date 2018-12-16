Welcome to the pingpong wiki!
explicar como llevar a ejercutar el proyecto
1 paso clonar el proyecto en git:
https://github.com/ramc256/pingpong.git

2) descargar composer.

2.1)para instalarlo seria composer install

3) php artisan key:generate
4) en el proyecto hay un archivo llamado .env.example, copias y pegar lo que contiene el archivo y lo guardas como .env
el contenido del archivo .env es asi:

APP_NAME=Vue.js
APP_ENV=local
APP_KEY=base64:gAE70jlD/G8RZ3M+dRKltHAj3prrEEr64+idUughH+c=
APP_DEBUG=true
APP_URL=http://localhost

LOG_CHANNEL=stack

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=pingpong
DB_USERNAME=root
DB_PASSWORD=

BROADCAST_DRIVER=log
CACHE_DRIVER=file
QUEUE_CONNECTION=sync
SESSION_DRIVER=file
SESSION_LIFETIME=120

REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

MAIL_DRIVER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null

PUSHER_APP_ID=
PUSHER_APP_KEY=
PUSHER_APP_SECRET=
PUSHER_APP_CLUSTER=mt1

MIX_PUSHER_APP_KEY="${PUSHER_APP_KEY}"

---------------------------------------------------------------------------------------------------
5)  npm install ( el te configura el ambiente de trabajo para vue).

5.1) para correr es: npm run watch.
