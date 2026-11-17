# Срочный хотфикс

**Уровень:** 👨‍💻 Средний · **Время:** 10 минут

---

## Задача

Исправить критический баг в продакшене, не дожидаясь следующего релиза, и не потерять исправление в будущих версиях.

---

## Ситуация

В версии `v1.2.0` найден критический баг. Нужно:

1. Исправить его от тега `v1.2.0`.
2. Слить в `main` (для будущих релизов).
3. Слить в `maint` (ветка поддержки).
4. Поставить тег `v1.2.1`.

---

## Решение

### 1. Убедитесь, что теги загружены

```bash
git fetch --tags
git tag --list "v1.2.*"
```

```text
v1.2.0
```

### 2. Создайте ветку от тега

```bash
git switch -c hotfix/critical-bug v1.2.0
```

### 3. Исправьте баг и закоммитьте

```bash
git add .
git commit -m "fix: исправлена уязвимость в авторизации"
```

### 4. Слейте в `main`

```bash
git switch main
git pull
git merge --no-ff hotfix/critical-bug
git push origin main
```

`--no-ff` сохраняет информацию о том, что это был хотфикс, в виде merge-коммита.

### 5. Слейте в `maint`

```bash
git switch maint
git pull
git merge --no-ff hotfix/critical-bug
git push origin maint
```

### 6. Поставьте тег на `maint`

```bash
git tag -a v1.2.1 -m "Hotfix: уязвимость в авторизации"
git push origin v1.2.1
```

### 7. Удалите ветку

```bash
git branch -d hotfix/critical-bug
git push origin -d hotfix/critical-bug
```

---

## Объяснение

Этот процесс называется **«Merge Upwards»**: исправление вносится в самую старую ветку, которой оно нужно, и затем сливается в более новые. Так гарантируется, что баг не вернётся в будущих релизах.

```text
v1.2.0 ──●── hotfix ──●── maint (v1.2.1)
                      └──●── main
```

> **⚠️ Внимание:** Если баг затрагивает несколько поддерживаемых версий, повторите шаги 5–6 для каждой ветки поддержки.

---

## Проверка

```bash
git log --oneline --graph --all
git tag --contains HEAD~1
```

Убедитесь, что коммит хотфикса есть и в `main`, и в `maint`, а тег `v1.2.1` указывает на правильный коммит.

---

## Связанные материалы

- [Merge Upwards](../workflows/merge-upwards.md)
- [Справочник: git tag](../reference/advanced.md#git-tag)
- [Пример: срочный хотфикс](../../examples/hotfix.md)

---

<div align="center">

[⬆ Наверх](#срочный-хотфикс) · [К руководствам](README.md)

</div>
