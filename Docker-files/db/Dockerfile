FROM mysql:8.0.33
ENV MYSQL_DATABASE=accounts
# Seed schema and sample data on first start
ADD https://raw.githubusercontent.com/hkhcoder/vprofile-project/docker/src/main/resources/db_backup.sql /docker-entrypoint-initdb.d/db_backup.sql
RUN chmod 644 /docker-entrypoint-initdb.d/db_backup.sql
