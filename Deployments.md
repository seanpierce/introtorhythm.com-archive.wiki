# Deployment Notes

The application is hosted on a DigitalOcean droplet cloud server running Ubuntu (16.04.5 x64). See Ubuntu setup documentation [here](https://www.digitalocean.com/community/tutorials/how-to-install-django-and-set-up-a-development-environment-on-ubuntu-16-04). The application is served using [Nginx](https://www.nginx.com/) and [Gunicorn](https://gunicorn.org/). See webserver configuration documentation [here](https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-ubuntu-16-04).

After deploying code, or making updates on the server, restart nginx and gunicorn by running:
* `sudo systemctl restart nginx gunicorn`