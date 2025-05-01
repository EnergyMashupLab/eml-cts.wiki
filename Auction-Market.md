# Auction Market

The EML-CTS Auction Market is a decentralized, standards-compliant transactive energy system that enables autonomous agents to coordinate energy buying and selling in real time. The auction market is powered and built through the CTS model.

For more information about the type of auction market, see https://en.wikipedia.org/wiki/Double_auction

## How it works
The implementation allows for listings of both buyers and sellers. Orders are sent through tenders using payloads. Specifically, these are done through ClientTender, ClientStreamTender, ClientQuote, ClientStreamQuote, and ClientQuote payload classes.

Each payload for tenders contains info such as which side (buy/sell), tenderId, quantity, price, streamInterval (for stream tenders), etc.
For more information, see [JSON Payload Documentation](https://github.com/EnergyMashupLab/eml-cts/wiki/JSON-Payload-Documentation)

## Testing
For testing, 