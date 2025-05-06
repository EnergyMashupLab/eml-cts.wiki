**Step 1: SbeTool documentation & helpful information**
* SBE version: v1-0-STANDARD.
* real-logic simple-binary-encoding github: [Link](https://github.com/real-logic/simple-binary-encoding).
* real-logic SBE tool: [Link](https://search.maven.org/artifact/uk.co.real-logic/sbe-tool/1.20.3/pom) The SBE tool is a command line utility that can be used to generate codecs and validate message declaration schemas. The tool is written in Java and can run as an executable JAR file.

**Step 2:  Running the SbeTool**
* Find and download the appropriate XML schema for use in running the SbeTool.
Link to SBE message schema for communication between the LMM and the Matching Engine: [MarketSbePayloads.xml](https://github.com/EnergyMashupLab/eml-cts/blob/dev-sbe_implementation/complete/src/main/resources/CTS-Base-sbe.xml).
* (SBE uses an XML schema to specify messages, headers, and other elements. The system is typed and users can create new types from primitives. An example schema can be found [here](https://github.com/real-logic/simple-binary-encoding/blob/master/sbe-samples/src/main/resources/example-schema.xml)).
* Command:<br/>
$ java -jar sbe-all-1.20.3.jar MarketSbePayloads.xml

**Step 3: SbeTool Output**
* Running the SbeTool will create the appropriate Java source files. These files represent the types and messages declared in the schema.
* You may also find the generated files in [here](https://github.com/EnergyMashupLab/eml-cts/tree/dev-sbe_implementation/complete/src/main/java/org/theenergymashuplab/cts/generated_files).

**Step 4: Baseline Package Error Handling**
* Warning: You may encounter errors related to the package declaration. One of the fist lines in each of the generated files is the baseline package declaration: package baseline;
* Commenting out this line in each generated file should fix the package related errors.

**Step 5: Validating the SbeTool**
* To validate the SbeTool, write the directBuffer.byteBuffer() to a text file.
* In Windows, use the command Format-Hex on the text file to view the encoded message in hex format.
* In Linux, the command hexdump can be used.
 
**Other SBE links:**
* real-logic simple-binary-encoding examples: [Link](https://github.com/real-logic/simple-binary-encoding/tree/master/sbe-samples/src/main/java/uk/co/real_logic/sbe/examples).
* Simple-binary-encoding: [Link](https://www.javacodegeeks.com/2014/05/simple-binary-encoding.html).
* 5 Simple Binary Encoding gotchas: [Link](https://medium.com/@tommyqq/5-simple-binary-encoding-gotchas-83d77de7bf4f).



