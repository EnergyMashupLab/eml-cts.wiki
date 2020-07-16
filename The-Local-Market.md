There is a principle that any local microgrid can be operated by means of a
local micromarket in transactive energy. This principle is extended to by
considering that any microgrid can as a whole be represented as a single
participant in the micromarket operating a larger scale microgrid. A corollary
is that any participating node in a microgrid might itself be a microgrid
organized internally by a micromarket. (See [Understanding Microgrids as the
Essential Architecture of Smart
Energy](https://www.gridwiseac.org/pdfs/forum_papers12/considine_paper_gi12.pdf).)

In this NIST-CTS project, the principle components of the local micromarket are
the Local Market Agent (LMA) and the Local Market Engine (LME).

The LMA is the common interface for all interactions between buyers and sellers
and the market. Communication with the LMA always uses the Common Transactive
Services (CTS) as defined by TEMIX and refined in the NIST Transactive Energy
Challenge. These services are a sub-set of those that were defined initially in
the [OASIS Energy
Interoperation](http://docs.oasis-open.org/energyinterop/ei/v1.0/energyinterop-v1.0.html)
standard.

The LME is best understood as a match engine. The LME receives structured
requests from the LMA, and then matches Buyer and Seller in accord with rules.
Different markets have distinct matching algorithms. The Double Auction Market
periodically clears the market with a single price for all buyer and sellers.
Buyers that bid higher than the clearing price and sellers that bid lower are
excluded from that round. The PowerMatcher engine fits a time series of linked
tenders (power curves) selecting a single linked set for each participant over
time. The CTS LME algorithm matches agreements between individual tenders to buy
or to sell by matching price.

The CTS Local Market is designed to support swapping LMEs without changing the
rest of the Local Market.

Other Charges in the Local Market are made through the Market Adjustment
mechanism.
