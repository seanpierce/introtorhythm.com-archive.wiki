# Deployment Notes

The application is hosted on a DigitalOcean droplet cloud server running Ubuntu (16.04.5 x64). See Ubuntu setup documentation [here](https://www.digitalocean.com/community/tutorials/how-to-install-django-and-set-up-a-development-environment-on-ubuntu-16-04). The application is served using [Nginx](https://www.nginx.com/) and [Gunicorn](https://gunicorn.org/). See webserver configuration documentation [here](https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-ubuntu-16-04).

Updates can be deployed [using ssh or sftp](https://github.com/seanpierce/introtorhythm.com/wiki/Server-Access). If using ssh (preferred) navigate to the root of the project where you can access the project's git repository. Run `git pull origin master` to bring the latest updates onto the server from github.

After deploying code, or making updates on the server, restart nginx and gunicorn by running:
* `sudo systemctl restart nginx gunicorn`