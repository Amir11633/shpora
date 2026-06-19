echo "# shpora" >> README.md

git init

git add README.md

git commit -m "first commit"

git branch -M main

git remote add origin https://github.com/Amir11633/shpora.git

git push -u origin main


# 1. Создал проект

Перешёл в папку:

```bash
cd МойПроект
```

Создал репозиторий:

```bash
git init
```

---

# 2. Проверил состояние

```bash
git status
```

Показывает, какие файлы изменены.

---

# 3. Добавил файлы

Все файлы:

```bash
git add .
```

---

# 4. Создал коммит

```bash
git commit -m "Первый коммит"
```

Коммит = сохранение версии проекта.

---

# 5. Создал репозиторий на GitHub

Например:

```text
my-project
```

---

# 6. Связал проект с GitHub

```bash
git remote add origin https://github.com/USERNAME/my-project.git
```

Проверить:

```bash
git remote -v
```

---

# 7. Первый раз загрузил проект

Если основная ветка называется `main`:

```bash
git push -u origin main
```

Если `master`:

```bash
git push -u origin master
```

---

# 8. Обычная работа каждый день

Изменил код:

```bash
git add .
git commit -m "Что изменил"
git push
```

Всё.

---

# 9. Скачать чужой проект

```bash
git clone ССЫЛКА
```

Например:

```bash
git clone https://github.com/user/project.git
```

---

# 10. Получить новые изменения

```bash
git pull
```

---

# 11. Работа с ветками

Посмотреть ветки:

```bash
git branch
```

---

Создать новую ветку и перейти в неё:

```bash
git switch -c feature-login
```

или

```bash
git switch -c feature-dark-theme
```

---

# 12. После работы в ветке

Сохраняешь изменения:

```bash
git add .
git commit -m "Добавил тёмную тему"
```

---

# 13. Объединить с main

Перейти на главную ветку:

```bash
git switch main
```

Объединить:

```bash
git merge feature-dark-theme
```

Отправить на GitHub:

```bash
git push
```

---

# 14. Удалить ветку

После слияния:

```bash
git branch -d feature-dark-theme
```

---

# Самая важная схема

```text
Создал проект
    ↓
git init
    ↓
git add .
    ↓
git commit -m "..."
    ↓
git push
```

Если используешь ветки:

```text
main
  ↓
feature-login
  ↓
git add .
git commit -m "..."
  ↓
git switch main
  ↓
git merge feature-login
  ↓
git push
```

Если ты выучишь и поймёшь эти команды:

```bash
git init
git status
git add .
git commit -m "..."
git push
git pull
git clone
git switch
git merge
git branch
```


