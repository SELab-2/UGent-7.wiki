We provide three Docker stacks: a development stack, a testing stack and a production stack.

# Prerequisites

## Required

- **Docker-compose**: Both Docker stacks utilize a `.yml` file to organize components.
- **Bash**: The development and testing Docker stack include a bash script. If you're on Windows, you'll need WSL to execute it.

## Optional

- **Docker group**: By default, most Docker commands require sudo rights. You can avoid this by [adding yourself to the Docker group](https://askubuntu.com/questions/477551/how-can-i-use-docker-without-sudo).

# Development

The development and production Docker stacks differ in several aspects:

- **Database**: Instead of Postgres, a simple SQLite file is used.
- **Hot reloading**: The development Docker stack utilizes volume binding for hot reloading. After modifying backend or frontend files locally, the respective Docker container will reload to reflect the changes.

## Setup

1. Run the `development.sh` script:
    1. If the environment file, `.env`, doesn't exist, it will copy the development environment file, `.dev.env`.
    2. It will then generate self-signed SSL certificates if they don't exist.
    3. Next, it will start all Docker containers.
    4. Finally, it will display the output of the desired container.

To stop and remove all containers, press `CTRL + C`.

The `development.sh` script accepts four optional arguments:
- **c**: Performs a clean build instead of starting preexisting images. Use this option if Docker encounters an error.
- **b**: Follows the logs of the backend container.
- **f**: Follows the logs of the frontend container.
- **d**: Give what size of fixtures you want to load, accepting small, medium or large.

These arguments can be combined. If both `-b` and `-f` are provided, it will output the logs of both containers. If neither is given, the output of both the backend and frontend container is displayed.

## Access

Access to the deployed application is as follows:

- **Frontend**: Accessible at `https://localhost`.
- **Backend**: Accessible at `https://localhost/api`.

# Testing

The testing Docker stack mirrors the development stack with one notable difference: the nginx container doesn't bind ports 80, 443, and 8080; instead, it exposes them.

## Setup

1. Execute the testing.sh script. It follows the same steps as the developer script, with the exception of step 4. After executing the given tests it will delete all created images. This behaviour can be changed with the `-k` flag.

The `testing.sh` script accepts four optional arguments:
- **c**: Performs a clean build instead of starting preexisting images. Use this option if Docker encounters an error.
- **b**: Executes backend tests.
- **f**: Executes frontend tests.
- **k**: Keep the images after running the tests. 

These arguments can be combined. If both `-b` and `-f` are provided, it runs tests for both the frontend and backend. If neither is given, both the backend and frontend tests will be run.

# Production

## Setup

Deploying to production requires additional steps:

1. **SSL**: Replace self-signed certificates used in development with a CA certificate. One approach is using [certbot](https://certbot.eff.org/). Ensure the certificates are in the same directory and renamed to `certificate.crt` and `private.key`.

2. **Environment file**: Copy the production environment file, `.prod.env`, to `.env`, and populate the empty environment keys.

3. **Build & run**: Use your preferred method to build and run the containers. One way is `docker-compose -f production.yml up -d`.

## Access

Access to the deployed application is as follows:

- **Frontend**: Accessible at `https://{DJANGO_DOMAIN_NAME}`.
- **Backend**: Accessible at `https://{DJANGO_DOMAIN_NAME}/api`.

`DJANGO_DOMAIN_NAME` should be specified in the environment file.
