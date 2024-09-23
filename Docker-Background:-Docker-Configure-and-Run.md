NOTE:This information applies to the [EML-CTS (Java 11)](https://github.com/EnergyMashupLab/eml-cts/releases/tag/dev-docker-java11-1.0.0) which is the only release using Docker. The Docker Wiki pages are included to help those using Docker deployment of EML-CTS.

Remember that the EML-CTS project uses Java 8 or Java 11. Here's a sample Docker file for parity-client.

````
FROM java:8
WORKDIR B:/Bhanvanu/NJIT/sem-4/Energy Mashup Lab/Code dev docker/eml-cts-dev-docker/Demo/client-run/
ADD parity-client.jar parity-client.jar
ADD client0620.conf client0620.conf
EXPOSE 39401
EXPOSE 39402
CMD java -jar parity-client.jar 10.0.2.15 client0620.conf
````

Oracle changed the class inheritance and location of methods for buffer management after Java 8. This leads to an error similar to
java.lang.NoSuchMethodError in java.nio.ByteBuffer.clear() as the method is in Buffer.clear() in versions after Java 8.

The solution is to use compile-time flags to build for Java 8. Then running on the "java:8" JVM
used by this docker file works just fine. 
See [Setting the -source and -target of the Java Compiler](https://maven.apache.org/plugins/maven-compiler-plugin/examples/set-compiler-source-and-target.html) for how accomplish this with Maven.

A web search should help you set up Eclipse (the basis for Spring Tool Suite) to do this, typically with a download and install of JDK 8. In short, according to [Run Eclipse IDE on One Version of Java, but Target Another](https://blogs.eclipse.org/post/wayne-beaton/run-eclipse-ide-one-version-java-target-another) you can set the compiler conformance in Eclipse/Spring Tool Suite to any version earlier or the same as that used to compiler your version of Eclipse.

In Spring Tool Suite 4 go to Preferences > Java > Compiler and select *JDK Compliance*. Note that you'll have to run with the compliance level you compiled for.

A future update to this page should include step-by-step instructions for source and target. Our source is *always* Java 8.

Finally, if you run the standalone non-docker version of eml-cts, and compile and run in the same Java level, it all works. The problem is visible when running on an earlier Java Runtime Environment.

See [In Case of Difficulty](https://github.com/EnergyMashupLab/eml-cts/wiki/In-Case-of-Difficulty) for further description of the problem and solutions. **NoSuchMethodError** is the most common presentation of version asynchrony.
