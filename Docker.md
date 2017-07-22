## Mailcatcher
Below is a list of how you can `build`, `install`(which also starts the container right away), `start` and `stop` the docker `auth-sso-mailcatcher-web` and `auth-sso-mailcatcher-smtp` containers.

Build:
- cd `\\auth-sso\docker\mailcatcher`
- `docker build -t "auth-sso-mailcatcher" .`

Install:
- `docker run -d -p 1080:1080 --name auth-sso-mailcatcher-web auth-sso-mailcatcher`
- `docker run -d -p 1025:1025 --name auth-sso-mailcatcher-smtp auth-sso-mailcatcher`

Start:
- `docker start auth-sso-mailcatcher-web`
- `docker start auth-sso-mailcatcher-smtp`

Stop:
- `docker stop auth-sso-mailcatcher-web`
- `docker stop auth-sso-mailcatcher-smtp`

## Redis
Below is a list of how you can `build`, `install`(which also starts the container right away), `start` and `stop` the docker `auth-sso-redis` container.

Build:
- cd `\\auth-sso\docker\redis`
- `docker build -t "auth-sso-redis" .`

Install:
- `docker run -d --name auth-sso-redis auth-sso-redis`

Start:
- `docker start auth-sso-redis`

Stop:
- `docker stop auth-sso-redis`
