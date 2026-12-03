By default the application only outputs logs to stdout.
The underlying logging library is `log4cxx`, so if you want logs to be saved to a log file you will need to provide a `log4cxx.properties` file.

Because the application already has the console appender configured, you only need to configure your required file appenders here.

Please refer to the [log4cxx](https://logging.apache.org/log4cxx/latest_stable/) official docs for more configuration options and information.

An example is here of `log.properties` (change the root log level and file log level as required):
```
# Root log level + adding file appender
log4j.rootLogger=INFO,file

# File appender configuration
log4j.appender.file=org.apache.log4j.RollingFileAppender
log4j.appender.file.File=socket-forwarder.log
log4j.appender.file.MaxFileSize=100KB
log4j.appender.file.MaxBackupIndex=1
log4j.appender.file.layout=org.apache.log4j.PatternLayout
log4j.appender.file.layout.ConversionPattern=%d{yyyy-MM-dd HH:mm:ss} [%-5p] %m%n
log4j.appender.file.threshold=INFO
```

This then needs to be added into the container at the following directory: `/socket-forwarder` and the appropriate environment variable outlining this property file's path needs to be defined in `log4j.configuration` environment property.

An example Dockerfile is as follows:

```dockerfile
FROM kilemon/socket-forwarder:latest

# Copy in properties file into same directory as the executable
COPY log.properties /socket-forwarder/log.properties

# Since the properties file name is not `log4cxx.properties` you need to specify the configuration file in the environment variable
ENV log4j.configuration=/socket-forwarder/log.properties

# Example TCP listening port
EXPOSE 34765/tcp
```