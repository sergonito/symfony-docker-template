## http://localhost/
#### http://phpmyadmin.local/ - phpmyadmin
#### http://localhost:8080 - phpmyadmin

### Commands:
```bash
docker compose exec php bash
```
```bash
docker compose exec php composer update
```

### Clear Cache
```bash
docker compose exec php bin/console cache:clear --env=prod
```
```bash
docker compose exec php bin/console cache:warmup --env=prod
```

