# Работа с worktree

**Уровень:** 🧠 Продвинутый · **Время:** 10 минут

---

## Ситуация

Вы посреди большой фичи `feature/payment-integration` — в рабочей директории куча изменённых файлов, ещё не закоммиченных. Вдруг приходит срочный баг из продакшена. Обычно пришлось бы делать `git stash`, переключаться, потом возвращаться и делать `git stash pop` — риск потери контекста и конфликтов при pop.

**Worktree** решает это: две рабочие директории, один репозиторий.

---

## Решение

### 1. Посмотрите текущее состояние

```bash
$ git status
On branch feature/payment-integration
Changes not staged for commit:
        modified:   src/payment.js
        modified:   src/ui.js
```

Изменения не готовы к коммиту — но и стешить не хочется.

### 2. Создайте worktree рядом

```bash
$ git worktree add ../my-project-hotfix hotfix/critical-cve
Preparing worktree (new branch 'hotfix/critical-cve')
HEAD is now at a1b2c3d docs: initial commit
```

- `../my-project-hotfix` — новая директория.
- `hotfix/critical-cve` — имя ветки (создаётся автоматически).

### 3. Работайте в новом worktree

```bash
$ cd ../my-project-hotfix
$ ls
README.md  src/  package.json
```

Здесь — чистое состояние на `main`, никаких незакоммиченных изменений. Правьте, коммитьте, пушьте:

```bash
# Фикс + коммит
git add src/auth.js
git commit -m "fix(security): исправлена уязвимость CVE-2026-0001"
git push origin hotfix/critical-cve
```

### 4. Список worktree

```bash
$ git worktree list
/home/user/my-project            a9b8c7d [feature/payment-integration]
/home/user/my-project-hotfix     f7e8d9c [hotfix/critical-cve]
```

### 5. Вернитесь и продолжите фичу

```bash
$ cd ../my-project
$ git status
On branch feature/payment-integration
Changes not staged for commit:
        modified:   src/payment.js
        modified:   src/ui.js
```

Ваши незакоммиченные изменения **на месте** — они никуда не девались. Никакого stash, никаких потерь.

### 6. Удалите worktree после merge

```bash
$ git worktree remove ../my-project-hotfix
$ git branch -d hotfix/critical-cve
```

---

## Когда использовать worktree

| Задача | Worktree уместен? |
|---|---|
| Срочный хотфикс посреди работы | ✅ Идеально |
| Сравнить поведение двух веток | ✅ Удобно |
| Ревью чужого PR локально | ✅ Не трогая свою работу |
| Сборка документации в `gh-pages` из `main` | ✅ Классический кейс |
| Просто переключиться на 5 минут | ❌ Обычного `git switch` хватит |
| Долгоживущая ветка-близнец | ❌ Лучше отдельный clone |

---

## Ограничения

- **Одна и та же ветка не может быть в двух worktree одновременно.** Git не даст переключиться на неё дважды.
- **Удалять worktree нужно через `git worktree remove`**, а не `rm -rf`. Иначе останутся служебные файлы — почистить через `git worktree prune`.
- **Не переносите worktree через `mv`** — Git хранит абсолютные пути.

---

## Проверка

```bash
$ git worktree list
/home/user/my-project        a9b8c7d [feature/payment-integration]
```

Только один — хотфикс удалён.

---

## Связанные материалы

- [Справочник: git worktree](../docs/reference/advanced.md#git-worktree)
- [Руководство: срочный хотфикс](../docs/guides/hotfix.md)
- [Пример: срочный хотфикс](hotfix.md)

---

<div align="center">

[⬆ Наверх](#работа-с-worktree) · [К примерам](README.md)

</div>
