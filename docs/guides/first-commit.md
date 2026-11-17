# Первый коммит

**Уровень:** 👶 Новичок · **Время:** 5 минут

---

## Задача

Создать локальный репозиторий, добавить файл и сделать первый коммит.

---

## Решение

### 1. Инициализация репозитория

```bash
mkdir my-project
cd my-project
git init
```

Вы увидите:

```text
Initialized empty Git repository in /path/to/my-project/.git/
```

### 2. Создание файла

```bash
echo "# My Project" > README.md
```

### 3. Проверка состояния

```bash
git status
```

```text
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md
```

### 4. Добавление в индекс и коммит

```bash
git add README.md
git commit -m "docs: initial commit"
```

```text
[main (root-commit) a1b2c3d] docs: initial commit
 1 file changed, 1 insertion(+)
 create mode 100644 README.md
```

---

## Объяснение

- `git init` создаёт скрытую директорию `.git/`, где хранится вся история.
- `git add` перемещает изменения в **индекс** — промежуточную область между рабочей директорией и историей.
- `git commit` фиксирует содержимое индекса как новый коммит.

---

## Проверка

```bash
git log --oneline
```

```text
a1b2c3d (HEAD -> main) docs: initial commit
```

---

## Связанные материалы

- [Справочник: git init](../reference/commands.md#git-init)
- [Справочник: git add](../reference/commands.md#git-add)
- [Справочник: git commit](../reference/commands.md#git-commit)
- [Пример: первый репозиторий](../../examples/first-repo.md)

---

<div align="center">

[⬆ Наверх](#первый-коммит) · [К руководствам](README.md)

</div>
