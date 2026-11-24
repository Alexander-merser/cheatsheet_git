# Git Flow

**Когда использовать:** продукты с несколькими поддерживаемыми версиями, редкими, но крупными релизами.

> **⚠️ Для большинства современных веб-проектов Git Flow — избыточен.** Он подходит, когда важна поддержка нескольких версий одновременно (десктоп, мобильные приложения, embedded).

---

## Ветки

| Ветка | Назначение | Живёт |
|---|---|---|
| `main` | Продакшн-релизы | Всегда |
| `develop` | Интеграция фич | Всегда |
| `feature/*` | Новая функциональность | До merge в develop |
| `release/*` | Подготовка релиза | До merge в main и develop |
| `hotfix/*` | Срочные исправления | До merge в main и develop |

---

## Схема

```text
main     ─●───────────────●────────●─▶
           \             / \      /
release     \    ●──●──●    \    /
             \  /          \  /
develop   ────●──●──●──●───●──●───●─▶
              \/     \/       \/
            feature  feature  hotfix
```

---

## Типичный цикл

### 1. Начало фичи

```bash
git switch develop
git pull
git switch -c feature/login
```

### 2. Разработка

```bash
git add .
git commit -m "feat(auth): добавлен OAuth"
git push -u origin feature/login
```

PR → ревью → merge в `develop`.

### 3. Подготовка релиза

```bash
git switch develop
git pull
git switch -c release/1.3.0
```

Здесь — только исправления багов и подготовка (версии, changelog). Никаких новых фич.

### 4. Релиз

```bash
git switch main
git merge --no-ff release/1.3.0
git tag -a v1.3.0 -m "Release 1.3.0"
git push origin main
git push origin v1.3.0

# Слить обратно в develop, чтобы фиксы из релиза попали в следующую версию
git switch develop
git merge --no-ff release/1.3.0
git branch -d release/1.3.0
```

### 5. Хотфикс

```bash
git switch main
git pull
git switch -c hotfix/critical

# фикс + коммит
git commit -am "fix: исправлена уязвимость"
git switch main
git merge --no-ff hotfix/critical
git tag -a v1.3.1 -m "Hotfix 1.3.1"

git switch develop
git merge --no-ff hotfix/critical
git branch -d hotfix/critical
```

---

## Плюсы и минусы

| Плюсы | Минусы |
|---|---|
| Чёткая поддержка версий | Много веток, сложнее навигация |
| Отдельная фаза подготовки релиза | Долгоживущий `develop` → конфликты |
| Хотфиксы в обход develop | Медленная доставка |
| Подходит для регламентированных релизов | Не для CI/CD с деплоем в день |

---

## Связанные материалы

- [GitHub Flow](github-flow.md)
- [Trunk-based](trunk-based.md)
- [Merge Upwards](merge-upwards.md) — для хотфиксов

---

<div align="center">

[⬆ Наверх](#git-flow) · [К рабочим процессам](README.md)

</div>
