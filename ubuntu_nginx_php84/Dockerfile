FROM ubuntu:22.04 AS build-env

#if not set WORKDIR, each RUN & CMD & ADD & COPY ... need to run `cd /usr/local/src`
WORKDIR /usr/local/src

RUN nproc
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get -y update
RUN apt-get install -y wget
# 16.04 libreadline6-dev
# 18.04 libreadline-dev  add: libzip-dev
# Composer 2.11 在 Ubuntu 22.04 + libcurl-gnutls 7.81 上会误报 curl error 27
RUN apt-get install -y build-essential autoconf make automake bison libtool re2c libxml2-dev libssl-dev libfreetype6-dev libcurl4-openssl-dev libjpeg-dev libpng-dev libreadline-dev  pkg-config libzip-dev unzip
# for PHP 7.4
RUN apt-get install -y libsqlite3-dev libonig-dev
# 20.04 add: libpcre3-dev (for nginx)
RUN apt-get install -y libpcre3-dev

#http://nginx.org/en/download.html
ARG NGINX_VERSION=1.30.8
#https://www.php.net/
ARG PHP_VERSION=8.4.28
#https://github.com/php/pie/releases
ARG PIE_VERSION=1.6.1
#https://xdebug.org/ 安装xdebug扩展但是默认不开启
#https://xdebug.org/docs/compat
#https://github.com/xdebug/xdebug/releases
ARG XDEBUG_VERSION=3.5.3

#Add user  && download php and nginx source code
#    groupadd -r www && \
#    useradd -M -s /sbin/nologin -r -g www www && /sbin/usermod -u 1000 www && \
# -M, --no-create-home
# -m, --create-home   Create the user's home directory if it does not exist.
# composer install需要
#   Cannot create cache directory /home/www/.composer/cache/repo/https---packagist.org/, or directory is not writable. Proceeding without cache
#   Cannot create cache directory /home/www/.composer/cache/files/, or directory is not writable. Proceeding without cache
# for php pecl install *** autoconf
RUN useradd -m -s /sbin/nologin www
RUN wget -c -O nginx.tar.gz http://nginx.org/download/nginx-${NGINX_VERSION}.tar.gz
RUN tar -zxf nginx.tar.gz && rm -f nginx.tar.gz && \
     cd nginx-${NGINX_VERSION} && \
    ./configure --prefix=/usr/local/nginx \
    --user=www --group=www \
    --pid-path=/var/run/nginx.pid \
    --with-pcre \
    --without-mail_pop3_module \
    --without-mail_imap_module \
    --without-mail_smtp_module \
    --with-http_v2_module \
    --with-http_ssl_module \
    --with-http_gzip_static_module \
    --with-http_stub_status_module && \
    make -j$(nproc) > /dev/null && make install
#    --error-log-path=/var/log/nginx/error.log \
#    --http-log-path=/var/log/nginx/access.log \
#    --conf-path=/usr/local/nginx/nginx.conf \

RUN wget -c -O php.tar.gz http://php.net/distributions/php-${PHP_VERSION}.tar.gz
RUN tar zxf php.tar.gz && rm -f php.tar.gz && \
    cd php-${PHP_VERSION} && \
    ./buildconf && \
    ./configure --prefix=/usr/local/php \
    --with-config-file-path=/usr/local/php/etc \
    --with-config-file-scan-dir=/usr/local/php/etc/php.d \
    --with-fpm-user=www \
    --with-fpm-group=www \
    --with-mysqli \
    --with-pdo-mysql \
    --with-openssl \
    --enable-gd \
    --with-iconv \
    --with-zlib \
    --with-gettext \
    --with-curl \
    --with-jpeg \
    --with-freetype \
    --enable-fpm \
    --enable-xml \
    --enable-mbregex \
    --enable-mbstring \
    --enable-mysqlnd \
    --enable-sockets \
    --with-zip \
    --enable-soap \
    --enable-bcmath \
    --enable-exif \
    --enable-pcntl \
    --with-pear \
    --disable-cgi \
    --disable-phpdbg \
    && \
    make -j$(nproc) > /dev/null && make install;
#    --with-xmlrpc \  This extension is EXPERIMENTAL.
#    --with-mhash \
#    --disable-ctype \
#    --enable-shmop \
#    --enable-sysvsem \
#    --enable-ftp \
#   --without-pear    will remove pecl
# --enable-inline-optimization  PHP8.1移除了此编译选项：configure: WARNING: unrecognized options: --enable-inline-optimization

RUN cp ./php-${PHP_VERSION}/php.ini-production /usr/local/php/etc/php.ini && \
    mv /usr/local/php/etc/php-fpm.conf.default /usr/local/php/etc/php-fpm.conf && \
    mv /usr/local/php/etc/php-fpm.d/www.conf.default /usr/local/php/etc/php-fpm.d/www.conf  && \
    strip /usr/local/php/bin/php && \
    strip /usr/local/php/sbin/php-fpm && \
    strip /usr/local/nginx/sbin/nginx && \
    ln  -s  /usr/local/php/bin/php    /usr/local/bin/php && \
    ln  -s  /usr/local/php/bin/phpize    /usr/local/bin/phpize && \
    ln  -s  /usr/local/php/bin/pecl    /usr/local/bin/pecl && \
    ln  -s  /usr/local/php/bin/pear    /usr/local/bin/pear && \
    ln  -s  /usr/local/php/bin/php-config    /usr/local/bin/php-config
#RUN strip /usr/local/php/lib/php/extensions/no-debug-non-zts-20200930/opcache.so
RUN for tmp_file in /usr/local/php/lib/php/extensions/**/*;do strip $tmp_file; done;unset tmp_file;

# 要求：post_max_size ≥ upload_max_filesize
RUN sed -i 's/^;date\.timezone[ ]*=[ ]*/date\.timezone = Asia\/Shanghai/' /usr/local/php/etc/php.ini  && \
    sed -i 's/^session\.use_strict_mode = 0/session\.use_strict_mode = 1/' /usr/local/php/etc/php.ini  && \
    sed -i 's/^session\.cookie_httponly =$/session\.cookie_httponly = 1/' /usr/local/php/etc/php.ini && \
    sed -i 's/^memory_limit = 128M/memory_limit = 128M/' /usr/local/php/etc/php.ini && \
    sed -i 's/^expose_php = On/expose_php = Off/' /usr/local/php/etc/php.ini && \
    sed -i 's/^upload_max_filesize = 2M/upload_max_filesize = 100M/' /usr/local/php/etc/php.ini && \
    sed -i 's/^post_max_size = 8M/post_max_size = 100M/' /usr/local/php/etc/php.ini && \
    sed -i 's/^max_execution_time = 30/max_execution_time = 60/' /usr/local/php/etc/php.ini && \
    sed -i 's/^;request_terminate_timeout = 0/request_terminate_timeout = 120/' /usr/local/php/etc/php-fpm.d/www.conf && \
    sed -i 's/^listen = 127\.0\.0\.1:9000/listen = \/var\/run\/php-fpm\.sock/' /usr/local/php/etc/php-fpm.d/www.conf  && \
    sed -i 's/^;listen.owner = www/listen.owner = www/' /usr/local/php/etc/php-fpm.d/www.conf  && \
    sed -i 's/^;listen.group = www/listen.group = www/' /usr/local/php/etc/php-fpm.d/www.conf  && \
    sed -i 's/^;listen.mode = 0660/listen.mode = 0660/' /usr/local/php/etc/php-fpm.d/www.conf
#    sed -i 's/^;cgi\.fix_pathinfo[ ]*=[ ]*1/cgi\.fix_pathinfo=0/' /usr/local/php/etc/php.ini
#    sed -i 's/^;security\.limit_extensions .../default setting is safe/' /usr/local/php/etc/php-fpm.d/www.conf  && \
RUN wget -c -O /usr/local/bin/pie https://github.com/php/pie/releases/download/${PIE_VERSION}/pie.phar && \
    chmod +x /usr/local/bin/pie
RUN pie install --no-cache --skip-enable-extension "xdebug/xdebug:${XDEBUG_VERSION}"
# 默认不开启扩展，请自行开启：zend_extension=/usr/local/php/lib/php/extensions/no-debug-non-zts-20200930/xdebug.so >> /usr/local/php/etc/php.ini
RUN echo "#zend_extension=xdebug.so" >> /usr/local/php/etc/php.ini

# phpize need `/usr/local/php/include`; pecl安装扩展还需要依赖autoconf等工具
RUN rm -rf /usr/local/php/include

RUN ldd $(command -v php)

# amd64: /lib/x86_64-linux-gnu  arm64: /lib/aarch64-linux-gnu
# -L: 跟随 soname symlink，拷真实 .so（整目录 COPY 不会解引用，否则可能把悬空链接盖到 runtime）
RUN MULTIARCH="$(dpkg-architecture -qDEB_HOST_MULTIARCH)" && \
    mkdir -p /export/lib/${MULTIARCH} && \
    cp -L --preserve=timestamps,mode \
        /lib/${MULTIARCH}/libm.so.6 \
        /lib/${MULTIARCH}/libxml2.so.2 \
        /lib/${MULTIARCH}/libssl.so.3 \
        /lib/${MULTIARCH}/libcrypto.so.3 \
        /lib/${MULTIARCH}/libsqlite3.so.0 \
        /lib/${MULTIARCH}/libz.so.1 \
        /lib/${MULTIARCH}/libcurl.so.4 \
        /lib/${MULTIARCH}/libpng16.so.16 \
        /lib/${MULTIARCH}/libjpeg.so.8 \
        /lib/${MULTIARCH}/libfreetype.so.6 \
        /lib/${MULTIARCH}/libonig.so.5 \
        /lib/${MULTIARCH}/libzip.so.4 \
        /lib/${MULTIARCH}/libc.so.6 \
        /lib/${MULTIARCH}/libicuuc.so.70 \
        /lib/${MULTIARCH}/liblzma.so.5 \
        /lib/${MULTIARCH}/libnghttp2.so.14 \
        /lib/${MULTIARCH}/libidn2.so.0 \
        /lib/${MULTIARCH}/librtmp.so.1 \
        /lib/${MULTIARCH}/libssh.so.4 \
        /lib/${MULTIARCH}/libpsl.so.5 \
        /lib/${MULTIARCH}/libnettle.so.8 \
        /lib/${MULTIARCH}/libgnutls.so.30 \
        /lib/${MULTIARCH}/libgssapi_krb5.so.2 \
        /lib/${MULTIARCH}/libldap-2.5.so.0 \
        /lib/${MULTIARCH}/liblber-2.5.so.0 \
        /lib/${MULTIARCH}/libzstd.so.1 \
        /lib/${MULTIARCH}/libbrotlidec.so.1 \
        /lib/${MULTIARCH}/libbz2.so.1.0 \
        /lib/${MULTIARCH}/libicudata.so.70 \
        /lib/${MULTIARCH}/libstdc++.so.6 \
        /lib/${MULTIARCH}/libgcc_s.so.1 \
        /lib/${MULTIARCH}/libunistring.so.2 \
        /lib/${MULTIARCH}/libhogweed.so.6 \
        /lib/${MULTIARCH}/libgmp.so.10 \
        /lib/${MULTIARCH}/libp11-kit.so.0 \
        /lib/${MULTIARCH}/libtasn1.so.6 \
        /lib/${MULTIARCH}/libkrb5.so.3 \
        /lib/${MULTIARCH}/libk5crypto.so.3 \
        /lib/${MULTIARCH}/libcom_err.so.2 \
        /lib/${MULTIARCH}/libkrb5support.so.0 \
        /lib/${MULTIARCH}/libsasl2.so.2 \
        /lib/${MULTIARCH}/libbrotlicommon.so.1 \
        /lib/${MULTIARCH}/libffi.so.8 \
        /lib/${MULTIARCH}/libkeyutils.so.1 \
        /lib/${MULTIARCH}/libresolv.so.2 \
        /export/lib/${MULTIARCH}/

FROM ubuntu:22.04
COPY --from=build-env /usr/local/nginx /usr/local/nginx
COPY --from=build-env /usr/local/php /usr/local/php

# for dev
#COPY --from=build-env /usr/local/src/dependencies.txt /usr/local/src/dependencies.txt

COPY --from=build-env /export/lib /lib

#overwrite nginx.conf
ADD conf/nginx.conf /usr/local/nginx/conf/nginx.conf
ADD conf/default_server.conf /etc/nginx/conf.d/default_server.conf
ADD start.sh /start.sh

# /var/lib/apt/lists is huge
RUN useradd -m -s /sbin/nologin www && \
    mkdir /var/log/nginx && \
    mkdir -p /etc/nginx/conf.d && \
    mkdir -p /app/web && chown -R www:www /app && \
    ln  -s  /usr/local/php/bin/php    /usr/local/bin/php && \
    ln  -s  /usr/local/php/bin/phpize    /usr/local/bin/phpize && \
    ln  -s  /usr/local/php/bin/pecl    /usr/local/bin/pecl && \
    ln  -s  /usr/local/php/bin/pear    /usr/local/bin/pear && \
    ln  -s  /usr/local/php/bin/php-config    /usr/local/bin/php-config && \
    ln  -s  /usr/local/nginx/sbin/nginx    /usr/local/sbin/nginx && \
    chmod 755 /start.sh

RUN apt-get update && apt-get install -y ca-certificates && apt-get clean && rm -rf /var/lib/apt/lists/*

WORKDIR /app
VOLUME ["/app"]

#Set port
EXPOSE 80 443

#Start it
ENTRYPOINT ["/start.sh"]

#Start web server
#CMD ["/bin/bash", "/start.sh"]
