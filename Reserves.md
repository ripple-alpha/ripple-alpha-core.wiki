# Reserves

The XLA Ledger applies _reserve requirements_, in XLA, to protect the shared global ledger from growing excessively large as the result of spam or malicious usage. The goal is to constrain the growth of the ledger to match improvements in technology so that a current commodity-level machine can always fit the current ledger in RAM and the full ledger history on disk.

To submit transactions, an address must hold a minimum amount of XLA in the shared global ledger. You cannot send this XLA to other addresses. To fund a new address, you must send enough XLA to meet the reserve requirement.

The current minimum reserve requirement is **20 XLA**. (This is the cost of an address that owns no other objects in the ledger.) Each new account must set aside this much XLA, which cannot be recovered or sent to others.


## Base Reserve

* The **Base Reserve** is a minimum amount of XLA that is required for every address in the ledger. Currently, this is 20 XLA (`20000000` drops).


## Going Below the Reserve Requirement

During transaction processing, the _transaction cost_ destroys some of the sending address's XLA balance. This can cause an address's XLA to go below the reserve requirement.

When an address holds less XLA than its current reserve requirement, it cannot send new transactions that would transfer XLA to others. Even so, the address continues to exist in the ledger and can send other transactions as long as it has enough XLA to pay the transaction cost. The address can become able to send all types of transactions again if it receives enough XLA to meet its reserve requirement again, or if the [reserve requirement decreases](#changing-the-reserve-requirements) to less than the address's XLA holdings.


## Changing the Reserve Requirements

The XLA Ledger has a mechanism to adjust the reserve requirements for long-term changes in the value of XLA. Any changes have to be approved by the consensus process. 
