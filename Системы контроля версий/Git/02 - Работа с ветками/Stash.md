# Git Stash

Stash позволяет временно сохранить незакоммиченные изменения и вернуться к чистой рабочей директории.

## Зачем нужен Stash

**Переключение веток**
Нужно переключиться на другую ветку, но изменения не готовы к коммиту.

**Экстренные задачи**
Срочный баг требует внимания, но текущая работа не завершена.

**Эксперименты**
Попробовать другой подход, сохранив текущий прогресс.

**Синхронизация**
Выполнить pull без конфликтов.

## Основные команды

### Сохранение изменений

```bash
# Сохранить все изменения
git stash

# С описанием
git stash save "WIP: работа над функцией авторизации"

# Сохранить включая untracked файлы
git stash -u
git stash --include-untracked

# Сохранить всё, включая игнорируемые файлы
git stash -a
git stash --all

# Только staged изменения
git stash --staged

# Интерактивный режим (выбор что сохранять)
git stash -p
git stash --patch
```

**Что происходит:**
```bash
# До stash
git status
# Modified: file1.txt
# Modified: file2.txt

git stash

# После stash
git status
# nothing to commit, working tree clean
```

### Просмотр сохранённых изменений

```bash
# Список stash
git stash list

# Вывод:
# stash@{0}: WIP on main: abc1234 Last commit
# stash@{1}: On feature: Working on login
# stash@{2}: WIP on develop: def5678 Some work

# Подробная информация о последнем stash
git stash show

# С полным diff
git stash show -p
git stash show --patch

# Конкретный stash
git stash show stash@{1}
git stash show -p stash@{1}
```

### Применение сохранённых изменений

```bash
# Применить последний stash (оставить в списке)
git stash apply

# Применить последний stash (удалить из списка)
git stash pop

# Применить конкретный stash
git stash apply stash@{1}
git stash pop stash@{2}

# Применить только staged файлы
git stash apply --index
```

**Разница между apply и pop:**
- `apply` - применяет изменения, но оставляет stash в списке
- `pop` - применяет изменения и удаляет stash из списка

### Удаление stash

```bash
# Удалить последний stash
git stash drop

# Удалить конкретный stash
git stash drop stash@{1}

# Удалить все stash
git stash clear
```

## Практические сценарии

### Переключение на другую ветку

```bash
# Работа в ветке feature
git status
# Modified: important-work.txt

# Нужно срочно переключиться на main
git stash save "WIP: важная работа"
git checkout main

# Исправление бага
git commit -m "Hotfix"

# Возврат к работе
git checkout feature
git stash pop
```

### Применение stash с конфликтами

```bash
# Применить stash
git stash pop

# Если возникли конфликты:
# CONFLICT (content): Merge conflict in file.txt

# Разрешить конфликты
nano file.txt
# Удалить маркеры <<<<, ====, >>>>

# Добавить разрешённые файлы
git add file.txt

# Stash автоматически удалится если был использован pop
# При apply нужно удалить вручную
git stash drop
```

### Создание ветки из stash

```bash
# Создать новую ветку и применить stash
git stash branch new-feature

# Эквивалентно:
# git checkout -b new-feature
# git stash pop
```

Полезно когда:
- Работали не в той ветке
- Хотите изолировать эксперимент

### Частичное применение stash

```bash
# Сохранить изменения
git stash

# Применить только определённый файл
git checkout stash@{0} -- file.txt

# Или использовать patch режим
git stash apply -p
```

## Продвинутое использование

### Stash конкретных файлов

```bash
# Сохранить только определённые файлы
git stash push -m "Только важные файлы" file1.txt file2.txt

# Сохранить всё кроме определённых
git stash push -m "Без конфига" --keep-index config.txt
```

### Создание stash из коммита

```bash
# Создать stash из коммита
git stash store -m "Описание" abc1234
```

### Просмотр содержимого stash

```bash
# Список файлов в stash
git stash show -l stash@{0}

# Полный diff
git stash show -p stash@{0}

# Сравнить stash с текущей рабочей директорией
git diff stash@{0}
```

## Именование stash

```bash
# Без описания (автоматическое имя)
git stash
# WIP on main: abc1234 Last commit message

# С описанием
git stash save "Работа над формой регистрации"
git stash push -m "Исправление валидации"

# Список с описаниями более читаемый
git stash list
# stash@{0}: On feature: Работа над формой регистрации
# stash@{1}: On main: Исправление валидации
```

## Типичные проблемы и решения

### Забыли описание stash

```bash
# Просмотреть содержимое
git stash show -p stash@{0}

# Если нашли нужный, применить
git stash apply stash@{0}
```

### Stash применён не в ту ветку

```bash
# Отменить изменения
git reset --hard HEAD

# Переключиться на правильную ветку
git checkout correct-branch

# Применить stash заново
git stash apply
```

### Потеря stash после pop с конфликтами

```bash
# Stash сохраняется даже после неудачного pop
# Найти его в reflog
git fsck --no-reflog | awk '/dangling commit/ {print $3}'

# Или
git log --graph --oneline --all $(git fsck --no-reflog | grep commit | cut -d' ' -f3)

# Восстановить
git stash apply <найденный_хеш>
```

## Настройки и алиасы

```bash
# Алиас для stash с автоматическим описанием
git config --global alias.save '!git stash save "$(git symbolic-ref --short HEAD) $(date +%Y-%m-%d-%H:%M:%S)"'

# Использование
git save
# Создаст: stash@{0}: On feature-branch 2024-12-09-15:30:45

# Алиас для просмотра последнего stash
git config --global alias.sshow 'stash show -p stash@{0}'

# Алиас для списка с подробностями
git config --global alias.slist 'stash list --stat'
```

## Интеграция с рабочим процессом

### Ежедневная работа

```bash
# Утро - начало работы
git pull origin main
git checkout -b feature/new-task

# Работа...
git add .

# Обед - сохранить прогресс
git stash save "Перерыв: половина работы сделана"

# После обеда
git stash pop

# Конец дня
git add .
git commit -m "WIP: прогресс за день"
```

### Синхронизация с командой

```bash
# Получить изменения без потери своих
git stash
git pull origin main
git stash pop

# Если возникли конфликты - разрешить
```

### Экспериментирование

```bash
# Текущая работа
git stash save "Основной подход"

# Эксперимент
# ... пробуем другой вариант ...

# Не понравилось
git reset --hard HEAD
git stash pop

# Или понравилось - коммитим
git commit -m "Новый подход"
git stash drop  # Удаляем старый вариант
```

## Лучшие практики

**Давайте осмысленные названия**
```bash
# Плохо
git stash

# Хорошо
git stash save "Работа над API интеграцией - осталось добавить обработку ошибок"
```

**Регулярно очищайте stash**
```bash
# Периодически просматривайте
git stash list

# Удаляйте неактуальные
git stash drop stash@{5}

# Или все сразу если уверены
git stash clear
```

**Не храните в stash долго**
- Stash - временное хранилище
- Важные изменения коммитьте (даже WIP коммит лучше stash)

**Используйте stash вместо WIP коммитов**
```bash
# Вместо
git add .
git commit -m "WIP"
git checkout other-branch
# ... работа ...
git checkout main
git reset HEAD~1

# Используйте
git stash
git checkout other-branch
# ... работа ...
git checkout main
git stash pop
```

Stash - удобный инструмент для временного сохранения незавершённой работы, позволяющий гибко управлять рабочим процессом.
