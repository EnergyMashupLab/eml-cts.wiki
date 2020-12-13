Step 1: SbeTool documentation & helpful information
SBE version: v1-0-STANDARD
real-logic simple-binary-encoding github: https://github.com/real-logic/simple-binary-encoding
real-logic SBE tool: https://search.maven.org/artifact/uk.co.real-logic/sbe-tool/1.20.3/pom The SBE tool is a command line utility that can be used to generate codecs and validate message declaration schemas. The tool is written in Java and can run as an executable JAR file.

Step 2:  Running the SbeTool
Find and download XML schema for use in running the SbeTool.
(SBE uses an XML schema to specify messages, headers, and other elements. The system is typed and users can create new types from primitives. An example schema can be found here.
Command: java -jar sbe-all-${SBE_LIB_VERSION}.jar <message-declarations-file.xml>
$ java -jar sbe-all-1.20.3.jar MarketCreateTenderPayload.xml

Step 3: 
Running the SbeTool will create the appropriate Java source files. These files represent the types and messages declared in the schema.

Step 4:
Warning: You may encounter errors related to the package declaration. On top of each of the generated fil
 

