Pseudocode for LMA Main Loop
=======================

### Logical Description - Parallel Activities
<pre><code>
    1. Receive an EiCreateTender message (from a TEUA)><br />
    2. Respond to the TEUA with an EiCreatedTender message<br />
    3. Forward a [possibly rewritten] EiCreateTender to LMM <br />
    4. When the Matching Engine (parithy) matches and clears tenders aynchronously it sends EiCreateTransaction back to the LMM which forwards to LMA. 
    5. Add transaction quantity and buy/sell to the positiion for both parties<br />
    6. Respond to LMM with EiCreatedTransaction<br />
    7. Send [possibly rewritten] EiCreateTransaction to requesting TEUAs (mapping PartyId and CounterPartyId to the correct TEUA id) <br />
    8. Receive EiCreatedTransaction from TEUA and forward to LMM
</code></pre><br />

### Details of POST Requests

See [separate URI Structure and Payloads](uri_structure.md). 

