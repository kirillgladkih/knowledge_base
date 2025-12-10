# Git Hooks

Hooks (хуки) - скрипты, которые Git автоматически запускает при определённых событиях.

## Что такое Hooks

Git hooks позволяют автоматизировать действия:
- Проверка кода перед коммитом
- Форматирование кода
- Запуск тестов
- Отправка уведомлений
- Валидация сообщений коммитов

## Типы Hooks

### Client-Side Hooks (на стороне клиента)

Выполняются на компьютере разработчика.

**Pre-commit** - перед созданием коммита
**Prepare-commit-msg** - перед открытием редактора сообщения
**Commit-msg** - после ввода сообщения
**Post-commit** - после создания коммита
**Pre-push** - перед отправкой на сервер
**Pre-rebase** - перед rebase

### Server-Side Hooks (на стороне сервера)

Выполняются на Git сервере.

**Pre-receive** - перед приёмом push
**Update** - для каждой обновляемой ветки
**Post-receive** - после успешного push

## Расположение Hooks

```bash
# Hooks находятся в
.git/hooks/

# Примеры (с расширением .sample - неактивны)
.git/hooks/pre-commit.sample
.git/hooks/commit-msg.sample
.git/hooks/pre-push.sample

# Для активации убрать .sample
mv .git/hooks/pre-commit.sample .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit
```

## Pre-commit Hook

Запускается перед созданием коммита. Может отменить коммит.

### Проверка синтаксиса

```bash
#!/bin/bash
# .git/hooks/pre-commit

# Проверка PHP файлов
for file in $(git diff --cached --name-only --diff-filter=ACM | grep '\.php$'); do
    php -l "$file"
    if [ $? -ne 0 ]; then
        echo "PHP syntax error in $file"
        exit 1
    fi
done

# Проверка JavaScript
for file in $(git diff --cached --name-only --diff-filter=ACM | grep '\.js$'); do
    npx eslint "$file"
    if [ $? -ne 0 ]; then
        echo "ESLint error in $file"
        exit 1
    fi
done

exit 0
```

### Форматирование кода

```bash
#!/bin/bash
# .git/hooks/pre-commit

# Форматирование с Prettier
FILES=$(git diff --cached --name-only --diff-filter=ACM | grep -E '\.(js|jsx|ts|tsx|css|json)$')

if [ -n "$FILES" ]; then
    echo "Formatting files with Prettier..."
    npx prettier --write $FILES
    git add $FILES
fi

exit 0
```

### Запуск тестов

```bash
#!/bin/bash
# .git/hooks/pre-commit

echo "Running tests..."

# PHP тесты
./vendor/bin/phpunit
if [ $? -ne 0 ]; then
    echo "Tests failed! Commit aborted."
    exit 1
fi

# JavaScript тесты
npm test
if [ $? -ne 0 ]; then
    echo "Tests failed! Commit aborted."
    exit 1
fi

echo "All tests passed!"
exit 0
```

### Проверка на TODO/FIXME

```bash
#!/bin/bash
# .git/hooks/pre-commit

# Проверка на TODO в staged файлах
if git diff --cached | grep -i "TODO\|FIXME"; then
    echo "Warning: Found TODO or FIXME in staged files"
    echo "Continue? (y/n)"
    read answer
    if [ "$answer" != "y" ]; then
        exit 1
    fi
fi

exit 0
```

## Commit-msg Hook

Проверяет сообщение коммита.

### Валидация формата сообщения

```bash
#!/bin/bash
# .git/hooks/commit-msg

COMMIT_MSG_FILE=$1
COMMIT_MSG=$(cat "$COMMIT_MSG_FILE")

# Проверка на минимальную длину
if [ ${#COMMIT_MSG} -lt 10 ]; then
    echo "Commit message too short (minimum 10 characters)"
    exit 1
fi

# Проверка формата Conventional Commits
PATTERN="^(feat|fix|docs|style|refactor|test|chore)(\(.+\))?: .+"
if ! echo "$COMMIT_MSG" | grep -qE "$PATTERN"; then
    echo "Invalid commit message format!"
    echo "Expected: type(scope): message"
    echo "Example: feat(auth): add login functionality"
    echo ""
    echo "Types: feat, fix, docs, style, refactor, test, chore"
    exit 1
fi

exit 0
```

### Добавление номера задачи

```bash
#!/bin/bash
# .git/hooks/prepare-commit-msg

COMMIT_MSG_FILE=$1
BRANCH_NAME=$(git symbolic-ref --short HEAD)

# Извлечь номер задачи из имени ветки
# Пример: feature/TASK-123-description -> TASK-123
ISSUE=$(echo "$BRANCH_NAME" | grep -oE '[A-Z]+-[0-9]+')

if [ -n "$ISSUE" ]; then
    # Проверить что номер задачи ещё не в сообщении
    if ! grep -q "$ISSUE" "$COMMIT_MSG_FILE"; then
        # Добавить в начало сообщения
        sed -i.bak -e "1s/^/$ISSUE: /" "$COMMIT_MSG_FILE"
    fi
fi
```

## Pre-push Hook

Запускается перед git push.

### Запуск полных тестов

```bash
#!/bin/bash
# .git/hooks/pre-push

echo "Running full test suite before push..."

# Unit тесты
npm run test:unit
if [ $? -ne 0 ]; then
    echo "Unit tests failed!"
    exit 1
fi

# Integration тесты
npm run test:integration
if [ $? -ne 0 ]; then
    echo "Integration tests failed!"
    exit 1
fi

# E2E тесты
npm run test:e2e
if [ $? -ne 0 ]; then
    echo "E2E tests failed!"
    exit 1
fi

echo "All tests passed! Pushing..."
exit 0
```

### Проверка защищённых веток

```bash
#!/bin/bash
# .git/hooks/pre-push

PROTECTED_BRANCHES="^(main|master|production)$"
CURRENT_BRANCH=$(git symbolic-ref --short HEAD)

if echo "$CURRENT_BRANCH" | grep -qE "$PROTECTED_BRANCHES"; then
    echo "Direct push to $CURRENT_BRANCH is not allowed!"
    echo "Please create a pull request."
    exit 1
fi

exit 0
```

## Post-commit Hook

Выполняется после создания коммита. Не может отменить коммит.

### Уведомления

```bash
#!/bin/bash
# .git/hooks/post-commit

COMMIT_MSG=$(git log -1 --pretty=%B)
COMMIT_HASH=$(git log -1 --pretty=%h)
AUTHOR=$(git log -1 --pretty=%an)

# Отправить в Slack
curl -X POST https://hooks.slack.com/services/YOUR/WEBHOOK/URL \
  -H 'Content-Type: application/json' \
  -d "{
    \"text\": \"New commit by $AUTHOR: $COMMIT_HASH - $COMMIT_MSG\"
  }"
```

### Обновление документации

```bash
#!/bin/bash
# .git/hooks/post-commit

# Автогенерация документации после каждого коммита
if [ -f "generate-docs.sh" ]; then
    ./generate-docs.sh
    
    # Если документация изменилась, создать новый коммит
    if ! git diff --quiet docs/; then
        git add docs/
        git commit --amend --no-edit
    fi
fi
```

## Server-Side Hooks

### Pre-receive - защита веток

```bash
#!/bin/bash
# hooks/pre-receive на сервере

# Читаем stdin (формат: old-sha new-sha refname)
while read oldrev newrev refname; do
    # Получить имя ветки
    branch=$(echo $refname | sed 's/refs\/heads\///')
    
    # Защита main от прямых push
    if [ "$branch" = "main" ]; then
        echo "Direct push to main is not allowed!"
        echo "Please use pull requests."
        exit 1
    fi
    
    # Проверка что все коммиты подписаны
    for commit in $(git rev-list $oldrev..$newrev); do
        if ! git verify-commit $commit 2>/dev/null; then
            echo "Commit $commit is not signed!"
            exit 1
        fi
    done
done

exit 0
```

### Post-receive - деплой

```bash
#!/bin/bash
# hooks/post-receive на сервере

# Автоматический деплой при push в main
while read oldrev newrev refname; do
    branch=$(echo $refname | sed 's/refs\/heads\///')
    
    if [ "$branch" = "main" ]; then
        echo "Deploying to production..."
        cd /var/www/app
        git pull origin main
        npm install
        npm run build
        pm2 restart app
        echo "Deployment complete!"
    fi
done
```

## Управление Hooks в команде

### Проблема: .git/hooks не в репозитории

Git не отслеживает `.git/hooks/`, поэтому каждый разработчик должен настроить hooks вручную.

### Решение 1: Скрипт установки

```bash
# scripts/install-hooks.sh

#!/bin/bash

HOOKS_DIR=".git/hooks"
PROJECT_HOOKS_DIR="git-hooks"

# Копировать hooks из репозитория
for hook in $PROJECT_HOOKS_DIR/*; do
    hook_name=$(basename $hook)
    ln -sf "../../$PROJECT_HOOKS_DIR/$hook_name" "$HOOKS_DIR/$hook_name"
    chmod +x "$HOOKS_DIR/$hook_name"
    echo "Installed $hook_name"
done

echo "Git hooks installed successfully!"
```

```bash
# После клонирования
./scripts/install-hooks.sh
```

### Решение 2: Изменение пути hooks

```bash
# Настроить Git использовать hooks из другой папки
git config core.hooksPath git-hooks

# Теперь hooks в git-hooks/ в репозитории
# Структура:
# project/
# ├── git-hooks/
# │   ├── pre-commit
# │   ├── commit-msg
# │   └── pre-push
# └── ...
```

### Решение 3: Husky (для Node.js проектов)

```bash
# Установка
npm install --save-dev husky

# Инициализация
npx husky install

# Добавление hooks
npx husky add .husky/pre-commit "npm test"
npx husky add .husky/commit-msg 'npx --no -- commitlint --edit "$1"'

# Автоматическая установка после npm install
npm set-script prepare "husky install"
```

```json
// package.json
{
  "scripts": {
    "prepare": "husky install"
  },
  "devDependencies": {
    "husky": "^8.0.0"
  }
}
```

## Обход Hooks

```bash
# Пропустить pre-commit и commit-msg hooks
git commit --no-verify -m "Emergency fix"
git commit -n -m "Emergency fix"

# Пропустить pre-push hook
git push --no-verify
git push -n
```

**Используйте редко и только в крайних случаях!**

## Примеры полезных hooks

### Автоматический линтинг

```bash
#!/bin/bash
# .git/hooks/pre-commit

# lint-staged - только для staged файлов
npx lint-staged
```

```json
// package.json
{
  "lint-staged": {
    "*.js": ["eslint --fix", "prettier --write"],
    "*.css": ["stylelint --fix", "prettier --write"],
    "*.{json,md}": ["prettier --write"]
  }
}
```

### Проверка размера коммита

```bash
#!/bin/bash
# .git/hooks/pre-commit

MAX_SIZE=1048576  # 1MB в байтах

# Проверить размер staged файлов
for file in $(git diff --cached --name-only); do
    size=$(stat -f%z "$file" 2>/dev/null || stat -c%s "$file" 2>/dev/null)
    if [ $size -gt $MAX_SIZE ]; then
        echo "File $file is too large ($size bytes)"
        echo "Maximum allowed size is $MAX_SIZE bytes (1MB)"
        exit 1
    fi
done
```

### Проверка секретов

```bash
#!/bin/bash
# .git/hooks/pre-commit

# Проверка на пароли, API ключи и т.д.
if git diff --cached | grep -iE '(password|api_key|secret|token)\s*=\s*["\047]'; then
    echo "WARNING: Possible secret detected in staged files!"
    echo "Please remove secrets before committing."
    exit 1
fi
```

## Отладка Hooks

```bash
# Добавить отладочный вывод
#!/bin/bash
set -x  # Показывать выполняемые команды

# Логирование в файл
exec >> /tmp/git-hook.log 2>&1

# Ваш код hook
echo "Pre-commit hook started"
# ...
```

## Практическое применение

### Проверка стиля кода PHP

```bash
#!/bin/bash
# .git/hooks/pre-commit

echo "Checking PHP code style..."

# PHP CS Fixer
for file in $(git diff --cached --name-only --diff-filter=ACM | grep '\.php$'); do
    ./vendor/bin/php-cs-fixer fix "$file" --dry-run --diff
    if [ $? -ne 0 ]; then
        echo "Code style issues in $file"
        echo "Run: ./vendor/bin/php-cs-fixer fix $file"
        exit 1
    fi
done

# PHPStan
./vendor/bin/phpstan analyse
if [ $? -ne 0 ]; then
    echo "PHPStan found errors!"
    exit 1
fi

exit 0
```

### Laravel специфичные проверки

```bash
#!/bin/bash
# .git/hooks/pre-commit

echo "Running Laravel checks..."

# Проверка миграций
if git diff --cached --name-only | grep -q "database/migrations/"; then
    echo "Migration files detected. Running migrations in test..."
    php artisan migrate:fresh --database=testing
    if [ $? -ne 0 ]; then
        echo "Migration failed!"
        exit 1
    fi
fi

# Laravel Pint (code style)
./vendor/bin/pint --test
if [ $? -ne 0 ]; then
    echo "Code style issues! Run: ./vendor/bin/pint"
    exit 1
fi

exit 0
```

