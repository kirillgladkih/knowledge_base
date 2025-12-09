# GitHub Flow

GitHub Flow - упрощённая модель ветвления для команд с частыми релизами и continuous deployment.

## Концепция

Разработана GitHub для своих нужд. Проще чем Git Flow, подходит для продуктов с частыми деплоями.

**Принцип:** main всегда готов к деплою, все изменения через короткоживущие ветки и Pull Requests.

## Основные правила

**1. main всегда deployable**
- Код в main всегда работает
- Можно деплоить в любой момент
- Запрещены прямые коммиты

**2. Создавайте описательные ветки**
- От main для каждой задачи
- Осмысленные названия

**3. Коммитьте часто**
- Регулярные коммиты
- Отправляйте на сервер

**4. Открывайте Pull Request рано**
- Для обсуждения и code review
- Можно открыть до завершения работы

**5. Мержите после одобрения**
- После code review
- Когда тесты прошли

**6. Деплойте сразу после merge**
- Автоматический или ручной деплой

## Процесс работы

### Шаг 1: Создание ветки от main

```bash
# Обновить main
git checkout main
git pull origin main

# Создать ветку с описательным именем
git checkout -b add-user-avatar
git checkout -b fix-login-validation
git checkout -b update-api-docs
```

**Именование веток:**
- Краткое описание задачи
- Можно использовать номер issue: `123-add-feature`
- Или тип: `feature/user-profile`, `bugfix/null-pointer`

### Шаг 2: Коммиты и push

```bash
# Разработка
# ... код ...

# Коммит
git add .
git commit -m "Add user avatar upload functionality"

# Отправить на сервер (часто!)
git push origin add-user-avatar

# Продолжение работы
git commit -m "Add avatar validation"
git push

# Ещё коммиты
git commit -m "Add tests for avatar upload"
git push
```

**Почему push часто:**
- Резервная копия на сервере
- Команда видит прогресс
- Можно открыть PR для обсуждения

### Шаг 3: Открытие Pull Request

```bash
# После первого push можно открыть PR на GitHub

# В браузере:
# 1. Перейти в репозиторий
# 2. GitHub предложит создать PR
# 3. Или нажать "New Pull Request"
# 4. Выбрать base: main <- compare: add-user-avatar
# 5. Написать описание
# 6. Создать PR
```

**Структура описания PR:**

```markdown
## Что сделано
- Добавлена загрузка аватара пользователя
- Добавлена валидация размера и типа файла
- Добавлены тесты

## Почему
Пользователи просили возможность загрузки аватаров

## Как тестировать
1. Перейти в профиль
2. Нажать "Загрузить аватар"
3. Выбрать изображение
4. Проверить что аватар отображается

## Скриншоты
[прикрепить скриншоты]

## Связанные задачи
Closes #123
```

**Draft PR:**
```bash
# Можно создать черновик если работа не завершена
# На GitHub: "Create Draft Pull Request"
# Это сигнал что PR для обсуждения, не готов к merge
```

### Шаг 4: Обсуждение и Review

```bash
# Команда смотрит код, оставляет комментарии
# Вносите правки по комментариям

# Правки
git add .
git commit -m "Fix review comments: add error handling"
git push origin add-user-avatar

# Коммиты автоматически добавятся в PR
```

**Code Review процесс:**
- Reviewer оставляет комментарии
- Автор вносит правки
- Reviewer одобряет (Approve)
- Можно мержить

### Шаг 5: Deploy Preview (опционально)

```bash
# Многие команды деплоят PR в тестовое окружение
# Например через GitHub Actions, Vercel, Netlify

# Автоматический деплой PR:
# - PR открыт -> деплой в preview окружение
# - Команда тестирует в реальных условиях
# - Ссылка на preview в комментарии PR
```

### Шаг 6: Merge в main

```bash
# После одобрения и прохождения тестов

# Способ 1: Через GitHub интерфейс
# Кнопка "Merge Pull Request"
# Опции:
# - Merge commit (с merge commit)
# - Squash and merge (все коммиты в один)
# - Rebase and merge (линейная история)

# Способ 2: Локально
git checkout main
git pull origin main
git merge --no-ff add-user-avatar
git push origin main

# Удалить ветку
git branch -d add-user-avatar
git push origin --delete add-user-avatar
```

**Стратегии слияния:**

**Merge commit** (по умолчанию)
```bash
# Сохраняет всю историю
# Создаёт merge commit
git merge --no-ff add-user-avatar
```

**Squash and merge**
```bash
# Все коммиты PR в один
# Чище история main
# В GitHub: "Squash and merge"
```

**Rebase and merge**
```bash
# Линейная история
# Без merge commit
# В GitHub: "Rebase and merge"
```

### Шаг 7: Deploy в production

```bash
# Автоматический деплой после merge в main
# Через CI/CD (GitHub Actions, Jenkins, и т.д.)

# Или ручной
git checkout main
git pull origin main
./deploy.sh
```

## Полный пример

```bash
# День 1 - Начало работы
git checkout main
git pull origin main
git checkout -b feature/search-functionality

# Работа
git add search.js
git commit -m "Add basic search implementation"
git push origin feature/search-functionality

# Открыть Draft PR на GitHub для раннего фидбека

# Продолжение
git commit -m "Add search filters"
git push

# День 2 - Продолжение
git commit -m "Add search tests"
git push

# Готов к review - убрать Draft статус

# День 3 - Review
# Получены комментарии
git commit -m "Fix: handle empty search query"
git push

# Одобрен ✅

# Обновиться от main перед merge
git fetch origin
git rebase origin/main
git push --force-with-lease

# Merge через GitHub
# Squash and merge -> все коммиты в один
# Удалить ветку

# Локально
git checkout main
git pull origin main
git branch -d feature/search-functionality

# Автоматический деплой сработал ✅
```

## Преимущества

**Простота**
- Одна основная ветка
- Понятный процесс

**Быстрая доставка**
- Частые релизы
- Короткий цикл от кода до продакшена

**Code Review**
- Обязательный review через PR
- Улучшение качества кода

**Прозрачность**
- Вся работа видна в PR
- История изменений

**CI/CD friendly**
- Легко автоматизировать
- Тесты на каждый PR

## Недостатки

**Нет версионирования**
- Сложно поддерживать несколько версий
- Не подходит для продуктов с релизными циклами

**Требует дисциплины**
- main должен всегда работать
- Нужны хорошие тесты

**Длинные PR**
- Могут накопиться изменения
- Сложно ревьюить

## Сравнение с Git Flow

| Аспект | GitHub Flow | Git Flow |
|--------|-------------|----------|
| Основные ветки | main | main, develop |
| Сложность | Простой | Сложный |
| Релизы | Частые | Запланированные |
| Версионирование | Нет | Да |
| Hotfix | Обычная ветка | Специальная ветка |
| Обучение | Легко | Требует времени |
| Подходит для | SaaS, веб-приложения | Desktop, mobile, библиотеки |

## Лучшие практики

### Именование веток

```bash
# Хорошо
git checkout -b add-password-reset
git checkout -b fix-memory-leak
git checkout -b 456-implement-oauth

# Плохо
git checkout -b test
git checkout -b new-branch
git checkout -b asdfgh
```

### Размер PR

**Маленькие PR лучше:**
- Быстрее review
- Меньше багов
- Проще откатить

```bash
# Вместо одного большого PR
git checkout -b mega-feature
# 50 файлов, 2000 строк

# Лучше несколько маленьких
git checkout -b feature-step-1  # 5 файлов, 200 строк
git checkout -b feature-step-2  # 8 файлов, 300 строк
git checkout -b feature-step-3  # 4 файла, 150 строк
```

### Обновление от main

```bash
# Регулярно обновляться от main
git fetch origin
git rebase origin/main

# Или
git pull --rebase origin main

# Перед финальным merge
git fetch origin
git rebase origin/main
git push --force-with-lease
```

### Автоматизация

```yaml
# GitHub Actions - автотесты на PR
name: CI
on: pull_request
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - run: npm install
      - run: npm test

# GitHub Actions - деплой после merge
name: Deploy
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - run: ./deploy.sh
```

### Protected branches

```bash
# Настройка на GitHub:
# Settings -> Branches -> Add rule

# Защита main:
# ✅ Require pull request reviews before merging
# ✅ Require status checks to pass
# ✅ Require branches to be up to date
# ✅ Include administrators
```

## Типичные проблемы

### Забыли обновиться от main

```bash
# Проблема: ветка устарела
git fetch origin
git rebase origin/main

# Если конфликты
# Разрешить конфликты
git add resolved-files
git rebase --continue

git push --force-with-lease
```

### Нужен hotfix

```bash
# В GitHub Flow hotfix = обычная ветка
git checkout main
git pull origin main
git checkout -b fix-critical-security-bug

# Исправление
git commit -m "Fix: patch security vulnerability"
git push origin fix-critical-security-bug

# Быстрый review и merge
# Деплой
```

### Ошибка попала в main

```bash
# Вариант 1: Быстрый hotfix (предпочтительно)
git checkout main
git checkout -b fix-broken-feature
# Исправление
git push
# PR -> Merge -> Deploy

# Вариант 2: Revert
git checkout main
git revert abc1234
git push origin main
# Автоматический деплой

# Вариант 3: Откат деплоя
# Зависит от инфраструктуры
./rollback.sh previous-version
```

GitHub Flow - идеальный выбор для команд, которые деплоят часто, ценят простоту и имеют хорошее покрытие тестами.
