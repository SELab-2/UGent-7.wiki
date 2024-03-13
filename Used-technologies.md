# Backend

- **Django with DRF (Django Rest Framework)**: Django, a high-level Python web framework, along with DRF to construct our RESTful API. Following Django and DRF conventions, we ensured a robust backend structure. We implemented Django version 5 and utilized Python 3.11 for development.
- **Postgres Database**: We opted for Postgres as our database system due to its seamless integration with Django and relational capabilities.

# Frontend

- **Vue.js**: Our single-page application is developed using Vue.js, a progressive JavaScript framework known for it's simplicity and flexibility in building interactive user interfaces.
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