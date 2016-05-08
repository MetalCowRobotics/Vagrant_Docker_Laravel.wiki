### Config Files
- ````Vagrantfile````

This is the config file for the Vagrant VM. It is where all the ports, vm setup, shared directories, and etc are setup.
- ````docker-compose.yml````

This is the config file for the Docker Containers. It is where all the containers are defined in a similar manner to vagrant. With configuration of port mapping, shared directories, and etc.

### Directories
- ````data```` Directory

This is where the MySQL Database is stored
- ````src```` Directory

This is where all the Laravel Project files are stored. You want to modify things in this directory. All modifications are automatically synced with the VM. 

### Scripts
- ````docker_start.sh````

This is the start script for the docker containers. It runs when the VM is provisioned / first started.