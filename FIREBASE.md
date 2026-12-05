# SyncCinema 2.0 — Firebase Spark

Синхронизация и чат используют HTTPS/WSS к Firebase Realtime Database. Видео не пересылается, голосовой чат не включён. Старая версия: p2p.html. Не включайте Blaze, не вводите платёжные данные. На Spark превышение квоты ограничит работу, а не приведёт к автоматическому списанию.

## Настройка (однократно)
1. https://console.firebase.google.com/ → Create project → любое имя (например SyncCinema). Отключите Analytics, оставьте Spark.
2. Build → Authentication → Get started → Sign-in method → Anonymous → Enable → Save.
3. Build → Realtime Database (не Firestore) → Create Database → выберите регион → Start in locked mode. На вкладке Rules замените весь JSON содержимым database.rules.json из репозитория и нажмите Publish.
4. Project settings → General → Your apps → Web (значок </>) → Register app. Firebase Hosting не нужен. Скопируйте только публичный объект firebaseConfig (apiKey, authDomain, databaseURL, projectId, appId), включая URL созданной базы. НЕ отправляйте сервисные аккаунты, приватные ключи или токены. Объект можно передать в чат для обновления firebase-config.json в GitHub.
5. Если браузер сообщает auth/unauthorized-domain, в Authentication → Settings → Authorized domains добавьте tagaudykov17373-pixel.github.io.
6. Откройте https://tagaudykov17373-pixel.github.io/synccinema/?v=2.0 в Safari/Chrome. Создайте комнату, отправьте ссылку; второй участник открывает её и нажимает «Подключиться». Ответный код не требуется. Для первого теста используйте тестовый ролик.

## Модель безопасности
Анонимная Firebase Authentication (без формы регистрации). Код комнаты — 128 случайных бит, ссылка передаётся во фрагменте URL. Чтение только владельцу и одному закреплённому гостю; знание кода позволяет занять свободное место. Не публикуйте приглашения. Гость привязан к анонимному UID, поэтому не очищайте данные браузера. Организатор удаляет комнату при выходе. После 24 часов доступ закрывается правилами; не удалённые комнаты остаются в БД до ручной очистки. В чат сохраняются последние 16 сообщений каждого участника, а не полная история. Firebase хранит состояние, команды и сообщения, не видео. Это не сквозное шифрование чата. Публичный web config не является административным секретом; защиту обеспечивают правила. Владелец Firebase должен следить за квотой и удалять старые комнаты. Не используйте test mode.

## Проверка после настройки
Два отдельных браузера/телефона; создать, открыть ссылку, подключиться, запрет третьему участнику, тестовый ролик у обоих, запуск/пауза/перемотка, чат, обрыв сети и возврат, закрытие комнаты. До настройки реальное подключение и серверные правила не проверены. Перед полноценной эксплуатацией проверить правила в Firebase Emulator Suite.

Официальные инструкции:
https://firebase.google.com/docs/auth/web/anonymous-auth
https://firebase.google.com/docs/database/web/start
https://firebase.google.com/docs/database/security
https://firebase.google.com/docs/database/web/offline-capabilities
