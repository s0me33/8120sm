# Osmotics website — GitHub Pages

## Публикация
1. Распакуйте ZIP.
2. Загрузите **содержимое архива** в корень репозитория GitHub. `index.html` должен оказаться в корне.
3. GitHub → Settings → Pages → Build and deployment → Deploy from a branch.
4. Branch: `main`, Folder: `/ (root)`.
5. Save.

Все внутренние ссылки относительные, поэтому комплект подходит для project site вида `username.github.io/repository/`. Файл `.nojekyll` включён.

## Аналитика
`assets/js/site.js` формирует события `industry_filter` и `page_view_context` в `window.dataLayer`; их можно подключить к GTM/GA4/Яндекс Метрике.

## Контент
Фотографии, которые однозначно сопоставлены объектам в корпоративной презентации, размещены на соответствующих страницах. Векторные изображения оборудования являются схематичными и не фиксируют проектную конфигурацию.


## Обновление оформления
В assets/logo-ru.png и assets/logo-en.png лежат официальные версии логотипа. Сейчас интерфейс русскоязычный; английский логотип подготовлен для будущей EN-версии, перевод страниц не выполнен. Фотографии проектов взяты из предыдущего подтвержденного презентационного комплекта. Дополнительный архив SharePoint не удалось получить, поэтому новых фотографий из него нет. Пять отраслевых изображений адаптированы из предоставленного пользователем примера. Анимация отключается при prefers-reduced-motion.


## GitHub Pages: обязательные действия
1. Распакуйте ZIP и загрузите **содержимое** в корень репозитория (index.html должен быть в корне, не в подпапке). Скрытые файлы `.nojekyll` и `.github/workflows/pages.yml` тоже загрузите.
2. Settings > Pages > Build and deployment > Source: **GitHub Actions**. Workflow `Deploy static site to GitHub Pages` выполнится при push в main.
3. В Actions проверьте зелёный статус Deploy static site to GitHub Pages и адрес из шага deploy.
4. Если вместо сайта 404: проверьте, что репозиторий и Pages доступны, GitHub Actions включены, index.html в корне ветки main, а URL содержит имя репозитория (для project pages).
5. Альтернатива без Actions: Settings > Pages > Deploy from a branch > main > /(root). Выберите **один** способ деплоя.
6. После загрузки откройте главную и `projects/index.html`, проверьте CSS, логотипы, фильтры и фотографии.
