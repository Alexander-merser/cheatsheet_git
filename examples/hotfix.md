# Срочный хотфикс

**Уровень:** 👨‍💻 Средний · **Время:** 10 минут

---

## Ситуация

В продакшене найден критический баг. Нужно исправить его в `main` и в ветке поддержки `maint`.

---

## Решение

### 1. Создайте ветку от тега релиза

```bash
git fetch --tags
git switch -c hotfix/critical-bug v1.2.0
```

### 2. Исправьте баг и сделайте коммит

```bash
git add .
git commit -m "fix: исправлен критический баг в авторизации"
```

### 3. Слейте в `main`

```bash
git switch main
git pull
git merge --no-ff hotfix/critical-bug
git push origin main
```

### 4. Слейте в `maint`

```bash
git switch maint
git pull
git merge --no-ff hotfix/critical-bug
git push origin maint
```

### 5. Поставьте тег

```bash
git tag -a v1.2.1 -m "Hotfix: критический баг в авторизации"
git push origin v1.2.1
```

### 6. Удалите ветку

```bash
git branch -d hotfix/critical-bug
git push origin -d hotfix/critical-bug
```

---

## Проверка

```bash
git log --oneline --graph --all
```

Убедитесь, что коммит есть и в `main`, и в `maint`.

---

## Связанные материалы

- [Merge Upwards](../docs/workflows/merge-upwards.md)
- [Справочник: git tag](../docs/reference/advanced.md#git-tag)

---

<div align="center">

[⬆ Наверх](#срочный-хотфикс) · [К примерам](README.md)

</div>
