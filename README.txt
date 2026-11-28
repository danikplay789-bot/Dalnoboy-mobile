ДАЛЬНОБОЙЩИК MOBILE — PWA

Это не IPA, а устанавливаемая с Safari веб-версия игры.

КАК ОПУБЛИКОВАТЬ БЕЗ MAC:
1. На iPhone открой github.com в Safari и войди/создай аккаунт GitHub.
2. Создай новый публичный репозиторий с именем dalnoboy-mobile.
3. Открой Add file -> Upload files и загрузи ВСЕ файлы из этого архива (index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png).
4. Нажми Commit changes.
5. В репозитории открой Settings -> Pages.
6. В разделе Build and deployment выбери Deploy from a branch, ветку main и папку /(root), затем Save.
7. Подожди публикации. GitHub покажет HTTPS-ссылку вида https://ТВОЙ-АККАУНТ.github.io/dalnoboy-mobile/
8. Открой эту ссылку в Safari на iPhone -> кнопка Поделиться -> На экран «Домой» -> Добавить.

Важно:
- Для установки на главный экран сайт должен открываться по HTTPS.
- В текущем прототипе 3D-графика загружается с CDN, поэтому для игры нужен интернет.
- PWA не является IPA и не устанавливается через App Store.
- Не вводи пароль Apple ID на сторонних сайтах ради установки неизвестных IPA.
