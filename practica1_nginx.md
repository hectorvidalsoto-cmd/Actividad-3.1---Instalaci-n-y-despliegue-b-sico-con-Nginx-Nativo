# Actividad 3.1 - Instalación y despliegue básico con Nginx Nativo

## Parte 1: preparar la máquina virtual

Clono el repositorio a partir de una snapshot.

![imagen de ejemplo](img/1.1.png)

![imagen de ejemplo](img/1.2.png)

Añado una regla para acceder al puerto 80 de la VM desde el puerto 8081 del anfitrión:

![imagen de ejemplo](img/1.3.png)

Inicia la maquina virtual:

![imagen de ejemplo](img/1.4.png)

![imagen de ejemplo](img/1.5.png)

## Parte 2: instalar Nginx

Actualizamos los paquetes y descargamos nginx.

![imagen de ejemplo](img/2.1.png)

La pagina debe poder mostrarse en ```http://localhost:8081/```

![imagen de ejemplo](img/2.2.png)

## Parte 3: dónde está cada cosa

Exploramos lo que ha creado el paquete

![imagen de ejemplo](img/3.1.png)

Preguntas:

- ¿qué líneas de nginx.conf hacen que Nginx lea los sitios?
include /etc/nginx/conf.d/*.conf;
include /etc/nginx/sites-enabled/*;

- ¿Qué usuario indica la directiva user, y cuál indicaba en la imagen de Docker?
nginx en la imagen oficial, www-data en Ubuntu

## Parte 4: el cortafuegos

En un servidor expuesto a Internet, solo deben estar abiertos los puertos necesarios. UFW está instalado, pero inactivo:

![imagen de ejemplo](img/4.1.png)

app list muestra perfiles con los puertos de cada programa. Permite primero SSH y activa después el cortafuegos:

![imagen de ejemplo](img/4.2.png)

![imagen de ejemplo](img/4.3.png)

Ahora el puerto 80 está cerrado. Compruébalo desde los dos lados:

```curl -I http://localhost/```

Dentro de la VM sigue funcionando, porque el tráfico local no pasa por el filtro. Recarga ```http://localhost:8081/``` en el anfitrión, forzando la recarga con Ctrl+Shift+R: la página ya no carga. Abre el puerto y vuelve a probar:

![imagen de ejemplo](img/4.4.png)

## Parte 5: subir el sitio al servidor

Descargo en el anfitrión el sitio de ejemplo y lo descomprimo.

![imagen de ejemplo](img/5.1.png)

![imagen de ejemplo](img/5.2.png)

Ahora, también en la VM, copio el sitio a su ubicación definitiva y ajusto propietario y permisos:

![imagen de ejemplo](img/5.3.png)

## Parte 6: crear y activar el sitio

Creo la configuración del sitio:

![imagen de ejemplo](img/6.1.png)

![imagen de ejemplo](img/6.2.png)

Abro la pagina situada en ``` bash http://localhost:8081/ ```
![imagen de ejemplo](img/6.3.png)

![imagen de ejemplo](img/6.4.png)

![imagen de ejemplo](img/6.5.png)

¿Se ha borrado la configuración del sitio por defecto?
No. La configuración original sigue existiendo en /etc/nginx/sites-available/default. Lo único que se ha borrado es el enlace simbólico que había en /etc/nginx/sites-enabled/default, que era lo que hacía que Nginx leyera y activara ese sitio.

¿Cómo lo volverías a activar?
Creando de nuevo el enlace simbólico desde sites-available a sites-enabled y recargando Ngin

## Parte 7: provocar errores y diagnosticarlos

Elimino el punto y coma de la directiva root:

![imagen de ejemplo](img/7.1.png)

![imagen de ejemplo](img/7.2.png)

nginx -t indica el archivo y la línea del error. La recarga falla, pero el sitio sigue funcionando con la configuración anterior. Ahora reinicio:

![imagen de ejemplo](img/7.3.png)

Volvemos a poner el punto y coma y realizamos lo anterior de nuevo:
![imagen de ejemplo](img/7.4.png)

Permisos. Quito al resto de usuarios el permiso de lectura de la hoja de estilos:

![imagen de ejemplo](img/7.5.png)

Después, restauro el permiso con sudo chmod 644 /var/www/sitio/css/style.css

Logs. Abro una segunda sesión SSH y sigo el log de acceso en directo mientras navego desde el anfitrión:

![imagen de ejemplo](img/7.6.png)

## Parte 8: reinicio de la máquina

![imagen de ejemplo](img/8.1.png)

![imagen de ejemplo](img/8.2.png)

## Parte 9: Comparar con los contenedores

### Tabla comparativa

| Aspecto | Instalación nativa | Contenedor |
| --- | --- | --- |
| Orden de instalación | `sudo apt update && sudo apt install -y nginx` | `docker run ...` o `docker compose up -d` con una imagen de nginx |
| Versión de Nginx instalada y quién decide cuál es | La que ofrece el repositorio de Ubuntu (en mi caso `1.18.0`); la decide la distribución | La que elijas al indicar la etiqueta de la imagen (por ejemplo `nginx:latest` o `nginx:1.25`); la decides tú |
| Arrancar, detener y recargar | `sudo systemctl start/stop/reload nginx` | `docker start/stop/restart` o `docker compose start/stop/restart` |
| Arranque automático con el sistema | `sudo systemctl enable nginx` (viene habilitado tras `apt install`) | Política `restart: always` o `unless-stopped` en el contenedor o en `docker-compose.yml` |
| Archivo de configuración del sitio | `/etc/nginx/sites-available/sitio` + enlace en `sites-enabled/` | Archivo de configuración montado como volumen o incluido en la imagen, normalmente en `/etc/nginx/conf.d/` |
| Raíz de documentos | `/var/www/sitio` | Volumen montado (por ejemplo `/usr/share/nginx/html` o la ruta que se monte) |
| Usuario de los procesos trabajadores | `www-data` | `nginx` (o el usuario definido en la imagen) |
| Ubicación de los logs | `/var/log/nginx/` (archivos `access.log`, `error.log`, `sitio.access.log`) | `docker logs <contenedor>` o un volumen de logs |
| Cómo se abre el puerto | `sudo ufw allow 'Nginx HTTP'` (UFW sí filtra) | `-p 8080:80` o `ports:` en Compose; Docker publica el puerto saltándose UFW |
| Cómo se actualiza a una versión nueva | `sudo apt update && sudo apt upgrade nginx` | Cambiar la etiqueta de la imagen y recrear el contenedor (`docker compose pull && docker compose up -d`) |
| Cómo se deja todo como estaba | `sudo apt remove --purge nginx` y borrar configuraciones y `/var/www/sitio` | `docker compose down` y borrar volúmenes e imágenes si se quiere limpiar del todo |

### Respuestas razonadas

**¿Qué pasos has tenido que hacer aquí que el contenedor te daba resueltos?**

En la instalación nativa he tenido que instalar el paquete con `apt`, gestionar el servicio con `systemd` (`start`, `reload`, `enable`), abrir el puerto en el cortafuegos con `ufw`, crear la configuración del sitio en `sites-available` y activarla con un enlace en `sites-enabled`, copiar el sitio a `/var/www/sitio`, ajustar propietario y permisos (`chown`, `chmod`), y localizar los logs en `/var/log/nginx/`. Con el contenedor, la imagen ya trae Nginx instalado y configurado, el arranque se gestiona con Docker, la configuración y el sitio se montan como volúmenes, y los logs se ven con `docker logs`.

**Un compañero necesita tener exactamente el mismo servidor. ¿Qué tendría que hacer en cada caso?**

En la instalación nativa tendría que repetir la instalación (`apt install nginx`), copiar el archivo de configuración del sitio, crear el enlace en `sites-enabled`, copiar el sitio a `/var/www/sitio`, ajustar propietario y permisos, y configurar UFW. En el contenedor bastaría con compartir el `docker-compose.yml` (o el comando `docker run`), la configuración montada y el contenido del sitio; con `docker compose up -d` tendría el mismo servidor.

**¿En qué situación elegirías una instalación nativa y en cuál, contenedores?**

Elegiría instalación nativa cuando quiera control total del sistema, un servidor sencillo sin Docker, bajo consumo de recursos o cuando necesite integrar Nginx directamente con otros servicios del sistema operativo. Elegiría contenedores cuando necesite portabilidad, aislamiento, despliegue rápido y reproducible, actualizaciones sencillas de versión y poder levantar varios entornos sin tocar el sistema anfitrión.
