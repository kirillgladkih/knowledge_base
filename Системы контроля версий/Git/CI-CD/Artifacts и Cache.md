
## Artifacts (Артефакты)

Артефакты - файлы, создаваемые jobs и передаваемые следующим jobs.

## Базовое использование

```yaml
build:
  stage: build
  script:
    - npm run build
  artifacts:
    paths:
      - dist/
      - public/
```

### Использование в следующем job

```yaml
build:
  stage: build
  script:
    - npm run build
  artifacts:
    paths:
      - dist/

deploy:
  stage: deploy
  dependencies:
    - build
  script:
    - ls dist/  # Артефакты доступны
    - rsync -av dist/ user@server:/var/www/
```

## Параметры artifacts

### paths

Какие файлы сохранять.

```yaml
artifacts:
  paths:
    - dist/
    - build/
    - "*.jar"
    - logs/*.log
```

### expire_in

Срок хранения артефактов.

```yaml
artifacts:
  paths:
    - dist/
  expire_in: 1 week
```

**Варианты:**
- `30 mins`
- `1 hour`
- `1 day`
- `1 week`
- `1 month`
- `never`

### when

Когда сохранять артефакты.

```yaml
test:
  script:
    - npm test
  artifacts:
    paths:
      - coverage/
      - logs/
    when: always  # Всегда, даже при ошибке
```

**Значения:**
- `on_success` - только при успехе (по умолчанию)
- `on_failure` - только при ошибке
- `always` - всегда

### name

Имя архива с артефактами.

```yaml
artifacts:
  name: "build-$CI_COMMIT_REF_SLUG"
  paths:
    - dist/
```

### exclude

Исключить файлы из артефактов.

```yaml
artifacts:
  paths:
    - dist/
  exclude:
    - dist/**/*.map
    - dist/tmp/
```

## Отчеты (Reports)

### JUnit отчеты

```yaml
test:
  stage: test
  script:
    - ./vendor/bin/phpunit --log-junit report.xml
  artifacts:
    reports:
      junit: report.xml
```

### Coverage отчеты

```yaml
test:
  stage: test
  script:
    - ./vendor/bin/phpunit --coverage-cobertura=coverage.xml
  coverage: '/^\s*Lines:\s*\d+.\d+\%/'
  artifacts:
    reports:
      coverage_report:
        coverage_format: cobertura
        path: coverage.xml
```

### Dotenv артефакты

Передача переменных между jobs.

```yaml
build:
  stage: build
  script:
    - echo "BUILD_VERSION=1.2.3" >> build.env
    - echo "BUILD_TIME=$(date)" >> build.env
  artifacts:
    reports:
      dotenv: build.env

deploy:
  stage: deploy
  script:
    - echo "Deploying version $BUILD_VERSION"
    - echo "Built at $BUILD_TIME"
```

## Cache (Кеш)

Кеш - временное хранилище для ускорения выполнения jobs.

**Разница artifacts vs cache:**
- **Artifacts** - для передачи результатов между jobs
- **Cache** - для ускорения повторных запусков

## Базовое использование

```yaml
cache:
  paths:
    - vendor/
    - node_modules/

test:
  script:
    - composer install
    - npm install
    - npm test
```

## Параметры cache

### key

Уникальный ключ для кеша.

```yaml
cache:
  key: "$CI_COMMIT_REF_SLUG"
  paths:
    - vendor/
```

**Динамические ключи:**
```yaml
# По ветке
cache:
  key: "$CI_COMMIT_REF_SLUG"

# По файлу зависимостей
cache:
  key:
    files:
      - composer.lock
  paths:
    - vendor/

# Комбинация
cache:
  key: "$CI_COMMIT_REF_SLUG-$CI_JOB_NAME"
```

### policy

Политика использования кеша.

```yaml
# Pull-push (по умолчанию) - скачать и загрузить
build:
  cache:
    key: deps
    paths:
      - vendor/
    policy: pull-push
  script:
    - composer install

# Pull - только скачать
test:
  cache:
    key: deps
    paths:
      - vendor/
    policy: pull
  script:
    - ./vendor/bin/phpunit
```

### when

Когда сохранять кеш.

```yaml
cache:
  paths:
    - node_modules/
  when: on_success  # Только при успехе (по умолчанию)
```

## Примеры для разных технологий

### PHP Composer

```yaml
cache:
  key:
    files:
      - composer.lock
  paths:
    - vendor/

composer-install:
  script:
    - composer install --prefer-dist --no-progress
```

### Node.js NPM

```yaml
cache:
  key:
    files:
      - package-lock.json
  paths:
    - node_modules/
    - .npm/

npm-install:
  script:
    - npm ci --cache .npm --prefer-offline
```

### Python pip

```yaml
cache:
  key:
    files:
      - requirements.txt
  paths:
    - .pip-cache/

install:
  script:
    - pip install --cache-dir .pip-cache -r requirements.txt
```

### Go modules

```yaml
cache:
  key: go-mod
  paths:
    - .go/pkg/mod/

build:
  variables:
    GOPATH: $CI_PROJECT_DIR/.go
  script:
    - go build
```

## Глобальный и локальный cache

```yaml
# Глобальный для всех jobs
cache:
  key: global
  paths:
    - vendor/

# Переопределение для конкретного job
special-job:
  cache:
    key: special
    paths:
      - vendor/
      - custom/
  script:
    - composer install
```

## Несколько кешей

```yaml
test:
  cache:
    - key:
        files:
          - composer.lock
      paths:
        - vendor/
    - key:
        files:
          - package-lock.json
      paths:
        - node_modules/
  script:
    - composer install
    - npm ci
    - npm run build
    - ./vendor/bin/phpunit
```

## Очистка кеша

### В UI

Settings → CI/CD → Clear runner caches

### В pipeline

```yaml
clear-cache:
  stage: .pre
  script:
    - echo "Clearing cache"
  cache: {}
  when: manual
```

## Полный пример с artifacts и cache

```yaml
# Глобальный кеш
cache:
  key: laravel-$CI_COMMIT_REF_SLUG
  paths:
    - vendor/
    - node_modules/

stages:
  - prepare
  - build
  - test

# Установка зависимостей
composer:
  stage: prepare
  script:
    - composer install --prefer-dist --no-progress
  cache:
    key:
      files:
        - composer.lock
    paths:
      - vendor/
    policy: pull-push

npm:
  stage: prepare
  script:
    - npm ci
  cache:
    key:
      files:
        - package-lock.json
    paths:
      - node_modules/
    policy: pull-push

# Сборка
build:
  stage: build
  script:
    - npm run build
  cache:
    key:
      files:
        - package-lock.json
    paths:
      - node_modules/
    policy: pull
  artifacts:
    paths:
      - public/build/
    expire_in: 1 day

# Тесты
test:
  stage: test
  script:
    - ./vendor/bin/phpunit --log-junit report.xml --coverage-cobertura coverage.xml
  cache:
    key:
      files:
        - composer.lock
    paths:
      - vendor/
    policy: pull
  artifacts:
    when: always
    reports:
      junit: report.xml
      coverage_report:
        coverage_format: cobertura
        path: coverage.xml
```

## Лучшие практики

**Artifacts:**
- Используйте для передачи результатов сборки
- Устанавливайте разумный `expire_in`
- Используйте `exclude` для больших ненужных файлов
- Для отчетов используйте `reports`

**Cache:**
- Используйте для зависимостей (vendor, node_modules)
- Используйте `key` с файлами зависимостей
- Используйте `policy: pull` для jobs без установки
- Не кешируйте артефакты сборки

Правильное использование artifacts и cache значительно ускоряет pipeline.
