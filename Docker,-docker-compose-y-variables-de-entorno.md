# Docker, docker-compose y variables de entorno
## Descripción
Las variables de entorno son una forma interesante de tener la centralizada la configuración de nuestros proyectos docker, pero se deben tener en cuenta ciertos criterios a la hora de trabajar con ellos.

En esta entrada voy a describir como utilizar un archivo .env para tener centralizada la configuración de un proyecto docker, utilizado en conjunto con docker-compose.

## Docker-compose
En principio, el formato de docker-compose nos permite tener un archivo de configuración de varios servicios docker asociados a un proyecto, algo así
<pre>
<code>
version: '3'

services:
  mysql:
    image: mysql:5.6
    container_name: igpj-tramiteweb-tmysql
    volumes:
      - ./mysql/init:/docker-entrypoint-initdb.d
    environment:
      MYSQL_USER: desarrollo
      MYSQL_PASSWORD: desarrollo
      MYSQL_ROOT_PASSWORD: desarrollo
    ports:
      - "3310:3306"

  web:
    build:
      context: ./php
    container_name: igpj-tramiteweb-tphp
    volumes:
      - ../:/var/www/html:rw
    ports:
      - "80:80"
    dns:
      - 10.1.4.10
    extra_hosts:
      - "dsso.santafe.gob.ar:10.20.8.79"
      - "git.santafe.gov.ar:10.30.1.51"
      - "api.github.com:140.82.112.5"
      - "codeload.github.com:140.82.113.10"

    network_mode: "host"
</code>
</pre>
Dentro del directorio php ponemos nuestro archivo Dockerfile
<pre>
<code>
FROM php:5.6-apache

ENV http_proxy=http://10.100.254.219:3128
ENV https_proxy=http://10.100.254.219:3128
ENV no_proxy=localhost,127.0.0.1,santafe.gov.ar,santafe.gob.ar
ENV HTTP_PROXY=http://10.100.254.219:3128
ENV HTTPS_PROXY=http://10.100.254.219:3128
ENV NO_PROXY=localhost,127.0.0.1,santafe.gov.ar,santafe.gob.ar

# install git
RUN apt-get update && \
        apt-get install -y --no-install-recommends git nano

#install some base extensions
RUN apt-get install -y \
        zlib1g-dev \
        zip \
        libpng-dev \
        exiftool \
        libfreetype6-dev \
        libjpeg62-turbo-dev \
        libmcrypt-dev \
        libicu-dev \
        libpq-dev \
        libxpm-dev \
        libvpx-dev \
        mariadb-client \
        libxml2-dev \
        imagemagick \
        libmagickwand-dev
RUN docker-php-ext-configure gd --with-freetype-dir=/usr/include/ --with-jpeg-dir=/usr/include/ && \
    docker-php-ext-install \
        bcmath \
        exif \
        gd \
        iconv \
        intl \
        mysqli \
        pcntl \
        pdo \
        pdo_mysql \
        mbstring \
        soap \
#        opcache \
        zip
# RUN docker-php-ext-enable imagick
RUN pear config-set http_proxy http://10.100.254.219:3128
RUN pecl install imagick

# Install Composer
RUN echo "Install Composer"
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer
RUN composer --version

COPY "upload_max_filesize.ini" "/usr/local/etc/php/conf.d/upload_max_filesize.ini"

COPY entrypoint-composer.sh /usr/local/bin/entrypoint-composer.sh
RUN ["chmod", "+x", "/usr/local/bin/entrypoint-composer.sh"]
ENTRYPOINT ["/usr/local/bin/entrypoint-composer.sh"]
CMD ["/usr/sbin/apache2ctl", "-D", "FOREGROUND"]

EXPOSE 80
</code>
</pre>

Hasta acá todo correcto, ¿pero que pasa si queremos reutilizar esta configuración?, ¿o si hay que hacer alguna actualización de versiones?.
Para ello se puede utilizar un archivo .env donde se van a guardar las variables de entorno que se van a pasar al archivo docker-compose.yml, y de este hacia el archivo Dockerfile.

## El archivo .env
El archivo .env es un archivo donde se van a guardar variables de entorno, que luego se podrán "leer" en el archivo docker-compose.yml.
Por defecto docker busca en las variables de entorno del sistema host, pero si se proporciona un archivo .env en un directorio un nivel más arriba de donde está ubicado el docker-compose, docker va otorgar prioridad a lo que hayamos definido en ese archivo.

Entonces, el contenido del archivo .env podría ser el siguiente:
<pre>
<code>
MYSQL_VERSION=5.6
</code>
</pre>

En el archivo docker-compose.yml esta variable se leería así;
<pre>
<code>
version: '3'

services:
  mysql:
    image: mysql:${MYSQL_VERSION}
</code>
</pre>

## Pasando variables al Dockerfile
Para el caso donde sea necesario pasar alguna de estas variables de entorno al Dockerfile, hay que recordar que el Dockerfile solo lee al momento de construir los containers, por lo tanto estas "variables" se pueden pasar como argumentos:
<pre>
<code>
version: '3'

services:
...
  web:
    image: ${PHP_VERSION}
    build:
      context: ./php
      #args es una forma de pasar variables del .env hacia el Dockerfile en el momento de buildear
      args:
         PHP_VERSION: ${PHP_VERSION}
         PHP_POST_MAX_SIZE: ${PHP_POST_MAX_SIZE}
         PROXY: ${PROXY}
         NO_PROXY: ${NO_PROXY}
    container_name: ${PHP_CONTAINER_NAME}

</code>
</pre>
y luego en el Dockerfile se leen
<pre>
<code>
ARG PHP_VERSION
FROM php:$PHP_VERSION
</code>
</pre>
Con esta sintaxis ya tenemos en el Dockerfile el contenido de la variable PHP_VERSION que se define en el .env 
<pre>
<code>
#Configuracion para Php
PHP_VERSION=7.2-apache
</code>
</pre>

A continuación dejo un ejemplo que instala MySQL 5.6 y PHP 7.2 de :
 - Un archivo .env
 - El docker-compose.yml que lee las variables de entorno
 - El Dockerfile que recibe las variables y argumentos
### .env
<pre>
<code>
#Configuracion para Mysql
MYSQL_VERSION=5.6
#nombre que tendra el container sin espacios
MYSQL_CONTAINER_NAME=sf5_mysql-5.5
MYSQL_USER=desarrollo
MYSQL_PASSWORD=desarrollo
MYSQL_ROOT_PASSWORD=desarrollo

#Configuracion Proxy
PROXY=http://10.10.254.219:3128
NO_PROXY=localhost,127.0.0.1,santafe.gov.ar,santafe.gob.ar

#Configuracion para Php
PHP_VERSION=7.2-apache
#nombre que tendra el container sin espacios
PHP_CONTAINER_NAME=sf5_php-7.2

#Configuracion para SSO
HOST_SSO_SANTAFE=dsso.santafe.gob.ar
IP_SSO_SANTAFE=10.20.8.79
</code>
</pre>

### El docker-compose.yml
<pre>
<code>
version: '3'

services:
  mysql:
    image: mysql:${MYSQL_VERSION}
    container_name: ${MYSQL_CONTAINER_NAME}
    volumes:
      - ./mysql/init:/docker-entrypoint-initdb.d
    environment:
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
#ports no aplica porque se va utilizar el modo de red "host"
#que va a conectar los containers a la máquina anfitrion 
#por lo que deben estar libres los puertos 3306 y 80
#    ports:
#      - "3310:3306"
#    restart: always
    
  web:
    image: ${PHP_VERSION}
    build:
      context: ./php
      #args es una forma de pasar variables del .env hacia el Dockerfile en el momento de buildear
      args:
         PHP_VERSION: ${PHP_VERSION}
         PHP_POST_MAX_SIZE: ${PHP_POST_MAX_SIZE}
         PROXY: ${PROXY}
         NO_PROXY: ${NO_PROXY}
    container_name: ${PHP_CONTAINER_NAME}
#ports no aplica porque se va utilizar el modo de red "host"
#que va a conectar los containers a la máquina anfitrion 
#por lo que deben estar libres los puertos 3306 y 80
#    ports:
#      - "80:80"
    volumes:
      - ./proyecto/:/var/www/html
    extra_hosts: 
      - "${HOST_SSO_SANTAFE}:${IP_SSO_SANTAFE}"
    network_mode: "host"
</code>
</pre>

### Dockerfile
<pre>
<code>
ARG PHP_VERSION
FROM php:$PHP_VERSION

ARG PROXY
ARG NO_PROXY

ENV http_proxy=$PROXY
ENV https_proxy=$PROXY
ENV no_proxy=$NO_PROXY

ENV HTTP_PROXY=$PROXY
ENV HTTPS_PROXY=$PROXY
ENV NO_PROXY=$NO_PROXY

# install git
RUN apt-get update && \
        apt-get install -y --no-install-recommends git nano

#install some base extensions
RUN apt-get install -y \
        zlib1g-dev \
        zip \
        libpng-dev \
        exiftool \
        libfreetype6-dev \
        libjpeg62-turbo-dev \
        libmcrypt-dev \
        libicu-dev \
        libpq-dev \
        libxpm-dev \
        libvpx-dev \
        mariadb-client \
        libxml2-dev \
        imagemagick \
        libmagickwand-dev          

RUN pear config-set http_proxy $PROXY
RUN pecl install imagick
RUN docker-php-ext-install -j$(nproc) \
        zip \
        exif \
        bcmath \
        intl \
        pcntl \
        mysqli \
        pdo \
        gd \
        pdo_mysql \
        pdo_pgsql \
        mbstring \
        soap \
        opcache \
        iconv
RUN docker-php-ext-enable imagick

# Install Composer
RUN echo "Install Composer"
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer
RUN composer --version
</code>
</pre>

Si se quisiera hacer un upgrade sólo habría que cambiar las versiones en el archivo .env y rebuildear, para poner MySQl 5.7 y PHP 7.4 habria que cambiar
<pre>
<code>
...
MYSQL_VERSION=5.7
.....
PHP_VERSION=7.4-apache
.....
</code>
</pre>