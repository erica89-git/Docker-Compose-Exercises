Exercise 2.11 - Containerized development environment
For my development environment, I would use Docker Compose to run the different components of a web application in containers.

The environment consists of a frontend, a backend, Redis, PostgreSQL and Nginx. Docker Compose provides a common network for these services, so the backend can communicate with Redis and PostgreSQL using their service names instead of fixed IP addresses.

I would use bind mounts for the application source code so that changes made on the host machine are immediately available inside the development containers. This allows developers to edit the source code using their preferred editor while the application itself runs inside Docker.

The main advantage is that developers do not need to manually install and configure all application dependencies on their machines. They mainly need Git, Docker and an editor. The development environment can then be started with:

docker compose up

and rebuilt when necessary with:

docker compose up --build

This makes the development setup easier to reproduce and reduces differences between developers' local environments.
