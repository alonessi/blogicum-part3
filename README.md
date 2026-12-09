# Блогикум, часть 3

Учебный блог на Django. Публикации с изображениями, профили, комментарии,
пагинация и регистрация пользователей.

## Локальный запуск

Рекомендуется Python 3.10 или 3.11.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python blogicum/manage.py migrate
python blogicum/manage.py runserver
```

В Windows вместо `source .venv/bin/activate` запустите
`.venv\Scripts\activate`. Для создания администратора используйте
`python blogicum/manage.py createsuperuser`. Учебные письма сохраняются в
`blogicum/sent_emails/`, а не отправляются через интернет.

Проверка конфигурации: `python blogicum/manage.py check`.
