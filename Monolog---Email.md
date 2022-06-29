## Monolog

Symfony viene con una excelente herramienta para la gestión de logs, Monolog, la cual por defecto escribe los logs de la aplicación en:
- Symfony 2.x - 3-x: app/logs/
- Symfony 4.x - 5.x: var/logs/

Sin embargo Monolog puede hacer mas que sólo escribir un archivo.

## Monolog Handlers

Monolog incorpora el concepto de handlers, que serían los encargados de gestionar los logs, algunos de los handlers de Monolog son :

- _StreamHandler_: Guardar streams de datos. Es la típica opción para guardar logs en ficheros.
- _RotatingFileHandler_: Logs rotativos, un fichero por día.
- _FirePHPHandler_: Como su nombre indica, para tratar los logs desde la extensión FirePHP del navegador Firefox.
- _ChromePHPHandler_: Igual que el anterior pero para el navegador Chrome.
- _MongoDBHandler_: Logs en base de datos, en este caso escribe en MongoDB, por medio de la extensión de mongo de PHP.
- _NativeMailHandler_: Logs por email utilizando la función mail() de PHP.
- _SwiftMailerHandler_: Igual que el anterior pero utilizando la librería SwiftMailer.
- _SyslogHandler_: Escribe los mensaje en el log del sistema.
- _GelfHandler_: Con este handler podemos conectarlo con el servidor de logs [graylog2](http://www.graylog2.org/ "graylog2").
- _SocketHandler_: Utiliza sockets UNIX. 

Aparte existen varios handlers mas, se puede encontrar información sobre ellos en la documentación del proyecto: [Documentación Monolog](https://github.com/Seldaek/monolog#readme "monolog")

Esta nota se va enfocar en "_SwiftMailerHandler_" para enviar logs por email y en "_GelfHandler_" para enviar logs a un servidor Graylog

## Configurar Monolog
Symfony 2.x y 3.x vienen con Monolog preinstalado (en la instalación estándar), por lo cual en un proyecto Symfony ya tenemos todo preparado para trabajar con Monolog.

La configuración se realiza mediante archivos yaml que se encuentran en el directorio app/config.

Symfony administra los archivos de configuración según el entorno en el que se ejecuta el proyecto, a través de los controladores frontales:
- app.php para el entorno de producción
- app_dev.php para el entorno de desarrollo

por ese motivo en el directorio app/config vemos los archivos :
- config_prod.yml que se va cargar al momento en el que el proyecto se ejecute mediante el controlador frontal de producción app.php y
- config_dev.yml que se cargar cuando el proyecto se ejecute mediante el controlador frontal de desarrollo app_dev.php

Según sea la versión de Symfony que este instalada, el contenido de cada archivo puede variar, pero a los efectos del presente artículo, todos deberían tener una clave Monolog:

config_dev.yml
<pre>
monolog:
    handlers:
        main:
            type: stream
            path: '%kernel.logs_dir%/%kernel.environment%.log'
            level: debug
            channels: ['!event']
        console:
            type: console
            process_psr_3_messages: false
            channels: ['!event', '!doctrine', '!console']
        # To follow logs in real time, execute the following command:
        # `bin/console server:log -vv`
        server_log:
            type: server_log
            process_psr_3_messages: false
            host: 127.0.0.1:9911
        # uncomment to get logging in your browser
        # you may have to allow bigger header sizes in your Web server configuration
        #firephp:
        #    type: firephp
        #    level: info
        #chromephp:
        #    type: chromephp
        #    level: info

</pre>

config_prod.yml
<pre>
monolog:
    handlers:
        main:
            type: fingers_crossed
            action_level: error
            handler: nested
        nested:
            type: stream
            path: '%kernel.logs_dir%/%kernel.environment%.log'
            level: debug
        console:
            type: console
            process_psr_3_messages: false
</pre>

Las diferencias entre ambos archivos se deben a que en el entorno de desarrollo se tiene un nivel más detallado de logs, mientras que en el entorno de producción, con el objetivo de que la aplicación se ejecute más rápidamente, el nivel de logs es menor.

## Enviando los logs por email

Configuracion para enviar los logs por email

<pre>
monolog:
    handlers:
        main:
            type: fingers_crossed
            action_level: error
            handler:      grouped
        grouped:
            type:    group
            members: [streamed, deduplicated]
        streamed:
            type:  stream
            level: emergency
            path:  '%kernel.logs_dir%/%kernel.environment%.log'
        deduplicated:
            type:    deduplication
            handler: swift
        swift:
            type:       swift_mailer
            from_email: '%email_from%' # en parameters.yml se debe configurar el email desde el se envian las alertas
            to_email:   '%email_tecnico%' # en parameters.yml se debe configurar el email que reciben las alertas
            subject:    'Ha ocurrido un error! %%message%%'
            level:      critical
            formatter:  monolog.formatter.html
            content_type: text/html
</pre>

