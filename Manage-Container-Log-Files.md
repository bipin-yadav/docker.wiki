### Manage Container Log Files

When you start a container, Docker will track the Standard Out and Standard Error outputs from the process and make them available via the client.


we can access the standard out and standard error outputs using 
as:

docker logs catainer-name|id


SysLog:

By default, the Docker logs are outputting using the json-file logger meaning the output stored in a JSON file on the host.

The Syslog log driver will write all the container logs to the central syslog on the host.

The command below will redirect the redis logs to syslog.
docker run -d --name redis-syslog-example --log-driver=syslog redis


Disable Logging:

The third option is to disable logging on the container. This is particularly useful for containers which are very verbose in their logging.

docker run -d --name redis-name --log-driver=none redis
