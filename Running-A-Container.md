**Step 1 - Running A Container**

Docker Image. These images contain everything required to launch the process; the host doesn't require any configuration or dependencies.

_**docker search <name>**_. 
e.g. to find an image for cassandra, you would use **docker search cassandra**

The Docker CLI has a command called run which will start a container based on a Docker Image. 
The structure is _**docker run <options> <image-name>**_.

By default, Docker will run a command in the foreground. To run in the background, the option -d(detahced) needs to be specified.
e.g.docker run -d cassandra

By default, it will run the latest version available. 
If a particular version was required, it could be specified as a tag,
e.g. docker run -d cassandra:2.2.

**Step 2 - Finding Running Containers**

_**docker ps**_
 lists all running containers,

_**docker inspect <any-name|container-id>**_
It provides more details about a running container, such as IP address.

**docker logs <any-name|container-id>** 
it display messages/logs the container has written to standard error or standard out.

__**Step 3 - Accessing**__

Bound containers pot to the host port: like
 **host-port:container-port**

Problem of running cassandra in the background, with a name of my_cas on port 3737 is using 
**command docker run -d --name my_cas -p 3737:3737 cassandra:latest**
 
By default, the port on the host is mapped to 0.0.0.0, which means all IP addresses. 
We can specify a particular IP address when you define the port mapping, 
e.g, -p 127.0.0.1:2727:3737

To discover on which port is bound, with container like 
docker port cassandra 3737

**Step 4 - Persisting Data**

when we deletes and re-creates a container. we need the data be persisted and reused when we recreate a container.

Containers are designed to be stateless. 
Binding directories (volumes) is done using the option -v host-dir:container-dir. 

Any data which needs to be saved on the Docker Host, and not inside containers, should be stored in like /opt/docker/data/casssandra.

e.g.
The complete command to solve the task is docker run -d --name cas -v /opt/docker/data/cas:/data cas
Docker allows you to $PWD -> placeholder for the current directory.


**Step 5 - Running A Container In The Foreground**

-d to execute the container in a detached, background state.

If wanted to interact with the container (access a bash shell) you can use options **-it.**

**docker run -it cassandra bash**