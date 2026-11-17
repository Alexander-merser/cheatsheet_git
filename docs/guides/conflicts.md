# Разрешение конфликтов

**Уровень:** 👨‍💻 Средний · **Время:** 10 минут

---

## Задача

Понять, почему возникают конфликты при слиянии, и научиться их разрешать.

---

## Когда возникает конфликт

Git автоматически сливает изменения, если они не пересекаются. Конфликт появляется, когда **две ветки изменили одни и те же строки** одного файла.

```text
main:     "Привет, мир"
feature:  "Привет, Git"
```

---

## Решение

### 1. Создайте конфликт (для тренировки)

```bash
git switch -c feature/greeting
echo "Привет, Git" > hello.txt
git add hello.txt
git commit -m "feat: изменено приветствие"

git switch main
echo "Привет, мир" > hello.txt
git add hello.txt
git commit -m "docs: изменено приветствие"

git merge feature/greeting
```

Git сообщит:

```text
Auto-merging hello.txt
CONFLICT (content): Merge conflict in hello.txt
Automatic merge failed; fix conflicts and then commit the result.
```

### 2. Посмотрите, какие файлы конфликтуют

```bash
git status
```

```text
Unmerged paths:
  (use "git add <file>..." to mark resolution)
        both modified:   hello.txt
```

### 3. Откройте файл и найдите маркеры

```text
<<<<<<< HEAD
Привет, мир
=======
Привет, Git
>>>>>>> feature/greeting
```

- `<<<<<<< HEAD` — ваша текущая ветка (`main`).
- `=======` — разделитель.
- `>>>>>>> feature/greeting` — входящая ветка.

### 4. Отредактируйте файл вручную

Оставьте нужный вариант (или объедините оба):

```text
Привет, Git и мир
```

Удалите все маркеры `<<<<<<<`, `=======`, `>>>>>>>`.

### 5. Отметьте конфликт как разрешённый

```bash
git add hello.txt
git commit
```

Git откроет редактор с готовым сообщением `Merge branch 'feature/greeting'`. Сохраните и закройте.

---

## Полезные команды

| Команда | Что делает |
|---|---|
| `git merge --abort` | Отменить слияние и вернуться в исходное состояние |
| `git diff` | Показать конфликтующие участки |
| `git checkout --ours hello.txt` | Взять версию текущей ветки |
| `git checkout --theirs hello.txt` | Взять версию входящей ветки |
| `git mergetool` | Открыть графический инструмент слияния |

---

## Проверка

```bash
git status
```

```text
On branch main
nothing to commit, working tree clean
```

```bash
git log --oneline --graph --all
```

Убедитесь, что появился merge-коммит с двумя родителями.

---

## Объяснение

Git не может решить, какая версия «правильная» — это задача человека. Он лишь помечает конфликтующие участки маркерами. После ручного редактирования и `git add` Git считает конфликт разрешённым.

> **⚠️ Внимание:** Никогда не оставляйте маркеры `<<<<<<<` в коде — это сломает сборку.

---

## Связанные материалы

- [Справочник: git merge](../reference/branching.md#git-merge)
- [Интерактивный rebase](interactive-rebase.md) — конфликты при rebase
- [Пример: слияние веток](../../examples/hotfix.md)

---

<div align="center">

[⬆ Наверх](#разрешение-конфликтов) · [К руководствам](README.md)

</div>
