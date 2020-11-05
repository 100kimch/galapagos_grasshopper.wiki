# Initial setups to edge_server

## Setup user

```bash
# useradd www-data
# groupadd deploy
# usermod -a -G deploy www-data
# usermod -a -G deploy <username>
# chown <user-name>:deploy /var/www/<project-name>
# chown <user-name>:deploy /var/www/<vitrualenv-name>
```