# Utilisez une image Docker officielle pour PHP 7.4 avec Apache
FROM php:8.2.8-apache

# Durcissement sécurité : désactive register_argc_argv pour neutraliser
# CVE-2024-52301 (manipulation de l'environnement Laravel via la query string).
# Le correctif applicatif (laravel/framework >= 8.83.28) n'est pas retenu seul
# car la branche 8.x est en fin de vie et reste affectée par d'autres avis de
# sécurité ; la mitigation au niveau PHP ferme la condition d'exploitation.
# Réf : https://nvd.nist.gov/vuln/detail/CVE-2024-52301
RUN printf "register_argc_argv = Off\n" > "$PHP_INI_DIR/conf.d/zz-hardening.ini"

# Installez les extensions PHP nécessaires
RUN docker-php-ext-install pdo_mysql

RUN apt-get update && apt-get install -y git unzip p7zip-full

# Installez Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# Copiez les fichiers de l'application dans le conteneur
COPY . /var/www/html/

# Installez les dépendances de l'application
RUN composer install

RUN chown -R www-data:www-data /var/www/html/vendor /var/www/html/storage /var/www/html/bootstrap /var/www/html/public /var/www/html/app /var/www/html/config /var/www/html/routes /var/www/html/resources
RUN chmod -R 755 /var/www/html/vendor /var/www/html/storage /var/www/html/bootstrap /var/www/html/public /var/www/html/app /var/www/html/config /var/www/html/routes /var/www/html/resources

# Modifiez la configuration d'Apache pour pointer vers le répertoire public
ENV APACHE_DOCUMENT_ROOT /var/www/html/public
RUN sed -ri -e 's!/var/www/html!${APACHE_DOCUMENT_ROOT}!g' /etc/apache2/sites-available/*.conf
RUN sed -ri -e 's!/var/www/!${APACHE_DOCUMENT_ROOT}!g' /etc/apache2/apache2.conf /etc/apache2/conf-available/*.conf

# Activez le module Apache Rewrite
RUN a2enmod rewrite

# Exposez le port 80
EXPOSE 80