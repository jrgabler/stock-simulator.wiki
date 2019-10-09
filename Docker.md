# Launching Project

This project uses Docker version 19.03.02
[Install Docker on your development machine.](https://www.docker.com/products/docker-desktop)

To deploy the primary containers (API, Database), `run docker-compose -up --build`

To check that containers are running use `docker container ls`

The Flask API runs on localhost:5000
The PostgreSQL Database runs on localhost:5432


## Accessing Database

If you need to directly access the PostgreSQL database, you can do so by running `docker exec -it [container] /bin/bash`

This will open a bash terminal as root directly within the container through which you may access PostgreSQL and other necessary functions with the appropriate credentials.