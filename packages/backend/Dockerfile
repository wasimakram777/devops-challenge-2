FROM phpswoole/swoole:php8.3-alpine

RUN apk add --no-cache git unzip bash \
 && php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');" \
 && php composer-setup.php --install-dir=/usr/local/bin --filename=composer \
 && rm composer-setup.php

WORKDIR /app
COPY packages/backend/composer.json /app/composer.json
RUN composer install --no-dev --no-interaction --prefer-dist || true

COPY packages/backend/ /app/
RUN composer install --no-interaction --prefer-dist

ENV HTTP_HOST=0.0.0.0
ENV HTTP_PORT=8080
EXPOSE 8080

CMD ["php", "bin/server.php"]
