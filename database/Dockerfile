FROM mysql:latest

WORKDIR /var/lib/mysql/

ENV MYSQL_ROOT_PASSWORD=rootpassword

ENV MYSQL_DATABASE=mydatabase

ADD sql.sql /docker-entrypoint-initdb.d

EXPOSE 3306