FROM php:8.3-fpm

# نصب اکستنشن‌ها و ابزارها
RUN apt-get update && apt-get install -y \
    git zip unzip libpng-dev libjpeg-dev libfreetype6-dev libonig-dev libxml2-dev default-mysql-client procps \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install pdo pdo_mysql mbstring xml gd bcmath

# نصب Composer
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

WORKDIR /var/www

# کپی composer.json و نصب وابستگی‌ها قبل از کپی کل پروژه (برای cache بهتر)
COPY composer.json composer.lock ./
# RUN composer install --no-interaction --prefer-dist --optimize-autoloader

# کپی کل پروژه
COPY . .

# دسترسی‌ها
RUN chown -R www-data:www-data /var/www && chmod -R 755 /var/www/storage

EXPOSE 9000
CMD ["php-fpm"]
