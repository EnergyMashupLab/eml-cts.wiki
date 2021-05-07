**SBE Wiki page documentation**

Dependencies for SBE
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



How SBE works ?
===============

-   To use SBE tool we need to define the SBE message schema, which is an XML
    file.

-   SBE message schema contains the structure of the SBE message and defines all
    the possible attributes Marketpayloads-sbe.xml.

-   We define the encode method, in which we use an unsafe buffer to encode the
    message and message header encoder to encode all the attributes of the
    message into a single SBE message.

-   To decode we use unsafebuffer to wrap the message into payloaddecoder and
    extract the message.

-   Further we get each value of the payloaddecoder and create transaction
    payload.


How sbe is defined:<br>
=======================

-   TEUA creates a tender by updating EiCreateTenderPayload.java

-   Encode method in TeuaRestController.java tries to encode the message using
    byte buffers and sent it using resttemplate which is received at
    LmaRestcontroller.java

-   This SBE message is decoded at lmaRestcontroller using SBE Decoder method.

-   SBE message is encoded at LmaRestController.java and sent to
    LmeRestController.java by using EiCreatedTenderPayload.java

-   This communication between teua and lma is performed using resttemplate. And
    the following flow Chart illustrates how sbe works.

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






### Validation of messages

* Validation of SBE messages is performed at every hop from creating a tender to finding a match and responding back with match id.
We can achieve this by printing the message at every hop before encoding the message and after decoding the message.

* To print the message we use toString method in payloads classes(under controllers).

* This will help us to track the message at every step, sample snapshot as follows.

![](https://github.com/EnergyMashupLab/eml-cts/blob/ccec08bb68194f47e50ab2ddf4aaa13fcd62480f/complete/docs/pictures/SBE_Validatation_1.png)

* Now if we cross verify we can validate the message at the encoder end. and the decoder end to validate the message.

![](https://github.com/EnergyMashupLab/eml-cts/blob/ccec08bb68194f47e50ab2ddf4aaa13fcd62480f/complete/docs/pictures/SBE_Validation_2.png)
