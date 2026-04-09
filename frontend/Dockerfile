FROM nginx:alpine
# Copy the html file to the default nginx path
COPY index.html /usr/share/nginx/html/index.html
# Cloud Run requires nginx to listen on the PORT environment variable
# This command replaces the default port 80 with 8080
RUN sed -i 's/listen       80;/listen       8080;/g' /etc/nginx/conf.d/default.conf
EXPOSE 8080
CMD ["nginx", "-g", "daemon off;"]