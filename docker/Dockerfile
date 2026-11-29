# syntax=docker/dockerfile:1
# Local development only. Application and dependencies are mounted at runtime.
FROM php:8.0.30-apache@sha256:c87b4c94d53b35520467b6d026f38656ab9a6d446fa3a0fbba1bc633125f9ad2
# Configure in one layer so Docker storage drivers need fewer filesystem copies.
RUN --mount=type=bind,source=apache.conf,target=/tmp/apache.conf \
    --mount=type=bind,source=zz-errors.ini,target=/tmp/zz-errors.ini <<'CONFIGURE'
set -eu
cp /tmp/apache.conf /etc/apache2/sites-available/000-default.conf
cp /usr/local/etc/php/php.ini-development /usr/local/etc/php/php.ini
cp /tmp/zz-errors.ini /usr/local/etc/php/conf.d/zz-errors.ini
a2enmod rewrite headers
apache2ctl -t
mkdir -p /var/www/webapp
php -r 'if (PHP_VERSION !== "8.0.30" || error_reporting() !== E_ALL || ini_get("display_errors") || !ini_get("log_errors")) { throw new RuntimeException("Unexpected development PHP configuration"); } echo "Verified PHP ".PHP_VERSION." development server configuration\n";'
CONFIGURE
WORKDIR /var/www/webapp
