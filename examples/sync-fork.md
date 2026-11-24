# Синхронизация форка

**Уровень:** 👨‍💻 Средний · **Время:** 5 минут

---

## Ситуация

Вы форкнули open-source репозиторий, сделали PR, а пока ждали ревью — оригинал ушёл вперёд на 3 коммита. Ваш PR теперь «отстаёт» от `main`, и CI показывает конфликт.

---

## Решение (транскрипт с реального кейса)

### 1. Проверьте состояние

```bash
$ git remote -v
origin    git@github.com:you/awesome-lib.git (fetch)
origin    git@github.com:you/awesome-lib.git (push)
upstream  git@github.com:original/awesome-lib.git (fetch)
upstream  git@github.com:original/awesome-lib.git (push)
```

Если `upstream` отсутствует:

```bash
git remote add upstream git@github.com:original/awesome-lib.git
```

### 2. Загрузите свежие изменения

```bash
$ git fetch upstream
From github.com:original/awesome-lib
 * [new branch]      main       -> upstream/main
```

### 3. Обновите локальный `main`

```bash
$ git switch main
$ git merge --ff-only upstream/main
Updating a1b2c3d..e4f5g6h
Fast-forward
```

### 4. Перебазируйте свою ветку

```bash
$ git switch fix/typo-in-docs
$ git rebase main
Successfully rebased and updated refs/heads/fix/typo-in-docs.
```

Если появились конфликты — см. [руководство по конфликтам](../docs/guides/conflicts.md), затем:

```bash
git add <файлы>
git rebase --continue
```

### 5. Отправьте обновлённую ветку

Rebase переписал хеши, поэтому нужен force-push — но **безопасный**:

```bash
$ git push --force-with-lease origin fix/typo-in-docs
+ a1b2c3d...f7e8d9c fix/typo-in-docs -> fix/typo-in-docs (forced update)
```

---

## Проверка

```bash
$ git log --oneline --graph --all -5
* f7e8d9c (HEAD -> fix/typo-in-docs, origin/fix/typo-in-docs) fix: опечатка
* e4f5g6h (upstream/main, origin/main, main) feat: новая фича от автора
* a1b2c3d docs: initial commit
```

Ваша ветка теперь «сидит» поверх свежего `upstream/main`.

---

## Почему `--force-with-lease`, а не `--force`

| Команда | Поведение |
|---|---|
| `--force` | Перезапишет ветку, даже если кто-то успел в неё что-то добавить |
| `--force-with-lease` | Откажется пушить, если удалённая ветка изменилась с момента вашего последнего fetch |

В open-source кто-то мог открыть PR против вашей ветки. `--force-with-lease` защитит его работу.

---

## Связанные материалы

- [Руководство: синхронизация форка](../docs/guides/sync-fork.md)
- [Справочник: удалённые репозитории](../docs/reference/remotes.md)
- [Справочник: git rebase](../docs/reference/branching.md#git-rebase)

---

<div align="center">

[⬆ Наверх](#синхронизация-форка) · [К примерам](README.md)

</div>
