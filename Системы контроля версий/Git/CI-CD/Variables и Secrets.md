# Variables и Secrets

## Переменные в GitLab CI/CD

Переменные позволяют передавать данные в jobs без хардкода в коде.

## Встроенные переменные

GitLab предоставляет множество предопределенных переменных.

```yaml
deploy:
  script:
    - echo "Branch: $CI_COMMIT_BRANCH"
    - echo "Commit: $CI_COMMIT_SHA"
    - echo "Author: $CI_COMMIT_AUTHOR"
    - echo "Project: $CI_PROJECT_NAME"
    - echo "Pipeline ID: $CI_PIPELINE_ID"
```

### Основные переменные

**Информация о коммите:**
- `CI_COMMIT_SHA` - полный хеш коммита
- `CI_COMMIT_SHORT_SHA` - короткий хеш (8 символов)
- `CI_COMMIT_BRANCH` - имя ветки
- `CI_COMMIT_TAG` - имя тега (если есть)
- `CI_COMMIT_MESSAGE` - сообщение коммита
- `CI_COMMIT_AUTHOR` - автор коммита

**Информация о проекте:**
- `CI_PROJECT_ID` - ID проекта
- `CI_PROJECT_NAME` - имя проекта
- `CI_PROJECT_PATH` - полный путь проекта
- `CI_PROJECT_DIR` - директория проекта
- `CI_PROJECT_URL` - URL проекта

**Информация о pipeline:**
- `CI_PIPELINE_ID` - ID pipeline
- `CI_PIPELINE_IID` - внутренний ID
- `CI_PIPELINE_SOURCE` - источник запуска

**Информация о job:**
- `CI_JOB_ID` - ID задачи
- `CI_JOB_NAME` - имя задачи
- `CI_JOB_STAGE` - stage задачи

**GitLab Registry:**
- `CI_REGISTRY` - адрес container registry
- `CI_REGISTRY_IMAGE` - имя образа
- `CI_REGISTRY_USER` - пользователь
- `CI_REGISTRY_PASSWORD` - пароль

## Кастомные переменные

### В .gitlab-ci.yml

```yaml
variables:
  APP_ENV: production
  DATABASE_URL: "mysql://user:pass@localhost/db"
  NODE_VERSION: "18"

deploy:
  script:
    - echo "Deploying to $APP_ENV"
    - echo "Database: $DATABASE_URL"
    - echo "Node: $NODE_VERSION"
```

### Переопределение в job

```yaml
variables:
  ENVIRONMENT: staging

deploy-production:
  variables:
    ENVIRONMENT: production
  script:
    - echo "Deploying to $ENVIRONMENT"

deploy-staging:
  script:
    - echo "Deploying to $ENVIRONMENT"  # staging
```

## Переменные в UI

Settings → CI/CD → Variables

### Добавление переменной

1. Key - имя переменной (например, `API_KEY`)
2. Value - значение
3. Type - Variable или File
4. Environment scope - для каких окружений
5. Flags:
   - Protected - только для защищенных веток
   - Masked - скрывать в логах

### Использование

```yaml
deploy:
  script:
    - curl -H "Authorization: Bearer $API_KEY" https://api.example.com
```

## Защищенные переменные

Видны только для защищенных веток (main, production).

```yaml
deploy:
  script:
    - echo "Using secret: $SECRET_KEY"
  only:
    - main
```

**Настройка:**
- Settings → CI/CD → Variables
- Отметить "Protected variable"

## Masked переменные

Значение скрывается в логах pipeline.

```yaml
deploy:
  script:
    - echo $MASKED_SECRET  # Будет показано как [masked]
    - curl -u admin:$MASKED_PASSWORD https://api.example.com
```

**Требования:**
- Минимум 8 символов
- Только Base64 символы
- Не должно совпадать с другими переменными

## File переменные

Переменная создается как временный файл.

```yaml
deploy:
  script:
    - cat $SSH_PRIVATE_KEY  # Путь к файлу
    - ssh -i $SSH_PRIVATE_KEY user@server
```

**Настройка в UI:**
- Type: File
- Value: содержимое файла

## Environment Scope

Переменные для конкретных окружений.

**В UI можно создать:**
- `API_KEY` для production
- `API_KEY` для staging
- `API_KEY` для *

```yaml
deploy-production:
  environment:
    name: production
  script:
    - echo $API_KEY  # Значение для production

deploy-staging:
  environment:
    name: staging
  script:
    - echo $API_KEY  # Значение для staging
```

## Примеры использования

### SSH ключ для деплоя

```yaml
deploy:
  before_script:
    - mkdir -p ~/.ssh
    - echo "$SSH_PRIVATE_KEY" > ~/.ssh/id_rsa
    - chmod 600 ~/.ssh/id_rsa
    - ssh-keyscan -H $SERVER_HOST >> ~/.ssh/known_hosts
  script:
    - ssh $SSH_USER@$SERVER_HOST "cd /var/www && git pull"
```

**Переменные в UI:**
- `SSH_PRIVATE_KEY` (Type: File, Protected, Masked)
- `SSH_USER`
- `SERVER_HOST`

### API токены

```yaml
deploy:
  script:
    - |
      curl -X POST https://api.example.com/deploy \
        -H "Authorization: Bearer $API_TOKEN" \
        -d '{"version": "'$CI_COMMIT_SHA'"}'
```

**Переменная в UI:**
- `API_TOKEN` (Protected, Masked)

### Database credentials

```yaml
test:
  services:
    - mysql:8.0
  variables:
    MYSQL_ROOT_PASSWORD: $DB_ROOT_PASSWORD
    MYSQL_DATABASE: test_db
  script:
    - php artisan migrate --env=testing
    - ./vendor/bin/phpunit
```

**Переменная в UI:**
- `DB_ROOT_PASSWORD` (Protected, Masked)

### AWS credentials

```yaml
deploy-to-s3:
  script:
    - apt-get update && apt-get install -y awscli
    - aws s3 sync ./dist s3://$S3_BUCKET/
  variables:
    AWS_ACCESS_KEY_ID: $AWS_KEY
    AWS_SECRET_ACCESS_KEY: $AWS_SECRET
    AWS_DEFAULT_REGION: us-east-1
```

**Переменные в UI:**
- `AWS_KEY` (Protected, Masked)
- `AWS_SECRET` (Protected, Masked)
- `S3_BUCKET`

## Приоритет переменных

От высшего к низшему:

1. Trigger variables (при ручном запуске)
2. Job-level variables
3. Global variables в .gitlab-ci.yml
4. UI variables (Settings)
5. Предопределенные переменные GitLab

```yaml
variables:
  MY_VAR: global  # Приоритет 3

job1:
  variables:
    MY_VAR: job-level  # Приоритет 2 - используется это
  script:
    - echo $MY_VAR  # job-level
```

## Отладка переменных

```yaml
debug:
  script:
    - echo "=== All CI variables ==="
    - env | grep CI_
    - echo "=== Custom variables ==="
    - echo "APP_ENV: $APP_ENV"
    - echo "DATABASE_URL: $DATABASE_URL"
```

## Лучшие практики

**Безопасность:**
- Никогда не храните секреты в .gitlab-ci.yml
- Используйте Protected для production
- Используйте Masked для паролей и токенов
- Используйте File для приватных ключей

**Организация:**
- Группируйте переменные по окружениям
- Используйте префиксы (AWS_, DB_, API_)
- Документируйте необходимые переменные в README

**Примеры:**
```yaml
# .gitlab-ci.yml
# Required variables (set in Settings → CI/CD → Variables):
# - SSH_PRIVATE_KEY: SSH key for deployment
# - API_TOKEN: API authentication token
# - DB_PASSWORD: Database password
```

Переменные - ключевой инструмент для безопасной и гибкой настройки CI/CD.
