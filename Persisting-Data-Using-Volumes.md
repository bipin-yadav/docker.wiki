### Persisting Data Using Volumes

Docker Volumes allows you to upgrade containers, restart machines and share data without data loss

map a host directory to a container for sharing data.

mapping is bi-directional.

create a data volume using the -v parameter
e.g.

docker run  -v /docker/redis-data:/backup ubuntu

You can specify read-only permissions on the directory by adding the permissions :ro to the mount.

docker run -v /docker/redis-data:/data:ro -it ubuntu rm -rf /data

Here rm can't rempove '/data'.