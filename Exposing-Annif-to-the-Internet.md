
*Draft*

Annif can be used in production by REST API or Web UI. These can be opened to everyone or only users in a private network. 

One example is the [Finto AI service](https://ai.finto.fi/) by the National Library of Finland. It is run on an OpenShift Container Platform environment. [Finto AI's GitHub repository](https://github.com/NatLibFi/FintoAI) contains code for the service.

## Security considerations

> [!WARNING]
>When exposing Annif to the public internet, be aware that Annif on its own only provides a basic REST API and Web UI but *does not include* any authentication or authorization mechanisms (apart from project-level visibility settings and the `allow_learn` setting). It also does not protect against server or network overload, denial of service attacks and other potentially malicious traffic.

> [!IMPORTANT]
>To protect an Annif service from potentially harmful traffic, its REST API and Web UI should be placed behind a web proxy, web application firewall and/or API gateway. Examples of such infrastructure include Nginx in reverse proxy mode, Apache with `mod_proxy`, or commercial solutions such as Cloudflare or Fastly. The proxy service should take care of aspects such as:
>
>* authorization and authentication (e.g. with a password or API key)
>* rate limits
>* request size limits
>* filtering of malicious or misconfigured traffic and bots
>* restricting access to specific API methods
>
>By its nature, Annif performs relatively heavy computation on incoming requests. When doing so, it may consume large amounts of CPU and/or RAM. When facing an unknown amount of incoming traffic, it is important to limit the consequences of potential resource exhaustion on the server infrastructure running Annif. A particularly large request or a flood of requests may cause out-of-memory errors or excessively long computation. Running Annif in an isolated environment separate from other important services helps to limit the risks associated with high resource use; even if the server running Annif is temporarily overloaded, it should not cause degradation of other services. We also recommend using a framework that automatically restarts the Annif service in case of crashes or lack of timely responses.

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
