Each of these classes generate the specified objects in place and send the objects directly to the TEUA Controller.
### RandomCreateClientTender Class
Generates 50 random ClientCreateTenderPayload objects. 

Options exist to specify number of tenders generated, a range of values for the tenders, and a range of quantities for the tenders.
### RandomCreateClientStreamTender Class
Generates 50 random ClientCreateStreamTenderPayload objects with 6 stream intervals each. 

Options exist to specify number of tenders and stream intervals generated, a range of values for the tenders, and a range of quantities for the tenders.
### RandomCreateClientQuote Class
Generates 50 random ClientCreateQuotePayload objects. 

Options exist to specify number of quote create requests, a range of values for the quote create requests, and a range of quantities for the quote create requests.
### RandomCreateClientStreamQuote Class
Generates 50 random ClientCreateStreamQuotePayload objects with 6 stream intervals each. 

Options exist to specify number of quote create requests and stream intervals generated, a range of values for the quote create requests, and a range of quantities for the quote create requests.
### RandomAcceptClientQuote Class
Generates 50 random ClientAcceptQuotePayload objects. 

Because the Quote IDs of quote accepts generated must match the Quote IDs of quote create requests, which are not known by this generator, this class is currently useless.