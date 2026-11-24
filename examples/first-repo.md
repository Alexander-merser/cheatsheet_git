# Первый репозиторий

**Уровень:** 👶 Новичок · **Время:** 5 минут

---

## Ситуация

Вы создали папку с проектом на компьютере и хотите опубликовать её на GitHub.

---

## Решение

### 1. Инициализируйте репозиторий

```bash
cd my-project
git init -b main
```

```text
Initialized empty Git repository in /home/user/my-project/.git/
```

### 2. Создайте `.gitignore`

```bash
cat > .gitignore <<'EOF'
node_modules/
.env
.DS_Store
*.log
EOF
```

### 3. Добавьте файлы и закоммитьте

```bash
git add .
git commit -m "docs: initial commit"
```

```text
[main (root-commit) a1b2c3d] docs: initial commit
 3 files changed, 15 insertions(+)
 create mode 100644 .gitignore
 create mode 100644 README.md
 create mode 100644 index.js
```

### 4. Создайте пустой репозиторий на GitHub

- На GitHub → **New repository**.
- Имя: `my-project`.
- **Не** добавляйте README, `.gitignore` и лицензию — они уже есть локально.

### 5. Привяжите удалённый репозиторий и запушьте

```bash
git remote add origin git@github.com:you/my-project.git
git push -u origin main
```

```text
Enumerating objects: 6, done.
Writing objects: 100% (6/6), 1.2 KiB | 1.2 MiB/s, done.
To github.com:you/my-project.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

---

## Проверка

- Откройте `https://github.com/you/my-project` — файлы на месте.
- Локально:

```bash
git status
# On branch main
# Your branch is up to date with 'origin/main'.
# nothing to commit, working tree clean
```

---

## Частые ошибки

| Ошибка | Причина | Решение |
|---|---|---|
| `remote origin already exists` | Уже привязан другой remote | `git remote set-url origin <new-url>` |
| `Permission denied (publickey)` | Не настроен SSH-ключ | См. [урок 02](../docs/tutorials/02-setup.md) |
| `failed to push some refs` | На GitHub есть коммиты, которых нет локально | `git pull --rebase origin main` |

---

## Связанные материалы

- [Руководство: первый коммит](../docs/guides/first-commit.md)
- [Учебный урок: удалённые репозитории](../docs/tutorials/05-remotes.md)
- [Справочник: удалённые репозитории](../docs/reference/remotes.md)

---

<div align="center">

[⬆ Наверх](#первый-репозиторий) · [К примерам](README.md)

</div>
