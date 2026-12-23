# CHESSTAND: запуск онлайна в Telegram

## 1. Firebase
1. https://console.firebase.google.com → создай проект.
2. **Authentication** → Sign-in method → включи **Anonymous**.
3. **Realtime Database** → Create database.
4. Вкладка **Rules** → вставь и нажми Publish:

```json
{
  "rules": {
    "rooms": {
      "$id": {
        ".read": "auth != null",
        ".write": "auth != null && (!data.exists() || data.child('players/w').val() === auth.uid || data.child('players/b').val() === auth.uid || !data.child('players/b').exists())"
      }
    }
  }
}
```

5. **Project settings** → Your apps → Web (`</>`) → скопируй значения в `FIREBASE_CONFIG` в `index.html`. Если там нет `databaseURL`, возьми адрес со страницы Realtime Database.

## 2. GitHub Pages
1. Создай публичный репозиторий и загрузи `index.html`.
2. Settings → Pages → Deploy from a branch → `main`.
3. Получишь ссылку вида `https://имя.github.io/репозиторий/`.
4. В Firebase: Authentication → Settings → Authorized domains → добавь `имя.github.io`.

## 3. Telegram
1. @BotFather → `/newbot`.
2. `/newapp` → выбери бота → укажи ссылку GitHub Pages и короткое имя.
3. В `index.html` замени `APP_LINK` на `https://t.me/твой_бот/короткое_имя` и загрузи файл заново.

## Проверка
Открой мини-апп → PLAY → FRIENDS → «Создать комнату» → «Пригласить друга».

## Что знать
- В онлайне нет UNDO, а РЕВАНШ доступен после конца партии.
- King Crimson против человека показывает только угрозы, без «плана».
- Защиты от читеров нет: подходит для игры с друзьями.
- Старые комнаты остаются в базе, их можно удалять вручную в консоли.
