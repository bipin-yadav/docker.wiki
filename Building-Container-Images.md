Step 1 - Docker Images:

Are built based on a Dockerfile. 
A Dockerfile defines all the steps required to create a Docker image.
Dockerfile's are simple text files with a command on each line. 
To define a base command we use the command **FROM **image-name:tag

Step 2 - Running Commands:
With the base image defined, we need to run various commands to configure our image. There are many commands to help with this, the main commands two are **COPY **and **RUN**.

RUN <command> allows you to execute any command as you would at a command prompt

COPY <src> <dest> allows you to copy files from the directory containing the Dockerfile to the container's image


Step 3 - Exposing Ports:

Using the EXPOSE port command you tell Docker which ports should be open and can be bound.


Step 4 - Default Commands:

The CMD line in a Dockerfile defines the default command to run when a container is launched. 


Step 5 - Building Containers

build command takes in a directory containing the Dockerfile, executes the steps and stores the image in your local Docker Engine.

We can give the image a friendly name by using the -t any-name option.
e.g.
# This is your Editor pane. Write the Dockerfile here and 
# use the command line to execute commands
FROM tomcat
COPY index.html /usr/share/tomcat/app/html/index.html
EXPOSE 80
CMD ["tomcat", "-g", "daemon off;"]

Go to current directory and run command as:
docker build -t my-app:latest .




