# Docker WP API

WordPress callable by API.

## Docker

```bash
docker pull soulteary/wp-api:latest
docker pull soulteary/wp-api:7.2.0

docker pull soulteary/wp-api:latest-sqlite
docker pull soulteary/wp-api:7.2.0-sqlite
```

## Upgrade

Back up the complete WordPress directory and database before changing images.
The regular image uses WordPress 7.2.0 with PHP 8.6 and the SQLite variant uses
[soulteary/sqlite-wordpress 2027.01.01-r1](https://github.com/soulteary/docker-sqlite-wordpress/releases/tag/2027.01.01-r1).
Both images verify WP-CLI 3.0.1 against its published SHA-256 digest.

## Credits

- https://github.com/soulteary/docker-sqlite-wordpress
