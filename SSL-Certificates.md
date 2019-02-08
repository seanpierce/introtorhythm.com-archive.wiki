# SSL Certificates

Currently, ITR has a single-domain, positivessl certificate by Comodo, issued through namecheap. This certificate will expire `December 22, 2019`. See more info [here](https://www.namecheap.com/security/ssl-certificates/comodo/positivessl.aspx?gclid=EAIaIQobChMI9o6Qz9eV4AIVlaDsCh2icAKxEAAYASAAEgKilvD_BwE).

The SSL certificate for the main site was implemented via a combination of the following artices: <a href="https://simpleisbetterthancomplex.com/tutorial/2016/05/11/how-to-setup-ssl-certificate-on-nginx-for-django-application.html">Simple Cert</a> and <a href="https://www.digitalocean.com/community/tutorials/how-to-install-an-ssl-certificate-from-a-commercial-certificate-authority#install-certificate-on-web-server">Digitalocean install ssl cert instructions</a>. When this cert expires, do not renew it! Instead use a free `letsencrypt` cert, and install it using `certbot` (see below).

The live.introtorhtyhm.com server has a free cert from [letsencrypt](https://letsencrypt.org/) via [certbot](https://certbot.eff.org/). See [this article](https://certbot.eff.org/lets-encrypt/ubuntuxenial-nginx) for installation and renewal instructions. The live site's cert is set to expire `February 5, 2020`.
