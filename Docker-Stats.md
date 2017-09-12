### Docker Stats:

Step 1 - Single Container

Suppose environment has a container running with the name cas (tag name). 
You can find the stats for the container by using:

_docker stats cas_


Step 2 - Multiple Containers


A pipe passes the output from one command into the input of another while xargs allows you to provide this input as arguments to a command.

By combining the two we can take the list of all our running containers provided by docker ps and use them as the argument for docker stats. This gives us an overview of the entire machine's containers.
e.g

_docker ps -q | xargs docker stats_