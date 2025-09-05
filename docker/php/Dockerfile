FROM php:8.2-fpm-alpine

# Instalar dependências do sistema
RUN apk update && apk add \
    zip \
    unzip \
    curl \
    libpng-dev \
    libzip-dev \
    oniguruma-dev \
    libxml2-dev \
    mysql-client

# Instalar extensões PHP
RUN docker-php-ext-install \
    pdo_mysql \
    mbstring \
    exif \
    pcntl \
    bcmath \
    gd \
    zip

# Instalar Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# Criar usuário e grupo para compatibilidade de permissões
RUN addgroup -g 1000 www && \
    adduser -u 1000 -G www -s /bin/sh -D www

# Definir diretório de trabalho
WORKDIR /var/www/html

# Alterar proprietário do diretório de trabalho
RUN chown www:www /var/www/html

# Usar o usuário www
USER www

# Expor porta 9000
EXPOSE 9000

CMD ["php-fpm"]