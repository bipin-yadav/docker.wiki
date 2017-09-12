### Persisting Data Using Volumes

Docker Volumes allows you to upgrade containers, restart machines and share data without data loss

map a host directory to a container for sharing data.

mapping is bi-directional.

create a data volume using the -v parameter
e.g.

docker run  -v /docker/redis-data:/backup ubuntu

