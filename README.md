# Тестовое приложение (Docker + CI/CD)

Статическое веб-приложение на базе Nginx с автоматической сборкой Docker-образа и деплоем в Kubernetes через GitHub Actions.

* **Образ в Docker Hub:** `https://docker.com`
* **Логика CI/CD (`.github/workflows/ci-cd.yml`):**
  * При любом коммите в ветку `main` собирается образ и публикуется в Docker Hub с тегами `sha-<commit>` и `latest`.
  * При создании и отправке Git-тега формата `v*` (например, `v1.0.0`) образ собирается с соответствующим тегом версии и автоматически выкатывается в кластер Kubernetes (`kubectl set image`).
