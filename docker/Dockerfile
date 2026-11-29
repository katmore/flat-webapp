# syntax=docker/dockerfile:1
# Local development only. Application and dependencies are mounted at runtime.
FROM php:8.0.30-apache@sha256:c87b4c94d53b35520467b6d026f38656ab9a6d446fa3a0fbba1bc633125f9ad2
# Newer bullseye-security entries currently have no downloadable artifacts.
# The main archive version is the newest obtainable for this PHP 8.0 base.
ARG APACHE_DEBIAN_VERSION=2.4.62-1~deb11u1
# Configure in one layer so Docker storage drivers need fewer filesystem copies.
RUN --mount=type=bind,source=apache.conf,target=/tmp/apache.conf \
    --mount=type=bind,source=zz-errors.ini,target=/tmp/zz-errors.ini \
    --mount=type=secret,id=proxy_ca,mode=0444 <<'CONFIGURE'
set -eu
# Keep APT signature checks and TLS verification enabled. The CA is a build input.
task_ca=/etc/ssl/certs/ca-certificates.crt
if [ -f /run/secrets/proxy_ca ]; then task_ca=/run/secrets/proxy_ca; fi
for file in /etc/apt/sources.list /etc/apt/sources.list.d/*.list /etc/apt/sources.list.d/*.sources; do
    if [ -f "$file" ]; then
        sed -i 's|http://deb.debian.org|https://deb.debian.org|g;s|http://security.debian.org|https://security.debian.org|g' "$file"
    fi
done
apt-get -o Acquire::https::CaInfo="$task_ca" -o APT::Update::Error-Mode=any update
DEBIAN_FRONTEND=noninteractive apt-get -o Acquire::https::CaInfo="$task_ca" install -y --no-install-recommends \
    "apache2=$APACHE_DEBIAN_VERSION" "apache2-bin=$APACHE_DEBIAN_VERSION" \
    "apache2-data=$APACHE_DEBIAN_VERSION" "apache2-utils=$APACHE_DEBIAN_VERSION"
rm -rf /var/lib/apt/lists/* /var/cache/apt/archives/*.deb
test "$(dpkg-query -W -f='${Version}' apache2)" = "$APACHE_DEBIAN_VERSION"
cp /tmp/apache.conf /etc/apache2/sites-available/000-default.conf
cp /usr/local/etc/php/php.ini-development /usr/local/etc/php/php.ini
cp /tmp/zz-errors.ini /usr/local/etc/php/conf.d/zz-errors.ini
a2enmod rewrite headers
apache2ctl -t
mkdir -p /var/www/webapp
php -r 'if (PHP_VERSION !== "8.0.30" || error_reporting() !== E_ALL || ini_get("display_errors") || !ini_get("log_errors")) { throw new RuntimeException("Unexpected development PHP configuration"); } echo "Verified PHP ".PHP_VERSION." development server configuration\n";'
CONFIGURE
WORKDIR /var/www/webapp
