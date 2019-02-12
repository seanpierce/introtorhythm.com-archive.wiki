# AWS Storage Integration

Admin-uploaded files are stored in an AWS S3 bucket. This functionality is possible using the `boto3` and `django-storages` python packages. Stored files are read to the page on load. See implementation docs [here](https://simpleisbetterthancomplex.com/tutorial/2017/08/01/how-to-setup-amazon-s3-in-a-django-project.html).