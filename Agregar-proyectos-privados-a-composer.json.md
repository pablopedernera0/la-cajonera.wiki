 Ejecutar el siguiente comando

  composer config repositories.mjydh '{"type": "package", "package": { "name": "mjydh/mjydh-library", "version": "1.0", "source": {          "url": "https://git.santafe.gov.ar/mjydh/mjydh-library.git", "type": "git", "reference": "master" }}}'

- Luego de eso ya podes hacer

  composer require mjydh/mjydh-library

Si da error de ssl
 git config --global http.sslverify false

Inspirado en
https://stackoverflow.com/questions/12954051/use-php-composer-to-clone-git-repo
https://stackoverflow.com/questions/21181231/server-certificate-verification-failed-cafile-etc-ssl-certs-ca-certificates-c
https://alanstorm.com/composer-path-repositories/