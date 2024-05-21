```
version: '3.3'
services:
  db:
    image: mariadb:11.1.2
    #restart: always
    environment:
      MYSQL_DATABASE: 'javaBot'
      MYSQL_USER: 'test-db-user'
      MYSQL_PASSWORD: 'password'
      MYSQL_ROOT_PASSWORD: 'password'
    ports:
      # <Port exposed> : <MySQL Port running inside container>
      - 3307:3306
    expose:
      # Opens port 3306 on the container
      - 3306
    volumes:
      - ./db/data:/var/lib/mysql
      - ./db/backups:/home/mods/maria/backup
```