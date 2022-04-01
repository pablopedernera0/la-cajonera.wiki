 Ejecutar el siguiente comando

  composer config repositories.mjydh '{"type": "package", "package": { "name": "mjydh/mjydh-library", "version": "1.0", "source": {          "url": "https://git.santafe.gov.ar/mjydh/mjydh-library.git", "type": "git", "reference": "master" }}}'

- Luego de eso ya podes hacer

  composer require mjydh/mjydh-library

Si da error de ssl
 git config --global http.sslverify false