
ARG ORO_BASELINE_VERSION=master-latest
ARG ORO_IMAGE_FROM=harborio.oro.cloud/oro-platform-public/init
# copy: the application is copied into the image. mount: the image has no application, compose mounts the source
# folder at /var/www/oro (ORO_CODE=mount, compose-code-mount.yaml). The build then does not read the build context.
ARG ORO_CODE=copy

FROM ${ORO_IMAGE_FROM}:${ORO_BASELINE_VERSION} AS base

ARG ORO_IMAGE_FROM
ARG ORO_BASELINE_VERSION

ENV ORO_APP_FOLDER=/var/www/oro \
    ORO_USER=root \
    ORO_USER_RUNTIME=www-data

LABEL com.oroinc.orocloud.app="/var/www/oro" \
    com.oroinc.orocloud.image_type="init-app" \
    org.opencontainers.image.title="Application init image" \
    org.opencontainers.image.description="Application init image. Used for configure web server, php-fpm services" \
    org.opencontainers.image.authors="ORO Inc." \
    org.opencontainers.image.vendor="ORO Inc." \
    org.opencontainers.image.url="https://github.com/laboro/dev/blob/master/docker-build/docker/README.md" \
    org.opencontainers.image.documentation="https://github.com/laboro/dev/blob/master/docker-build/docker/README.md" \
    org.opencontainers.image.base.name="${ORO_IMAGE_FROM}:${ORO_BASELINE_VERSION}"

FROM base AS code-copy

RUN --mount=type=bind,target=/source <<EOR
    set -exo pipefail
    rsync -a --delete --exclude-from=/source/.rsync-exclude-prod --chmod=D755,F644 --chown="$ORO_USER":"$ORO_USER" /source/ $ORO_APP_FOLDER
    find $ORO_APP_FOLDER -xtype l -delete
    chmod +x "$ORO_APP_FOLDER"/bin/*
    mkdir -p "$ORO_APP_FOLDER"/var/{data,cache,logs,sessions,maintenance,multihost} "$ORO_APP_FOLDER"/public/media
    chown -R "$ORO_USER_RUNTIME":"$ORO_USER_RUNTIME" "$ORO_APP_FOLDER"/var/{data,cache,logs,sessions,maintenance,multihost} 2>/dev/null
    chown -R "$ORO_USER_RUNTIME":"$ORO_USER_RUNTIME" "$ORO_APP_FOLDER"/public/media 2>/dev/null
    chown -R "$ORO_USER_RUNTIME":"$ORO_USER" /var/log/php-fpm
    chown -R "$ORO_USER":"$ORO_USER_RUNTIME" /var/lib/php/{opcache,session,wsdlcache}
EOR

FROM base AS code-mount

# The folders stay in the image, hidden by the mount of the source folder: a volume mounted on one of them takes
# their owner (www-data) when it is created.
RUN <<EOR
    set -exo pipefail
    mkdir -p "$ORO_APP_FOLDER"/var/{data,cache,logs,sessions,maintenance,multihost} "$ORO_APP_FOLDER"/public/media
    chown -R "$ORO_USER_RUNTIME":"$ORO_USER_RUNTIME" "$ORO_APP_FOLDER"/var/{data,cache,logs,sessions,maintenance,multihost} "$ORO_APP_FOLDER"/public/media
    chown -R "$ORO_USER_RUNTIME":"$ORO_USER" /var/log/php-fpm
    chown -R "$ORO_USER":"$ORO_USER_RUNTIME" /var/lib/php/{opcache,session,wsdlcache}
EOR

FROM code-${ORO_CODE}

WORKDIR $ORO_APP_FOLDER
