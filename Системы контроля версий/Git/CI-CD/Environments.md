# Environments (Окружения)

## Что такое Environments

Environments - это логические окружения для развертывания приложения.

**Типичные окружения:**
- Development - разработка
- Staging - тестирование
- Production - продакшн

## Базовое использование

```yaml
deploy-staging:
  stage: deploy
  script:
    - ./deploy.sh staging
  environment:
    name: staging
    url: https://staging.example.com
```

## Параметры environment

### name

Имя окружения.

```yaml
environment:
  name: production
```

### url

URL окружения (отображается в UI).

```yaml
environment:
  name: production
  url: https://example.com
```

### on_stop

Job для остановки окружения.

```yaml
deploy:
  environment:
    name: review
    on_stop: stop_review

stop_review:
  environment:
    name: review
    action: stop
  when: manual
```

### action

Действие с окружением.

```yaml
# Запуск окружения
deploy:
  environment:
    name: production
    action: start  # По умолчанию

# Остановка окружения
stop:
  environment:
    name: production
    action: stop
```

### auto_stop_in

Автоматическая остановка через время.

```yaml
deploy-review:
  environment:
    name: review/$CI_COMMIT_REF_SLUG
    auto_stop_in: 1 day
```

## Динамические окружения

### Review Apps

Создание временного окружения для каждого MR.

```yaml
review:
  stage: deploy
  script:
    - ./deploy-review.sh $CI_COMMIT_REF_SLUG
  environment:
    name: review/$CI_COMMIT_REF_SLUG
    url: https://$CI_COMMIT_REF_SLUG.review.example.com
    on_stop: stop_review
    auto_stop_in: 1 week
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"

stop_review:
  stage: deploy
  script:
    - ./stop-review.sh $CI_COMMIT_REF_SLUG
  environment:
    name: review/$CI_COMMIT_REF_SLUG
    action: stop
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
      when: manual
```

### Feature окружения

```yaml
deploy-feature:
  stage: deploy
  script:
    - ./deploy.sh $CI_COMMIT_REF_SLUG
  environment:
    name: feature/$CI_COMMIT_REF_SLUG
    url: https://$CI_COMMIT_REF_SLUG.feature.example.com
  rules:
    - if: $CI_COMMIT_BRANCH =~ /^feature\/.*/
      when: manual
```

## Защищенные окружения

Settings → CI/CD → Environments → Protected Environments

**Ограничения:**
- Только определенные роли могут деплоить
- Только защищенные ветки/теги
- Требуется утверждение

```yaml
deploy-production:
  stage: deploy
  script:
    - ./deploy.sh
  environment:
    name: production
    url: https://example.com
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
      when: manual
```

## Deployment tiers

Уровни окружений для организации.

```yaml
deploy-production:
  environment:
    name: production
    deployment_tier: production

deploy-staging:
  environment:
    name: staging
    deployment_tier: staging

deploy-development:
  environment:
    name: development
    deployment_tier: development
```

**Доступные tiers:**
- `production`
- `staging`
- `testing`
- `development`
- `other`

## Примеры для разных сценариев

### Простой деплой на три окружения

```yaml
stages:
  - test
  - deploy

test:
  stage: test
  script:
    - npm test

deploy-dev:
  stage: deploy
  script:
    - ./deploy.sh dev
  environment:
    name: development
    url: https://dev.example.com
    deployment_tier: development
  rules:
    - if: $CI_COMMIT_BRANCH == "develop"

deploy-staging:
  stage: deploy
  script:
    - ./deploy.sh staging
  environment:
    name: staging
    url: https://staging.example.com
    deployment_tier: staging
  rules:
    - if: $CI_COMMIT_BRANCH == "develop"
      when: manual

deploy-production:
  stage: deploy
  script:
    - ./deploy.sh production
  environment:
    name: production
    url: https://example.com
    deployment_tier: production
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
      when: manual
```

### Kubernetes деплой

```yaml
deploy-k8s:
  stage: deploy
  image: bitnami/kubectl:latest
  script:
    - kubectl config set-cluster k8s --server="$KUBE_URL" --insecure-skip-tls-verify=true
    - kubectl config set-credentials admin --token="$KUBE_TOKEN"
    - kubectl config set-context default --cluster=k8s --user=admin
    - kubectl config use-context default
    - kubectl set image deployment/myapp myapp=$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
    - kubectl rollout status deployment/myapp
  environment:
    name: production
    url: https://example.com
    kubernetes:
      namespace: production
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
      when: manual
```

### Docker Compose деплой

```yaml
deploy-compose:
  stage: deploy
  before_script:
    - mkdir -p ~/.ssh
    - echo "$SSH_PRIVATE_KEY" > ~/.ssh/id_rsa
    - chmod 600 ~/.ssh/id_rsa
  script:
    - scp docker-compose.yml $SERVER_USER@$SERVER_HOST:/var/www/
    - scp .env.production $SERVER_USER@$SERVER_HOST:/var/www/.env
    - ssh $SERVER_USER@$SERVER_HOST "cd /var/www && docker-compose pull && docker-compose up -d"
  environment:
    name: production
    url: https://example.com
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
      when: manual
```

## Переменные окружения

### Scope переменных

Settings → CI/CD → Variables → Environment scope

```yaml
deploy:
  script:
    - echo "API_KEY: $API_KEY"
    - echo "DATABASE_URL: $DATABASE_URL"
  environment:
    name: $ENVIRONMENT
```

**В UI можно задать:**
- `API_KEY` для `production`
- `API_KEY` для `staging`
- `DATABASE_URL` для `production`
- `DATABASE_URL` для `staging`

### Использование в скрипте

```yaml
deploy:
  script:
    - |
      if [ "$CI_ENVIRONMENT_NAME" == "production" ]; then
        echo "Deploying to production"
        ./deploy.sh --prod
      else
        echo "Deploying to staging"
        ./deploy.sh --staging
      fi
  environment:
    name: $ENVIRONMENT
```

## Rollback (откат)

### Ручной откат

В UI: Deployments → Environments → Rollback

### Автоматический откат при ошибке

```yaml
deploy:
  stage: deploy
  script:
    - ./deploy.sh
    - ./healthcheck.sh || (./rollback.sh && exit 1)
  environment:
    name: production
```

## История деплоев

GitLab хранит историю всех деплоев:
- Deployments → Environments
- Можно посмотреть кто, когда и какой коммит задеплоил
- Можно откатиться на предыдущую версию

## Deployment freeze periods

Запрет деплоя в определенные периоды.

Settings → CI/CD → Deploy freezes

**Пример:**
- Каждую пятницу 18:00 - 23:59
- Праздничные дни
- Технические работы

## Мониторинг окружений

### Интеграция с Prometheus

```yaml
deploy:
  environment:
    name: production
    url: https://example.com
    metrics:
      - prometheus: 'avg(rate(http_requests_total[5m]))'
```

## Лучшие практики

**Именование:**
- Используйте понятные имена: `production`, `staging`, `development`
- Для динамических: `review/$CI_COMMIT_REF_SLUG`

**URL:**
- Всегда указывайте URL окружения
- Для Review Apps используйте переменные

**Безопасность:**
- Используйте Protected Environments для production
- Требуйте ручное подтверждение для критичных окружений
- Используйте переменные с environment scope

**Автоматизация:**
- Автоматический деплой для dev/staging
- Ручной деплой для production
- Auto-stop для review apps

**Организация:**
```yaml
# Хорошо
environment:
  name: production
  url: https://example.com
  deployment_tier: production
  on_stop: stop_production

# Плохо
environment: production
```

Environments помогают управлять деплоями и отслеживать состояние приложения.
