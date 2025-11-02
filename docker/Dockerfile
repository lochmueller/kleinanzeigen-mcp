# Verwende das offizielle PHP 8.4 CLI-Image
FROM php:8.4-cli

# Setze das Arbeitsverzeichnis
WORKDIR /app

# Systemabhängigkeiten installieren (z.B. git, unzip, etc.)
RUN apt-get update && apt-get install -y \
    git \
    unzip \
    libicu-dev \
    libzip-dev \
    zip \
    && docker-php-ext-install intl zip

# Installiere Composer
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

# Kopiere den Projektinhalt in das Image
COPY . /app

# Installiere Abhängigkeiten
RUN composer install --no-dev --optimize-autoloader

# Exponiere Port 8032
EXPOSE 8032

# Symfony Server starten
CMD ["php", "-S", "0.0.0.0:8032", "-t", "public"]
