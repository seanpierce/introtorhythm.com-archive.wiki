# TODOs and Considerations

* Purchase wildcard SSL certificate, or a second single-domain SSL certificate for live.introtorhythm.com
* Add `requirements.txt` file for easier dependency management
* Look into potential points of optimization by performing fewer sql queries and serializing data less. [See this article](https://medium.com/@ryleysill93/basic-performance-optimization-in-django-ebd19089a33f).
* Implement async display of "live" feature, and implement async live chat using django-channels. See the docs [here](https://channels.readthedocs.io/en/latest/)