### Docker Metadata & Labels


Labels can be attached to containers when they are launched via docker run. A container can have multiple labels attached to them at any one time.


Inspect Container:

By providing the running container's friendly name or hash id, you can query all of it's metadata.

docker inspect id


Using the -f option you can filter the JSON response to just the Labels section we're interested in.

docker inspect -f "{{json .Config.Labels }}" rd

Inspect Images:

Inspecting images works in the same way however the JSON format is slightly different, naming it ContainerConfig instead of Config.

