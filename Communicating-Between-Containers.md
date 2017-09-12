### Communicating Between Containers


Step 1:

The most common scenario for connecting to containers is an application connecting to a data-store.

Start Data Store
docker run -d --name cas-db cassandra:latest


Step 2 - Create Link

To connect to a source container you use the 
--link container-name|id:alias option 

when launching a new container.
The container name refers to the source container while the alias defines the friendly-name of the host.


