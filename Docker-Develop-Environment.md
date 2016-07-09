A script can be found [here](https://github.com/benj-zen/pdns_docker_dev), which enables you to build and run powerdns with different backend configurations in a docker container managing all dependencies.

## Usecase & Benefits

The script is designed to provide an easy setup for the powerdns development. You just clone the repository, run the setup and you immediately will be able to compile and run a server or the test cases.  
The benefits of a docker development environment include:
- You do not have to install any dependencies (except docker of course).
- It's easy to use pdns with different backends without changing anything on your system
- It is easy to reproduce problems other developers might face without having to worry that it's a configuration problem of the developers system

## Example workflow

### Setup
```
~$ git clone https://github.com/PowerDNS/pdns.git
~$ git clone https://github.com/benj-zen/pdns_docker_dev.git
~$ cd pdns_docker_dev
~/pdns_docker_dev$ ./pdns_dev init
Please enter the path to your pdns repository: /home/example/pdns_repo_location/
```
*After cloning the PowerDNS and pdns_docker_dev repositories the base image will now be set up.*

### Selecting and configuring a backend
```
~/pdns_docker_dev$ ./pdns_dev configure server gmysql
```
*Now building the backend image, installing dependencies for the server images and configuring the server build. Later perform this step if you want to do a clean build.*

### Compiling
```
~/pdns_docker_dev$ ./pdns_dev make server gmysql
```
*The server will now compile. This step can be repeated for building updated code.*

### Running
```
~/pdns_docker_dev$ ./pdns_dev run server gmysql
```
*The server will now run. When starting for the first time it can take some time for the backend to initialize.*

### Testing
*Repeat the steps above replacing 'server' with 'test' to compile an image capable of running the api-tests.*
```
~/pdns_docker_dev$ ./pdns_dev configure test
~/pdns_docker_dev$ ./pdns_dev make test
~/pdns_docker_dev$ ./pdns_dev run test
```
