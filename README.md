# CI/CD pipeline — README

**Цель проекта:** Внедрить автоматизированный процесс непрерывной интеграции и доставки (CI/CD) с помощью GitHub Actions для проверки, сборки и деплоя проекта. Это позволяет минимизировать ручной труд, быстрее выявлять ошибки, автоматически выполнять тесты и обеспечивать стабильный выпуск новых версий.⚙️

Этапы pipeline:
1. Проверка кода при каждом новом коммите или Pull Request.
2. Установка зависимостей.
3. Запуск автотестов.
4. Сборка приложения.
5. Автоматический деплой на сервер.

---

## Основные этапы пайплайна и триггеры

| Стадия | Описание | Триггеры |
|---|---|---|
| **Checkout** | Клонирование кода из репозитория | push, pull_request |
| **Install dependencies** | Установка зависимостей (npm/pip и т.д.) | push, pull_request |
| **Run tests** | Запуск автоматических тестов | push, pull_request |
| **Build** | Сборка приложения | push, pull_request |
| **Deploy** | Автоматический деплой на сервер | Только после успешного Build |

---

## Пример `workflow`

name: CI/CD Pipeline

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Install dependencies
        run: npm install

      - name: Run tests
        run: npm test

      - name: Build project
        run: npm run build

  deploy:
    needs: build-test
    runs-on: ubuntu-latest
    if: ${{ success() }}
    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Deploy via SSH
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SERVER_SSH_KEY }}
          script: |
            rsync -avz --delete ./build/ ${{ secrets.SERVER_USER }}@${{ secrets.SERVER_HOST }}:/var/www/html

> 💡 Примечание: замените `https://github.com/example/app-repo.git` на URL вашего проекта.

---

## Инструкция по добавлению секретов и запуску pipeline

### 🧱 Откройте репозиторий на GitHub.

### ▶️ Перейдите во вкладку Settings → Secrets and variables → Actions.

Добавьте новые секреты:
**SERVER_HOST** – адрес сервера деплоя
**SERVER_USER** – имя пользователя на сервере
**SERVER_SSH_KEY** – приватный SSH-ключ для доступа к серверу

### ▶️ Создайте директорию .github/workflows и поместите туда файл workflow *(например, ci.yml)*.

Все действия будут автоматически запускаться при каждом push или pull_request в ветку main. 🚀

---

## Полезные ссылки
- [Методичка](https://github.com/xDesh4ka/hello-devops?tab=readme-ov-file#dry-dont-repeat-yourself)

---

📘 *Проект создан для демонстрации принципов CI/CD и может быть адаптирован под любую технологию (Node.js, Java, Python, Go и т.д.).*
