# Работа с ветками

**Уровень:** 👶 Новичок · **Время:** 10 минут

---

## Задача

Научиться создавать ветки, переключаться между ними и сливать изменения обратно в основную ветку.

---

## Решение

### 1. Посмотреть существующие ветки

```bash
git branch
```

```text
* main
```

Звёздочка `*` показывает текущую ветку.

### 2. Создать ветку и сразу переключиться

```bash
git switch -c feature/login
```

```text
Switched to a new branch 'feature/login'
```

### 3. Внести изменения и закоммитить

```bash
echo "login form" > login.txt
git add login.txt
git commit -m "feat: добавлена форма входа"
```

### 4. Переключиться обратно на `main`

```bash
git switch main
```

Файл `login.txt` «исчезнет» — он есть только в ветке `feature/login`.

### 5. Слить ветку в `main`

```bash
git merge feature/login
```

```text
Updating a1b2c3d..e4f5g6h
Fast-forward
 login.txt | 1 +
 1 file changed, 1 insertion(+)
```

### 6. Удалить слитую ветку

```bash
git branch -d feature/login
```

---

## Объяснение

- **Ветка** — это лёгкий указатель на коммит. Создание ветки не копирует файлы.
- `git switch -c` создаёт ветку и переключается на неё за один шаг.
- **Fast-forward** — слияние без нового коммита, когда `main` не менялся с момента создания ветки.
- Если обе ветки менялись, Git создаст **merge-коммит** или попросит разрешить конфликт (см. [Разрешение конфликтов](conflicts.md)).

> **💡 Совет:** Называйте ветки по схеме `тип/краткое-описание`: `feature/login`, `fix/typo`, `docs/readme`.

---

## Проверка

```bash
git log --oneline --graph --all
```

```text
* e4f5g6h (HEAD -> main, feature/login) feat: добавлена форма входа
* a1b2c3d docs: initial commit
```

Убедитесь, что коммит из `feature/login` теперь есть и в `main`.

---

## Связанные материалы

- [Справочник: git branch](../reference/branching.md#git-branch)
- [Справочник: git switch](../reference/branching.md#git-switch)
- [Справочник: git merge](../reference/branching.md#git-merge)
- [Разрешение конфликтов](conflicts.md)

---

<div align="center">

[⬆ Наверх](#работа-с-ветками) · [К руководствам](README.md)

</div>
