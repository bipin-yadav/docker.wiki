**Step 1 - Running A Container**

Docker Image. These images contain everything required to launch the process; the host doesn't require any configuration or dependencies.

Find existing images at registry.hub.docker.com/ or by using the command docker search <name>. 
For example, to find an image for cassandra, you would use **docker search cassandra**


The Docker CLI has a command called run which will start a container based on a Docker Image. 
The structure is docker run <options> <image-name>.

By default, Docker will run a command in the foreground. To run in the background, the option -d(detahced) needs to be specified.

docker run -d cassandra