# infra-mysql (Apple Silicon / ARM64)

## Uso
1) Copia .env.example a .env y edítalo (ya lo tienes hecho).
2) docker compose up -d
3) docker compose logs -f mysql8
4) Conecta: host localhost, puerto ${MYSQL_PORT}, usuario ${MYSQL_USER}.

## Comandos útiles
- CLI root:
  docker exec -it mysql8-main mysql -uroot -p$MYSQL_ROOT_PASSWORD
- Probar:
  docker exec -it mysql8-main mysql -uroot -p$MYSQL_ROOT_PASSWORD -e "SHOW DATABASES; SELECT * FROM atlas_lab.hello;"
