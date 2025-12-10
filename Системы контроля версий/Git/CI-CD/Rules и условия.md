# Rules и условия

## Управление запуском jobs

Контроль того, когда и как запускаются jobs.

## Only/Except (устаревший синтаксис)

### Only - запускать только для

```yaml
# Только для main
deploy-production:
  script:
    - ./deploy.sh
  only:
    - main

# Только для тегов
release:
  script:
    - ./release.sh
  only:
    - tags

# Для нескольких веток
deploy:
  script:
    - ./deploy.sh
  only:
    - main
    - develop
```

### Except - не запускать для

```yaml
# Исключить develop
build:
  script:
    - npm run build
  except:
    - develop

# Исключить feature ветки
test:
  script:
    - npm test
  except:
    - /^feature\/.*/
```

### Only/Except с паттернами

```yaml
# Только ветки начинающиеся с release/
release-job:
  script:
    - ./release.sh
  only:
    - /^release\/.*/

# Исключить временные ветки
test:
  script:
    - npm test
  except:
    - /^tmp\/.*/
    - /^wip\/.*/
```

## Rules (современный синтаксис)

Более мощная и гибкая система условий.

### Базовое использование

```yaml
# Запускать только на main
deploy:
  script:
    - ./deploy.sh
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
```

### Условия по ветке

```yaml
# Main ветка
deploy-production:
  script:
    - ./deploy-prod.sh
  rules:
    - if: $CI_COMMIT_BRANCH == "main"

# Develop ветка
deploy-staging:
  script:
    - ./deploy-staging.sh
  rules:
    - if: $CI_COMMIT_BRANCH == "develop"

# Feature ветки
feature-test:
  script:
    - npm test
  rules:
    - if: $CI_COMMIT_BRANCH =~ /^feature\/.*/
```

### Условия по тегам

```yaml
# Запускать для всех тегов
release:
  script:
    - ./release.sh
  rules:
    - if: $CI_COMMIT_TAG

# Для тегов версий (v1.0.0)
release-version:
  script:
    - ./release.sh
  rules:
    - if: $CI_COMMIT_TAG =~ /^v\d+\.\d+\.\d+$/
```

### Условия по изменениям файлов

```yaml
# Запускать если изменились PHP файлы
test-php:
  script:
    - ./vendor/bin/phpunit
  rules:
    - changes:
        - "**/*.php"
        - composer.json
        - composer.lock

# Запускать если изменились JS файлы
build-js:
  script:
    - npm run build
  rules:
    - changes:
        - "**/*.js"
        - "**/*.vue"
        - package.json
```

### When - когда запускать

```yaml
# Ручной запуск
deploy-production:
  script:
    - ./deploy.sh
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
      when: manual

# Отложенный запуск
delayed-job:
  script:
    - ./notify.sh
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
      when: delayed
      start_in: 30 minutes
```

**Значения when:**
- `on_success` - при успехе (по умолчанию)
- `manual` - ручной запуск
- `always` - всегда
- `never` - никогда
- `delayed` - отложенный запуск

### Allow_failure

```yaml
# Разрешить неудачу
optional-test:
  script:
    - npm run experimental-tests
  rules:
    - if: $CI_COMMIT_BRANCH == "develop"
      allow_failure: true
```

## Сложные условия

### Несколько условий (OR)

```yaml
deploy:
  script:
    - ./deploy.sh
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
    - if: $CI_COMMIT_BRANCH == "develop"
    - if: $CI_COMMIT_TAG
```

### Комбинированные условия (AND)

```yaml
deploy:
  script:
    - ./deploy.sh
  rules:
    - if: $CI_COMMIT_BRANCH == "main" && $CI_PIPELINE_SOURCE == "push"
    - if: $CI_COMMIT_TAG =~ /^v/ && $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

### Условия с переменными

```yaml
deploy:
  script:
    - ./deploy.sh
  rules:
    # Production
    - if: $CI_COMMIT_BRANCH == "main"
      variables:
        ENVIRONMENT: production
        DEPLOY_SERVER: prod.example.com
    # Staging
    - if: $CI_COMMIT_BRANCH == "develop"
      variables:
        ENVIRONMENT: staging
        DEPLOY_SERVER: staging.example.com
    # Feature - ручной запуск
    - if: $CI_COMMIT_BRANCH =~ /^feature\/.*/
      variables:
        ENVIRONMENT: feature
      when: manual
```

### Исключения в rules

```yaml
test:
  script:
    - npm test
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
    - if: $CI_MERGE_REQUEST_ID
    - if: $CI_COMMIT_TAG
      when: never  # Никогда не для тегов
```

## Merge Requests

```yaml
# Только для MR
mr-test:
  script:
    - npm test
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"

# Для MR и веток
test:
  script:
    - npm test
  rules:
    - if: $CI_MERGE_REQUEST_ID
    - if: $CI_COMMIT_BRANCH == "main"
    - if: $CI_COMMIT_BRANCH == "develop"
```

## Workflow rules

Глобальные правила для всего pipeline.

```yaml
# Запускать pipeline только для MR и защищенных веток
workflow:
  rules:
    - if: $CI_MERGE_REQUEST_ID
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
    - if: $CI_COMMIT_TAG

stages:
  - test
  - deploy

test:
  script:
    - npm test
```

### Запрет дублирования pipelines

```yaml
# Избежать двойного запуска для MR
workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH && $CI_OPEN_MERGE_REQUESTS
      when: never
    - if: $CI_COMMIT_BRANCH
```

## Exists - проверка существования файлов

```yaml
# Запускать если есть Dockerfile
build-docker:
  script:
    - docker build -t app .
  rules:
    - exists:
        - Dockerfile

# Запускать если есть тесты
test:
  script:
    - npm test
  rules:
    - exists:
        - tests/**/*.php
        - tests/**/*.js
```

## Практические примеры

### Деплой по окружениям

```yaml
deploy:
  script:
    - ./deploy.sh $ENVIRONMENT $SERVER
  rules:
    # Production - main ветка, ручной запуск
    - if: $CI_COMMIT_BRANCH == "main"
      variables:
        ENVIRONMENT: production
        SERVER: prod.example.com
      when: manual
    # Staging - develop ветка, автоматически
    - if: $CI_COMMIT_BRANCH == "develop"
      variables:
        ENVIRONMENT: staging
        SERVER: staging.example.com
    # Preview - feature ветки, ручной запуск
    - if: $CI_COMMIT_BRANCH =~ /^feature\/.*/
      variables:
        ENVIRONMENT: preview
        SERVER: preview.example.com
      when: manual
      allow_failure: true
```

### Тестирование

```yaml
# Быстрые тесты - всегда
unit-tests:
  script:
    - ./vendor/bin/phpunit --testsuite=Unit
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH

# Интеграционные тесты - только для MR и main
integration-tests:
  script:
    - ./vendor/bin/phpunit --testsuite=Integration
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == "main"

# E2E тесты - только для main, можно упасть
e2e-tests:
  script:
    - npm run test:e2e
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
      allow_failure: true
```

### Условный деплой

```yaml
deploy-production:
  script:
    - ./deploy.sh
  rules:
    # Автоматический деплой для хотфиксов
    - if: $CI_COMMIT_BRANCH =~ /^hotfix\/.*/
      when: on_success
    # Ручной деплой для main
    - if: $CI_COMMIT_BRANCH == "main"
      when: manual
    # Автоматический для тегов релизов
    - if: $CI_COMMIT_TAG =~ /^v\d+\.\d+\.\d+$/
      when: on_success
```

## Отладка rules

```yaml
debug-rules:
  script:
    - echo "Branch: $CI_COMMIT_BRANCH"
    - echo "Tag: $CI_COMMIT_TAG"
    - echo "MR: $CI_MERGE_REQUEST_ID"
    - echo "Source: $CI_PIPELINE_SOURCE"
  rules:
    - if: $CI_COMMIT_BRANCH
```

## Лучшие практики

**Используйте rules вместо only/except:**
- Более гибкие
- Поддержка переменных
- Лучшая читаемость

**Структурируйте условия:**
- Самые специфичные условия первыми
- Используйте `when: never` для исключений
- Группируйте похожие правила

**Документируйте сложную логику:**
```yaml
deploy:
  script:
    - ./deploy.sh
  rules:
    # Production: main branch, manual trigger required
    - if: $CI_COMMIT_BRANCH == "main"
      when: manual
    # Staging: develop branch, automatic
    - if: $CI_COMMIT_BRANCH == "develop"
```

Rules дают полный контроль над выполнением pipeline.
