## Overview:

SBE is designed by FIX Trading company, which is industry standard trading protocol designed for high frequency trading.

### Index: 
* [SBE Dependencies](#dependencies)
* [How SBE works?](#sbe-works)
* [How SBE is defined](#sbe-defined)
* [Validation of message](#validation)
* [References](#references)

<a id="dependencies"></a>Dependencies for SBE
====================
 The SBE Tool does not have a dedicated Maven plugin. So we need to add few dependencies and configurations as follows:
-   Insert the agrona dependency in the pom.xml file to allow maven to run SBE.

````               
    <dependency>
           <groupId>org.agrona</groupId>
           <artifactId>agrona</artifactId>
	   <version>1.9.0</version>
    </dependency>
````

-   Add the configuration in the pom.xml file as mentioned below, we use sbe
    1.20.4 version in our project.

![](https://github.com/EnergyMashupLab/eml-cts/blob/ccec08bb68194f47e50ab2ddf4aaa13fcd62480f/complete/docs/pictures/SBE_dependency_Config.png)

-   [how to add plugins in maven project.](https://github.com/real-logic/simple-binary-encoding/wiki/Sbe-Tool-Maven) 


<a id="sbe-works"></a> How SBE works?
===============

-   To use SBE tool we need to define the SBE message schema, which is an XML
    file.

-   SBE message schema contains the structure of the SBE message and defines all
    the possible attributes [CTS-Base-sbe.xml](https://github.com/EnergyMashupLab/eml-cts/blob/dev-sbe_implementation/complete/src/main/resources/CTS-Base-sbe.xml)

-   We define the encode method, in which we use an unsafe buffer to encode the
    message and [message header encoder](https://github.com/EnergyMashupLab/eml-cts/tree/dev-sbe_implementation/complete/src/main/java/org/theenergymashuplab/cts/sbe) to encode all the attributes of the
    message into a single SBE message.

-   To decode we use unsafebuffer to wrap the message into [payload decoder](https://github.com/EnergyMashupLab/eml-cts/tree/dev-sbe_implementation/complete/src/main/java/org/theenergymashuplab/cts/sbe) and extract the message.

-   Further we get each value of the payload decoder and create transaction
    payload.


<a id="sbe-defined"> </a> How SBE is defined:<br>
=======================

-   TEUA creates a tender by updating [EiCreateTenderPayload.java](https://github.com/EnergyMashupLab/eml-cts/blob/dev-sbe_implementation/complete/src/main/java/org/theenergymashuplab/cts/controller/payloads/EiCreateTenderPayload.java)

-   Encode method in [TeuaRestController.java](https://github.com/EnergyMashupLab/eml-cts/blob/dev-sbe_implementation/complete/src/main/java/org/theenergymashuplab/cts/controller/TeuaRestController.java) tries to encode the message using
    byte buffers and sent it using resttemplate which is received at
    [LmaRestcontroller.java](https://github.com/EnergyMashupLab/eml-cts/blob/dev-sbe_implementation/complete/src/main/java/org/theenergymashuplab/cts/controller/LmaRestController.java)

-   This SBE message is decoded at lmaRestcontroller using SBE Decoder method.

-   SBE message is encoded at LmaRestController.java and sent to
    [LmeRestController.java](https://github.com/EnergyMashupLab/eml-cts/blob/dev-sbe_implementation/complete/src/main/java/org/theenergymashuplab/cts/controller/LmeRestController.java) by using [EiCreateTenderPayload.java](https://github.com/EnergyMashupLab/eml-cts/blob/dev-sbe_implementation/complete/src/main/java/org/theenergymashuplab/cts/controller/payloads/EiCreateTenderPayload.java)

-   This communication between TEUA and LMA is performed using resttemplate And
    the following flow Chart illustrates how SBE works.

![](https://github.com/EnergyMashupLab/eml-cts/blob/ccec08bb68194f47e50ab2ddf4aaa13fcd62480f/complete/docs/pictures/SBE_flowchart_Eiplayloads.png)

-   When marketcreatetenderpayload.java is created encode method in
    [SBEEncoderDecoder.java](https://github.com/EnergyMashupLab/eml-cts/blob/dev-sbe/complete/src/main/java/org/theenergymashuplab/cts/sbe/SBEEncoderDecoder_EML.java) encodes the message using unsafebuffer and
    MarketCreateTenderPayloadEncoder to encode the message.

-   This message is received by the CTSSocketServer.java which decodes the
    message using [MarketcreatetenderpayloadDecoder](https://github.com/EnergyMashupLab/parity-cts/blob/dev-sbe/applications/client/src/main/java/com/paritytrading/parity/sbe/SBEEncoderDecoder_Parity.java)

-   If there is a match then [CTSSocketClient.java](https://github.com/EnergyMashupLab/parity-cts/blob/dev-sbe/applications/client/src/main/java/com/paritytrading/parity/client/CtsSocketClient.java) will create an matchnumber
    along with parityorderId.

-   This communication between [LmesocketClient](https://github.com/EnergyMashupLab/eml-cts/blob/dev-sbe/complete/src/main/java/org/theenergymashuplab/cts/LmeSocketClient.java) - [CTSSocketServer](https://github.com/EnergyMashupLab/parity-cts/blob/dev-sbe/applications/client/src/main/java/com/paritytrading/parity/client/CtsSocketServer.java) is performed
    using serversocket.

![](https://github.com/EnergyMashupLab/eml-cts/blob/ccec08bb68194f47e50ab2ddf4aaa13fcd62480f/complete/docs/pictures/SBE_flowchart_Marketplayloads.png)


<a id="validation"> </a> Validation of Messages:
==========================

* Validation of SBE messages is performed at every hop from creating a tender to finding a match and responding back with match id.
We can achieve this by printing the message at every hop before encoding the message and after decoding the message.

* To print the message we use toString method in payloads classes [under controllers.](https://github.com/EnergyMashupLab/eml-cts/tree/dev-sbe_implementation/complete/src/main/java/org/theenergymashuplab/cts/controller)

* This will help us to track the message at every step, sample snapshot as follows.

![](https://github.com/EnergyMashupLab/eml-cts/blob/ccec08bb68194f47e50ab2ddf4aaa13fcd62480f/complete/docs/pictures/SBE_Validatation_1.png)

* Now if we cross verify we can validate the message at the encoder end. and the decoder end to validate the message.


![](https://github.com/EnergyMashupLab/eml-cts/blob/ccec08bb68194f47e50ab2ddf4aaa13fcd62480f/complete/docs/pictures/SBE_Validation_2.png)

* Using the example of EiCreateTenderPayload, we can use the SBE-generated toString() method to interpret the raw ByteBuffer into a human-readable format. We can then compare this against the toString() output of the original Java payload object to verify that the encoding and decoding processes preserve data integrity.

![](https://github.com/EnergyMashupLab/eml-cts/blob/dev-sbe-v2.0/complete/docs/pictures/printablepayload.png)

* This hex dump and decoded layout represent a serialized `EiCreateTenderPayload` message using SBE. Each field is mapped to its byte range and decoded value, verifying that the encoded buffer matches the expected payload structure. The expiration time and interval timestamps confirm proper Instant encoding, while fields like `side`, `quantity`, and `price` demonstrate that numeric and enum types are correctly represented. The `Full Raw Buffer` shows the actual bytes transmitted over the wire. This output can be used to visually validate correctness of the encoding process at a low level.

![](https://github.com/EnergyMashupLab/eml-cts/blob/dev-sbe-v2.0/complete/docs/pictures/bytesanalyzed.png)

<a id="evaluation"> </a> Evaluation of SBE:
==========================
* We benchmarked EiCreateTenderPayload using both JSON and Simple Binary Encoding (SBE). SBE completed 1 million operations in 190.99ms (0.19µs/op), while JSON took 6635.37ms (6.64µs/op)—showing SBE is nearly 35x faster. These results validate our SBE encoder/decoder implementation, highlighting major improvements in speed, memory efficiency, and suitability for high-performance energy market messaging in EML-CTS.

<a id="references"> </a> Few useful references:
===================================
* FIX trading protocol, [SBE detailed synopsis](https://www.fixtrading.org/standards/sbe-online/)
* SBE dependencies are not pre-defined in Maven, so we need to add few dependencies and configurations in pom.xml file. [click here for step by step](https://github.com/real-logic/simple-binary-encoding/wiki/Sbe-Tool-Maven).