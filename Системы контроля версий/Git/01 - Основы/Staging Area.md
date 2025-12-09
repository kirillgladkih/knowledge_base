# Staging Area (Индекс)

Staging Area (область подготовки или индекс) - промежуточная область между рабочей директорией и репозиторием.

## Три состояния файлов

```
Working Directory  →  Staging Area  →  Git Repository
   (Modified)         (Staged)         (Committed)
        ↓                  ↓                 ↓
   git add          git commit         git push
```

**1. Modified (Изменён)**
Файл изменён в рабочей директории, но не добавлен в staging.

**2. Staged (Подготовлен)**
Файл добавлен в staging area, готов к коммиту.

**3. Committed (Зафиксирован)**
Изменения сохранены в локальном репозитории.

## Зачем нужна Staging Area

**Выборочные коммиты**
Можно добавить только часть изменений в коммит.

**Группировка изменений**
Логически связанные изменения в одном коммите.

**Проверка перед коммитом**
Возможность просмотреть, что именно будет закоммичено.

**Отмена изменений**
Легко убрать файлы из staging без потери изменений.

## Добавление файлов в Staging

### Базовые команды

```bash
# Добавить один файл
git add file.txt

# Добавить несколько файлов
git add file1.txt file2.txt file3.txt

# Добавить все файлы текущей директории
git add .

# Добавить все изменения в проекте
git add -A
git add --all

# Добавить только изменённые и удалённые (не новые)
git add -u
git add --update
```

### Добавление по шаблону

```bash
# Все JS файлы
git add *.js

# Все файлы в директории
git add src/

# Все файлы с определённым расширением во всех поддиректориях
git add **/*.css
```

## Интерактивное добавление

### Patch mode (частичное добавление)

```bash
# Интерактивный выбор изменений
git add -p file.txt
git add --patch file.txt
```

**Доступные команды:**
- `y` - добавить это изменение
- `n` - не добавлять
- `s` - разбить на меньшие части
- `e` - редактировать вручную
- `q` - выйти
- `?` - справка

**Пример использования:**
```bash
# file.txt содержит два независимых изменения
git add -p file.txt

# Git покажет первое изменение:
# Stage this hunk [y,n,q,a,d,s,e,?]?
# Выбираете: y - добавить, n - пропустить

# Теперь можете создать коммит только с одним изменением
git commit -m "Исправлена функция login"

# Остальные изменения остаются в рабочей директории
```

### Интерактивный режим

```bash
# Полный интерактивный режим
git add -i
git add --interactive
```

Меню:
```
*** Commands ***
  1: status       2: update       3: revert       4: add untracked
  5: patch        6: diff         7: quit         8: help
```

## Просмотр состояния

### Статус файлов

```bash
# Подробный статус
git status

# Краткий формат
git status -s
git status --short
```

**Вывод короткого формата:**
```
M  file1.txt    # Modified (в staging)
 M file2.txt    # Modified (не в staging)
MM file3.txt    # Modified в обоих местах
A  file4.txt    # Added (новый файл в staging)
?? file5.txt    # Untracked (неотслеживаемый)
D  file6.txt    # Deleted (в staging)
 D file7.txt    # Deleted (не в staging)
```

### Просмотр изменений

```bash
# Изменения в рабочей директории (не в staging)
git diff

# Изменения в staging (готовые к коммиту)
git diff --staged
git diff --cached  # Синоним

# Изменения конкретного файла
git diff file.txt
git diff --staged file.txt

# Только имена изменённых файлов
git diff --name-only
git diff --staged --name-only

# Статистика изменений
git diff --stat
git diff --staged --stat
```

## Удаление из Staging

### Убрать файл из staging (unstage)

```bash
# Современный синтаксис
git restore --staged file.txt

# Убрать все файлы из staging
git restore --staged .

# Старый синтаксис (тот же эффект)
git reset HEAD file.txt
git reset HEAD .
```

**Важно:** Файл остаётся изменённым в рабочей директории!

### Отменить изменения в рабочей директории

```bash
# Отменить изменения файла (вернуть к состоянию последнего коммита)
git restore file.txt
git checkout -- file.txt  # Старый синтаксис

# Отменить все изменения
git restore .

# Убрать из staging И отменить изменения
git restore --staged --worktree file.txt
```

**Осторожно:** Эта команда безвозвратно удаляет изменения!

## Работа с новыми файлами

```bash
# Создание нового файла
echo "content" > newfile.txt

# Файл будет в состоянии Untracked
git status
# ?? newfile.txt

# Добавить в отслеживание
git add newfile.txt

# Теперь файл в состоянии Staged
git status
# A  newfile.txt
```

## Работа с удалёнными файлами

```bash
# Удалить файл и добавить удаление в staging
git rm file.txt

# Удалить только из Git (оставить в файловой системе)
git rm --cached file.txt

# Удалить директорию
git rm -r directory/

# Принудительное удаление (если файл изменён)
git rm -f file.txt
```

## Работа с переименованными файлами

```bash
# Переименовать файл и добавить в staging
git mv old-name.txt new-name.txt

# Эквивалентно:
mv old-name.txt new-name.txt
git rm old-name.txt
git add new-name.txt

# Git автоматически определит переименование
git status
# R  old-name.txt -> new-name.txt
```

## Практические сценарии

### Частичный коммит изменений

```bash
# Файл содержит два независимых исправления
# Хотим закоммитить только одно

git add -p file.txt
# Выбрать нужные изменения: y/n

git commit -m "Исправлена валидация"

# Второе исправление остаётся в рабочей директории
# Можно закоммитить отдельно позже
```

### Случайно добавили лишнее

```bash
# Добавили все файлы
git add .

# Поняли, что файл не должен быть в коммите
git restore --staged unwanted-file.txt

# Создаём коммит без этого файла
git commit -m "Обновление без unwanted-file"
```

### Проверка перед коммитом

```bash
# Добавили файлы
git add .

# Проверка что именно будет закоммичено
git diff --staged

# Если всё верно
git commit -m "Описание"

# Если что-то не так
git restore --staged problem-file.txt
# Исправить и добавить снова
```

### Разделение большого изменения на несколько коммитов

```bash
# Внесли много изменений в разные файлы
git status
# M feature1.js
# M feature2.js
# M styles.css

# Первый коммит - feature1
git add feature1.js
git commit -m "Добавлена feature1"

# Второй коммит - feature2
git add feature2.js
git commit -m "Добавлена feature2"

# Третий коммит - стили
git add styles.css
git commit -m "Обновлены стили"
```

## Игнорирование файлов (.gitignore)

Файлы, которые не должны отслеживаться Git.

### Создание .gitignore

```bash
# Создать файл
touch .gitignore

# Добавить правила
cat >> .gitignore << EOF
# Зависимости
node_modules/
vendor/

# Файлы окружения
.env
.env.local

# IDE
.idea/
.vscode/

# Логи
*.log

# Сборки
dist/
build/
EOF

# Добавить в Git
git add .gitignore
git commit -m "Добавлен .gitignore"
```

### Синтаксис .gitignore

```gitignore
# Комментарий

# Игнорировать файл
file.txt

# Игнорировать все .log файлы
*.log

# НЕ игнорировать important.log
!important.log

# Игнорировать директорию
node_modules/

# Игнорировать все .txt в директории doc/
doc/*.txt

# Игнорировать все .pdf во всех поддиректориях doc/
doc/**/*.pdf

# Игнорировать файлы только в корне
/TODO

# Игнорировать временные файлы
*~
*.tmp
```

### Удаление уже отслеживаемых файлов

```bash
# Файл уже в Git, но теперь должен игнорироваться

# Добавить в .gitignore
echo "config.local.php" >> .gitignore

# Удалить из отслеживания (файл останется на диске)
git rm --cached config.local.php

# Закоммитить
git commit -m "Убран config.local.php из отслеживания"
```

## Временное игнорирование (assume-unchanged)

```bash
# Временно игнорировать изменения в файле
git update-index --assume-unchanged file.txt

# Вернуть отслеживание
git update-index --no-assume-unchanged file.txt

# Список файлов с assume-unchanged
git ls-files -v | grep '^h'
```

Staging Area - мощный инструмент для контроля того, что попадёт в коммит. Правильное использование staging позволяет создавать чистые, логически связанные коммиты.
