Step 1:
SBE version: v1-0-STANDARD

- real-logic simple-binary-encoding github: https://github.com/real-logic/simple-binary-encoding
- real-logic SBE tool https://search.maven.org/artifact/uk.co.real-logic/sbe-tool/1.20.3/pom
// The SBE tool is a command line utility that can be used to generate codecs and validate message declaration schemas. The tool is written in Java and can run as an executable JAR file.
command: $ java -jar sbe-all-1.20.3.jar MarketCreateTenderPayload.xml

Step 2:
Run the SbeTool to create the appropriate Java source files. These files represent the types and messages declared in the schema.