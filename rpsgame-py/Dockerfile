# Используем официальный образ Python
FROM python:3.9-slim

LABEL version = "1.0.1"

# Устанавливаем рабочую директорию
WORKDIR /app

# Копируем файл с игрой в контейнер
COPY . /app

# Указываем команду для запуска
CMD ["python", "RockPaperScissorsGame.py"]