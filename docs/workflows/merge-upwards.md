# Merge Upwards

**Когда использовать:** есть несколько поддерживаемых веток (`maint`, `main`), и нужно гарантировать, что исправления попадут во все будущие релизы.

---

## Проблема

Классическая ошибка: хотфикс делают **только** в `main`, забывая о ветке поддержки `maint`. Или наоборот — только в `maint`, и в следующем релизе баг возвращается.

---

## Решение

**Правило:** исправление вносится в **самую старую ветку**, которой оно нужно, и затем **сливается вверх** — в более новые.

```text
maint (старейшая) ──●── fix ──●──▶ maint v1.2.1
                              ↘
main (следующая)  ─────────────●──▶ main
                              ↘
next (самая новая)  ────────────●──▶ next
```

---

## Шаги

### 1. Определить «самую старую» ветку

Куда баг должен попасть в первую очередь? Обычно это ветка поддержки стабильной версии (`maint`, `release/1.2`, `v1.x`).

### 2. Создать хотфикс от неё

```bash
git switch maint
git pull
git switch -c hotfix/critical
# исправить, закоммитить
```

### 3. Слить в старую ветку

```bash
git switch maint
git merge --no-ff hotfix/critical
git tag -a v1.2.1 -m "Hotfix"
git push origin maint v1.2.1
```

### 4. Слить вверх — в `main`

```bash
git switch main
git merge --no-ff hotfix/critical
git push origin main
```

### 5. Слить вверх — в ещё более новую ветку

```bash
git switch next
git merge --no-ff hotfix/critical
git push origin next
```

### 6. Удалить ветку

```bash
git branch -d hotfix/critical
git push origin -d hotfix/critical
```

---

## Правила

1. Хотфикс **сначала** в старую ветку.
2. Затем **merge upwards** — во все более новые.
3. Никогда не делай хотфикс только в `main` — вернётся регрессией.
4. После merge — тег на каждой ветке поддержки.

---

## Anti-patterns

| ❌ | ✅ |
|---|---|
| Хотфикс только в `main` | Хотфикс сначала в `maint`, затем upwards |
| Хотфикс только в `maint` | Также merge в `main` и новее |
| Cherry-pick «по необходимости» | Полноценный merge upwards |
| Забыть поставить тег | Тег на каждой поддерживаемой ветке |

---

## Пример: две поддерживаемые версии

Есть ветки `v1.x` и `v2.x` плюс `main`:

```bash
# Баг задевает все версии
git switch v1.x
git switch -c hotfix/cve-2026-0001
# фикс
git commit -am "fix: закрыта уязвимость CVE-2026-0001"

git switch v1.x
git merge --no-ff hotfix/cve-2026-0001
git tag -a v1.8.3 -m "Security fix"

git switch v2.x
git merge --no-ff hotfix/cve-2026-0001
git tag -a v2.1.5 -m "Security fix"

git switch main
git merge --no-ff hotfix/cve-2026-0001

git branch -d hotfix/cve-2026-0001
```

---

## Связанные материалы

- [Руководство: срочный хотфикс](../guides/hotfix.md)
- [Пример: срочный хотфикс](../../examples/hotfix.md)
- [Git Flow](git-flow.md)

---

<div align="center">

[⬆ Наверх](#merge-upwards) · [К рабочим процессам](README.md)

</div>
