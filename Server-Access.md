# Server Access

The server is set up to be accessible via ssh and sftp

### SSH
```shell
$ ssh [user]@[ip.address]
``` 
Using SSH requires that you have a valid ssh key installed on the machine with which you are attempting to access the server. Do not delete your SSH key unless you absolutely need to. See the [initial server setup documentation](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-18-04) for more details.

### SFTP
Currently, the server allows for the same ssh user to access the file system via sftp on the machine that hosts the valid ssh key. A profile was set up though filezilla to allow access via a GUI.