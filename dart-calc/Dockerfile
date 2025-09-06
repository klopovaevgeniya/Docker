# Используем официальный образ Dart
FROM dart:stable-sdk

# Устанавливаем рабочую директорию
WORKDIR /app

# Копируем Dart файл в контейнер
COPY . /app

# Компилируем Dart программу в исполняемый файл
RUN dart compile exe calc.dart -o calc

# Указываем команду для запуска
CMD ["./calc"]