# Documentación de xarxa-back

## Introducción

Este proyecto genera un servidor para node-express capaz de gestionar el banco de libros de la "Xarxa de llibres", programa de la Generalitat Valenciana para la gratuidad de los libros de texto en la ESO y en FPB. 
Aunque este proyecto viene con un front-end preparado en la carpeta "views" (que puede servir el mismo node-express), no se garantiza que el contenido de dicha carpeta esté actualizado. La carpeta views debe ser generada a partir del proyecto [pmxarxa-web](https://github.com/rmarinmart/pmxarxa-web.git)

## Requerimientos

+ El proyecto ha sido compilado con la versión 17 de node. Una versión igual o superior de node sería deseable, aunque es probable que el proyecto funcione también con versiones anteriores.
+ El servidor ataca una base de datos mysql. Los datos de conexión se encuentran en la carpeta app/config. La base de datos debe existir, pero la tabla se genera automáticamente si no existe al arrancar el servidor.
+ Por defecto, el servidor utiliza el puerto 8080, así que en principio ese puerto debería estar libre para poder ejecutar la aplicación.

## Instalación
1. Instalar un servidor mysql
2. Crear un usuario para mysql
3. Crear una base de datos vacía
4. Clonar este repositorio
5. Añadir el front-end:
  + Clonar el repositorio [pmxarxa-web](https://github.com/rmarinmart/pmxarxa-web.git)
  + Descargar dependencias con `npm i`
  + Construir la web estática con `npm run build`
  + Sustituir el contenido de la carpeta "views" del proyecto de back con el contenido de la carpeta "build" del proyecto de front
6. Desde la carpeta xarxa-server, arrancar con node server.js

Se puede instalar como servicio del siguiente modo:
1. Crear un fichero xarxa.service como el indicado más abajo
2. Copiar el fichero en /etc/systemd/system/
3. Ejecutar `sudo systemctl enable xarxa.service`
4. Reinicia el ordenador

Ejemplo de fichero xarxa.service:

``` 
[Unit]
Description=Xarxa service
After=network.target

[Service]
Type=simple
User=user
ExecStart=/usr/bin/node /home/user/xarxa/server.js
Restart=on-failure

[Install]
WantedBy=multi-user.target
```
## Como modificar el puerto de escucha

El puerto de escucha del server se puede modificar estableciendo la variable de entorno PORT. Por ejemplo, se podría modificar el fichero xarxa.service (si está configurado como servicio, añadiendo la línea `Environment="PORT=8080"` en la sección "Service".

No he dedicado tiempo a que este cambio sea tan sencillo de realizar en el front-end, así que en principio habría que editar el fichero http-common.js del proyecto de front-end y compilar de nuevo la web estática que se copia a la carpeta "views" del servidor.
