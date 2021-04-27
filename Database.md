This project have in `docker-compose.yml` MariaDB ready container. It will automatically use same user credentials as defined to Laravel environment variables. 

## Local Development

```
DB_CONNECTION=mysql
DB_HOST=db
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=laravel
DB_PASSWORD=laravel
```