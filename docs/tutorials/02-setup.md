# 02. Установка и настройка

**Курс:** Git с нуля · **Время:** 10 минут

---

## Установка

| ОС | Команда / ссылка |
|---|---|
| Windows | [git-scm.com/download/win](https://git-scm.com/download/win) |
| macOS | `brew install git` |
| Debian/Ubuntu | `sudo apt install git` |
| Fedora | `sudo dnf install git` |
| Arch | `sudo pacman -S git` |

Проверка:

```bash
git --version
# git version 2.56.0
```

---

## Обязательная настройка

```bash
git config --global user.name "Ваше Имя"
git config --global user.email "you@example.com"
```

Эти данные попадают в каждый коммит — по ним вас будут идентифицировать в истории.

---

## Современные настройки по умолчанию

```bash
# Имя основной ветки
git config --global init.defaultBranch main

# Не делать rebase автоматически при pull
git config --global pull.rebase false

# Запоминать разрешение конфликтов
git config --global rerere.enabled true
git config --global rerere.autoupdate true

# Цветной вывод
git config --global color.ui auto
```

---

## Полезные алиасы

```bash
git config --global alias.st status
git config --global alias.co switch
git config --global alias.br branch
git config --global alias.lg "log --oneline --graph --all"
git config --global alias.last "log -1 HEAD"
```

Теперь `git st` = `git status`, `git lg` = красивая история.

---

## SSH-ключ для GitHub/GitLab

```bash
# Создать ключ (Ed25519 — современный стандарт)
ssh-keygen -t ed25519 -C "you@example.com"

# Скопировать публичный ключ
cat ~/.ssh/id_ed25519.pub
```

Вставьте содержимое в GitHub → Settings → SSH keys.

Проверка:

```bash
ssh -T git@github.com
# Hi username! You've successfully authenticated...
```

---

## Уровни конфигурации

| Уровень | Файл | Ключ |
|---|---|---|
| Системный | `/etc/gitconfig` | `--system` |
| Пользовательский | `~/.gitconfig` | `--global` |
| Репозиторий | `.git/config` | `--local` (по умолчанию) |

Посмотреть всё:

```bash
git config --list --show-origin
```

---

## Упражнение

1. Установите Git и проверьте версию.
2. Настройте `user.name`, `user.email`, `init.defaultBranch`.
3. Добавьте 2–3 алиаса.
4. Сгенерируйте SSH-ключ и добавьте на GitHub.

---

## Проверьте себя

1. Зачем нужны `user.name` и `user.email`?
2. Чем `--global` отличается от `--local`?
3. Зачем нужен SSH-ключ, если есть HTTPS?

<details>
<summary>Ответы</summary>

1. Они попадают в метаданные каждого коммита — по ним определяется автор.
2. `--global` действует на все репозитории пользователя, `--local` — только на текущий.
3. SSH удобнее: не нужно вводить токен при каждом push.

</details>

---

## Связанные материалы

- [Урок 03. Основы: коммиты](03-commits.md)
- [Справочник: git config](../reference/commands.md)

---

<div align="center">

[⬆ Наверх](#02-установка-и-настройка) · [К учебным материалам](README.md)

</div>
