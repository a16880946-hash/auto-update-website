# Автоматическое обновление веб-проекта

Учебный статический сайт для практической работы по настройке автоматической публикации через GitHub Actions и GitHub Pages.

## Структура проекта

- `index.html` — главная страница
- `css/style.css` — оформление
- `js/script.js` — JavaScript
- `.github/workflows/deploy.yml` — автоматическая публикация

## Публикация

1. Создайте на GitHub репозиторий и загрузите в него файлы проекта.
2. Убедитесь, что основная ветка называется `main`.
3. Откройте Settings → Pages.
4. В разделе Build and deployment выберите **GitHub Actions**.
5. Откройте Actions и дождитесь завершения Workflow со статусом Success.
6. Ссылка на опубликованный сайт появится в запуске Workflow или в Settings → Pages.

## Проверка автоматического обновления

Измените заголовок или стиль в `index.html` / `css/style.css`, затем выполните:

```bash
git add .
git commit -m "Update website content and design"
git push origin main
```

Отправка изменений в `main` автоматически запускает Workflow. После успешной публикации проверьте сайт по ссылке GitHub Pages.

## Важно

Workflow публикует файлы из корня проекта. Это подходит для данного статического HTML/CSS/JS проекта; сборка Vite не требуется.
