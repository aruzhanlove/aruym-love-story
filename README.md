# Aruym Story — protected build

Это версия для загрузки на GitHub Pages или Netlify.

Что сделано:
- исходные JS-файлы объединены и закодированы в `js/app.min.js`;
- CSS объединён в `css/app.min.css`;
- отключены правый клик, Ctrl+U, F12 и основные горячие клавиши DevTools;
- добавлены `robots.txt` и `_headers` для запрета индексации.

Важно: на статическом сайте невозможно на 100% скрыть код, потому что браузер должен скачать HTML/CSS/JS, чтобы показать сайт. Эта версия прячет код от обычного просмотра и случайных людей, но человек с опытом всё равно сможет его достать.

Медиа заменяй так же:
- `assets/photos/hero.jpg`
- `assets/photos/wheel1.jpg` ... `wheel8.jpg`
- `assets/photos/chapter1.jpg` ... `chapter4.jpg`
- `assets/videos/chapter5.mp4`, `chapter6.mp4`
- `assets/music/song.mp3`
