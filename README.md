# HOTLINE 1.0 Infinity

## Публикация на GitHub Pages

1. Распакуйте архив. Загрузите содержимое в корень ветки main репозитория Hotline-wiki. Файлы index.html и latest.json должны лежать рядом с папками assets, ru и en. Сохраните изменения через Commit changes.
2. В Settings → Pages выберите Deploy from a branch, main, /(root) и Save. Если репозиторий уже публикует корень main, оставьте настройки как есть.
3. Откройте сайт через Visit site. Добавьте к его адресу /latest.json. Убедитесь, что браузер показывает JSON с версией 1.0.0.
4. В Roblox Studio включите Allow HTTP Requests. В ServerScriptService → Hotline → Config укажите адрес опубликованного файла в UpdateManifestUrl. Для стандартного адреса этой вики строка выглядит так

```lua
UpdateManifestUrl = "https://lightek-research.github.io/Hotline-wiki/latest.json",
```

Если изменили домен или название репозитория, используйте свой адрес. Сохраните модель с настройкой перед распространением.

## Новый релиз

Сначала обновите UIStyle.Version и Scripts.ReleaseCheck.Build в модели. Для 1.0.0 код сборки равен 10000, для 1.0.1 он равен 10001, для 1.1.0 он равен 10100. Формула — major × 10000 + minor × 100 + patch. Выпустите новую модель и только затем поменяйте версию в latest.json, например на {"version":"1.0.1"}. Сохраните файл в UTF-8 без BOM. Проверьте опубликованный адрес. Кеш на сервере действует до пяти минут. Проверка выполняется при установке GUI оператору, без постоянного опроса.

Тестовый баннер включён только в Studio. Его можно отключить в Client → LocalStorage → Modules → UpdateNotice через PREVIEW_IN_STUDIO = false. Задержка START_DELAY_SECONDS равна 5 секундам, время показа HOLD_SECONDS — 4 секундам.

В первой схеме виден Discord-инвайт. При публикации он станет доступен посетителям сайта.

[GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
