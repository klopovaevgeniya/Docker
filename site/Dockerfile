# Используем официальный образ Nginx
FROM nginx:alpine

# Удаляем дефолтные файлы Nginx
RUN rm -rf /usr/share/nginx/html/*

# Копируем наши HTML файлы в контейнер
COPY *.html /usr/share/nginx/html/

# Открываем порт 80
EXPOSE 80