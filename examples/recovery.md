# Восстановление после ошибок

**Уровень:** 🧠 Продвинутый · **Время:** 10 минут

---

## Ситуация

Вы сделали `git reset --hard HEAD~3`, чтобы «откатить» три последних коммита. Через минуту поняли, что откатили **не те** — в них была вся сегодняшняя работа. Коммиты «исчезли» из `git log`.

---

## Решение (транскрипт)

### 1. Не паниковать — Git почти ничего не удаляет

Любое перемещение `HEAD` записывается в `reflog` на 90 дней.

```bash
$ git reflog
f7e8d9c (HEAD -> main) HEAD@{0}: reset: moving to HEAD~3
a9b8c7d HEAD@{1}: commit: feat: API для заказов
b8a7c6e HEAD@{2}: commit: test: тесты для корзины
c7b6a5d HEAD@{3}: commit: feat: корзина покупок
b3a2f1e HEAD@{4}: commit: docs: initial
```

Коммит `a9b8c7d` — верхушка потерянного стека.

### 2. Восстановите через `reset`

```bash
$ git reset --hard a9b8c7d
HEAD is now at a9b8c7d feat: API для заказов
```

### 3. Проверьте

```bash
$ git log --oneline
a9b8c7d (HEAD -> main) feat: API для заказов
b8a7c6e test: тесты для корзины
c7b6a5d feat: корзина покупок
b3a2f1e docs: initial
```

Всё на месте.

---

## Альтернатива: спасти в отдельную ветку

Если не хотите двигать `main`, создайте ветку:

```bash
git branch recovered-work a9b8c7d
git switch recovered-work
```

Теперь старый `main` остался как был, а работа доступна в `recovered-work`.

---

## Другие сценарии

### «Удалил ветку с нужными коммитами»

```bash
$ git reflog | grep feature/experiment
d1e2f3a HEAD@{12}: checkout: moving from feature/experiment to main
c4b5a6d HEAD@{15}: commit: feat: эксперимент

$ git switch -c feature/experiment c4b5a6d
Switched to a new branch 'feature/experiment'
```

### «Сделал rebase и сломал историю»

```bash
$ git reflog | head -3
f7e8d9c HEAD@{0}: rebase (finish): returning to refs/heads/main
a1b2c3d HEAD@{1}: rebase (start): checkout main

# До rebase ветка была на a1b2c3d
$ git reset --hard a1b2c3d
```

### «Запушил плохой коммит в общую ветку»

Нельзя `reset` — история уже у всех. Используйте `revert`:

```bash
git revert f7e8d9c
git push
```

---

## Профилактика

| Практика | Зачем |
|---|---|
| `git branch backup-before-rebase` перед rebase | Мгновенный откат |
| Частые коммиты | Меньше потерь |
| `git reflog` в закладках | Спасёт в 90 % случаев |
| `git stash` перед экспериментами | Не потерять WIP |
| Никогда `--force` в общих ветках | Не сломать коллегам |

---

## Связанные материалы

- [Руководство: восстановление после ошибок](../docs/guides/recovery.md)
- [Справочник: git reflog](../docs/reference/undo.md#git-reflog)
- [Справочник: git reset](../docs/reference/undo.md#git-reset)

---

<div align="center">

[⬆ Наверх](#восстановление-после-ошибок) · [К примерам](README.md)

</div>
