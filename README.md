# ⚡ Pulse Messenger

Полноценный мессенджер с реальным временем, группами, каналами и ботами.
Работает на Python (Flask + Socket.IO), хранит данные в JSON файлах.

---

## 🚀 Быстрый старт

### 1. Установка зависимостей
```bash
pip install -r requirements.txt
```

### 2. Запуск
```bash
python app.py
```

Откройте браузер: **http://localhost:5000**

---

## ✨ Функционал

### Аккаунт
- Регистрация: Имя, Фамилия, @username, пароль
- Уникальный 8-значный номер **#12345678** — генерируется автоматически
- Не привязан к Google, телефону или email
- JWT-токен сессии в localStorage

### Чаты
- **Личные сообщения (DM)** — найди пользователя по @username или #номеру
- **Группы** — создавай с участниками, покидай
- **Каналы** — публичные и приватные, владелец пишет → подписчики читают
- **Реальное время** через WebSocket (Socket.IO)

### Контакты
- Добавляй / удаляй контакты
- Поиск по имени, @username, #номеру

### UI
- 🌙 Тёмная / ☀️ Светлая тема
- 📱 Адаптивный мобильный интерфейс
- Ответ на сообщение (свайп/двойной клик)
- Индикатор печатания
- Эмодзи-панель

### Боты
- Создавай ботов с уникальным токеном
- Токен для интеграции через Pulse Bot API

---

## 📁 Структура данных

```
data/
  users.json          — все пользователи
  groups.json         — группы
  channels.json       — каналы
  bots.json           — боты
  messages/
    {chat_id}.json    — сообщения каждого чата
```

---

## 🌐 Деплой на сервер

### Heroku / Railway / Render
```bash
# Procfile
web: python app.py
```

### Nginx + Gunicorn
```bash
pip install gunicorn eventlet
gunicorn --worker-class eventlet -w 1 app:app --bind 0.0.0.0:5000
```

### Nginx конфиг (для WebSocket):
```nginx
location / {
    proxy_pass http://localhost:5000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
}
```

---

## 🔧 Расширение функционала

### Добавить бота с командами
В `app.py` при получении сообщения можно добавить обработку команд:
```python
if text.startswith('/'):
    # handle bot command
    pass
```

### Добавить файлы и медиа
Расширить endpoint `/api/messages` для поддержки base64 изображений.

### База данных вместо JSON
Заменить `load_json/save_json` на SQLAlchemy + SQLite/PostgreSQL.
