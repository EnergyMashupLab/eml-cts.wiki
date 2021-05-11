Overview:

SBE is designed by FIX Trading company, which is industry standard trading protocol designed for high frequency trading.

Following gives a glimpse of how we implemented SBE in our project.

### Index: 
* [SBE Dependencies](#dependencies)
* [How SBE works?](#sbe-works)
* [How SBE is defined](#sbe-defined)
* [Validation of message](#validation)
* [References](#references)

<a id="dependencies"></a>Dependencies for SBE
====================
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

-   [Click here](https://github.com/real-logic/simple-binary-encoding/wiki/Sbe-Tool-Maven) for detailed step by step.


<a id="sbe-works"></a> How SBE works?
===============

-   To use SBE tool we need to define the SBE message schema, which is an XML
    file.

-   SBE message schema contains the structure of the SBE message and defines all
    the possible attributes [Marketpayloads-sbe.xml] (https://github.com/EnergyMashupLab/eml-cts/blob/dev-sbe/complete/src/main/resources/MarketPayloads-sbe.xml)

-   We define the encode method, in which we use an unsafe buffer to encode the
    message and [message header encoder](https://github.com/EnergyMashupLab/eml-cts/tree/dev-sbe/complete/src/main/java/org/theenergymashuplab/cts/sbe) to encode all the attributes of the
    message into a single SBE message.

-   To decode we use unsafebuffer to wrap the message into [payloaddecoder](https://github.com/EnergyMashupLab/eml-cts/tree/dev-sbe/complete/src/main/java/org/theenergymashuplab/cts/sbe) and extract the message.

-   Further we get each value of the payloaddecoder and create transaction
    payload.


<a id="sbe-defined"> </a> How SBE is defined:<br>
=======================

-   TEUA creates a tender by updating [EiCreateTenderPayload.java] (https://github.com/EnergyMashupLab/eml-cts/blob/dev-sbe/complete/src/main/java/org/theenergymashuplab/cts/controller/payloads/EiCreatedTenderPayload.java)

-   Encode method in [TeuaRestController.java](https://github.com/EnergyMashupLab/eml-cts/blob/dev-sbe/complete/src/main/java/org/theenergymashuplab/cts/controller/TeuaRestController.java) tries to encode the message using
    byte buffers and sent it using resttemplate which is received at
    [LmaRestcontroller.java](https://github.com/EnergyMashupLab/eml-cts/tree/dev-sbe/complete/src/main/java/org/theenergymashuplab/cts/controller)

-   This SBE message is decoded at lmaRestcontroller using SBE Decoder method.

-   SBE message is encoded at LmaRestController.java and sent to
    LmeRestController.java by using EiCreatedTenderPayload.java

-   This communication between TEUA and LMA is performed using resttemplate And
    the following flow Chart illustrates how SBE works.

![](https://github.com/EnergyMashupLab/eml-cts/blob/ccec08bb68194f47e50ab2ddf4aaa13fcd62480f/complete/docs/pictures/SBE_flowchart_Eiplayloads.png)

-   When marketcreatetenderpayload.java is created encode method in
    SBEEncoderDecoder.java encodes the message using unsafebuffer and
    MarketCreateTenderPayloadEncoder to encode the message.

-   This message is received by the CTSSocketServer.java which decodes the
    message using MarketcreatetenderpayloadDecoder

-   If there is a match then CTSSocketClient.java will create an matchnumber
    along with parityorderId.

-   This communication between LmesocketClient - CTSSocketServer is performed
    using serversocket.

![](https://github.com/EnergyMashupLab/eml-cts/blob/ccec08bb68194f47e50ab2ddf4aaa13fcd62480f/complete/docs/pictures/SBE_flowchart_Marketplayloads.png)


<a id="validation"> </a> Validation of Messages:
==========================

* Validation of SBE messages is performed at every hop from creating a tender to finding a match and responding back with match id.
We can achieve this by printing the message at every hop before encoding the message and after decoding the message.

* To print the message we use toString method in payloads classes [under controllers.](https://github.com/EnergyMashupLab/eml-cts/tree/dev-sbe/complete/src/main/java/org/theenergymashuplab/cts/controller)

* This will help us to track the message at every step, sample snapshot as follows.

![](https://github.com/EnergyMashupLab/eml-cts/blob/ccec08bb68194f47e50ab2ddf4aaa13fcd62480f/complete/docs/pictures/SBE_Validatation_1.png)

* Now if we cross verify we can validate the message at the encoder end. and the decoder end to validate the message.

![](https://github.com/EnergyMashupLab/eml-cts/blob/ccec08bb68194f47e50ab2ddf4aaa13fcd62480f/complete/docs/pictures/SBE_Validation_2.png)


<a id="references"> </a> Few useful references:
===================================
* FIX trading protocol, [SBE detailed synopsis](https://www.fixtrading.org/standards/sbe-online/)
* SBE dependencies are not pre-installed in Maven, so we need to add few dependencies and configurations in pom.xml file. [click here for step by step](https://github.com/real-logic/simple-binary-encoding/wiki/Sbe-Tool-Maven).