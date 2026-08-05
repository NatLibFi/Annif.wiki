
*Draft*

Annif can be used in production by REST API or Web UI. These can be opened to everyone or only users in a private network. 

One example is the [Finto AI
service](https://ai.finto.fi/) by the National Library of Finland. It is run on an OpenShift
Container Platform environment. [Finto AI's GitHub repository](https://github.com/NatLibFi/FintoAI) contains code for the service.


## Web component stack
Annif is based on [Flask](https://flask.palletsprojects.com/en/2.2.x/),
which is a WSGI (Web Server Gateway Interface) *application framework*
well suitable for development and debugging, but in production systems
[it is recommended](https://flask.palletsprojects.com/en/2.2.x/deploying/)
to use a WSGI *server* in front.

[Gunicorn](https://gunicorn.org/) is a good choice for the WSGI server. 
To start Annif behind Gunicorn run e.g.

    gunicorn "annif:create_app()" --bind 0.0.0.0:8000 --timeout 600 --worker-class uvicorn.workers.UvicornWorker

This exposes port 8000, sets the timeout to 600 s to allow the Annif models to load in case they are large, and uses Uvicorn workers. 

> [!TIP]
> It might be wise to limit the maximum amount of content or the size of the request that can be fed into Annif

In addition to a WSGI server, in front of all it is recommended
to put a dedicated *HTTP server* to act as a reverse proxy.
[Gunicorn documentation](https://docs.gunicorn.org/en/stable/deploy.html)
advices to use [NGINX](https://nginx.org/).
In addition to increasing performance the proxying HTTP server can serve static files for a web page
(in the case you don't want to use the default Annif Web UI), perform TLS/SSL handling, redirections etc.

## Server platform 
The platform to run the above components can be a traditional server, but nowadays
a more common approach is to employ containers.
Docker image of Annif is available on [quay.io/natlibfi/annif](https://quay.io/repository/natlibfi/annif) repository.
The image includes Gunicorn as well as all optional dependencies of Annif
(see how to [customize the Annif image](https://github.com/NatLibFi/Annif/wiki/Usage-with-Docker#customizing-docker-image) for example to reduce the size of the image).
NGINX is better to be run on a separete container.


See also: [Annif tutorial: production use](https://github.com/NatLibFi/Annif-tutorial#book-optional-production-use)
