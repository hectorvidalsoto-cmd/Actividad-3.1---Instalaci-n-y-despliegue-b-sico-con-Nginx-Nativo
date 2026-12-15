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

Descargo en el anfitrión el sitio de ejemplo y descomprímelo.

![imagen de ejemplo](img/5.1.png)