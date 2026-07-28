# Telegram mailer

Telegram mailer es una aplicación web que permite enviar mensajes a una lista de usuarios desde una serie de cuentas que hayas conectado, para que no tengas que hacerlo manualmente ni preocuparte por los baneos. Es una herramienta excelente para la automatización de la distribución de correos para tu base de clientes a través de Telegram.

## Primeros pasos

### Requisitos

- Python 3
- MongoDB 3.2+
- Nginx/Apache
- 1+ cuentas de telegram

### Instalación

Clona el repositorio

```bash
git clone https://github.com/30mb1/Telegram-mailer.git
cd Telegram-mailer
```

Crea un entorno virtual e instala los requisitos.

```bash
virtualenv -p python3 venv
source venv/bin/activate
pip install -r requirements.txt
```

Configura el servidor proxy (ejemplo para nginx):

- Crea un nuevo archivo de configuración y guárdalo en */etc/nginx/sites-available/your_app.conf*

  Contenido de *your_app.conf*:

  ```
  server {
      listen 80;
      server_name some_domain.com;
   
      root /path/to/your_app;
   
      access_log /path/to/your_app/logs/access.log;
      error_log /path/to/your_app/logs/error.log;
   
      location / {
          proxy_set_header X-Forward-For $proxy_add_x_forwarded_for;
          proxy_set_header Host $http_host;
          proxy_redirect off;
          if (!-f $request_filename) {
              proxy_pass http://127.0.0.1:8000; # puedes elegir otro puerto
              break;
          }
      }
  }
  ```

- Crea un enlace simbólico para sites-enabled:

  ```
  sudo ln -s /etc/nginx/sites-available/your_app.conf /etc/nginx/sites-enabled/
  ```

- Verifica que la configuración no tenga errores:

  ```
  nginx -t
  ```

- Si es correcta, recarga nginx.

  ```
  service nginx reload
  ```

Ahora puedes ejecutar la aplicación localmente con gunicorn, utilizando nginx para manejar las solicitudes externas y redireccionarlas.

### Configuración

La aplicación utiliza la API de cliente de telegram, por lo que necesitamos claves de API. Sigue las instrucciones en [esta](https://core.telegram.org/api/obtaining_api_id) página para obtener el **api_id** y el **api_hash**. Luego debes instalarlos en la aplicación usando el módulo *initialize.py*:

```
> cd Telegram-mailer
> source venv/bin/activate
> python initialize.py
Enter api_id:
YOUR_API_ID
Enter api_hash:
YOUR_API_HASH
```

Ahora puedes ejecutar la aplicación y comprobarla localmente o desde la dirección externa que especificamos en el archivo .conf.

```bash
cd Telegram-mailer
source venv/bin/activate
# elige el puerto que usamos anteriormente en el archivo .conf de nginx
gunicorn app:app -b 127.0.0.1:8000 -w 8 --threads 8 # también puedes ejecutarlo en screen
# puedes configurar otro número de workers o hilos, dependiendo de las características de tu sistema
# puedes encontrar información más detallada, por ejemplo, aquí
# http://docs.gunicorn.org/en/stable/settings.html
```

Para que el programa funcione, necesitamos vincular algunas cuentas de telegram a él, de modo que el programa las utilice para la entrega de mensajes. Puedes hacerlo en la página *account* de nuestra aplicación. Allí también puedes cambiar el usuario y la contraseña.

![http://pix.toile-libre.org/upload/original/1508499881.png](http://pix.toile-libre.org/upload/original/1508499881.png)

Después de introducir tu número de teléfono en el formulario, recibirás un código que deberás pegar en el nuevo formulario que aparecerá.

![http://pix.toile-libre.org/upload/original/1508500245.png](http://pix.toile-libre.org/upload/original/1508500245.png)

Si el código es correcto, el número se marcará como activado y permanecerá en esta página. Esta cuenta ha sido añadida a la lista que se utilizará para la entrega. Es recomendable añadir más cuentas para que las posibilidades de baneo sean menores, ya que la aplicación utiliza las cuentas en cola.

### Ejecución

Para iniciar la distribución de mensajes, ve a la página de configuración.

![http://pix.toile-libre.org/upload/original/1508502322.png](http://pix.toile-libre.org/upload/original/1508502322.png)

Especifica en el formulario una lista de usuarios a los que quieras enviar tu mensaje en formato @tg_username/phone_number y el mensaje. El intervalo se utiliza para hacer una pausa antes de enviar el siguiente mensaje con el fin de evitar el baneo.

Las cuentas vinculadas a la aplicación se utilizarán en cola al enviar los mensajes. Esto significa que si tenemos 10 cuentas y queremos enviar un mensaje a 20 usuarios, el orden será:

```
acc1 -> user1
pausa por algún intervalo
acc2 -> user2
...
acc1 -> user11
acc2 -> user12
```

Mientras la aplicación envía los mensajes, habrá una ventana correspondiente en la pestaña *mailer*. No debes iniciar una nueva distribución antes de que termine la anterior, debido a la posibilidad de baneo.
