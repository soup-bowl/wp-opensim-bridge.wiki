# Using Docker for Development
The plugin is developed using docker-compose. When run (`docker-compose up`), this will create the following environment:
* A **wordPress** site on port **80** and **443**.
* A **MySQL** database server with **no exposed ports**.
* A **phpMyAdmin** instance on port **8082** (auto-login).
* An **OpenSimulator** instance on port **8002** and **9000**.

I was unable to get the OpenSimulator container to work using [docker attach](https://docs.docker.com/engine/reference/commandline/attach/), so instead I have put the running server instance into a screen session. You can quickly gain access to this by running the following command:

`docker-compose exec metaverse screen -d -r OpenSim` (-d to detach a previous session, not necessary on first instance).
