1. Docker Files
> System Docker File
````
FROM java:8
WORKDIR <PATH TO JAR & CONF FILE>
ADD parity-system.jar parity-system.jar
ADD system0620.conf system0620.conf
EXPOSE 4000
CMD java -jar parity-system.jar system0620.conf
````
> Client Docker File
````
FROM java:8
WORKDIR <PATH TO JAR & CONF FILE>
ADD parity-client.jar parity-client.jar
ADD client0620.conf client0620.conf
EXPOSE 39401
EXPOSE 39402
CMD java -jar parity-client.jar 192.168.1.52 client0620.conf
````
> Eml Docker File
````
FROM java:8
WORKDIR <PATH TO JAR FILE>
ADD eml-cts.jar eml-cts.jar
EXPOSE 8080
EXPOSE 39401
EXPOSE 39402
CMD java -jar eml-cts.jar
````