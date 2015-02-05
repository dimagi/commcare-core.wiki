# Change Log

V.1 - Initial Version

# Ledger Workflow XML Schema 

**this needs to be rewritten**

Ledger Models in CommCare applications provide a mechanism to store a structured list of numeric values. Unlike a case, where each property tracked has to have a structurally unique ID, in a ledger the list of what is tracked can be defined dynamically. 

Currently ledger models have a "0 or 1" relationship with cases, and piggy-back onto the case lifecycle. If a ledger model exists for a case, it will be synced down for any user who receives that case. If a case is no longer relevant for a user, the ledger model associated with that case will be purged. Ledger models never need to be "declared" before a transaction references them. The first transaction processed will create a ledger model in the system.

Inside of their model, there can be multiple ledgers, each with a unique ID, so that different values can be tracked (IE: Real ledgers, losses, estimates of consumption). The term "ledger" refers to a set of products all "tagged" with the same ledger-id, and associated with a case. IE: an individual case has a set of "ledgers", within a "ledger" of that case, each product should represent the same type of value being tracked. 

## Ledger XML Transactions

Modifications to the ledger database occur when a valid ledger xml transaction is found while processing a form. All transactions in CommCare are processed in document order, so a transaction which occurs above another will be processed before the latter. All ledger transactions are defined in the '''http://commtrack.org/stock_report''' namespace. Currently two transactions are available, `<balance>``` and ```xml

<!-- Per-Product Ledger Transfer -->

 <transfer xmlns="http://commtrack.org/section_report" src="" dest="" type="" date="">
                                                    <!-- src - At Most One (Exactly One if dest is not defined): the GUID of the the entity whose ledger model should have its its entry values on the specified section subtracted by the described quantities  -->         
                                                    <!-- dest- At Most One (Exactly One if src is not defined): the GUID of the the entity whose ledger model should have its its entry values on the specified section subtracted by the described quantities -->
                                                    <!-- date - Exactly One: The date and time when this transfer occurred-->
                                                    <!-- type- At Most One: An arbitrary string which describes what action is being represented by this transfer (like "loss", "receipt", etc). Can be used to provide the id of a structured action in a fixture. -->
    <entry id="">
                                                    <!-- id - Exactly One: The unique ID of this entry .-->         
        <value section-id="" quantity="" exponent=""/>
                                                    <!-- section-id- Exactly One: The ID of the section that this entry transfer should be applied to. Must exist if <transfer> does not supply a ledger ID. Must not exist otherwise. -->
                                                    <!-- quantity- Exactly One: The quantity (an integer value) of the entry being reported-->
                                                    <!-- [Not yet implemented, proposed] exponent- Zero or One: If present, describes the exponent E to be multiplied in the form (10^E) to the quantity. Defaults to 0 -->
    </entry >
 </transfer>
```
