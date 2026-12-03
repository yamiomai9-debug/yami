# Yami: установка программы

Файлы в архиве: `index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`.
Программу нужно один раз выложить в интернет (бесплатно, на GitHub Pages). После этого её открывают и устанавливают все клиенты по одной ссылке, а данные каждого клиента хранятся у него на устройстве и в его Google Drive.

## 1. Хостинг (GitHub Pages, бесплатно)
1. Зарегистрируйся на github.com.
2. «New repository» → название `yami` → Public → Create.
3. «Add file → Upload files» → перетащи все 5 файлов → «Commit changes».
4. Settings → Pages → Source: «Deploy from a branch», Branch: `main`, папка `/ (root)` → Save.
5. Через 1–2 минуты программа будет доступна по адресу `https://ТВОЙ-ЛОГИН.github.io/yami/`.

## 2. Google Drive (бесплатно)
1. Открой console.cloud.google.com → создай проект «Yami».
2. APIs & Services → Library → найди **Google Drive API** → Enable.
3. Google Auth Platform → Branding: название приложения **Yami** и твоя почта.
   Audience: **External**, затем нажми **Publish app** (In production).
4. Data access → Add scopes → `.../auth/drive.file` → Save.
5. Clients → Create client → тип **Web application** →
   Authorized JavaScript origins: `https://ТВОЙ-ЛОГИН.github.io` → Create.
6. Скопируй **Client ID** (заканчивается на `.apps.googleusercontent.com`).
7. На GitHub открой `index.html` → карандаш (Edit) → найди строку
   `const GOOGLE_CLIENT_ID = '';` → вставь ID между кавычками → Commit changes.

## 3. Установка у клиента
- **Компьютер (Chrome/Edge):** открыть ссылку → значок «Установить» в адресной строке.
- **iPhone (Safari):** открыть ссылку → «Поделиться» → «На экран „Домой“».
- **Android (Chrome):** открыть ссылку → ⋮ → «Установить приложение».
- В программе: ⚙ Ustawienia → выбрать профессию → «☁ Synchronizuj z Google» → войти **в Gmail клиента**. То же самое сделать на втором устройстве.

## Что важно знать
- Данные хранятся на устройстве и работают без интернета. После каждого изменения программа сама отправляет их на Google Drive, пока есть вход. Вход действует около часа. Если у облачка оранжевая точка, нажми на него.
- Если одну и ту же запись изменили на двух устройствах до синхронизации, сохраняется более новая версия.
- На Google Drive клиента: папка «Yami – dane» (данные, фото и ежедневные копии за 30 дней).
- На iPhone программу обязательно ставить «на экран Домой» и подключать Google, иначе Safari может удалить данные сайта, если им долго не пользоваться.
- Кнопка «Pobierz kopię (plik)» делает полную копию в файл, его можно сохранить на флешку.
