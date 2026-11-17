# GitHub Flow

**Когда использовать:** большинство команд, веб-проекты, частая доставка.

---

## Схема

```text
main ────●────────●────────●────▶
          \      /        /
           ●────●        /
          feature     hotfix
```

---

## Шаги

### 1. Создайте ветку от `main`

```bash
git switch main
git pull
git switch -c feature/login
```

### 2. Делайте коммиты

```bash
git add .
git commit -m "feat: добавлена форма входа"
```

### 3. Отправьте ветку

```bash
git push -u origin feature/login
```

### 4. Откройте Pull Request

- Опишите изменения.
- Свяжите с issue: `Closes #42`.
- Запросите ревью.

### 5. Ревью и правки

```bash
# После комментариев ревьюера
git add .
git commit -m "fix: учтены замечания ревью"
git push
```

### 6. Слияние

После одобрения:

- **Squash and merge** — один коммит в `main`.
- **Merge commit** — сохранить историю ветки.
- **Rebase and merge** — линейная история.

### 7. Удаление ветки

```bash
git switch main
git pull
git branch -d feature/login
git push origin -d feature/login
```

---

## Правила

- Ветка живёт не дольше 1–2 дней.
- Один PR — одна задача.
- `main` всегда готова к деплою.
- Все изменения проходят через PR.

---

## Связанные материалы

- [Trunk-based Development](trunk-based.md)
- [Code Review](../tutorials/03-code-review.md)

---

<div align="center">

[⬆ Наверх](#github-flow) · [К рабочим процессам](README.md)

</div>
