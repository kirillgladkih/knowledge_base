# Базовый Workflow

Базовый рабочий процесс для ежедневной работы с Git.

## Начало работы с проектом

### Клонирование репозитория

```bash
# Клонировать репозиторий
git clone https://github.com/user/project.git
cd project

# Просмотр информации
git remote -v
git branch -a
git log --oneline -5
```

### Создание нового репозитория

```bash
# Создать папку проекта
mkdir my-project
cd my-project

# Инициализировать Git
git init -b main

# Создать README
echo "# My Project" > README.md

# Первый коммит
git add README.md
git commit -m "Initial commit"

# Связать с удалённым репозиторием
git remote add origin https://github.com/user/my-project.git

# Отправить на сервер
git push -u origin main
```

## Ежедневный цикл работы

### Утро - начало работы

```bash
# 1. Переключиться на main
git checkout main

# 2. Получить последние изменения
git pull origin main

# 3. Создать ветку для задачи
git checkout -b feature/user-authentication

# Или через switch (Git 2.23+)
git switch main
git pull
git switch -c feature/user-authentication
```

### Работа над задачей

```bash
# Редактирование файлов
# ... код ...

# Просмотр изменений
git status
git diff

# Добавление файлов
git add src/auth.js
git add tests/auth.test.js

# Или добавить всё
git add .

# Коммит
git commit -m "feat(auth): добавлена базовая аутентификация"

# Ещё работа
# ... код ...

git add .
git commit -m "feat(auth): добавлена валидация паролей"
```

### Несколько коммитов в день

```bash
# Утро
git add .
git commit -m "feat(auth): начата работа над регистрацией"

# Обед
git add .
git commit -m "feat(auth): добавлена форма регистрации"

# Вечер
git add .
git commit -m "feat(auth): добавлены тесты регистрации"
git commit -m "docs(auth): обновлена документация"
```

### Отправка изменений

```bash
# Первая отправка ветки
git push -u origin feature/user-authentication

# Последующие отправки
git push

# Принудительная отправка (после rebase)
git push --force-with-lease
```

## Синхронизация с командой

### Получение изменений из main

```bash
# Способ 1: Merge
git checkout main
git pull origin main
git checkout feature/user-authentication
git merge main

# Способ 2: Rebase (предпочтительнее)
git checkout feature/user-authentication
git fetch origin
git rebase origin/main

# Если возникли конфликты
# Разрешить конфликты в файлах
git add resolved-files.txt
git rebase --continue
```

### Обновление своей ветки

```bash
# Периодически (раз в день или чаще)
git fetch origin
git rebase origin/main

# Или
git pull --rebase origin main
```

## Pull Request / Merge Request

### Подготовка к PR

```bash
# 1. Обновиться от main
git fetch origin
git rebase origin/main

# 2. Проверить что всё работает
npm test  # или другие тесты

# 3. Почистить коммиты (опционально)
git rebase -i HEAD~5  # Последние 5 коммитов

# 4. Отправить
git push --force-with-lease origin feature/user-authentication
```

### Создание PR (на GitHub)

```bash
# Отправить ветку
git push origin feature/user-authentication

# Затем на GitHub:
# 1. Открыть репозиторий
# 2. Кнопка "Pull Request"
# 3. Выбрать ветки: base (main) <- compare (feature/user-authentication)
# 4. Написать описание
# 5. Создать PR
```

### После одобрения PR

```bash
# Если PR смержен через GitHub, локально:
git checkout main
git pull origin main
git branch -d feature/user-authentication
git push origin --delete feature/user-authentication

# Или если мержите локально:
git checkout main
git pull origin main
git merge --no-ff feature/user-authentication
git push origin main
git branch -d feature/user-authentication
git push origin --delete feature/user-authentication
```

## Исправление ошибок

### Опечатка в последнем коммите

```bash
# Изменить сообщение
git commit --amend -m "Исправленное сообщение"

# Добавить забытый файл
git add forgotten-file.txt
git commit --amend --no-edit

# Отправить (если уже был push)
git push --force-with-lease
```

### Отменить последний коммит

```bash
# Оставить изменения в staging
git reset --soft HEAD~1

# Оставить изменения в рабочей директории
git reset HEAD~1
git reset --mixed HEAD~1

# Удалить изменения полностью
git reset --hard HEAD~1
```

### Отменить изменения в файле

```bash
# Отменить изменения (не в staging)
git restore file.txt
git checkout -- file.txt  # Старый синтаксис

# Убрать из staging
git restore --staged file.txt
git reset HEAD file.txt  # Старый синтаксис
```

## Работа с несколькими задачами

### Переключение между задачами

```bash
# Работа над feature-1
git checkout feature-1
# ... код ...

# Срочная задача
git stash save "WIP: feature-1"
git checkout main
git checkout -b hotfix/critical-bug
# ... исправление ...
git commit -m "fix: критический баг"
git push origin hotfix/critical-bug

# Вернуться к feature-1
git checkout feature-1
git stash pop
```

### Параллельная работа

```bash
# Задача 1
git checkout -b feature/task-1
# ... работа ...
git commit -m "Прогресс по задаче 1"

# Задача 2
git checkout main
git checkout -b feature/task-2
# ... работа ...
git commit -m "Прогресс по задаче 2"

# Вернуться к задаче 1
git checkout feature/task-1
```

## Типичные сценарии

### Начало новой функции

```bash
git checkout main
git pull origin main
git checkout -b feature/add-search
# ... разработка ...
git add .
git commit -m "feat(search): добавлен поиск по товарам"
git push -u origin feature/add-search
# Создать PR
```

### Исправление бага

```bash
git checkout main
git pull origin main
git checkout -b bugfix/fix-login
# ... исправление ...
git add .
git commit -m "fix(auth): исправлена валидация email"
git push -u origin bugfix/fix-login
# Создать PR
```

### Срочное исправление (hotfix)

```bash
# От продакшена
git checkout main
git pull origin main
git checkout -b hotfix/security-patch
# ... исправление ...
git commit -m "fix(security): закрыта уязвимость XSS"
git push origin hotfix/security-patch

# Быстрое слияние
git checkout main
git merge hotfix/security-patch
git tag -a v1.0.1 -m "Hotfix 1.0.1"
git push origin main --tags

# Также слить в develop
git checkout develop
git merge hotfix/security-patch
git push origin develop
```

### Обновление документации

```bash
git checkout main
git pull origin main
git checkout -b docs/update-readme
# ... правка README.md ...
git add README.md
git commit -m "docs: обновлена инструкция по установке"
git push -u origin docs/update-readme
# Создать PR
```

## Советы и лучшие практики

### Частые коммиты

```bash
# Лучше делать маленькие коммиты часто
git add specific-file.js
git commit -m "feat: добавлена функция X"

git add another-file.js
git commit -m "feat: добавлена функция Y"

# Чем один большой редко
git add .
git commit -m "Сделал всё"
```

### Осмысленные сообщения

```bash
# Плохо
git commit -m "фикс"
git commit -m "обновление"

# Хорошо
git commit -m "fix(auth): исправлена валидация email с символом +"
git commit -m "feat(ui): добавлена кнопка экспорта в PDF"
```

### Проверка перед коммитом

```bash
# Просмотр изменений
git diff

# Статус
git status

# Добавить выборочно
git add -p

# Проверить staged изменения
git diff --staged

# Коммит
git commit -m "Описание"
```

### Регулярная синхронизация

```bash
# Минимум раз в день
git fetch origin
git rebase origin/main

# Перед началом работы
git pull origin main

# Перед созданием PR
git fetch origin
git rebase origin/main
```

## Полезные алиасы

```bash
# Настройка алиасов
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.st status

# Использование
git co main
git br -a
git ci -m "Сообщение"
git st
```

Базовый workflow - фундамент ежедневной работы с Git. Освоив его, вы сможете эффективно управлять кодом и работать в команде.
