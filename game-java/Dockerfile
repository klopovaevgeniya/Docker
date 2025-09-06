# Используем официальный образ Java
FROM openjdk:17-jdk-slim

# Устанавливаем рабочую директорию
WORKDIR /app

# Копируем исходный код в контейнер
COPY . /app

# Компилируем Java программу
RUN javac game.java

# Указываем команду для запуска
CMD ["java", "game"]