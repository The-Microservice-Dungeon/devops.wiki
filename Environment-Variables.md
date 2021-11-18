To ensure that all of the services work within the prodution environment, it is necessary, that each service uses environment variables that can be set in the container. You can usually set environment variables in your local IDE as well, so you don't have to change any code when you push your changes.

## Specification

```yml
KAFKA_BOOTSTRAP_ADDRESS: address in the form of host:port_number | example: localhost:29092
DB_HOST: hostname of your database
DB_USER: username of your database
DB_PASSWORD: password of your database ( this will be a secret in your repository )

# Addresses of all the other services, can be empty in your local environment but should be used to connect to API endpoints
GAME_SERVICE: some address
MAP_SERVICE: some address
ROBOT_SERVICE: some address
TRADING_SERVICE: some address
GAMELOG_SERVICE: some address
```