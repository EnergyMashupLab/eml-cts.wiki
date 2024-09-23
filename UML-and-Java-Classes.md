NOTE: The UML presented on this page is from the first CTS Draft Standard; this page will eventually be updated.

Standards and Models Used
====================
### Standards Used

The project uses standards including

-   The TEMIX profile of [OASIS Energy
    Interoperation](https://docs.oasis-open.org/energyinterop/ei/v1.0/os/).
    Energy Interoperation is the profile base of [OpenADR 2] standardized as
    [IEC 62746-10-1] (<https://webstore.iec.ch/publication/26267>)

-   Informative UML models for Energy Interoperation/CTS payloads as shown in
    the EI Standard
    
-   UML models for scheduling using the [WS-Calendar Platform-Independent Model](http://docs.oasis-open.org/ws-calendar/ws-calendar-pim/v1.0/ws-calendar-pim-v1.0.html)

-   The [WS-Calendar Minimal PIM-Conformant Schema](http://docs.oasis-open.org/ws-calendar/ws-calendar-min/v1.0/ws-calendar-min-v1.0.html)

-   ISO 17800 Facility Smart Grid Information Model
    (<https://www.iso.org/standard/71547.html> )

-   Adapter methods for integrating with Independent System Operator Wholesale
    Markets and other energy markets are based on [IEC 62746-10-3:2018]
    (<https://webstore.iec.ch/publication/59771>)

### UML Model Description 
Most of these standards were built and defined using UML models. In some cases the UML is normative (WS-Calendar PIM, ISO 17800) and others informative (Energy Interoperation, EMIX, and initial versions of WS-Calendar).

For the development of this project we have been informed by the standards' UML models, and simplified them for easier use, while ensuring that a conformance statement would accurately describe the standards aspects of this project.

### UML Model Diagrams for CTS
These figures are from The Energy Mashup Lab's [Common Transactive Services Specification](https://www.theenergymashuplab.org/s/cts-1-0-draft-20201130.pdf) We show the EiTender and EiTransaction classes. They are simplified and profiled from the base standard models as shown in the next section.

EiTender is part of a message payload that describes a *tender*, or an offer to buy or sell.
![EiTender](pictures/EiTender.png)

EiTransaction is part of a message payload that describes a *transaction*, or a notice that two tenders have matched in the market:
![EiTransaction](pictures/EiTransaction.png) 

### Starting Point for the CTS Model
For the EiTender and EiTransaction classes, CTS flattens the model inheritance hierarchy from OASIS Energy Interoperation shown below:
![EiTender and EiTransaction Types 20191107](pictures/EiTender+EiTransactionTypes20191107.png).

The price and time interval are not shown in this diagram, as they are high in the inheritance hierarchy, so we explicitly include them in the EiTender and EiTransaction Java classes.

Note that the standards describe streams of time intervals; we simplify to one time interval only.
