# Синхронизация форка

**Уровень:** 👨‍💻 Средний · **Время:** 5 минут

---

## Задача

Обновить свой форк до актуального состояния оригинального репозитория.

---

## Ситуация

Вы форкнули репозиторий, поработали в своей ветке, а оригинал тем временем ушёл вперёд. Нужно подтянуть изменения, чтобы PR не содержал устаревших коммитов.

---

## Решение

### 1. Один раз добавьте upstream

```bash
git remote add upstream https://github.com/<оригинальный-автор>/git-guide.git
```

Проверьте:

```bash
git remote -v
```

```text
origin    https://github.com/<ваш-username>/git-guide.git (fetch)
origin    https://github.com/<ваш-username>/git-guide.git (push)
upstream  https://github.com/<оригинальный-автор>/git-guide.git (fetch)
upstream  https://github.com/<оригинальный-автор>/git-guide.git (push)
```

### 2. Загрузите изменения из upstream

```bash
git fetch upstream
```

### 3. Переключитесь на `main` и обновите его

```bash
git switch main
git merge --ff-only upstream/main
git push origin main
```

### 4. Обновите свою рабочую ветку

```bash
git switch feature/login
git rebase main
```

При конфликтах — см. [Разрешение конфликтов](conflicts.md).

### 5. Отправьте обновлённую ветку

Поскольку rebase переписал историю, нужен **безопасный force-push**:

```bash
git push --force-with-lease origin feature/login
```

---

## Объяснение

- `upstream` — соглашение об именах: `origin` = ваш форк, `upstream` = оригинал.
- `--ff-only` запрещает создавать merge-коммит — обновление пройдёт только если `main` не менялся.
- `--force-with-lease` безопаснее `--force`: он откажется пушить, если кто-то успел изменить удалённую ветку.

> **⚠️ Внимание:** Никогда не используйте `--force` на общих ветках вроде `main`.

---

## Проверка

```bash
git log --oneline --graph --all
```

Ветка `feature/login` должна «сидеть» поверх свежего `main`, без лишних коммитов из upstream.

---

## Связанные материалы

- [Справочник: git remote](../reference/remotes.md#git-remote)
- [Справочник: git rebase](../reference/branching.md#git-rebase)
- [Интерактивный rebase](interactive-rebase.md)

---

<div align="center">

[⬆ Наверх](#синхронизация-форка) · [К руководствам](README.md)

</div>
