# Objective
* Understand Docker 
* Install Docker
## Estimate Duration
30 min
# Procedures
1. watch lecture video
2. install docker on my own machine
# Results
## Docker
* A container platform similar to the virtual machine but better
* Allows you to create environments to run bioinformatics pipeline
* Test modification to pipeline without disrupting current set up
* Do not need to install operating system for virtual machine

### Bioc
* Build on Rocker -> (docker of R)
## Container
* Instance of an image
* Can be multiple containers derived from the same image
* Image is container blueprint

## Dockerfile
* A description of everything that is needed for the image
* A set of commands to create the image
    * FROM - which OS to start from
    * RUN - execute a given command
    * COPY - copy local files into new container
    * CMD - specify default parameters for the container
    * ENTRYPOINT - specify scripts to be run at image creation

## Volume
* Files written to a directory on the container will not remain on the container once it has been stopped
* Map a drive from the host machine to drive on the container

## Port forwarding
* Map a port in the container to the host

# Conclusion
* Understand the advantages of Docker
* Install the docker on my machine

