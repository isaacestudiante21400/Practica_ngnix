# Práctica 1: despliegue multitenant con Nginx

* La salida del comando nginx -t y ss -tlnp | grep :80 ejecutados dentro del contenedor daw.

![Captura 1](capturas/1.png)

* Las peticiones curl -I -H "Host: ..." devolviendo 200 OK para ambos dominios.

![Captura 2](capturas/2.png)

* Ambas webs cargadas en el navegador mostrando las URLs http://planes.daw y http://puertos.daw.

![Captura 3 - planes.daw](capturas/3.png)

![Captura 3 - puertos.daw](capturas/3'.png)

* El contenido de /var/log/nginx/access.log reflejando las peticiones exitosas y un error 404 probado deliberadamente.

![Captura 4](capturas/4.png)
