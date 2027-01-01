FROM wordpress:7.2.0-php8.6-apache@sha256:2458404f40501779c5d7951588bf92e029490e648b4914523ef75b9ff4e4dcf6
LABEL org.opencontainers.image.authors="soulteary@gmail.com"

# Refs:
#  - https://soulteary.com/2024/04/21/wordpress-sqlite-docker-image-packaging-details.html
#  - https://soulteary.com/2024/04/22/turn-wordpress-into-a-baas-service-a-guide-to-wp-api-calls.html

# WP CLI
# https://github.com/wp-cli/wp-cli/blob/5a91c54f1ced8fac5486181bfd805083b22b7c96/php/WP_CLI/Runner.php#L1073C48-L1073C65
ENV WP_CLI_ALLOW_ROOT=1
ARG WP_CLI_VERSION=3.0.1
ARG WP_CLI_SHA256=9fa301a5a49818abc77f5a0c70656978487cefc53150c1abc3ac2562d733a161
RUN apt-get update && apt-get install -y --no-install-recommends less && \
    rm -rf /var/lib/apt/lists/* && \
    curl -fsSL --retry 4 "https://github.com/wp-cli/wp-cli/releases/download/v${WP_CLI_VERSION}/wp-cli-${WP_CLI_VERSION}.phar" -o /usr/local/bin/wp && \
    echo "${WP_CLI_SHA256}  /usr/local/bin/wp" | sha256sum -c - && \
    chmod +x /usr/local/bin/wp

# WP REST API
RUN echo "# Enable WP REST API, by @soulteary" >> /usr/src/wordpress/wp-config-docker.php
RUN echo "if ( ! defined( 'REST_REQUEST' ) ) { define('REST_REQUEST', true); }" >> /usr/src/wordpress/wp-config-docker.php
RUN php -l /usr/src/wordpress/wp-config-docker.php && wp --version | grep -F "WP-CLI ${WP_CLI_VERSION}"
