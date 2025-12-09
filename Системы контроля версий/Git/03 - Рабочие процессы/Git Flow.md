# Git Flow

Git Flow - модель ветвления для организации работы над крупными проектами с чёткими релизными циклами.

## Концепция Git Flow

Разработана Vincent Driessen в 2010 году для управления сложными проектами.

**Подходит для:**
- Проектов с запланированными релизами
- Поддержки нескольких версий
- Крупных команд
- Продуктов с длительным циклом разработки

**Не подходит для:**
- Continuous Delivery
- Маленьких проектов
- Частых релизов (используйте GitHub Flow)

## Структура веток

### Основные ветки (живут вечно)

**main (master)**
- Стабильный продакшен код
- Каждый коммит - это релиз
- Тегируется версиями (v1.0.0, v1.1.0)
- Запрещены прямые коммиты

**develop**
- Интеграционная ветка
- Следующая версия в разработке
- Сюда сливаются все feature ветки
- Всегда стабильна и готова к релизу

```
main     ─●─────────●────────●────────
          │ v1.0    │ v1.1   │ v2.0
          │         │        │
develop  ─●─●─●─●─●─●─●─●─●──●─●─●────
```

### Вспомогательные ветки (временные)

**feature/** - новые функции

**release/** - подготовка релиза

**hotfix/** - срочные исправления

## Feature Branches

### Назначение

Разработка новых функций изолированно от основного кода.

### Правила

- Создаются от: `develop`
- Сливаются в: `develop`
- Именование: `feature/название` или `feature/описание-функции`

### Процесс работы

```bash
# Создание feature
git checkout develop
git pull origin develop
git checkout -b feature/user-profile

# Разработка
git add .
git commit -m "feat: добавлен профиль пользователя"
git commit -m "feat: добавлена загрузка аватара"

# Периодическое обновление от develop
git fetch origin
git rebase origin/develop

# Завершение feature
git checkout develop
git pull origin develop
git merge --no-ff feature/user-profile
git push origin develop

# Удаление ветки
git branch -d feature/user-profile
git push origin --delete feature/user-profile
```

**Флаг `--no-ff`** (no fast-forward):
```bash
git merge --no-ff feature/user-profile
```

Создаёт merge commit даже если возможен fast-forward.
Сохраняет историю что это была отдельная feature.

### Пример

```bash
# Разработчик А - новая функция
git checkout develop
git checkout -b feature/search-functionality

# Работа
git commit -m "feat: базовый поиск"
git commit -m "feat: фильтры поиска"
git commit -m "test: тесты поиска"

# Обновление от develop
git rebase develop

# Завершение
git checkout develop
git merge --no-ff feature/search-functionality
git branch -d feature/search-functionality
```

## Release Branches

### Назначение

Подготовка новой версии к релизу: исправление багов, обновление версий, финальные тесты.

### Правила

- Создаются от: `develop`
- Сливаются в: `develop` и `main`
- Именование: `release/версия` (например, `release/1.2.0`)

### Процесс

```bash
# Создание release
git checkout develop
git pull origin develop
git checkout -b release/1.2.0

# Обновление версии
echo "1.2.0" > VERSION
git commit -am "chore: версия 1.2.0"

# Исправление багов
git commit -m "fix: исправлена проблема с валидацией"
git commit -m "fix: исправлена опечатка в документации"

# Завершение release - слияние в main
git checkout main
git pull origin main
git merge --no-ff release/1.2.0
git tag -a v1.2.0 -m "Релиз версии 1.2.0"
git push origin main --tags

# Слияние в develop (чтобы исправления попали в develop)
git checkout develop
git pull origin develop
git merge --no-ff release/1.2.0
git push origin develop

# Удаление ветки
git branch -d release/1.2.0
git push origin --delete release/1.2.0
```

**Важно:** В release ветке НЕ добавляются новые функции!

### Пример

```bash
# Готовы к релизу
git checkout develop
git checkout -b release/2.0.0

# Подготовка
npm version 2.0.0
git commit -am "chore: версия 2.0.0"

# Нашли баг в тестировании
git commit -m "fix: исправлена загрузка изображений"

# Обновили CHANGELOG
git commit -m "docs: обновлён CHANGELOG для 2.0.0"

# Релиз готов - в main
git checkout main
git merge --no-ff release/2.0.0
git tag -a v2.0.0 -m "Релиз 2.0.0"
git push origin main --tags

# В develop
git checkout develop
git merge --no-ff release/2.0.0
git push origin develop

# Удаление
git branch -d release/2.0.0
```

## Hotfix Branches

### Назначение

Срочное исправление критического бага в продакшене.

### Правила

- Создаются от: `main`
- Сливаются в: `main` и `develop`
- Именование: `hotfix/описание` (например, `hotfix/critical-security-patch`)

### Процесс

```bash
# Создание hotfix
git checkout main
git pull origin main
git checkout -b hotfix/security-vulnerability

# Исправление
git commit -m "fix: закрыта уязвимость SQL injection"

# Тестирование
npm test

# Обновление версии (patch)
echo "1.2.1" > VERSION
git commit -am "chore: версия 1.2.1"

# Слияние в main
git checkout main
git merge --no-ff hotfix/security-vulnerability
git tag -a v1.2.1 -m "Hotfix 1.2.1 - исправлена уязвимость"
git push origin main --tags

# Слияние в develop
git checkout develop
git merge --no-ff hotfix/security-vulnerability
git push origin develop

# Или в release ветку если она существует
git checkout release/1.3.0
git merge --no-ff hotfix/security-vulnerability

# Удаление
git branch -d hotfix/security-vulnerability
git push origin --delete hotfix/security-vulnerability
```

### Пример

```bash
# Обнаружен критический баг в продакшене
git checkout main
git checkout -b hotfix/login-bypass

# Исправление
git commit -m "fix: закрыта возможность обхода авторизации"

# Версия
npm version patch  # 1.2.0 -> 1.2.1
git commit -am "chore: версия 1.2.1"

# В main
git checkout main
git merge --no-ff hotfix/login-bypass
git tag -a v1.2.1 -m "Hotfix: исправлена авторизация"
git push origin main --tags

# В develop
git checkout develop
git merge --no-ff hotfix/login-bypass
git push origin develop

git branch -d hotfix/login-bypass
```

## Полный цикл релиза

```bash
# 1. Разработка features
git checkout develop
git checkout -b feature/feature-a
# работа
git checkout develop
git merge --no-ff feature/feature-a

git checkout -b feature/feature-b
# работа
git checkout develop
git merge --no-ff feature/feature-b

# 2. Создание release
git checkout -b release/1.0.0
echo "1.0.0" > VERSION
git commit -am "chore: версия 1.0.0"

# Баг-фиксы в release
git commit -m "fix: исправлен баг"

# 3. Финализация release
git checkout main
git merge --no-ff release/1.0.0
git tag -a v1.0.0 -m "Релиз 1.0.0"
git push origin main --tags

git checkout develop
git merge --no-ff release/1.0.0
git push origin develop

git branch -d release/1.0.0

# 4. Hotfix если необходимо
git checkout main
git checkout -b hotfix/critical-fix
git commit -m "fix: критическое исправление"
npm version patch
git commit -am "chore: версия 1.0.1"

git checkout main
git merge --no-ff hotfix/critical-fix
git tag -a v1.0.1 -m "Hotfix 1.0.1"
git push origin main --tags

git checkout develop
git merge --no-ff hotfix/critical-fix
git push origin develop

git branch -d hotfix/critical-fix
```

## Визуализация

```
main      ●────────────●─────●──────────●─────
          │ v1.0       │ v1.1│          │ v2.0
          │            │     │          │
hotfix    │         ●──●     │          │
          │        /    \    │          │
release   │     ●─●─────●    │       ●──●
          │    /         \   │      /    \
develop   ●───●───●───●───●──●─●──●──●───●────
               \     /     \    /
feature         ●───●       ●──●
```

## Инструменты

### git-flow расширение

```bash
# Установка (Linux)
sudo apt install git-flow

# Инициализация
git flow init

# Feature
git flow feature start user-profile
git flow feature finish user-profile

# Release
git flow release start 1.0.0
git flow release finish 1.0.0

# Hotfix
git flow hotfix start security-patch
git flow hotfix finish security-patch
```

### Ручные команды (без расширения)

Все операции можно выполнять стандартными git командами, как показано выше.

## Преимущества и недостатки

### Преимущества

**Структурированность**
- Чёткие правила работы с ветками
- Понятная история проекта

**Стабильность**
- main всегда стабилен
- develop готов к релизу

**Параллельная работа**
- Разработка, релиз и hotfix не мешают друг другу

**Поддержка версий**
- Легко поддерживать несколько версий

### Недостатки

**Сложность**
- Много веток для управления
- Требует дисциплины команды

**Overhead**
- Много шагов для релиза
- Не подходит для частых деплоев

**Долгие циклы**
- Функции могут долго ждать релиза

## Альтернативы

**GitHub Flow** - для частых релизов

**GitLab Flow** - компромисс между Git Flow и GitHub Flow

**Trunk Based Development** - одна основная ветка

Git Flow отлично подходит для крупных проектов с чёткими релизными циклами и необходимостью поддержки нескольких версий продукта.
