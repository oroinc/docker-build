# Docker Compose configurations to run and test the application

Below is the configuration for docker compose and configuration files for services, in addition to `.env`, where all the variables required for the services and the application are specified.

## Types of environment
The environments for CE (Community Edition) and EE (Enterprise Edition) are different. The `ORO_CE` variable is used to select the desired environment.
Set `ORO_CE=yes` to use the environment for CE (Community Edition). Used in conjunction with the desired application image.

Additionally, you can configure which optional services will be enabled and which implementation to use by setting service variables. These variables affect which include files are used (for example: compose-file-storage-${ORO_FILE_STORAGE:-mongo}.yaml, compose-${ORO_MQ_SERVICE:-rmq}.yaml, etc.).
Examples:

Enable services for Enterprise Edition (enabled by default)
```
ORO_FILE_STORAGE_SERVICE=mongo
ORO_MQ_SERVICE=rmq
ORO_PDF_CONVERSION_SERVICE=gotenberg
ORO_SEARCH_SERVICE=es
```

Enable and disable services for Community Edition
```
ORO_FILE_STORAGE_SERVICE=file
ORO_MQ_SERVICE=no
ORO_PDF_CONVERSION_SERVICE=no
ORO_SEARCH_SERVICE=no
```

### Multihost
Multihost operations are not supported: no service processes the multihost operation files, and the application runs with multihost disabled (`ORO_MULTIHOST_ENABLED=false`, the default). Do not set `ORO_MULTIHOST_ENABLED=true`: operations such as the schema update of extended entities would wait for a response until the timeout.

## This configuration allows you to perform the following actions:

1. Install application
1. Create init image
1. Init application with init image
1. Run application
1. Run functional test
1. Run behat test
1. Get the total test execution time from the statistics database

## Requirements
You must have images with the application. See docker-build/docker/README.md for more details.

If you already have an init image, use it to restore data. If not, install the application. Init images allows quickly restore database, ES indexes, mongo data.
You can use images built on CI with a PR or other branches.

## Configuration
All configuration of scripts and applications is described using variables specified in `.env`. Additionally, the application has `.env-build` , which keeps specific settings for every application. You can also set some variables through the environment variables.

The file contains several sections of variables:

1. Common variables used in the CI to specify the names of images, versions, the application name, users, folders, timeouts, etc.
2. Variables used to configure the application.
3. Variables used to configure a specific service: database, Elasticsearch, RMQ, Redis, mail, etc.

### SSL certificate
For SSL, a special web service `waf-behat` or `waf` is used. For more details, [see](https://gitlab.oro.cloud/orocloud-devops/oro-cloud-docker/-/blob/master/jenkins/nginx-waf/oel8/README.md)

The certificates are signed by one CA. The `pki-init` service runs before the other services and prepares it:
- If the `CAROOT` variable points to a folder on the host with `rootCA.pem` and `rootCA-key.pem` (the files of [mkcert](https://github.com/FiloSottile/mkcert)), this CA is used. It replaces a CA from a previous run. The folder is mounted read-only and is not changed. If the files are missing, the key does not match the certificate, or the certificate is not a CA, `pki-init` fails and the stack does not start.
- Otherwise, the CA from a previous run is used, or a new CA is created in `ORO_CAROOT` (the `etc-pki` volume).

`pki-init` adds the CA to the trust store in the `etc-pki` volume, which the services of the application, behat and chrome mount. `waf-init` signs the certificate of nginx with this CA.

To make the browser on the host trust the application, use your own CA: install it on the host with `mkcert -install`, uncomment the `CAROOT` variable in the `.env` file and point it to the folder of the CA (`mkcert -CAROOT`).
For more details, see https://web.dev/articles/how-to-use-local-https.

> **NOTE:** `waf-init` does not run again while the `nginx-waf` volume contains the result of a previous run. After a change of the CA, remove the volume (`docker compose down -v`), otherwise nginx keeps the certificate of the previous CA.

### TLS for Redis, RabbitMQ, Elasticsearch, PostgreSQL, SMTP and Gotenberg
TLS is off by default (`ORO_SERVICES_TLS=` is empty in the `.env` file): the application connects to Redis, RabbitMQ, Elasticsearch, PostgreSQL, SMTP and Gotenberg over plain connections. To turn TLS on, set `ORO_SERVICES_TLS=tls` and `ORO_MAIL_SERVICE=mailpit` in the `.env` file or in the environment: `ORO_SERVICES_TLS=tls ORO_MAIL_SERVICE=mailpit docker compose up ...`. With TLS on, the application connects over TLS only and the plain ports are closed.

- `pki-init` issues one certificate for `session-storage`, `mq` and `search-engine`, signed by the CA above.
- The DSN over TLS are in `.env-ce-no-tls` (EE) and `.env-ce-yes-tls` (CE). They are loaded after `.env-ce-no` / `.env-ce-yes` and override only the DSN: `rediss://`, `amqps://` (port 5671) and `https://` (Elasticsearch, and Gotenberg on the same port 3000), with `ssl[cafile]=/etc/oro-services-tls/ca.pem`. For PostgreSQL, `ORO_DB_DSN` has `sslmode=verify-full&sslrootcert=/etc/oro-services-tls/ca.pem`, and `PGSSLMODE` / `PGSSLROOTCERT` make `psql` and `pg_dump` of the entrypoints (backup, restore) use TLS too.
- The TLS of the servers is in `compose-tls-*.yaml`. Elasticsearch runs with security enabled and anonymous access as `superuser`, because it ignores TLS without security.
- PostgreSQL accepts TCP connections with TLS only (`hostnossl ... reject` in its `pg_hba.conf`); the local socket stays for its own entrypoint. The image keeps its entrypoint and command: `postgres/tls.sh` in `docker-entrypoint-initdb.d` takes the files from `ORO_DB_SSL_CERT_FILE`, `ORO_DB_SSL_KEY_FILE` and `ORO_DB_SSL_CA_FILE` and adds only the `pg_hba.conf` lines that are not there yet. PostgreSQL refuses a key that others can read, so `pki-init` issues `db-key.pem` of `root:999` with mode `0640` next to `server-key.pem`.
- The `mail` service is MailCatcher by default (`ORO_MAIL_SERVICE=mailcatcher`). MailCatcher has no TLS, so TLS needs Mailpit (`ORO_MAIL_SERVICE=mailpit`); with MailCatcher, compose fails with `compose-tls-mail-mailcatcher.yaml: no such file or directory`. Both have SMTP on port 1025 and the web UI and API on port 1080 (`ORO_MAILER_WEB_URL`, over HTTPS with TLS), and the Behat email client uses the API of the selected service (`ORO_MAILER_WEB_TYPE`). The Behat email client supports Mailpit since 7.0.6. Mailpit has one SMTP port 1025, so one TLS mode at a time: `ORO_MAILER_TLS_MODE=starttls` (default, `ORO_MAILER_DSN=smtp://mail:1025?require_tls=1&ssl[cafile]=...`) or `ORO_MAILER_TLS_MODE=tls` (implicit TLS, `smtps://mail:1025?ssl[cafile]=...`). Change `ORO_MAILER_DSN` together with the mode.
- Redis and Dragonfly require the password `ORO_REDIS_PASSWORD` (set in `.env-ce-*-tls`), because Dragonfly does not start with TLS and without authentication. The DSN contain it: `rediss://:<password>@session-storage:6379/...`.

To check the connections, run `redis-cli --tls --cacert /etc/oro-services-tls/ca.pem -h localhost ping` in `session-storage`, or `curl --cacert /etc/oro-services-tls/ca.pem https://search-engine:9200` (or `https://pdf-conversion:3000/health`) in a service of the application, or `psql "host=db user=$ORO_DB_USER dbname=$ORO_DB_NAME sslmode=verify-full sslrootcert=/etc/oro-services-tls/ca.pem"` in `db`.

> **NOTE:** `tls` and an empty value are the only supported values. Do not set `ORO_SERVICES_TLS=no` to turn TLS off: the names of include files are built from the value, and compose fails with `compose-no-...yaml: no such file or directory`. Set it empty instead.

> **NOTE:** The application caches the DSN. After you turn TLS on or off, run `restore` or `warmup-cache` again.

### Data of the services in memory
By default (`ORO_SERVICES_TMPFS=tmpfs` in the `.env` file), PostgreSQL, MongoDB, Elasticsearch, RabbitMQ and Redis/Dragonfly keep their data in memory (tmpfs) instead of the volume of the image or the container layer on disk. This removes their disk I/O, which matters on CI nodes with several environments at once. The data is lost when the container stops, restarts or is recreated, including a restart after a crash and a recreation after a change of its configuration; consecutive `docker compose up` calls in the same project keep it, because the services stay running. Each tmpfs can grow up to half of the RAM of the host (the default size), and its pages count against the memory of the container. To keep the data on disk, set the variable empty in the `.env` file or in the environment: `ORO_SERVICES_TMPFS= docker compose up ...`.

- The tmpfs of each service is in `compose-tmpfs-*.yaml`: `compose-tmpfs-db.yaml`, `compose-tmpfs-file-storage-mongo.yaml`, `compose-tmpfs-es.yaml`, `compose-tmpfs-rmq.yaml`, `compose-tmpfs-session-storage.yaml` and `compose-tmpfs-cache.yaml` (the cache of the application and of Behat, see below). Redis and Dragonfly both keep their data in `/data`. `compose-tmpfs-file-storage-file.yaml` is empty: with `ORO_FILE_STORAGE_SERVICE=file` there is no file storage service.
- The named volumes of the application `var_data`, `public_storage`, `private_storage` and others stay on disk. In the prod folder mode the application tree is read from the image (see below), and in the dev folder mode it is a folder of the host, so memory would not reduce disk I/O for it. Also, a tmpfs volume of the local driver is unmounted, and its data is lost, as soon as no container uses it, so the content would not survive from `install` or `restore` to the services that use it.
- The volume `cache` is a bind mount of a folder in the memory of the host: `${ORO_CACHE_TMPFS_PATH:-/dev/shm/oro-cache}/<project>`, one folder for each compose project (`compose-tmpfs-cache.yaml`). The service `cache-init` creates the folder, gives it to the user `www-data` and empties it after `docker compose down -v` (it keeps the content after a plain `down`, and between `up restore` and `up behat`), before any service that mounts the volume starts, so no extra step is needed before `docker compose up`. After a reboot of the host the folder is gone, and the services with a restart policy cannot start until the next `docker compose up`, which runs `cache-init` again. `docker compose down -v` does not remove the folder: `cache-init` empties it on the next `up` after `down -v`, and until then, or until a reboot of the host, it stays in memory. The folders share `/dev/shm` with its other users (the memory limit of `/dev/shm` is the one of the host: half of the RAM by default), and there is one for each project name: `du -sh <base>/*` shows what they hold. Remove a folder by hand with `sudo rm -rf <base>/<project>`, where `<base>` is the value of `ORO_CACHE_TMPFS_PATH` in the `.env` file or in the environment, or `/dev/shm/oro-cache` (the folder belongs to `www-data` of the container, hence `sudo`). The CI pipeline removes the default base folder `/dev/shm/oro-cache` in `cleanDocker`; a folder under a custom `ORO_CACHE_TMPFS_PATH` is not removed by it. `restore` and `restore-test` copy the cache of the install, which the init image carries (see `docker-build/docker/README.md`), into `var/cache`, so into this folder. `backup` and `backup-test` take the cache of the install from this folder as the build context `oro-cache` (see `docker-build/docker/README.md`).
- The cache folder is one for each compose project and is not shared between the projects of a node, although the cache of one build is the same for all of them. `restore` writes into it even when the cache is already warm: it runs the console commands of the application and `cache:warmup`, which removes and rewrites files, so the projects that start together would remove and write the same files at the same time. The functional tests write into it while they run (the cache pools and the sessions of the `test` environment, under `var/cache/test`), and each project has its own database, so one project would read what another one cached. And `docker compose down -v` of one project makes `cache-init` empty the folder on the next `up`, which would take the cache away from the other projects while their tests run. A cache shared by the projects is possible only as a read-only one, with a `restore` that does not warm it up, and that does not fit the functional tests, `install`, `update` and `warmup-cache`.
- The cache of the `behat` service (`/var/www/oro/var/cache` of the test image) is a tmpfs of the container, instead of `var/cache` in the container layer of the test image. In the dev folder mode `/var/www/oro` is the host folder `oro_test`: with the tmpfs on, it replaces the `var/cache` of that folder; with the tmpfs off (`ORO_SERVICES_TMPFS` empty), `behat` writes the cache into `oro_test/var/cache` of the host, written by `www-data` of the container, ignored by git and kept after `docker compose down -v`. Remove it by hand after code changes or when a clean cache is needed.
- **Prod folder mode (the default): the application from the image.** The services `volume-init`, `restore`, `install`, `update`, `warmup-cache`, `php-fpm-app`, `web`, `ws`, `consumer` and `cron` read `/var/www/oro` straight from the application image, read-only, with an image mount (`type: image`, `subpath: var/www/oro`; `compose-prod.yaml`), instead of a copy in the volume `oro_app`. There is no copy, no memory for it and no step before `docker compose up`, and no service mounts the volume `oro_app` in this mode. The init image is built FROM the application image of the same tag, so `update` and `warmup-cache` run on the tree of their own code. It needs Docker Compose 2.35.0 or later (`image.subpath`) and a Docker Engine with image mounts; with an older version `docker compose` stops with an error, and only the dev folder mode (`ORO_DOCKER_FOLDER_MODE=dev`, host folders) can be used. The Docker documentation names the containerd image store as a requirement; on the master branch the image mount was tested on Docker Engine 29.9.3 and Compose 5.7.1 with the overlay2 storage driver, where it works; it has not been tested with the images of this branch. Writable for these services under `/var/www/oro`: the volumes `logs` (`var/logs`, which `docker cp` reads after a container exits) and `sessions` (`var/sessions`, used when the application keeps its sessions in files: `ORO_SESSION_DSN=native:`, as the CE environment does; with Redis it stays empty), `var/cache` (the volume `cache`; not in `volume-init`), `var/maintenance` (`consumer`, `cron`, `php-fpm-app`, `web`, `ws` and `warmup-cache` share the volume `maintenance_folder`; `update` has its own tmpfs), and the storage: with the default MongoDB file storage `consumer` has `var/data` (the volume `var_data`), `install` and `update` have it too (the volume `private_storage`), and nothing is mounted at `public/media`; with `ORO_FILE_STORAGE_SERVICE=file` `restore`, `install`, `update`, `warmup-cache`, `php-fpm-app`, `web`, `ws`, `consumer` and `cron` have `public/media` and `var/data` (the volumes `public_storage` and `private_storage`). Everything else under `/var/www/oro` is read-only for these services, so an application that keeps its files locally must run with `ORO_FILE_STORAGE_SERVICE=file` (as the applications without MongoDB storage already do in their `.env-build`).
  - `update` takes the global lock and the maintenance lock in its own `var/maintenance` (a tmpfs of the container), not in the volume that the services share: the Composer script of the application does not release the global lock, and `web` answers 503 while it exists. `install` and `update` also have a writable `var/data` (the volume `private_storage`, because the installer checks it): with the `file` storage it is the volume of the storage file, with the MongoDB storage only these two services use it. `warmup-cache` does not need `var/data`. A project created earlier may still have an unused volume `<project>_oro_app`: remove it with `docker volume rm <project>_oro_app`. With `ORO_IMAGE_TAG_OLD`, `restore` runs the init image of the old tag against the application of the new tag (the image mount of `ORO_IMAGE_TAG`), as `volume-init` did with `oro_app` before. The cache of the install of that old init image was built for the old code, so it is not used then: `restore` and `restore-test` get `ORO_IMAGE_TAG_OLD` in their environment and warm up the cache as before.
  - Dev folder mode (`ORO_DOCKER_FOLDER_MODE=dev`): `oro_app` and `oro_test` are folders of the host (`compose-dev.yaml`), as before, and the services read and write them; the image mount is not used.

> **NOTE:** After `ORO_SERVICES_TMPFS` is turned on or off for an existing project, and for a project created before the cache was moved to memory, run `docker compose down -v` first: the volume `cache` of the project is recreated only then.

> **NOTE:** `tmpfs` and an empty value are the only supported values. Do not set `ORO_SERVICES_TMPFS=no`: the names of include files are built from the value, and compose fails with `compose-no-...yaml: no such file or directory`. Set it empty instead.

## Actions

> **NOTE:** Before running, edit `.env` and set the ORO_IMAGE and ORO_IMAGE_TAG variables to what image and tag to use. The name of image can get from `.env-build` in application source.

> **NOTE:** If there is a completed build on jenkins, you can specify the appropriate tag in ORO_IMAGE_TAG variables in the `.env` file and use the images built on jenkins. In this case, you can skip the installation and backup and immediately start with the restore.

### Install application
Install application in prod mode:
```
docker compose up install
```
Install application for test mode:
```
docker compose up install-test
```

### Make init image
To save application data, you can prepare an init image that contains a database dump and file storage data. This image can then be easily used for initialization or recovery. The build takes the cache of the install from the cache folder of the project, so run it in the same project as `install`, after it.
```
   CACHEBUST=$(uuidgen) DB_IP=$(docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' docker-compose-db-1) FILE_STORAGE_IP=$(docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' docker-compose-file-storage-1) docker compose build backup
```

### Init application
```
docker compose up restore
```
> **NOTE:** If there is a completed build on jenkins, you can specify the appropriate tag in ORO_IMAGE_TAG variables in the `.env` file and use the images built on jenkins. In this case, you can skip the installation and backup and immediately start with the restore.

If localized images exist, you can specify the language in the ORO_LANGUAGE_SUFFIX variable to append to the init name of the restore image.
Example:
```
ORO_LANGUAGE_SUFFIX='-de' docker compose up restore
```
If you plan to run functional tests in the future, then you need to do restore-test
```
docker compose up restore-test
```

### Run application only web interface
```
docker compose up -d waf
```

### Run application with consumer and websocket services
```
docker compose up application
```

### Update application
Edit ORO_IMAGE_TAG variable in `.env`. Set new tag. Then run:
> **NOTE:** The app will be unavailable during the update. For docker compose, rollback is not supported. If there is important data, you need to make a new init image with the data included. In case the update fails, you can use it for recovery.

In the prod folder mode `update` and the other services read the application from the image of the new tag, so no volume has to be removed. Pull the application image of the new tag first (`docker pull <ORO_IMAGE>:<new tag>`), because it is the source of the image mounts. Then stop the services: `update` migrates the database, which they must not use meanwhile.

```
docker compose stop web php-fpm-app consumer ws cron
docker compose up -V update
docker compose up application
```

### Use local folder for development
When dealing with errors, it is important to be able to quickly edit the code and test it. Editing code in a Docker instance is inconvenient because the instances are recreated every time they are launched. To address this, a special mode (ORO_DOCKER_FOLDER_MODE=dev) is available. When activated, the code is copied to folders on the host and used from there. The file owner is set to the current user, giving developers the ability to conveniently edit the code and run tests immediately.

To enable this mode:
 - Edit the `.env` file and set variables:
```
ORO_DOCKER_FOLDER_MODE=dev
ORO_USER=1000
ORO_DOCKER_FOLDER_PATH=/home/user/tmp
```
Where 1000 is the user ID output from the`id -u` command.

 - Create two folders, `$ORO_DOCKER_FOLDER_PATH/oro_app` and `$ORO_DOCKER_FOLDER_PATH/oro_test`, into which the application will be copied. Two folders are necessary because there are two types of images used to run behat: one requires the `oro_app` folder for the application runtime image, and the other requires the `oro_test` folder for the application test images. For more details on the types of images, please refer to the `docker-build/docker/README.md` file.

> **NOTE:** In order for Docker to automatically copy the code into the folder at startup, the folders must be completely empty. If the folders are not empty, copying does not occur.
 
```
mkdir -p $ORO_DOCKER_FOLDER_PATH/oro_{app,test}
```

> **NOTE:** As a result of the operation of the application and tests, some files are created where the owner is the user `www-data`. To remove such files from the host, you must use `sudo` or delete as `root`.

### Run the application from the source folder (ORO_CODE=mount)
With `ORO_CODE=mount` the services read `/var/www/oro` from the source folder of the application on the host, instead of the copy in the image. The code is edited on the host and the running services use it without a new image. `copy` (the default) keeps the application in the image.

 - Build the application in the source folder: `vendor/` and the assets (see `scripts/README.md`: `scripts/composer.sh`). With the dev packages (the default command of `composer.sh`) for `ORO_ENV=dev` or for tests.
 - Build an application image without the application, it takes seconds and does not read the source folder:
```
docker buildx build --load --build-arg ORO_BASELINE_VERSION --build-arg ORO_CODE=mount -t ${ORO_IMAGE}:${ORO_IMAGE_TAG} -f .build/docker/Dockerfile .build/docker
```
 - Set `ORO_CODE=mount` in `.env` or in the environment. `ORO_SOURCE_PATH` is the source folder, relative to this folder; the default `../..` is the application that has docker-build as `.build`.

What changes (`compose-code-mount.yaml`):
 - `volume-init`, `web-init`, `install`, `install-test`, `restore`, `update`, `warmup-cache`, `php-fpm-app`, `web`, `ws`, `consumer` and `cron` mount the source folder read-only at `/var/www/oro`, over the image mount of the prod folder mode or the volume `oro_app` of the dev folder mode. The writable folders are the volumes of those modes, as before: the services never write to the source folder. The folders they are mounted on must exist in the source folder, because a read-only mount can't get new mount points: `var/cache`, `var/logs`, `var/sessions`, `var/data` and `var/maintenance`, and `public/media` with `ORO_FILE_STORAGE_SERVICE=file`.
 - `install-test` runs from the application image, with the code of the source folder: the test image has a copy of the application. It runs `php bin/console oro:install` itself, because the entrypoint of the application image has no `console` command. Its `var/logs` and `var/data` are tmpfs: in the copy mode they are written to the container.
 - `php-fpm-app`, `ws` and `consumer` check the files for changes (`PHP_OPCACHE_VALIDATE_TIMESTAMPS=1`). The cache of the application (`var/cache`) is not rebuilt by itself in the `prod` environment: clear it, or use `ORO_ENV=dev`.
 - `restore` does not copy the cache of the init image: it was built for the code of that image.

Not supported with `ORO_CODE=mount`: the build of init images (`backup`, `backup-test`: the build needs the application in the image) and the test services `functional-init`, `functional`, `behat-init`, `behat` and `behat-remote`, which run from the test image. The init images of a CI build of the same code can be used with `restore`.

> **NOTE:** `tmpfs` and an empty value of `ORO_SERVICES_TMPFS` work as before. Values of `ORO_CODE` other than `copy` and `mount` are not supported: the name of the include file is built from the value, and compose fails with `compose-code-...yaml: no such file or directory`.

### Enable xdebug

[Xdebug](https://xdebug.org) is an extension for PHP, and provides a range of features to improve the PHP development experience.

To enable the xdebug, edit the `.env` file and set variable (uncomment example):
```
ORO_DEBUGGER=-xdebug
```

It will include the required changes from `compose-xdebug.yaml`.

You can use the `XDEBUG_CONFIG` variable to setup the required options for xdebug extension. XDebug uses port 9003 to connect to IDE.

 - Install and configure in IDE:
   - [PHPStorm](https://www.jetbrains.com/help/phpstorm/configuring-xdebug.html#integrationWithProduct)
   - [VSCode](https://marketplace.visualstudio.com/items?itemName=xdebug.php-debug) For VSCode you can use example `.vscode/launch.json`


### Enable blackfire service

To enable the blackfire debugger:
 
 - Edit the `.env` file and set variables:
```
BLACKFIRE_SERVER_ID=XXXXXXXXX
BLACKFIRE_SERVER_TOKEN=XXXXXXXXXXX
```
 
 - Start the `blackfire` service:
```
docker compose up application
docker compose up -d blackfire
```

### Run functional test
> **NOTE:** To run functional tests, the application must be ready: - the `restore-test` or `install-test` action must be performed.

For functional and behat tests, it is possible to connect to the mysql statistics database and run tests in parallel on several nodes. This is the default mode of operation on CI. And before running tests on different nodes, you need to initialize them once. During initialization, a list of tests is created and written to the database. When running a test on a node, each node selects one test from the database, executes it, and the test time and the result is written to the database. And so it goes until all the tests are completed.

Mysql database, user, password must be pre-created and specified in `.env`. The necessary tables are created automatically.
Example:
```
ORO_DB_STAT_HOST=jenkins-dev.dev.oroinc.com
ORO_DB_STAT_NAME_FUNCTIONAL=dev_functional_stats
ORO_DB_STAT_NAME_BEHAT=dev_behat_stats
ORO_DB_STAT_USER=dev
# Password for access to statistic DB
# ORO_DB_STAT_PASSWORD
```

> **NOTE:**
`build_tag = '${ORO_IMAGE_TAG}${ORO_LOCAL_RUN}'`

Init functional test:
```
docker compose up functional-init
```

Then you can run in parallel 2 threads:
```
docker compose -p thread_1 up functional
docker compose -p thread_2 up functional
```

If you don't have a Mysql database or don't want to use the parallel test execution feature, you should set the ORO_FUNCTIONAL_ARGS variable:
```
ORO_FUNCTIONAL_ARGS=' ' docker compose up functional
```

After running the tests, if you need logs, junit reports, or other artifacts, you must copy them from the instance to the host:
```
docker ps -a --format '{{.Names}}' -f "name=.*_.*-functional-.*" | xargs -r -I {} bash -c "docker cp {}:/var/www/oro//var/logs ."
```

### Run behat test
> **NOTE:** To run behat tests, the application must be ready: - the `restore` or `install` action must be performed.

As well as for functional tests, a mysql database can be used to run tests in parallel on different nodes. See the database requirements for running functional tests.

Init behat test:
```
docker compose up behat-init
```

Then you can run in parallel 2 threads:
```
docker compose -p thread_1 up behat
docker compose -p thread_2 up behat
```

If you don't have a Mysql database or don't want to use the parallel test execution feature, you should set the ORO_BEHAT_ARGS variable:
```
ORO_BEHAT_ARGS=' ' docker compose up behat
```

To run only one test:
```
ORO_BEHAT_ARGS='src/Tests/Behat/Features/demo_smoke_test.feature' docker compose up behat
```

After running the tests, if you need logs, junit reports, or other artifacts, you must copy them from the instance to the host (if ORO_DOCKER_FOLDER_MODE=dev is not set up):
```
docker ps -a --format '{{.Names}}' -f "name=.*_.*-behat-.*" | xargs -r -I {} bash -c "docker cp {}:/var/www/oro//var/logs ."
```
