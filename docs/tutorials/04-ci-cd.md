# 04. CI/CD и Git

**Курс:** Git для команд · **Время:** 20 минут

---

## Зачем Git дружит с CI/CD

CI (непрерывная интеграция) и CD (непрерывная доставка) автоматизируют проверку и деплой каждого изменения. Git — источник истины: что попало в `main`, то и тестируется/деплоится.

---

## Типичный пайплайн

```text
push в ветку → линтер → тесты → сборка → PR → merge в main → деплой на stage → деплой на prod
```

Каждый шаг запускается автоматически при `push` или `pull_request`.

---

## Что проверять в CI

| Этап | Инструменты |
|---|---|
| Линтер | ESLint, ruff, golangci-lint, markdownlint |
| Тесты | jest, pytest, go test |
| Сборка | webpack, vite, go build, cargo build |
| Безопасность | Dependabot, Snyk, trivy |
| Артефакты | Docker image, бинарник |

---

## GitHub Actions — пример

`.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '22'
      - run: npm ci
      - run: npm run lint
      - run: npm test
```

Каждый push и каждый PR запускают эти шаги. Красный CI блокирует merge.

---

## Защита `main`

В GitHub Settings → Branches:

- ✅ Require pull request before merging.
- ✅ Require status checks (CI) to pass.
- ✅ Require approvals (1–2).
- ✅ Require linear history (squash/rebase merge).
- ✅ Do not allow force pushes.

---

## CD — деплой

### По тегу

```yaml
on:
  push:
    tags:
      - 'v*'
```

Пуш тега `v1.2.0` запускает релизный пайплайн.

### По merge в main

Каждый merge в `main` → деплой на stage. Продакшн — вручную или по расписанию.

### По окружениям

`develop` → dev, `main` → stage, тег → prod.

---

## Git-хуки

Локальные проверки до коммита или push:

`.git/hooks/pre-commit`:

```bash
#!/bin/sh
npm run lint || exit 1
```

Или через [pre-commit](https://pre-commit.com/):

```yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.6.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
```

---

## Упражнение

1. Создайте `.github/workflows/ci.yml` в своём репозитории.
2. Настройте линтер + тесты.
3. Включите защиту `main`: требовать зелёный CI.
4. Откройте PR с намеренной ошибкой — убедитесь, что CI падает и merge заблокирован.
5. Исправьте — CI зелёный, merge разрешён.

---

## Проверьте себя

1. Чем CI отличается от CD?
2. Зачем защищать `main` обязательным CI?
3. Что лучше запускать на pre-commit, а что — в CI?

<details>
<summary>Ответы</summary>

1. CI — интеграция и проверка изменений, CD — автоматическая доставка/деплой.
2. Чтобы сломанный код не попал в основную ветку и не «сломал всем жизнь».
3. Быстрые локальные проверки (линтер, форматирование) — на pre-commit; тяжёлые (тесты, сборка) — в CI.

</details>

---

## Связанные материалы

- [Урок 02. Trunk-based Development](02-trunk-based.md)
- [Урок 03. Code Review](03-code-review.md)
- [GitHub Flow](../workflows/github-flow.md)

---

<div align="center">

[⬆ Наверх](#04-cicd-и-git) · [К учебным материалам](README.md)

</div>
