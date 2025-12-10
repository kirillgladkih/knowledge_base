# Docker в CI/CD

## Использование Docker образов

GitLab CI/CD использует Docker для изоляции окружения выполнения jobs.

## Глобальный образ

Образ для всех jobs по умолчанию.

```yaml
image: php:8.2-cli

stages:
  - test

test:
  script:
    - php -v
    - composer install
    - ./vendor/bin/phpunit
```

## Разные образы для разных jobs

```yaml
stages:
  - build
  - test

build-php:
  stage: build
  image: php:8.2
  script:
    - composer install

build-node:
  stage: build
  image: node:18
  script:
    - npm install
    - npm run build

test-php:
  stage: test
  image: php:8.2
  script:
    - ./vendor/bin/phpunit

test-node:
  stage: test
  image: node:18
  script:
    - npm test
```

## Популярные образы

### PHP

```yaml
# PHP 8.2 CLI
image: php:8.2-cli

# PHP 8.2 с Apache
image: php:8.2-apache

# PHP с расширениями
image: php:8.2
before_script:
  - docker-php-ext-install pdo pdo_mysql
```

### Node.js

```yaml
# Node 18
image: node:18

# Node 20 Alpine (меньше размер)
image: node:20-alpine
```

### Python

```yaml
image: python:3.11
```

### Composer

```yaml
image: composer:latest
script:
  - composer install
```

## Services (Дополнительные контейнеры)

Запуск дополнительных сервисов для тестов.

### MySQL

```yaml
test-with-mysql:
  image: php:8.2
  services:
    - mysql:8.0
  variables:
    MYSQL_DATABASE: test_db
    MYSQL_ROOT_PASSWORD: secret
    DB_HOST: mysql
  script:
    - apt-get update && apt-get install -y default-mysql-client
    - while ! mysqladmin ping -h mysql --silent; do sleep 1; done
    - php artisan migrate --env=testing
    - ./vendor/bin/phpunit
```

### PostgreSQL

```yaml
test-with-postgres:
  image: php:8.2
  services:
    - postgres:15
  variables:
    POSTGRES_DB: test_db
    POSTGRES_USER: testuser
    POSTGRES_PASSWORD: secret
    DB_HOST: postgres
  script:
    - php artisan migrate --env=testing
    - ./vendor/bin/phpunit
```

### Redis

```yaml
test-with-redis:
  image: php:8.2
  services:
    - redis:latest
  variables:
    REDIS_HOST: redis
  script:
    - php artisan test
```

## Несколько services одновременно

```yaml
integration-test:
  image: php:8.2
  services:
    - mysql:8.0
    - redis:latest
    - mailhog/mailhog:latest
  variables:
    MYSQL_DATABASE: test_db
    MYSQL_ROOT_PASSWORD: secret
    DB_HOST: mysql
    REDIS_HOST: redis
    MAIL_HOST: mailhog
  script:
    - php artisan test
```

## Docker-in-Docker (dind)

Сборка Docker образов внутри CI/CD.

```yaml
build-docker:
  stage: build
  image: docker:latest
  services:
    - docker:dind
  variables:
    DOCKER_TLS_CERTDIR: "/certs"
  script:
    - docker build -t myapp:latest .
    - docker push myapp:latest
```

## Кастомный Dockerfile

Создание собственного образа для CI/CD.

```dockerfile
# Dockerfile.ci
FROM php:8.2-cli

# Установка расширений
RUN docker-php-ext-install pdo pdo_mysql

# Установка Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# Установка Node.js
RUN curl -fsSL https://deb.nodesource.com/setup_18.x | bash -
RUN apt-get install -y nodejs

WORKDIR /app
```

```yaml
# .gitlab-ci.yml
image: registry.gitlab.com/mygroup/myproject/ci-image:latest

test:
  script:
    - composer install
    - npm install
    - npm run build
    - ./vendor/bin/phpunit
```

## Переменные для Docker

```yaml
variables:
  DOCKER_DRIVER: overlay2
  DOCKER_TLS_CERTDIR: "/certs"

build:
  image: docker:latest
  services:
    - docker:dind
  script:
    - docker build -t app .
```

## Оптимизация образов

### Использование Alpine

```yaml
# Меньше размер, быстрее загрузка
image: node:18-alpine

test:
  script:
    - npm ci
    - npm test
```

### Кеширование слоев

```yaml
build:
  image: docker:latest
  services:
    - docker:dind
  script:
    - docker pull $CI_REGISTRY_IMAGE:latest || true
    - docker build --cache-from $CI_REGISTRY_IMAGE:latest -t $CI_REGISTRY_IMAGE:latest .
    - docker push $CI_REGISTRY_IMAGE:latest
```

## GitLab Container Registry

Использование встроенного registry.

```yaml
build-and-push:
  stage: build
  image: docker:latest
  services:
    - docker:dind
  script:
    - echo $CI_REGISTRY_PASSWORD | docker login -u $CI_REGISTRY_USER --password-stdin $CI_REGISTRY
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA .
    - docker tag $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA $CI_REGISTRY_IMAGE:latest
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
    - docker push $CI_REGISTRY_IMAGE:latest
```

**Встроенные переменные:**
- `$CI_REGISTRY` - адрес registry
- `$CI_REGISTRY_IMAGE` - полное имя образа
- `$CI_REGISTRY_USER` - пользователь
- `$CI_REGISTRY_PASSWORD` - пароль

Docker обеспечивает изолированное и воспроизводимое окружение для CI/CD.
