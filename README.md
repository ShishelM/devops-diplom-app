# Тестовое веб-приложение (Docker + CI/CD)

> **Главный репозиторий дипломного проекта:** [ShishelM/devops-diplom](https://github.com/ShishelM/devops-diplom)

Репозиторий содержит исходный код статического веб-приложения на базе Nginx, `Dockerfile` для сборки контейнера и CI/CD пайплайн **GitHub Actions** с автоматической публикацией образов в Docker Hub и обновлением релиза в закрытом кластере Kubernetes через **Self-Hosted Runner** на Bastion-хосте.

---

## 1. Артефакты и ссылки

* **Публичный образ в Docker Hub:** [shishelm/diplom-app](https://hub.docker.com/r/shishelm/diplom-app)
* **Актуальный релизный тег:** `v1.0.5`
* **Манифесты развертывания в Kubernetes:** [ShishelM/devops-diplom-k8s](https://github.com/ShishelM/devops-diplom-k8s)

---

## 2. Структура репозитория

```text
.
├── .github/
│   └── workflows/
│       └── ci-cd.yml   # Пайплайн сборки образа и деплоя в Kubernetes
├── app/
│   └── index.html      # Статическая веб-страница приложения
├── Dockerfile          # Инструкция сборки образа на базе nginx:1.27-alpine
└── README.md           # Документация приложения и CI/CD
```

---

## 3. Логика работы CI/CD (`.github/workflows/ci-cd.yml`)

Пайплайн разделён на два этапа:

1. **Сборка и публикация образа (`Build & Push Docker Image`):**
   * Выполняется на облачном раннере `ubuntu-latest` при каждом пуше в ветку `main` или создании Git-тега `v*`.
   * Собирает образ с помощью Docker Buildx и отправляет его в Docker Hub (`shishelm/diplom-app`):
     * При коммите в `main` присваиваются теги `sha-<короткий-хеш>` и `latest`.
     * При создании Git-тега (например, `v1.0.5`) присваиваются теги `v1.0.5` и `latest`.
2. **Автоматический деплой в Kubernetes (`Deploy to Kubernetes`):**
   * Срабатывает **только при отправке Git-тега** формата `v*` после успешной сборки образа.
   * Запускается на **Self-Hosted Runner**, развёрнутом как служба `systemd` на **Bastion-хосте** внутри VPC, что позволяет безопасно управлять закрытым кластером без открытия порта API (`6443`) в интернет.
   * Выполняет обновление образа в `Deployment` и контролирует успешное завершение выкатки:
     ```bash
     kubectl set image deployment/diplom-app diplom-app=shishelm/diplom-app:<TAG> -n default
     kubectl rollout status deployment/diplom-app -n default --timeout=120s
     ```

---

## 4. Настройка секретов и Self-Hosted Runner

### Секреты репозитория (`Settings → Secrets and variables → Actions`)
* `DOCKERHUB_USERNAME` — логин учётной записи Docker Hub.
* `DOCKERHUB_TOKEN` — токен доступа Docker Hub с правами `Read & Write`.

### Подготовка Self-Hosted Runner на Bastion-хосте
1. На Bastion-хост скопирован конфиг кластера (`~/.kube/config`) и установлен бинарный файл `kubectl` (`v1.30.4`).
2. Агент GitHub Actions зарегистрирован в разделе `Settings → Actions → Runners` с меткой `self-hosted` и запущен в виде системного сервиса (`sudo ./svc.sh install && sudo ./svc.sh start`).

---

## 5. Выпуск нового релиза

Чтобы собрать новую версию приложения и автоматически выкатить её в Kubernetes:

```bash
# 1. Внесите изменения в app/index.html и зафиксируйте в main
git add app/index.html
git commit -m "Release v1.0.6"
git push origin main

# 2. Создайте и отправьте Git-тег версии
git tag v1.0.6
git push origin v1.0.6
```
