# Backend

- **Django with DRF (Django Rest Framework)**: Django, a high-level Python web framework, along with DRF to construct our RESTful API, following Django and DRF conventions. We used Django version 5 and utilized Python 3.11 for development.
- **Postgres Database**: We opted for Postgres as our database system due to its seamless integration with Django and relational capabilities.

## Documentation

Our REST API follows the OpenAPI specification version 3.11. A schema is generated automatically using Swagger and can be found at `/api/swagger`.

## Authentication

Authentication is done through the UGent CAS service. The authentication endpoint can be found at `/api/auth/cas/login`. Only when `DEBUG=true` is set in the environment file, the authentication procedure redirects to an endpoint that gives back obtained JWT tokens and the CAS attributes of the authenticated user.

# Frontend

- **Vue.js**: Our single-page application is developed using Vue.js, a progressive JavaScript framework known for its simplicity and flexibility in building interactive user interfaces.
    - **PrimeVue, PrimeFlex and PrimeIcons**: we leveraged notable packages from PrimeTek, to integrate customizable and feature-rich UI components.
- **Vite**: For an efficient development workflow, we recommend using Vite, offering a fast development server with HMR support.

# Containerization and deployment

Our application stacks are containerized using Docker. We're making use of 6 containers.
- **Nginx**: Reverse Proxy that redirects the requests to either the backend or frontend container.
- **Backend**: The container running django by making use of gunicorn.
- **Frontend**: After building the frontend we're using another nginx container to serve the frontend to any requests coming in.
- **Postgres**: Our database.
- **Redis**: In memory data store.
- **Celery**: Allows us to run tasks from django in the background.