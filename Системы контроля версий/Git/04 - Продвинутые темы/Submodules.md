# Git Submodules

Submodules (подмодули) позволяют включать один Git репозиторий в другой как поддиректорию.

## Зачем нужны Submodules

**Переиспользование кода**
Общая библиотека используется в нескольких проектах.

**Разделение больших проектов**
Монорепозиторий из нескольких независимых компонентов.

**Версионирование зависимостей**
Контроль версии внешней зависимости.

**Разные команды**
Разные команды работают над разными частями проекта.

## Основы работы

### Добавление submodule

```bash
# Добавить submodule
git submodule add https://github.com/user/library.git libs/library

# Закоммитить изменения
git add .gitmodules libs/library
git commit -m "Add library submodule"
git push
```

### Клонирование проекта с submodules

```bash
# Вариант 1: Клонирование с инициализацией submodules
git clone --recursive https://github.com/user/project.git

# Вариант 2: Клонирование, затем инициализация
git clone https://github.com/user/project.git
cd project
git submodule update --init --recursive
```

### Обновление submodules

```bash
# Обновить все submodules до последней версии
git submodule update --remote

# Закоммитить
git add .
git commit -m "Update all submodules"
git push
```

### Удаление submodule

```bash
# 1. Деинициализировать submodule
git submodule deinit libs/library

# 2. Удалить из .git/modules
rm -rf .git/modules/libs/library

# 3. Удалить из рабочей директории
git rm libs/library

# 4. Закоммитить
git commit -m "Remove library submodule"
git push
```

Submodules - мощный инструмент для управления зависимостями между репозиториями.
