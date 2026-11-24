# Справочник: удалённые репозитории

---

## git remote

```bash
git remote [команда]
```

**Назначение:** управление удалёнными репозиториями.

| Команда | Описание |
|---|---|
| `-v` | Список с URL |
| `add <name> <url>` | Добавить remote |
| `remove <name>` | Удалить remote |
| `rename <old> <new>` | Переименовать |
| `set-url <name> <url>` | Изменить URL |
| `show <name>` | Подробная информация |

**Пример:**

```bash
git remote add upstream https://github.com/original/repo.git
git remote -v
```

---

## git clone

```bash
git clone [параметры] <url> [<dir>]
```

**Назначение:** клонировать репозиторий.

| Параметр | Описание |
|---|---|
| `--depth <n>` | Клонировать только последние `n` коммитов |
| `--branch <branch>` | Клонировать конкретную ветку |
| `--recurse-submodules` | Клонировать с сабмодулями |

**Пример:**

```bash
git clone --depth 1 https://github.com/user/repo.git
```

---

## git fetch

```bash
git fetch [remote] [branch]
```

**Назначение:** загрузить изменения без слияния.

| Параметр | Описание |
|---|---|
| `--all` | Из всех remote |
| `--prune` | Удалить ссылки на исчезнувшие ветки |
| `--tags` | Загрузить теги |

**Пример:**

```bash
git fetch --all --prune
```

---

## git pull

```bash
git pull [remote] [branch]
```

**Назначение:** `fetch` + `merge` (или `rebase`).

| Параметр | Описание |
|---|---|
| `--rebase` | Использовать rebase вместо merge |
| `--ff-only` | Только fast-forward |
| `--no-rebase` | Явно merge |

**Пример:**

```bash
git pull --ff-only origin main
```

---

## git push

```bash
git push [параметры] [remote] [branch]
```

**Назначение:** отправить изменения в удалённый репозиторий.

| Параметр | Описание |
|---|---|
| `-u` | Установить upstream |
| `--force-with-lease` | Безопасный force |
| `-d <branch>` | Удалить ветку |
| `--tags` | Отправить все теги |
| `--follow-tags` | Отправить аннотированные теги |

**Пример:**

```bash
git push -u origin feature/login
git push --force-with-lease origin feature/login
```

> **⚠️ Внимание:** никогда не используйте `--force` в общих ветках.

---

## Отслеживаемые ветки

```bash
# Настроить upstream вручную
git branch -u origin/main

# Список с информацией о tracking
git branch -vv
```

---

## См. также

- [Руководство: синхронизация форка](../guides/sync-fork.md)
- [Учебный урок: удалённые репозитории](../tutorials/05-remotes.md)

---

<div align="center">

[⬆ Наверх](#справочник-удалённые-репозитории) · [К справочнику](README.md)

</div>
