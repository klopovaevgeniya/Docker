# официальный образ Java
FROM openjdk:17-jdk-slim

# рабочая директория
WORKDIR /app

# копия исходный код в контейнер
COPY calc.java .

# компилируем программу
RUN javac calc.java

# команду для запуска
CMD ["java", "calc"]