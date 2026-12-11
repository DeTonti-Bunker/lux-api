FROM alpine:3.22

RUN apk add --no-cache sqlite

WORKDIR /db

# Keep the container running so the sqlite3 CLI can be used with `docker compose exec`.
CMD ["tail", "-f", "/dev/null"]
