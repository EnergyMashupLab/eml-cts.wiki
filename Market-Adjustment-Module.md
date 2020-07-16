

Market Adjustments The local micromarket that operates the local microgrid may opt to (or be required by regulation to) assess any number of local charges. These may include but are not limited to:

    Local distribution charge per transaction to pay for microgrid operation and infrastructure.
    Ratable fee (5%) on transactions to pay for microgrid operation and infrastructure..
    Preferred pricing on Distributed Energy sources
    Preferred pricing on Green Energy Sources
    Distribution Congestion Charges
    Discounts or Premiums based on Social Credit
    Discounts given to designated classes of the community, whether for socioeconomic status, or to battlefield-disabled veterans or to retiree households…

The architecture places these market adjustments at the edge, so the Local Market and the Local Market Engine (LME) may ignore them.

    If my socioeconomic status grants me a 2 cent discount per kilowatt, each tender I make is rounded up on the edge, so my 8 cent bid competes with your 10 cent bid to acquire power from the market.
    If our shared use agreement adds a penny to each transaction, that is allocated when the bid enters the market.
    Once in the market, all bids are comparable, because the discounts, premiums, and fees have already been assessed. The entry of all tenders to the market is through the EI2J interface to the Market Agent. The EI2J module includes a call-out to an external MarketAdjustment module. As implemented in this repository, the MarketAdjustment module is null, that is, it returns exactly what is submitted.

The only part of the market that can be adjusted is the Payload. Typically the initial payload is presented initially Tender. Adjustments might, for example, adjust a price differential to meet one of the goals as described above. The MarketAdjustment cannot change the tendered product, as each TEUA and Local Market are focused on single product. Changing the product would make payload invalid for the specified Local Market. Custom MarketModification can be quite creative, but caution should be used as changes not thoroughly considered might cause failures in the market matchin engine.

When Transactions are created, they flow back from the Local Market Agent to the TEUA. Changes should be made on this side that properly balance the changes made on the Tender side.

Interfering with markets is a careful process. The leaders of this project can only caution that any Market Adjustments be made carefully, and be simulated extensively.

Another consideration is that any adjustments will be reflected in the ledger. Assume that a Socioeconomic marker awards some a 2 cent discount per kWh. That change must be accounted for in the ledger. It is out of scope for this project to determine where all these fees and charges are applied. Are socioeconomic discounts summed and a bill sent to the state welfare agency? Are they charged back to the ISO? Are they netted paid for by the neighborhood / district energy association that votes them in? Are the distribution charges summed and placed into an escrow account of the HOA? That is all out of scope.
