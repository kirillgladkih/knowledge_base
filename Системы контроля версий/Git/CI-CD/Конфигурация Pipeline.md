# Конфигурация Pipeline

## Файл .gitlab-ci.yml

Конфигурация CI/CD хранится в корне репозитория в файле `.gitlab-ci.yml`.

## Базовая структура

```yaml
# Определение этапов
stages:
  - build
  - test
  - deploy

# Job для сборки
build-job:
  stage: build
  script:
    - echo "Building application..."
    - npm install
    - npm run build

# Job для тестов
test-job:
  stage: test
  script:
    - echo "Running tests..."
    - npm test

# Job для деплоя
deploy-job:
  stage: deploy
  script:
    - echo "Deploying to production..."
    - ./deploy.sh
  only:
    - main
```

## Stages (Этапы)

Определение последовательности выполнения.

```yaml
stages:
  - prepare
  - build
  - test
  - deploy
  - cleanup
```

**Правила:**
- Jobs выполняются в порядке stages
- Jobs внутри одного stage выполняются параллельно
- Следующий stage запускается только после успешного завершения предыдущего

## Jobs (Задачи)

### Простой job

```yaml
my-job:
  script:
    - echo "Hello World"
    - npm install
    - npm test
```

### Job с параметрами

```yaml
test-job:
  stage: test
  image: node:18
  before_script:
    - npm install
  script:
    - npm test
  after_script:
    - echo "Tests completed"
  only:
    - main
    - develop
```

### Параметры job

**script** - команды для выполнения (обязательно)
```yaml
script:
  - composer install
  - ./vendor/bin/phpunit
```

**before_script** - команды перед script
```yaml
before_script:
  - apt-get update
  - apt-get install -y git
```

**after_script** - команды после script (всегда выполняются)
```yaml
after_script:
  - echo "Job finished"
  - ./cleanup.sh
```

**stage** - этап выполнения
```yaml
stage: test
```

**image** - Docker образ
```yaml
image: php:8.2
```

**tags** - теги для выбора runner
```yaml
tags:
  - docker
  - linux
```

## Пример для PHP/Laravel

```yaml
stages:
  - build
  - test
  - deploy

# Установка зависимостей
composer:
  stage: build
  image: php:8.2
  script:
    - curl -sS https://getcomposer.org/installer | php
    - php composer.phar install --no-dev --prefer-dist
  artifacts:
    paths:
      - vendor/
    expire_in: 1 hour

# Тесты
phpunit:
  stage: test
  image: php:8.2
  dependencies:
    - composer
  script:
    - cp .env.example .env
    - php artisan key:generate
    - ./vendor/bin/phpunit

# Деплой
deploy-production:
  stage: deploy
  script:
    - ssh user@server "cd /var/www && git pull && php artisan migrate --force"
  only:
    - main
```

## Пример для Node.js

```yaml
stages:
  - install
  - build
  - test

install:
  stage: install
  image: node:18
  script:
    - npm ci
  artifacts:
    paths:
      - node_modules/
    expire_in: 1 hour

build:
  stage: build
  image: node:18
  dependencies:
    - install
  script:
    - npm run build
  artifacts:
    paths:
      - dist/
    expire_in: 1 day

test:
  stage: test
  image: node:18
  dependencies:
    - install
  script:
    - npm test
```

## Скрытые jobs (templates)

Jobs начинающиеся с `.` не выполняются, используются как шаблоны.

```yaml
.common-script:
  before_script:
    - apt-get update
    - apt-get install -y git

test-1:
  extends: .common-script
  script:
    - npm test

test-2:
  extends: .common-script
  script:
    - composer test
```

## Валидация конфигурации

GitLab проверяет синтаксис `.gitlab-ci.yml` автоматически.

**Локальная проверка:**
- CI/CD → Pipelines → CI Lint
- Вставить YAML и проверить

Правильная конфигурация pipeline - основа успешного CI/CD.
