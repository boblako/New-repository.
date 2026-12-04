# Radotech — 3D-просмотр

Интерактивная страница с 3D-моделью прибора Radotech (three.js, без внешних зависимостей).

## Что внутри

```
index.html          — страница просмотрщика
radotech.glb        — модель (экспорт из Blender)
lib/                — three.js и аддоны (локально, интернет для страницы не нужен)
.nojekyll           — чтобы GitHub Pages отдавал файлы как есть
```

Управление: ЛКМ — вращение, колесо — масштаб, ПКМ — сдвиг, двойной клик — сброс вида.
Есть ползунок «Контраст» и переключатель фона «День / Ночь».

Страница должна открываться по http(s) — при открытии файла напрямую с диска
(`file://`) браузер заблокирует загрузку модели.

---

## Публикация на GitHub Pages

### Вариант А — через сайт GitHub (без командной строки)

1. Зайдите на github.com → **New repository**.
2. Имя: `radotech` (или любое), тип: **Public**, галочку «Add a README» можно не ставить → **Create repository**.
3. На странице пустого репозитория нажмите **uploading an existing file**
   (или **Add file → Upload files**).
4. Перетащите **всё содержимое папки `dist`** — то есть `index.html`, `radotech.glb`,
   папку `lib` и файл `.nojekyll`. Важно: тащите именно содержимое, а не саму папку `dist`,
   чтобы `index.html` оказался в корне репозитория.
   Папку `lib` можно перетащить целиком — структура внутри сохранится.
5. Внизу нажмите **Commit changes**.
6. Репозиторий → **Settings** → раздел **Pages**:
   * Source: **Deploy from a branch**
   * Branch: **main**, папка **/ (root)** → **Save**.
7. Подождите 1–2 минуты и обновите страницу Settings → Pages — сверху появится ссылка вида
   **https://ЛОГИН.github.io/radotech/**

### Вариант Б — через git (быстрее, если git уже установлен)

Создайте пустой репозиторий `radotech` на github.com (как в п.1–2), затем в терминале:

```powershell
cd "C:\-\05-claude\04 blender radotech\dist"
git init
git add .
git commit -m "Radotech 3D viewer"
git branch -M main
git remote add origin https://github.com/ЛОГИН/radotech.git
git push -u origin main
```

После первого push: **Settings → Pages → Deploy from a branch → main / (root) → Save**.

### Ссылка

```
https://ЛОГИН.github.io/radotech/
```

Если назвать репозиторий `ЛОГИН.github.io`, адрес будет короче: `https://ЛОГИН.github.io/`
(такой репозиторий может быть только один на аккаунт).

### Обновить страницу

Перезалейте изменённые файлы тем же способом (Add file → Upload files) или `git add . && git commit -m "update" && git push`.
GitHub Pages пересоберётся за минуту.

---

## Вставить на страницу Shopify

Готовую ссылку можно встроить в любую страницу Shopify через секцию **Custom Liquid**:

```html
<iframe src="https://ЛОГИН.github.io/radotech/"
        style="width:100%;height:85vh;border:0;border-radius:12px"
        loading="lazy" allowfullscreen></iframe>
```

## Свой домен (необязательно)

Settings → Pages → Custom domain → впишите поддомен (например `3d.сайт.ру`) и
пропишите у регистратора CNAME на `ЛОГИН.github.io`.
