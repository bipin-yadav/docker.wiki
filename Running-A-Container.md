**Step 1 - Running A Container**

Docker Image. These images contain everything required to launch the process; the host doesn't require any configuration or dependencies.

Find existing images at registry.hub.docker.com/ or by using the command _**docker search <name>**_. 
For example, to find an image for cassandra, you would use **docker search cassandra**


The Docker CLI has a command called run which will start a container based on a Docker Image. 
The structure is _**docker run <options> <image-name>**_.

By default, Docker will run a command in the foreground. To run in the background, the option -d(detahced) needs to be specified.
e.g.
docker run -d cassandra

By default, it will run the latest version available. 
If a particular version was required, it could be specified as a tag,
e.g. docker run -d cassandra:2.2.

As this is the first time Jane is using the cassandra image, it will be downloaded onto the Docker Host machine.

**Step 2 - Finding Running Containers**
_**docker ps**_
 lists all running containers,

_**docker inspect <any-name|container-id> **_
It provides more details about a running container, such as IP address.

