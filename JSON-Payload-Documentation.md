# JSON requests manual

## Introduction

The eml-cts (Energy Market Lab - Common Transactive Services) project is a Spring Boot-based solution for handling real-time trading operations within the energy sector. It enables clients to interact with an energy trading system that supports complex transactions such as streaming quotes, interval-based pricing, and time-bound expirations. The eml-cts library uses HTTP requests, including POST for creating or modifying resources and GET for retrieving data, to manage data flows between clients and the server.

### Key HTTP Requests within eml-cts
1. **POST Requests**: These are used to initiate or modify specific trading actions. For example:

    * **POST /clientCreateStreamQuote**: Allows clients to create streaming quotes by providing details such as transaction type (side), unique identifiers, interval prices, quantities, start times, and expiration times. This is particularly valuable for time-sensitive trading decisions, enabling clients to outline multiple pricing intervals within a single quote request.
    * **POST /clientModifyStreamQuote (hypothetical)**: Could allow clients to adjust existing quotes by changing intervals, quantities, or expiration times based on updated market data.
    * **POST /clientCancelStreamQuote (hypothetical)**: May enable clients to cancel previously created stream quotes, helping to manage trading risks or cancel stale requests.
2. **GET Requests**: These requests retrieve current or historical data, supporting clients in making informed trading decisions. For example:

    * GET /clientGetStreamQuotes: Retrieves a list of all active streaming quotes, including details like interval pricing, quantities, and timeframes.
    * GET /clientStreamQuoteStatus/{*id*}: Allows clients to check the status of a specific quote, retrieving metadata about interval pricing updates, trade executions, or pending quantities.
    * GET /clientHistoricalQuotes: Could be used to pull historical trading data, allowing clients to analyze past quote performance and trends in market demand.

## Methodology

### [ClientCreatedStreamQuotePayload](#)

This class acts akin to a container that holds all the details about a client's request to create a streaming quote. 

The `ClientCreatedStreamQuotePayload` class provides the following:

1. **Attributes for Tracking the Quote Information**:

    * `ctsStreamQuotesIds`: A list of unique identifiers(`List<long>`) for *client-generated* quotes, essential for referencing and handling multiple quote streams.

    * `success`: A Boolean flag to indicate if the quote creation was successful.

    * `info`: A string for metadata?, allowing details about the payload

2. **Constructors:**
    * There are 3 different constructors: a no-argument constructor, a constractor that accepts a list of quote IDs and sets success to `true`, and a full constructor that simply allows setting all the member class member variables.

3. **JSON Structure for Payload:** The JSON structure posted to the endpoint includes:

    ```json
    Post to : http://localhost:8080/teua/1/clientCreateStreamQuote
    {
        "info": "ClientCreateStreamQuotePayload",
        "side": "BUY",
        "ctsQuoteId": 0,
        "streamInvervals": [
                {"streamIntervalPrice":190, "streamIntervalQuantity":50, "streamUid": 1},
                {"streamIntervalPrice":110, "streamIntervalQuantity":20, "streamUid": 1},
                {"streamIntervalPrice":123, "streamIntervalQuantity":23, "streamUid": 1},
                {"streamIntervalPrice":123, "streamIntervalQuantity":23, "streamUid": 1},
                {"streamIntervalPrice":112, "streamIntervalQuantity":33, "streamUid": 1},
                {"streamIntervalPrice":200, "streamIntervalQuantity":53, "streamUid": 1}
        ],
        "streamStart":{"instantString": "2020-06-20T08:00:00Z"},
        "intervalDurationInMinutes": 60,
        "bridgeExpireTime": {
            "instantString": "2020-06-20T19:00:00Z"
        }
    }
    ```

    * `info`: Metadata about the payload.
    * `side`: The type of transaction (e.g., `BUY`)
    * `ctsQuoteId`: The specific identifier for the quote
    * `streamIntervals`: A list of intervals with `streamIntervalPrice`, `streamIntervalQuantity`, `streamUid` to indicate the price, the quantity, and the unique identifiers.
    * `streamStart` and `bridgeExpireTime`: Objects containing timestamp strings, defining the start and expiration/end times for the quote stream.
    * `intervalDurationInMinutes`: Indicates the duration in minutes for each streaming interval.            

### [EiCreatedStreamTenderPayload](#)

Design of the component:
In the CTS market, stream tenders do not exist. They are simply a client-side semantic that allows clients to construct a stream tender specifying a stream of resource purchases or sales. Stream tenders themselves are just a sequence of separate tenders with different prices and quantities, arranged in sequential intervals of the same length. So, we can leverage the existing architecture around creating tenders to generate a sequence of createTender requests according to the prices and intervals outlined in the stream tender object. This may later be changed with the implementation of `allOrNone`, but currently, it serves our purposes.

Please note, this class' main functionality stems from [TeuaRestController.java](https://github.com/EnergyMashupLab/eml-cts/blob/dev-sprint2-streams/complete/src/main/java/org/theenergymashuplab/cts/controller/TeuaRestController.java) to [LmaRestController.java](https://github.com/EnergyMashupLab/eml-cts/blob/dev-sprint2-streams/complete/src/main/java/org/theenergymashuplab/cts/controller/LmaRestController.java) and finally ends in the [LmeRestController.java](https://github.com/EnergyMashupLab/eml-cts/blob/dev-sprint2-streams/complete/src/main/java/org/theenergymashuplab/cts/controller/LmeRestController.java). 

The JSON structure posted to the endpoint includes:
    
```json
Post to : http://localhost:8080/...
{
    "info": "ClientCreateStreamTenderPayload",
    "side": "BUY",
    "ctsTenderId": 0,
    "streamIntervals": [
            {"streamIntervalPrice":190, "streamIntervalQuantity":50, "streamUid": 1},
            {"streamIntervalPrice":110, "streamIntervalQuantity":20, "streamUid": 1},
            {"streamIntervalPrice":123, "streamIntervalQuantity":23, "streamUid": 1},
            {"streamIntervalPrice":123, "streamIntervalQuantity":23, "streamUid": 1},
            {"streamIntervalPrice":112, "streamIntervalQuantity":33, "streamUid": 1},
            {"streamIntervalPrice":200, "streamIntervalQuantity":53, "streamUid": 1}
    ],
    "streamStart":{"instantString": "2020-06-20T08:00:00Z"},
    "intervalDurationInMinutes": 60,
    "bridgeExpireTime": {
        "instantString": "2020-06-20T19:00:00Z"
    }
}
```

* `info`: Metadata about the payload.
* `side`: The type of transaction (e.g., `BUY`)
* `ctsTenderId`: The specific identifier for the Tender 
* `streamIntervals`: A list of intervals with `streamIntervalPrice`, `streamIntervalQuantity`, `streamUid` to indicate the price, the quantity, and the unique identifiers.
* `streamStart` and `bridgeExpireTime`: Objects containing timestamp strings, defining the start and expiration/end times for the quote stream.
* `intervalDurationInMinutes`: Indicates the duration in minutes for each streaming interval.            