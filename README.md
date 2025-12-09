# Demo project for Spring Boot 

It compiles under java 17. 

## Building

In order to build the project do:

```shell
$ ./mvnw clean package
```

## Starting database container

```shell
$ podman run --replace -it --name oracle-demosb -p 1521:1521 -e TZ="Europe/Rome" -e ORACLE_PASSWORD=demosb -e ORACLE_DATABASE=demosb -e APP_USER=demosb -e APP_USER_PASSWORD=demosb  docker.io/gvenzl/oracle-xe:21-slim-faststart
```

## Start application

```shell
$ ./mvnw spring-boot:run
```


## Miscellaneous commands:


Get readiness probe
```shell

curl -v  http://localhost:9080/actuator/health/readiness
```

Expected output:
```
* Host localhost:9080 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:9080...
* Connected to localhost (::1) port 9080
* using HTTP/1.x
> GET /actuator/health/readiness HTTP/1.1
> Host: localhost:9080
> User-Agent: curl/8.15.0
> Accept: */*
> 
* Request completely sent off
< HTTP/1.1 200 
< Content-Type: application/vnd.spring-boot.actuator.v3+json
< Transfer-Encoding: chunked
< Date: Tue, 09 Dec 2025 13:51:24 GMT
< 
* Connection #0 to host localhost left intact
{"status":"UP","components":{"db":{"status":"UP","details":{"database":"Oracle","validationQuery":"isValid()"}},"diskSpace":{"status":"UP","details":{"total":1021414735872,"free":854797721600,"threshold":10485760,"path":"/home/lsnidero/Projects/poc/.","exists":true}}}}
```

Get liveness probe
```shell

curl -v  http://localhost:9080/actuator/health/liveness
```

Expected output (no db probe as configured):


```
* Host localhost:9080 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:9080...
* Connected to localhost (::1) port 9080
* using HTTP/1.x
> GET /actuator/health/liveness HTTP/1.1
> Host: localhost:9080
> User-Agent: curl/8.15.0
> Accept: */*
> 
* Request completely sent off
< HTTP/1.1 200 
< Content-Type: application/vnd.spring-boot.actuator.v3+json
< Transfer-Encoding: chunked
< Date: Tue, 09 Dec 2025 13:52:45 GMT
< 
* Connection #0 to host localhost left intact
{"status":"UP","components":{"diskSpace":{"status":"UP","details":{"total":1021414735872,"free":854780858368,"threshold":10485760,"path":"/home/lsnidero/Projects/poc/.","exists":true}}}}

```

Readiness probe with db DOWN (HTTP status 503)

```
* Host localhost:9080 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:9080...
* Connected to localhost (::1) port 9080
* using HTTP/1.x
> GET /actuator/health/readiness HTTP/1.1
> Host: localhost:9080
> User-Agent: curl/8.15.0
> Accept: */*
> 
* Request completely sent off
< HTTP/1.1 503 
< Content-Type: application/vnd.spring-boot.actuator.v3+json
< Transfer-Encoding: chunked
< Date: Tue, 09 Dec 2025 13:56:54 GMT
< Connection: close
< 
* shutting down connection #0
{"status":"DOWN","components":{"db":{"status":"DOWN","details":{"error":"org.springframework.jdbc.CannotGetJdbcConnectionException: Failed to obtain JDBC Connection"}},"diskSpace":{"status":"UP","details":{"total":1021414735872,"free":854742437888,"threshold":10485760,"path":"/home/lsnidero/Projects/poc/.","exists":true}}}}sh-5.3$ curl -v  http://localhost:9080/actuator/health/readiness
* Host localhost:9080 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:9080...
* Connected to localhost (::1) port 9080
* using HTTP/1.x
> GET /actuator/health/readiness HTTP/1.1
> Host: localhost:9080
> User-Agent: curl/8.15.0
> Accept: */*
> 
* Request completely sent off

```


How many startup events?

```shell
$ curl -v http://localhost:9080/actuator/startup  | jq '.timeline.events| map(.startupStep.id)|length'
```